# Proxmox VE — Clúster y redes de laboratorio

En este apartado reúno los fundamentos y el desarrollo de mi laboratorio Proxmox para HOSTLOCK. Trabajaré con un clúster, una red con IPTables en VirtualBox o VMware y otra con un router LXC, Alpine Linux y Nginx en Proxmox.

## Índice

- [Avance](#avance)
- [1. Fundamentos](#1-fundamentos)
  - [1.1. Clúster de Proxmox](#11-clúster-de-proxmox)
  - [1.2. Emulación del clúster](#12-emulación-del-clúster)
  - [1.3. Alta disponibilidad](#13-alta-disponibilidad)
  - [1.4. Hipervisores de tipo 1 y tipo 2](#14-hipervisores-de-tipo-1-y-tipo-2)
  - [1.5. Sistema operativo y virtualización](#15-sistema-operativo-y-virtualización)
  - [1.6. QEMU, KVM, noVNC y Ceph](#16-qemu-kvm-novnc-y-ceph)
  - [1.7. Usuarios, grupos y roles](#17-usuarios-grupos-y-roles)
  - [1.8. ISO y plantillas](#18-iso-y-plantillas)
- [2. Clúster](#2-clúster)
  - [2.1. Hardware y preparación](#21-hardware-y-preparación)
  - [2.2. Creación y comprobaciones](#22-creación-y-comprobaciones)
  - [2.3. Incidencias](#23-incidencias)
  - [2.4. Retirada de nodos y desmantelamiento](#24-retirada-de-nodos-y-desmantelamiento)
- [3. Red en VirtualBox o VMware](#3-red-en-virtualbox-o-vmware)
  - [3.1. Router y cliente](#31-router-y-cliente)
  - [3.2. IPTables y pruebas](#32-iptables-y-pruebas)
- [4. Red en Proxmox](#4-red-en-proxmox)
  - [4.1. Topología y bridges](#41-topología-y-bridges)
  - [4.2. Router LXC y VM Alpine](#42-router-lxc-y-vm-alpine)
  - [4.3. Configuración de red y Netplan](#43-configuración-de-red-y-netplan)
  - [4.4. IPTables](#44-iptables)
  - [4.5. Nginx y acceso desde la WAN](#45-nginx-y-acceso-desde-la-wan)
  - [4.6. Persistencia, pruebas e incidencias](#46-persistencia-pruebas-e-incidencias)
- [5. Evidencias](#5-evidencias)
- [6. Fuentes](#6-fuentes)

## Avance

| Apartado | Realizado | Pendiente |
|---|---|---|
| Fundamentos | [Conceptos y componentes](#1-fundamentos) | — |
| Clúster | [Procedimiento previsto](#2-clúster) | Preparar máquinas, configurar y comprobar |
| VirtualBox/VMware | [Diseño](#3-red-en-virtualbox-o-vmware) | Configurar router, cliente y salida a Internet |
| Red Proxmox | [Diseño](#4-red-en-proxmox) | Configurar bridges, LXC, Alpine, IPTables y Nginx |
| Evidencias | — | Añadir capturas y salidas reales |

He desarrollado los fundamentos y el diseño. La instalación y las pruebas siguen pendientes.

## 1. Fundamentos

### 1.1. Clúster de Proxmox

Un clúster agrupa nodos Proxmox para administrarlos conjuntamente. `pvecm` administra el clúster, Corosync mantiene la comunicación y pertenencia y `pmxcfs` distribuye su configuración.

No suma automáticamente la RAM de los nodos ni convierte sus discos locales en almacenamiento compartido.

### 1.2. Emulación del clúster

Puedo montar varios nodos Proxmox como VM sobre otro hipervisor mediante virtualización anidada. Para ejecutar invitados KVM dentro de ellos necesito exponer las extensiones de virtualización y comprobar la compatibilidad del entorno.

Este montaje permite practicar, pero todos los nodos siguen dependiendo del mismo equipo físico.

### 1.3. Alta disponibilidad

La alta disponibilidad requiere quorum estable, comunicaciones fiables, discos disponibles, capacidad en los nodos restantes y recursos configurados en el gestor HA. El fencing mediante watchdog ayuda a evitar ejecuciones incompatibles.

El quorum necesita una mayoría de votos. Se recomiendan al menos tres nodos para un quorum fiable. Dos nodos pueden apoyarse en un QDevice externo, que aporta un voto pero no ejecuta invitados.

Crear un clúster no activa por sí solo HA. Reiniciar un recurso en otro nodo puede interrumpir el servicio y no sustituye las copias de seguridad.

### 1.4. Hipervisores de tipo 1 y tipo 2

Un hipervisor permite ejecutar VM y administrar sus recursos.

| Tipo | Funcionamiento | Ejemplos |
|---|---|---|
| Tipo 1 | Trabaja sobre la infraestructura del servidor, sin depender de un sistema anfitrión de escritorio | VMware ESXi, Microsoft Hyper-V y KVM en una plataforma dedicada |
| Tipo 2 | Se ejecuta sobre un sistema operativo anfitrión | VirtualBox y VMware Workstation |

Proxmox utiliza KVM integrado en el kernel Linux, no un hipervisor de escritorio de tipo 2.

### 1.5. Sistema operativo y virtualización

Proxmox VE se basa en Debian GNU/Linux e integra administración web, API y línea de comandos.

Incluye dos tecnologías principales:

- QEMU/KVM para VM con kernel propio.
- LXC para contenedores Linux que comparten el kernel del host.

### 1.6. QEMU, KVM, noVNC y Ceph

| Componente | Función |
|---|---|
| QEMU | Modelo de máquina virtual, dispositivos virtuales y emulación |
| KVM | Virtualización asistida por hardware integrada en el kernel Linux |
| noVNC | Acceso a la consola VNC desde el navegador; no es un hipervisor |
| Ceph | Almacenamiento distribuido integrable con Proxmox |

QEMU y KVM trabajan conjuntamente. Ceph ofrece RBD para almacenamiento de bloques y CephFS como sistema de archivos distribuido. La distribución y redundancia dependen de sus políticas.

Ceph consume recursos de disco, RAM y red. No es obligatorio para crear un clúster ni sustituye las copias de seguridad independientes.

### 1.7. Usuarios, grupos y roles

Proxmox aplica permisos mediante usuarios, grupos, roles y ACL sobre rutas de recursos. Incluye `Administrator`, `PVEAdmin`, `PVEVMAdmin`, `PVEVMUser` y `PVEAuditor`; comprobaré sus privilegios en la versión instalada.

La autenticación puede proceder de PAM, del servidor propio de Proxmox o de fuentes externas como LDAP y Active Directory.

Para HOSTLOCK planteo separar administración, operación de invitados, consulta y automatización con tokens API limitados. La creación de estas cuentas queda pendiente.

### 1.8. ISO y plantillas

Los almacenamientos se definen en `/etc/pve/storage.cfg`. Cada backend admite determinados contenidos.

En el almacenamiento de directorio `local`, con su ruta habitual:

```text
/var/lib/vz/template/iso/      Imágenes ISO
/var/lib/vz/template/cache/    Plantillas LXC
```

Las rutas dependen de la configuración y no indican dónde están todos los discos de invitados. `local-lvm` no es un directorio para subir ISO.

## 2. Clúster

### 2.1. Hardware y preparación

Pendiente: registrar CPU física, RAM, discos, interfaces, versión de Proxmox y el hipervisor exterior, si lo utilizo.

Conservo este dimensionamiento orientativo para un laboratorio sin Ceph; todavía no es la asignación definitiva:

| Elemento | CPU | RAM | Disco |
|---|---|---|---|
| Cada nodo pve1, pve2 y pve3 | 2–4 vCPU | 4–8 GB | 40–80 GB |
| Router LXC | 1 vCPU | 512 MB–1 GB | 4–8 GB |
| Alpine con Nginx | 1 vCPU | 512 MB–1 GB | 4–8 GB |

Los invitados consumirán recursos de los nodos que los alojen.

Antes de crear el clúster fijaré nombres e IP, comprobaré conectividad, sincronización de hora, versiones y almacenamiento. Incorporaré los nodos antes de crear invitados en ellos: la unión sustituye la configuración de `/etc/pve` del nodo que se incorpora.

### 2.2. Creación y comprobaciones

Estos son los comandos previstos, todavía no ejecutados.

En el primer nodo:

```bash
pvecm create HOSTLOCK-LAB
pvecm status
```

En cada nodo adicional, sustituyendo la IP:

```bash
pvecm add IP_DEL_NODO_EXISTENTE
```

Comprobaciones:

```bash
pvecm nodes
pvecm status
systemctl status corosync --no-pager
```

Pendiente: añadir miembros, IP y resultados reales del quorum.

### 2.3. Incidencias

Todavía no he registrado incidencias del montaje. Para cada problema anotaré síntoma, diagnóstico, causa, cambio aplicado y comprobación posterior.

Como referencia de diagnóstico revisaré conectividad, hora, versiones y servicios si un nodo no se incorpora; comunicación y miembros si falta quorum; y exposición de virtualización por hardware si falla un invitado anidado. Corosync necesita comunicación estable y de baja latencia.

### 2.4. Retirada de nodos y desmantelamiento

Para retirar un nodo seguiría este procedimiento:

1. Migrar o respaldar invitados y conservar los datos locales.
2. Revisar HA, replicación, almacenamiento, Ceph y QDevice. Si existe un QDevice, seguir primero su procedimiento oficial de retirada.
3. Apagar y aislar el nodo para impedir que vuelva con su configuración antigua.
4. Desde otro nodo con quorum, eliminar el miembro usando su nombre real:

```bash
pvecm delnode NOMBRE_DEL_NODO
pvecm nodes
pvecm status
```

5. Revisar referencias residuales antes de limpiarlas y conservar la configuración necesaria.
6. Reinstalar el nodo antes de reutilizarlo o reincorporarlo.

Retirar un nodo no elimina todo el clúster ni protege automáticamente sus datos. Para desmantelar el laboratorio completo respaldaría primero los servicios y planificaría la retirada de dependencias según el quorum. No forzaría votos como solución habitual a una partición de red. Consultaría el procedimiento oficial antes de cualquier operación destructiva.

## 3. Red en VirtualBox o VMware

### 3.1. Router y cliente

Montaré dos VM: un router con WAN y LAN, y un cliente conectado solo a la red interna. El cliente utilizará la IP LAN del router como puerta de enlace.

```text
Internet / red exterior
          |
      VM router
          |
      Red interna
          |
      VM cliente
```

Pendiente: elegir el hipervisor y registrar sistemas, adaptadores, interfaces, IP, máscaras, gateway y DNS.

### 3.2. IPTables y pruebas

Configuraré encaminamiento IPv4, filtrado y NAT cuando la red exterior no tenga ruta de retorno a la LAN.

Pendiente: añadir comandos completos, explicar sus opciones, configurar persistencia y comprobar conectividad, Internet y DNS. Guardaré las evidencias de esta práctica por separado de las de Proxmox.

## 4. Red en Proxmox

### 4.1. Topología y bridges

```text
Equipo externo del laboratorio
             |
      Red exterior / WAN
             |
           vmbr0
             |
    LXC router (WAN y LAN)
             |
           vmbr1
             |
     VM Alpine — Nginx
```

Los bridges conectan interfaces virtuales. Un bridge sin puerto físico permite crear una red interna del nodo. Tener el mismo nombre de bridge en varios nodos no los conecta automáticamente. Para el diseño inicial alojaré router y Alpine en el mismo nodo.

Pendiente: definir red WAN, gateway exterior, red LAN, direcciones, DNS, interfaces y puerto publicado, evitando solapamientos.

### 4.2. Router LXC y VM Alpine

Crearé un contenedor LXC con interfaces WAN y LAN y una VM Alpine conectada a la LAN. La puerta de enlace de Alpine será la IP LAN del router.

El contenedor comparte el kernel del host. Comprobaré las capacidades de red necesarias sin desactivar el aislamiento ni convertirlo en privilegiado como primera solución.

Pendiente: instalación, recursos definitivos y configuración de ambos equipos.

### 4.3. Configuración de red y Netplan

Proxmox utiliza habitualmente la interfaz web y `/etc/network/interfaces`. Alpine y el contenedor utilizarán el mecanismo correspondiente a su sistema. Solo incluiré Netplan donde realmente se utilice.

Pendiente: incorporar archivos reales, bridges, interfaces, direcciones, rutas y DNS.

### 4.4. IPTables

| Elemento | Función |
|---|---|
| FORWARD | Filtrar tráfico que atraviesa el router |
| PREROUTING | Aplicar DNAT antes de decidir el encaminamiento |
| POSTROUTING | Traducir el origen en la salida |
| MASQUERADE | NAT de origen con la dirección de la interfaz de salida |
| DNAT | Cambiar dirección o puerto de destino |
| Seguimiento de conexiones | Gestionar conexiones y respuestas autorizadas |

Aplicaré las reglas al router de la práctica, sin vaciar las del host Proxmox. Si utilizo OpenWrt, separaré su configuración de las instrucciones de otros sistemas.

Pendiente: comandos con IP e interfaces reales, explicación de opciones y contadores.

### 4.5. Nginx y acceso desde la WAN

Instalaré Nginx en Alpine y comprobaré el servicio primero desde la LAN. Después publicaré la web mediante DNAT en el router y permitiré el tráfico reenviado necesario, comprobando la ruta de retorno y los filtros.

Pendiente: instalación, comandos y prueba desde un equipo externo a la LAN. Antes de publicar concretaré si la WAN será la red del laboratorio o Internet.

### 4.6. Persistencia, pruebas e incidencias

Pendiente:

- Comprobar comunicación de Alpine con el router.
- Comprobar Internet y DNS.
- Acceder a Nginx desde la LAN y la WAN.
- Verificar persistencia tras reiniciar.
- Registrar incidencias y soluciones.

Si falla Internet revisaré gateway, DNS, forwarding, filtros y NAT. Si la web funciona dentro pero no fuera revisaré DNAT, FORWARD, retorno y filtros.

## 5. Evidencias

Guardaré capturas y salidas de comandos en `evidencias/` y enlazaré cada archivo desde el paso correspondiente. Todavía no he añadido evidencias.

Estructura prevista:

```text
evidencias/
├── cluster/
├── virtualbox-vmware/
└── red-proxmox/
```

No añado enlaces a archivos que todavía no existen.

## 6. Fuentes

- [Guía de administración de Proxmox VE](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Gestión del clúster](https://pve.proxmox.com/wiki/Cluster_Manager)
- [Configuración de red](https://pve.proxmox.com/wiki/Network_Configuration)
- [Almacenamiento](https://pve.proxmox.com/wiki/Storage)
- [Características de Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/features)
