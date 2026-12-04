# Despliegue en Proxmox

## 1. Propósito

Este apartado recoge la infraestructura que estoy construyendo en el clúster Proxmox VE del equipo para alojar el laboratorio de HOSTLOCK. Es independiente de las actividades de clase: aquí documento el despliegue del proyecto, no las prácticas realizadas en VirtualBox.

Solo describo lo que he hecho y comprobado. Lo que aún no he realizado figura como pendiente.

## 2. Estado general

| Fase | Estado |
|---|---|
| Revisión del nodo y del clúster | Comprobada |
| Redes virtuales del laboratorio | Comprobada |
| Creación de máquinas virtuales y contenedores LXC | Parcial: creadas `hl-router`, `hl-dns` y `hl-test`; faltan 4 LXC |
| Router con firewall y DHCP | Parcial: DHCP comprobado; firewall pendiente |
| DNS interno | Pendiente |
| Base de datos | Pendiente |
| Nginx y aplicación | Pendiente |
| Copias de seguridad | Pendiente |
| Publicación con Cloudflare | Pendiente |
| Pruebas de segmentación | Pendiente |

## 3. Criterio de virtualización

Utilizo una arquitectura híbrida: mantengo como máquinas virtuales KVM los componentes que ya están creados y necesitan mayor aislamiento, y utilizo contenedores LXC para los servicios Linux ligeros que aún tengo que crear.

`hl-router` y `hl-dns` son máquinas virtuales KVM. El router concentra el firewall, el DHCP y el control del tráfico entre zonas, por lo que necesita un aislamiento más fuerte. `hl-dns` ya está creada como VM y mantiene esa función.

Para `hl-bd`, `hl-bkp`, `hl-nube` y `hl-nginx` utilizaré contenedores LXC. Son servicios Linux independientes y ligeros; al compartir el kernel del host Proxmox, consumen menos memoria y arrancan más rápido que una VM completa. Esto me permite aprovechar mejor los recursos disponibles en el nodo.

| Tipo | Máquinas | Motivo |
|---|---|---|
| VM KVM | hl-router, hl-dns | Mayor aislamiento, kernel propio y componentes ya creados |
| Contenedor LXC | hl-bd, hl-bkp, hl-nube, hl-nginx | Servicios Linux ligeros, menor consumo de RAM y arranque rápido |

## 4. Diseño previsto

Cada máquina cumple una sola función. El router solo lleva firewall y DHCP; el resto de servicios se separa en máquinas independientes.

| Máquina | Tipo | Función | Zona | IP prevista |
|---|---|---|---|---|
| hl-router | VM KVM | Firewall y DHCP | Todas | .1 en cada red |
| hl-dns | VM KVM | DNS interno | Gestión | 10.10.10.53 |
| hl-bd | LXC | Base de datos | Gestión | 10.10.10.30 |
| hl-bkp | LXC | Copias de seguridad | Gestión | 10.10.10.40 |
| hl-nube | LXC | Aplicación | Aplicación | 10.10.30.81 |
| hl-nginx | LXC | Publicación web | DMZ | 10.10.20.80 |
| hl-test | LXC | Cliente de pruebas | Gestión | DHCP (10.10.10.100) |

`hl-test` no estaba en el diseño inicial. Es un contenedor que utilizo como cliente de pruebas en la zona de Gestión, por ejemplo para comprobar el DHCP. Su función como cliente de pruebas es la que le asigno en el laboratorio y aún no está confirmada con el equipo.

`hl-router` dispone además de una interfaz en `vmbr0` para conectarse a la red del laboratorio; su dirección no se publica en este documento por ser un repositorio público.

| Zona | Red | Puente en Proxmox |
|---|---|---|
| Gestión | 10.10.10.0/24 | vmbr10 |
| DMZ | 10.10.20.0/24 | vmbr20 |
| Aplicación | 10.10.30.0/24 | vmbr30 |

Las direcciones y las zonas son una propuesta y se confirmarán con el equipo antes de aplicarlas. La red de gestión del clúster (`vmbr0`) no se modifica.

## 5. Revisión del nodo

El trabajo lo realizo en el nodo `nodo2`, que forma parte del clúster `cluster-fp`. Antes de crear nada revisé su estado con estos comandos:

```bash
hostname
pvecm status
ip -br address
cat /etc/network/interfaces
pvesm status
free -h
```

| Elemento | Resultado observado |
|---|---|
| Clúster | cluster-fp, 2 nodos, con quórum |
| Votos | 2 esperados y 2 presentes |
| Almacenamiento `local` | Directorio, unos 71 GB totales |
| Almacenamiento `local-lvm` | LVM-thin, unos 148 GB totales y sin uso |
| Memoria | 7,6 GiB totales y 5,7 GiB disponibles |
| Redes existentes | Solo `vmbr0`, usada por la gestión del clúster |

