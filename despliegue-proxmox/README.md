# Despliegue en Proxmox

## 1. Propósito

Este apartado recoge la infraestructura que se construye en un nodo del clúster Proxmox VE del equipo para alojar el laboratorio de HOSTLOCK. Es independiente de las actividades de clase: aquí se documenta el despliegue del proyecto, no las prácticas realizadas en VirtualBox.

Solo se describe lo que se ha hecho y comprobado. Lo que aún no se ha realizado figura como pendiente.

## 2. Estado general

| Fase | Estado |
|---|---|
| Revisión del nodo y del clúster | Comprobada |
| Redes virtuales del laboratorio | Comprobada |
| Creación de las máquinas virtuales | Pendiente |
| Router con firewall y DHCP | Pendiente |
| Publicación con Cloudflare | Pendiente |
| DNS | Pendiente |
| Base de datos | Pendiente |
| Nginx y aplicación | Pendiente |
| Copias de seguridad | Pendiente |
| Pruebas de segmentación | Pendiente |

## 3. Diseño previsto

Cada máquina cumple una sola función. El router solo lleva firewall y DHCP.

| Máquina | Función | Zona | IP prevista |
|---|---|---|---|
| hl-router | Firewall y DHCP | Todas | .1 en cada red |
| hl-dns | DNS | Gestión | 10.10.10.53 |
| hl-bd | Base de datos | Gestión | 10.10.10.30 |
| hl-bkp | Copias de seguridad | Gestión | 10.10.10.40 |
| hl-nube | Aplicación | Aplicación | 10.10.30.81 |
| hl-nginx | Publicación web | DMZ | 10.10.20.80 |

| Zona | Red | Puente en Proxmox |
|---|---|---|
| Gestión | 10.10.10.0/24 | vmbr10 |
| DMZ | 10.10.20.0/24 | vmbr20 |
| Aplicación | 10.10.30.0/24 | vmbr30 |

Las direcciones y las zonas son una propuesta y se confirmarán con el equipo antes de aplicarlas. La red de gestión del clúster (vmbr0) no se modifica.

## 4. Revisión del nodo

El trabajo se realiza en el nodo `nodo2`, que forma parte del clúster `cluster-fp`. Antes de crear nada se revisó su estado con estos comandos:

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

Con dos nodos y dos votos esperados, si uno de ellos queda apagado o sin red el otro pierde el quórum. Por eso no se apaga ni reinicia el otro nodo sin avisar al equipo.

Los identificadores 101 a 107 ya están en uso en el clúster. Las máquinas del laboratorio utilizarán el rango 201 a 299 para evitar conflictos.

![Estado del nodo y del clúster](evidencias/01-estado-nodo-cluster.png)

## 5. Redes del laboratorio

Se añadieron tres puentes de Linux al nodo, sin puerto físico, de modo que quedan aislados de la red real. Antes del cambio se guardó una copia de `/etc/network/interfaces`. No se modificó `vmbr0`.

| Puente | Zona | Comentario |
|---|---|---|
| vmbr10 | Gestión | HOSTLOCK-gestion |
| vmbr20 | DMZ | HOSTLOCK-dmz |
| vmbr30 | Aplicación | HOSTLOCK-aplicacion |

Cada puente se definió con `bridge-ports none`, `bridge-stp off` y `bridge-fd 0`, y se aplicó con `ifreload -a`. Después se comprobó con `ip -br address | grep vmbr` que aparecen `vmbr0`, `vmbr10`, `vmbr20` y `vmbr30`. Los tres nuevos muestran el estado `UNKNOWN` y solo una dirección IPv6 local, lo habitual en un puente sin puerto físico.

![Puentes del laboratorio](evidencias/02-puentes-laboratorio.png)

Para revertir el cambio basta restaurar la copia guardada y ejecutar `ifreload -a`.

## 6. Máquinas virtuales

Pendiente. Se documentarán el identificador, los recursos y la red de cada máquina.

## 7. Firewall y DHCP

Pendiente. El filtrado con iptables se aplicará en `hl-router`, que es el único equipo con una interfaz en cada zona. Las reglas se documentarán con su justificación: qué comunicación permiten entre zonas y cuáles bloquean. Opcionalmente, `hl-nginx` tendrá un filtrado local propio como segunda capa.

## 8. Publicación con Cloudflare

Pendiente. La publicación del servicio web a través de Cloudflare se realizará desde `hl-nginx`, en la DMZ. El resto de máquinas no se publica. Cloudflare actúa como capa adicional delante de Nginx y no sustituye al firewall.

El equipo no dispone por ahora de dominio ni de cuenta de Cloudflare. Por eso se plantea esta secuencia:

1. Para la demostración, un túnel rápido (Quick Tunnel) con `cloudflared`, que no requiere cuenta ni dominio. Cloudflare lo orienta a pruebas y desarrollo, y su dirección es aleatoria.
2. Si se necesita una dirección estable, adquirir un dominio, añadirlo a Cloudflare y crear un túnel con nombre.

El túnel abre una conexión de salida hacia Cloudflare, por lo que no exige abrir puertos de entrada en la DMZ. Las reglas del router deberán permitir esa salida desde `hl-nginx`.

## 9. Servicios

Pendiente: DNS, base de datos, Nginx, aplicación y copias de seguridad, cada uno en su máquina.

## 10. Comprobaciones

Pendiente. Se comprobarán las comunicaciones permitidas y las bloqueadas entre zonas, y se registrará el resultado real.

## 11. Resumen de evidencias

| Nº | Evidencia | Estado | Captura |
|---|---|---|---|
| 1 | Estado del nodo y del clúster | Incorporada | [Ver evidencia](evidencias/01-estado-nodo-cluster.png) |
| 2 | Puentes del laboratorio | Incorporada | [Ver evidencia](evidencias/02-puentes-laboratorio.png) |
| 3 | Máquinas creadas | Pendiente | — |
| 4 | Reglas del firewall | Pendiente | — |
| 5 | Concesión DHCP en una máquina | Pendiente | — |
| 6 | Publicación con Cloudflare | Pendiente | — |
| 7 | Pruebas entre zonas | Pendiente | — |

## 12. Limitaciones

El entorno es un laboratorio. Las direcciones, las reglas y las versiones se concretarán durante el desarrollo. El nodo dispone de unos 5,7 GiB de memoria libre, por lo que no puede alojar además un servidor de Wazuh; esa parte exigirá otro nodo o más memoria. Un túnel rápido de Cloudflare no es adecuado para un servicio estable.

---

[← Volver al contexto del proyecto](../README.md)
