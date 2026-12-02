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
| Publicación con Cloudflare | Pendiente |
| DNS | Pendiente |
| Base de datos | Pendiente |
| Nginx y aplicación | Pendiente |
| Copias de seguridad | Pendiente |
| Pruebas de segmentación | Pendiente |

## 3. Criterio de virtualización

He decidido utilizar contenedores LXC para la mayoría de los servicios del laboratorio y máquinas virtuales KVM solo en los casos en los que aportan una ventaja real.

Los contenedores LXC son adecuados para servicios Linux ligeros que controlo yo mismo, como DNS, Nginx, la base de datos, la aplicación y las copias de seguridad. Comparten el kernel del host Proxmox, por lo que consumen menos memoria y arrancan más rápido que una máquina virtual completa. Esto me permite aprovechar mejor los recursos disponibles en el nodo.

Las máquinas virtuales las reservo para el router, el firewall y el DHCP, porque es el componente que separa las zonas de red y necesita un aislamiento más fuerte. También utilizaré una VM si necesito ejecutar Docker, Windows, FreeBSD, una aplicación con requisitos especiales del kernel o un entorno con interfaz gráfica.

| Tipo | Cuándo lo utilizo | Motivo |
|---|---|---|
| Contenedor LXC | Servicios Linux propios, ligeros y sin Docker | Menor consumo de RAM, arranque rápido y buena integración con Proxmox |
| Máquina virtual KVM | Router, firewall, DHCP, Docker, Windows o interfaces gráficas | Mayor aislamiento, kernel propio y compatibilidad con más sistemas operativos |

## 4. Diseño previsto

Cada máquina cumple una sola función. El router solo lleva firewall y DHCP; el resto de servicios se separa en contenedores independientes.

| Máquina | Tipo | Función | Zona | IP prevista |
|---|---|---|---|---|
| hl-router | VM KVM | Firewall y DHCP | Todas | .1 en cada red |
| hl-dns | LXC | DNS | Gestión | 10.10.10.53 |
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

Pendiente. Crearé una VM KVM para `hl-router` y contenedores LXC para `hl-dns`, `hl-bd`, `hl-bkp`, `hl-nube` y `hl-nginx`.

Documentaré para cada máquina su identificador, plantilla o imagen utilizada, recursos asignados, interfaces de red, dirección IP y comprobaciones realizadas.

## 8. Firewall y DHCP

Pendiente. El filtrado con iptables lo aplicaré en `hl-router`, que será la única máquina con una interfaz en cada zona. Documentaré las reglas con su justificación: qué comunicaciones permito entre zonas y cuáles bloqueo. Opcionalmente, `hl-nginx` tendrá un filtrado local propio como segunda capa.

## 9. Publicación con Cloudflare

Pendiente. La publicación del servicio web a través de Cloudflare la realizaré desde `hl-nginx`, en la DMZ. El resto de máquinas no se publica. Cloudflare actúa como capa adicional delante de Nginx y no sustituye al firewall.

El equipo no dispone por ahora de dominio ni de cuenta de Cloudflare. Por eso planteo esta secuencia:

1. Para la demostración, un túnel rápido (Quick Tunnel) con `cloudflared`, que no requiere cuenta ni dominio. Cloudflare lo orienta a pruebas y desarrollo, y su dirección es aleatoria.
2. Si necesito una dirección estable, adquirir un dominio, añadirlo a Cloudflare y crear un túnel con nombre.

El túnel abre una conexión de salida hacia Cloudflare, por lo que no exige abrir puertos de entrada en la DMZ. Las reglas del router deberán permitir esa salida desde `hl-nginx`.

## 10. Servicios

Pendiente. Instalaré y configuraré DNS, base de datos, Nginx, la aplicación y las copias de seguridad en contenedores LXC independientes.

## 11. Comprobaciones

Pendiente. Comprobaré las comunicaciones permitidas y las bloqueadas entre zonas, y registraré el resultado real.

## 12. Resumen de evidencias

| Nº | Evidencia | Estado | Captura |
|---|---|---|---|
| 1 | Estado del nodo y del clúster | Incorporada | [Ver evidencia](evidencias/01-estado-nodo-cluster.png) |
| 2 | Puentes del laboratorio | Incorporada | [Ver evidencia](evidencias/02-puentes-laboratorio.png) |
| 3 | Máquinas creadas | Pendiente | — |
| 4 | Reglas del firewall | Pendiente | — |
| 5 | Concesión DHCP en una máquina | Pendiente | — |
| 6 | Publicación con Cloudflare | Pendiente | — |
| 7 | Pruebas entre zonas | Pendiente | — |

## 13. Limitaciones

El entorno es un laboratorio. Las direcciones, las reglas y las versiones se concretarán durante el desarrollo. El nodo dispone de unos 5,7 GiB de memoria libre, por lo que no puede alojar además un servidor de Wazuh; esa parte exigirá otro nodo o más memoria. Un túnel rápido de Cloudflare no es adecuado para un servicio estable.

---

[← Volver al contexto del proyecto](../README.md)