Con dos nodos y dos votos esperados, si uno queda apagado o sin red el otro pierde el quórum. Por eso no apago ni reinicio el otro nodo sin avisar al equipo.

Los identificadores 101 a 107 ya están en uso en el clúster. Las máquinas del laboratorio utilizarán el rango 201 a 299 para evitar conflictos.

![Estado del nodo y del clúster](evidencias/01-estado-nodo-cluster.png)

## 6. Redes del laboratorio

Añadí tres puentes de Linux al nodo, sin puerto físico, de modo que quedan aislados de la red real. Antes del cambio guardé una copia de `/etc/network/interfaces`. No modifiqué `vmbr0`.

| Puente | Zona | Comentario |
|---|---|---|
| vmbr10 | Gestión | HOSTLOCK-gestion |
| vmbr20 | DMZ | HOSTLOCK-dmz |
| vmbr30 | Aplicación | HOSTLOCK-aplicacion |

Cada puente lo definí con `bridge-ports none`, `bridge-stp off` y `bridge-fd 0`, y lo apliqué con `ifreload -a`. Después comprobé con `ip -br address | grep vmbr` que aparecen `vmbr0`, `vmbr10`, `vmbr20` y `vmbr30`. Los tres nuevos muestran el estado `UNKNOWN` y solo una dirección IPv6 local, lo habitual en un puente sin puerto físico.

![Puentes del laboratorio](evidencias/02-puentes-laboratorio.png)

Para revertir el cambio basta restaurar la copia guardada y ejecutar `ifreload -a`.

## 7. Máquinas virtuales y contenedores LXC

Estado a 4 de diciembre de 2026. Las máquinas se crearon en `nodo2` con identificadores del rango 201 a 299.

| ID | Nombre | Tipo | Sistema | CPU | RAM | Disco | Interfaces |
|---|---|---|---|---|---|---|---|
| 201 | hl-router | VM KVM | Debian 13 | 1 | 1024 MB | 8 GB | vmbr0, vmbr10, vmbr20, vmbr30 |
| 202 | hl-dns | VM KVM | Sin confirmar | 1 | 512 MB | 8 GB | vmbr0, vmbr10 y una segunda interfaz en vmbr0 |
| 210 | hl-test | LXC sin privilegios | Debian | 1 | 512 MB + 512 MB de swap | 4 GB | vmbr10 (DHCP) |

`hl-dns` tiene una segunda interfaz en `vmbr0` que no estaba en el diseño y está pendiente de revisar. Las tres máquinas están en marcha con `onboot: 0`, es decir, no arrancan solas con el nodo.

En `hl-router`, las interfaces `ens19`, `ens20` y `ens21` tienen las direcciones `10.10.10.1/24`, `10.10.20.1/24` y `10.10.30.1/24`, correspondientes a Gestión, DMZ y Aplicación.

Todavía faltan los contenedores `hl-bd` (203), `hl-bkp` (204), `hl-nube` (205) y `hl-nginx` (206).

![Máquinas creadas](evidencias/03-maquinas-creadas.png)

![Configuración de las máquinas](evidencias/04-configuracion-vms.png)

## 8. Firewall y DHCP

### DHCP (comprobado)

`hl-router` ejecuta `isc-dhcp-server`, activo y escuchando en `ens19`, `ens20` y `ens21`.

| Zona | Red | Rango | Puerta de enlace |
|---|---|---|---|
| Gestión | 10.10.10.0/24 | .100 a .200 | 10.10.10.1 |
| DMZ | 10.10.20.0/24 | .100 a .200 | 10.10.20.1 |
| Aplicación | 10.10.30.0/24 | .100 a .200 | 10.10.30.1 |

El servidor reparte como DNS la dirección `10.10.10.53` (`hl-dns`, todavía sin configurar). La concesión dura 3600 s por defecto y 7200 s como máximo. Los rangos no se solapan con las IP fijas previstas.

`hl-test` recibió `10.10.10.100/24` con ruta por defecto por `10.10.10.1`. El reenvío de paquetes (`ip_forward`) vale `1` en el router; no he comprobado todavía que sea persistente tras un reinicio.

La prueba cubre solo la zona de Gestión. No tengo evidencia de DHCP en DMZ ni en Aplicación.

![DHCP en el cliente](evidencias/05a-dhcp-cliente-hl-test.png)

![DHCP en el servidor](evidencias/05b-dhcp-servidor-hl-router.png)

### Firewall (pendiente)

Las reglas de iptables y el NAT aún no están revisados ni configurados. El filtrado con iptables lo aplicaré en `hl-router`, que será la única máquina con una interfaz en cada zona. Documentaré las reglas con su justificación: qué comunicaciones permito entre zonas y cuáles bloqueo. Opcionalmente, `hl-nginx` tendrá un filtrado local propio como segunda capa.

