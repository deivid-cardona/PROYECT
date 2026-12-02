# Despliegue en Proxmox

## 1. Propósito

Este apartado recoge la infraestructura que estoy construyendo en el clúster Proxmox VE del equipo para alojar el laboratorio de HOSTLOCK. Es independiente de las actividades de clase: aquí documento el despliegue del proyecto, no las prácticas realizadas en VirtualBox.

Solo describo lo que he hecho y comprobado. Lo que aún no he realizado figura como pendiente.

## 2. Estado general

| Fase | Estado |
|---|---|
| Revisión del nodo y del clúster | Comprobada |
| Redes virtuales del laboratorio | Comprobada |
| Creación de máquinas virtuales y contenedores LXC | Pendiente |
| Router con firewall y DHCP | Pendiente |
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

Pendiente. Mantendré `hl-router` y `hl-dns` como máquinas virtuales KVM, y crearé contenedores LXC para `hl-bd`, `hl-bkp`, `hl-nube` y `hl-nginx`.

Documentaré para cada máquina su identificador, plantilla o ISO utilizado, recursos asignados, interfaces de red, dirección IP y comprobaciones realizadas.

## 8. Firewall y DHCP

Pendiente. El filtrado con iptables lo aplicaré en `hl-router`, que será la única máquina con una interfaz en cada zona. Documentaré las reglas con su justificación: qué comunicaciones permito entre zonas y cuáles bloqueo. Opcionalmente, `hl-nginx` tendrá un filtrado local propio como segunda capa.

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
| 3 | Máquinas creadas | Pendiente | — |
| 4 | Reglas del firewall | Pendiente | — |
| 5 | Concesión DHCP en una máquina | Pendiente | — |
| 6 | DNS interno | Pendiente | — |
| 7 | Publicación con Cloudflare | Pendiente | — |
| 8 | Pruebas entre zonas | Pendiente | — |

## 14. Limitaciones

El entorno es un laboratorio. Las direcciones, las reglas y las versiones se concretarán durante el desarrollo. El nodo dispone de unos 5,7 GiB de memoria libre, por lo que no puede alojar además un servidor de Wazuh; esa parte exigirá otro nodo o más memoria.

---

[← Volver al contexto del proyecto](../README.md)
