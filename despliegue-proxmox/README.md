# Despliegue en Proxmox

## 1. Propósito

Este apartado recoge la infraestructura que se construye en un nodo del clúster Proxmox VE del equipo para alojar el laboratorio de HOSTLOCK. Es independiente de las actividades de clase: aquí se documenta el despliegue del proyecto, no las prácticas realizadas en VirtualBox.

Solo se describe lo que se ha hecho y comprobado. Lo que aún no se ha realizado figura como pendiente.

## 2. Estado general

| Fase | Estado |
|---|---|
| Revisión del nodo y del clúster | Pendiente |
| Redes virtuales del laboratorio | Pendiente |
| Creación de las máquinas virtuales | Pendiente |
| Router con firewall y DHCP | Pendiente |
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

Pendiente. Se registrarán el nombre del nodo, el estado del clúster, las redes existentes y el almacenamiento disponible.

```bash
hostname
pvecm status
ip -br address
pvesm status
```

## 5. Redes del laboratorio

Pendiente. Se crearán los puentes sin puerto físico, separados de la red del clúster.

## 6. Máquinas virtuales

Pendiente. Se documentarán el identificador, los recursos y la red de cada máquina.

## 7. Firewall y DHCP

Pendiente. Se indicará qué comunicaciones se permiten entre zonas y cuáles se bloquean, junto con las reglas aplicadas.

## 8. Servicios

Pendiente: DNS, base de datos, Nginx, aplicación y copias de seguridad, cada uno en su máquina.

## 9. Comprobaciones

Pendiente. Se comprobarán las comunicaciones permitidas y las bloqueadas entre zonas, y se registrará el resultado real.

## 10. Resumen de evidencias

| Nº | Evidencia | Estado | Captura |
|---|---|---|---|
| 1 | Estado del nodo y del clúster | Pendiente | — |
| 2 | Puentes del laboratorio | Pendiente | — |
| 3 | Máquinas creadas | Pendiente | — |
| 4 | Reglas del firewall | Pendiente | — |
| 5 | Concesión DHCP en una máquina | Pendiente | — |
| 6 | Pruebas entre zonas | Pendiente | — |

## 11. Limitaciones

El entorno es un laboratorio. Las direcciones, las reglas y las versiones se concretarán durante el desarrollo.

---

[← Volver al contexto del proyecto](../README.md)