## 9. DNS interno y externo

Pendiente. `hl-dns` será el servidor DNS interno del laboratorio. Resolverá los nombres de las máquinas de las redes de Gestión, DMZ y Aplicación.

El dominio interno elegido es `hostlock.local`. Los nombres de las máquinas seguirán este formato:

- `hl-router.hostlock.local`
- `hl-dns.hostlock.local`
- `hl-bd.hostlock.local`
- `hl-bkp.hostlock.local`
- `hl-nube.hostlock.local`
- `hl-nginx.hostlock.local`

He elegido `hostlock.local` porque es un dominio interno sencillo, no requiere adquirir un dominio público y permite identificar fácilmente los equipos del laboratorio. No modifica el direccionamiento actual: solo define el nombre del espacio DNS que gestionará `hl-dns`.

El sufijo `.local` está reservado para mDNS (*Multicast DNS*), un mecanismo de descubrimiento de dispositivos en una red local. En un entorno empresarial grande podría generar conflictos con servicios que utilizan mDNS, como impresoras o descubrimiento automático de dispositivos.

En este laboratorio se utiliza como dominio interno porque el entorno es controlado, las máquinas usarán `hl-dns` como servidor DNS y no se prevé depender de mDNS para la resolución de nombres. Esta decisión se documenta para que quede claro que es una elección práctica para el proyecto, no una recomendación general para entornos de producción.

Cloudflare se utilizará exclusivamente para el DNS público y la publicación externa de la aplicación web. El dominio público adquirido por el equipo se gestionará en Cloudflare, y el acceso desde Internet se realizará mediante Cloudflare Tunnel hacia `hl-nginx`, situado en la DMZ.

De esta forma se separa el DNS interno del externo: los servicios internos permanecen aislados y solo la aplicación web publicada será accesible desde Internet. Cloudflare no sustituirá al DNS interno ni al firewall.

## 10. Publicación con Cloudflare

Pendiente. La aplicación web se publicará desde `hl-nginx`, situado en la DMZ, mediante Cloudflare Tunnel. Cloudflare actuará como DNS autoritativo del dominio público adquirido por el equipo y gestionará los registros DNS necesarios para acceder a la web desde Internet.

El túnel establecerá una conexión saliente desde `hl-nginx` hacia Cloudflare, por lo que no será necesario abrir puertos de entrada en la DMZ. El firewall de `hl-router` deberá permitir únicamente el tráfico necesario para esa conexión.

La secuencia prevista será:

1. Adquirir un dominio.
2. Añadirlo a Cloudflare y cambiar los nameservers del registrador por los de Cloudflare.
3. Crear un túnel con nombre en `hl-nginx`.
4. Crear un registro CNAME para el subdominio público de la web.
5. Acceder a la web desde Internet mediante el dominio público.

Cloudflare actúa como capa adicional delante de Nginx y no sustituye al firewall ni al DNS interno.

## 11. Servicios

Pendiente. Instalaré y configuraré DNS interno, base de datos, Nginx, la aplicación y las copias de seguridad en máquinas independientes.

## 12. Comprobaciones

Pendiente. Comprobaré las comunicaciones permitidas y las bloqueadas entre zonas, y registraré el resultado real.

## 13. Resumen de evidencias

| Nº | Evidencia | Estado | Captura |
|---|---|---|---|
| 1 | Estado del nodo y del clúster | Incorporada | [Ver evidencia](evidencias/01-estado-nodo-cluster.png) |
| 2 | Puentes del laboratorio | Incorporada | [Ver evidencia](evidencias/02-puentes-laboratorio.png) |
| 3 | Máquinas creadas | Incorporada | [Lista](evidencias/03-maquinas-creadas.png) y [configuración](evidencias/04-configuracion-vms.png) |
| 4 | Reglas del firewall | Pendiente | — |
| 5 | Concesión DHCP en una máquina | Incorporada | [Cliente](evidencias/05a-dhcp-cliente-hl-test.png) y [servidor](evidencias/05b-dhcp-servidor-hl-router.png) |
| 6 | DNS interno | Pendiente | — |
| 7 | Publicación con Cloudflare | Pendiente | — |
| 8 | Pruebas entre zonas | Pendiente | — |

## 14. Limitaciones

El entorno es un laboratorio. Las direcciones, las reglas y las versiones se concretarán durante el desarrollo. El nodo dispone de unos 5,7 GiB de memoria libre, por lo que no puede alojar además un servidor de Wazuh; esa parte exigirá otro nodo o más memoria.

Estado a 4 de diciembre de 2026: las máquinas no arrancan automáticamente con el nodo (`onboot: 0`), el DHCP solo se ha probado en la zona de Gestión, y el DNS interno y el firewall siguen sin configurar.

---

[← Volver al contexto del proyecto](../README.md)
