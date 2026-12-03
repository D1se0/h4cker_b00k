---
icon: vial-virus
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Arquitectura LAB (Hacking Ético)

## Índice

- [Introducción](#introduccion)
- [Desarrollo de la práctica](#desarrollo-de-la-practica)

  - [1. OBJETIVO DE LA PRÁCTICA](#1-objetivo-de-la-practica)
  - [2. DISEÑO DE LA ARQUITECTURA](#2-diseno-de-la-arquitectura)
  - [3. CONFIGURACIÓN DE LAS REDES VIRTUALES EN VMWARE](#3-configuracion-de-las-redes-virtuales-en-vmware)
  - [4. CONFIGURACIÓN BÁSICA DE OPNSENSE DESDE LA CONSOLA](#4-configuracion-basica-de-opnsense-desde-la-consola)
  - [5. CONFIGURACIÓN DEL EQUIPO LAN (KALI LINUX)](#5-configuracion-del-equipo-lan-kali-linux)
  - [6. CONFIGURACIÓN WEB DE OPNSENSE: ZONAS, NAT Y ALIAS](#6-configuracion-web-de-opnsense-zonas-nat-y-alias)
  - [7. CONFIGURACIÓN DEL SERVIDOR DMZ (UBUNTU-DMZ)](#7-configuracion-del-servidor-dmz-ubuntu-dmz)
  - [8. CONFIGURACIÓN DE LA WAN SIMULADA (WAN-TEST)](#8-configuracion-de-la-wan-simulada-wan-test)
  - [9. REGLAS DE FIREWALL Y NAT](#9-reglas-de-firewall-y-nat)
  - [10.ACTIVACIÓN DE SURICATA EN MODO IDS](#10activacion-de-suricata-en-modo-ids)
  - [11.PRUEBAS DE BLOQUEO Y REGISTROS](#11pruebas-de-bloqueo-y-registros)
  - [12.EXTRA 1: SURICATA EN MODO IPS](#12extra-1-suricata-en-modo-ips)
  - [13.EXTRA 2: DVWA EN LA DMZ](#13extra-2-dvwa-en-la-dmz)
  - [14.EXTRA 3: REGLAS ADICIONALES](#14extra-3-reglas-adicionales)
  - [15.EXTRA 4: PROTECCIÓN HIDS EN LA DMZ CON FAIL2BAN](#15extra-4-proteccion-hids-en-la-dmz-con-fail2ban)
- [Conclusiones](#conclusiones)

## Introducción

La seguridad perimetral es una de las capas fundamentales de defensa en cualquier infraestructura de red. Un firewall bien diseñado no se limita a permitir o denegar paquetes: segmenta la red en zonas con distintos niveles de confianza, de modo que el compromiso de un servicio expuesto a Internet no suponga automáticamente el compromiso de la red interna de la organización.

Esta práctica consiste en diseñar y desplegar, sobre VMware, un laboratorio de red completo que reproduce un escenario empresarial realista. El entorno se compone de cuatro máquinas virtuales organizadas en tres zonas: una red interna de usuarios (LAN), una zona desmilitarizada (DMZ) que aloja un servidor web y una red externa (WAN) simulada, con una máquina de pruebas denominada WAN-TEST. En el centro de la arquitectura se sitúa un firewall OPNsense que interconecta las tres zonas, aplica NAT y filtra el tráfico entre ellas; sobre él se despliega además Suricata para la detección de intrusiones.

Los equipos que forman el laboratorio son los siguientes:

- Equipo LAN (Kali Linux, 2 GB de RAM): estación de trabajo de la red interna, con las herramientas de auditoría necesarias para generar tráfico legítimo y ataques de prueba.

<figure><img src="../.gitbook/assets/practica-5-01.png" alt=""><figcaption>Figura 1. Máquina virtual Kali Linux (equipo LAN) ya creada en VMware</figcaption></figure>

- Ubuntu-DMZ (Ubuntu Server, 2 GB de RAM): servidor web con Apache y una página de prueba, alojado en la zona expuesta. De forma opcional (extra) puede alojar DVWA (Damn Vulnerable Web Application), una aplicación web vulnerable por diseño pensada para practicar técnicas de hacking web de forma controlada.

<figure><img src="../.gitbook/assets/practica-5-02.png" alt=""><figcaption>Figura 2. Máquina virtual Ubuntu Server para la DMZ ya creada en VMware</figcaption></figure>

- Firewall (OPNsense, 4 GB de RAM): equipo con tres interfaces de red situado entre todas las zonas, responsable del enrutamiento, el NAT, el filtrado y el motor de detección Suricata (IDS/IPS), que ya viene integrado en la plataforma y solo es necesario activar y configurar.

<figure><img src="../.gitbook/assets/practica-5-03.png" alt=""><figcaption>Figura 3. Máquina virtual OPNsense (firewall) ya creada en VMware</figcaption></figure>

- WAN-TEST (Ubuntu Server minimal, 1 GB de RAM): cliente externo simulado que hace las veces del exterior, tanto para comprobar la salida de los equipos internos como para acceder al servidor web de la DMZ a través de la IP de la WAN del firewall.

<figure><img src="../.gitbook/assets/practica-5-04.png" alt=""><figcaption>Figura 4. Máquina virtual Ubuntu Server para la WAN simulada ya creada en VMware</figcaption></figure>

El documento recoge, paso a paso, los requisitos y convenciones de la práctica, el diseño de la arquitectura y el plan de direccionamiento, la creación de las redes virtuales en VMware, la configuración del firewall y de cada una de las máquinas, la publicación del servidor web mediante redirección de puertos, las reglas de filtrado, Suricata en modo IDS, las pruebas de bloqueo y registros y las respuestas a las preguntas del enunciado. Como ampliación se incluyen los extras: modo IPS, DVWA, reglas adicionales y Fail2ban. Se parte de la base de que las cuatro máquinas virtuales ya están instaladas y preparadas para ser configuradas.

El resultado es un entorno aislado, reproducible y seguro sobre el que practicar posteriormente con reglas de firewall, segmentación de redes y detección de intrusiones sin riesgo para redes reales.

## Desarrollo de la práctica

### 1. OBJETIVO DE LA PRÁCTICA

El objetivo de la práctica es desplegar y configurar un laboratorio de seguridad perimetral sobre VMware que simule un escenario real con tres zonas de red (LAN, DMZ y WAN simulada), un firewall central OPNsense y un servidor web en la DMZ, de forma que sirva de banco de pruebas para trabajar con reglas de firewall, NAT y detección de intrusiones. Los objetivos específicos son:

- Diseñar la arquitectura de tres zonas y su plan de direccionamiento IP.
- Crear en VMware las redes virtuales aisladas que representan cada zona (equivalentes a las redes internas Lab-WAN, Lab-LAN y Lab-DMZ).
- Configurar OPNsense con tres interfaces (WAN, LAN y DMZ), NAT de salida y filtrado entre zonas.
- Montar un servidor web Apache en Ubuntu-DMZ y publicarlo en la WAN simulada mediante una redirección de puerto (8080 → 80).
- Simular el exterior con WAN-TEST, sin puerta de enlace ni acceso a Internet real.
- Configurar el equipo Kali Linux de la LAN como estación de trabajo y de auditoría.
- Aplicar una política de filtrado acorde a las buenas prácticas vistas en el tema (denegar por defecto, mínimo privilegio, filtrado de salida y registro) mediante reglas explícitas en LAN, DMZ y WAN.
- Configurar Suricata en modo IDS, realizar las pruebas de bloqueo y consultar los registros del firewall.
- Responder a las preguntas del enunciado y, como ampliación, abordar el modo IPS, DVWA, reglas adicionales y Fail2ban. Requisitos previos. Las cuatro máquinas virtuales (Kali Linux, Ubuntu-DMZ, OPNsense y WANTEST) deben estar ya instaladas en VMware y apagadas. Entre todas suman 9 GB de RAM (2 + 2 + 4 + 1), por lo que se recomienda un equipo anfitrión con al menos 16 GB. Entorno aislado. Esta práctica contiene un servidor deliberadamente vulnerable (DVWA, opcional). Todas las máquinas deben conectarse únicamente a redes aisladas del laboratorio (redes host-only de VMware, equivalentes a las redes internas del enunciado). No se utiliza adaptador puente ni se publica DVWA en una red real o en Internet. Requisitos de las máquinas

Los recursos orientativos de cada máquina virtual se recogen en la Tabla 1.

| Máquina virtual | RAM orientativa | CPU | Disco | Sistema |
| --- | --- | --- | --- | --- |
| OPNsense | 4 GB | 2 vCPU | 20 GB | OPNsense amd64 |
| Kali Linux | 2 GB | 2 vCPU | 25 GB | Kali amd64 |
| Ubuntu-DMZ | 2 GB | 2 vCPU | 20 GB | Ubuntu Server 24.04 LTS |
| WAN-TEST | 1 GB | 1 vCPU | 10 GB | Ubuntu Server minimal / Debian minimal |

*Tabla 1. Requisitos de las máquinas virtuales*

Aspectos que tener en cuenta

1. WAN: desmarcar Block bogon networks, porque 203.0.113.0/24 (TEST-NET-3) está en la lista de bogons y OPNsense bloquearía todo el tráfico de WAN-TEST. Block private networks puede quedarse marcado.

2. LAN: desactivar o eliminar la regla por defecto Default allow LAN to any; si no, ninguna regla restrictiva de la LAN tendrá efecto. Se mantiene la regla anti-lockout.

3. Outbound NAT: modo automático o híbrido, para que la LAN y la DMZ salgan hacia la WAN enmascaradas con 203.0.113.2.

4. Recordatorio teórico: el filtrado es stateful. Las reglas se evalúan en la interfaz de entrada, gana la primera coincidencia y lo no permitido se deniega.

Convenciones

Para tener claro todo el diseño, la Tabla 2 relaciona cada máquina con su adaptador de VMware, su red virtual, el nombre de la interfaz en el sistema operativo y su dirección IP.

| Máquina | Adaptador VMware | Red virtual | Interfaz en el SO | Zona | Dirección IP |
| --- | --- | --- | --- | --- | --- |
| OPNsense | Adaptador 1 | VMnet4 | vmx0 (em0) | WAN | 203.0.113.2/24 |
| OPNsense | Adaptador 2 | VMnet2 | vmx1 (em1) | LAN | 192.168.10.2/24 |
| OPNsense | Adaptador 3 | VMnet3 | vmx2 (em2) | OPT1 → DMZ | 192.168.20.2/24 |
| Kali Linux | Adaptador 1 | VMnet2 | eth0 | LAN | 192.168.10.20/24 |
| Ubuntu-DMZ | Adaptador 1 | VMnet3 | ens33 | DMZ | 192.168.20.30/24 |
| WAN-TEST | Adaptador 1 | VMnet4 | ens33 | WAN | 203.0.113.10/24 |

*Tabla 2. Relación entre máquinas, interfaces, redes virtuales y direcciones IP*

- Los nombres de interfaz del sistema operativo (ens33, eth0…) son de ejemplo: se sustituyen por el nombre real que muestra ip -br link en cada máquina.
- En OPNsense, los nombres vmx0/vmx1/vmx2 (o em0/em1/em2) también son ejemplos: cada tarjeta se identifica por su dirección MAC y por el orden de los adaptadores de VMware.
- Se hace una instantánea (snapshot) de cada máquina virtual tras completar su instalación básica y antes de activar Suricata (y, en su caso, el modo IPS del extra).

### 2. DISEÑO DE LA ARQUITECTURA

El laboratorio se organiza en tres zonas de seguridad conectadas entre sí exclusivamente a través del firewall. Ninguna máquina tiene comunicación directa con otra zona: todo el tráfico atraviesa OPNsense, que decide qué se permite, qué se traduce mediante NAT y qué se inspecciona con Suricata. El laboratorio no necesita Internet para las pruebas funcionales: la WAN es un segmento externo simulado con una máquina de pruebas, WAN-TEST, que permite comprobar conexiones desde un supuesto exterior pero no equivale a una conexión real a Internet. La Figura 5 muestra la topología completa, que sigue el modelo de DMZ de tres patas descrito en el tema.

<figure><img src="../.gitbook/assets/practica-5-05.png" alt=""><figcaption>Figura 5. Topología del laboratorio: LAN, DMZ, WAN simulada y firewall OPNsense</figcaption></figure>

Máquinas del laboratorio

La Tabla 3 resume los equipos, los recursos asignados y su ubicación en la red.

| Máquina | Sistema operativo | RAM | Rol | Red(es) | Dirección IP |
| --- | --- | --- | --- | --- | --- |
| Equipo LAN | Kali Linux | 2 GB | Cliente interno y estación de auditoría | VMnet2 | 192.168.10.20/24 |
| Ubuntu-DMZ | Ubuntu Server | 2 GB | Servidor web Apache | VMnet3 | 192.168.20.30/24 |
| Firewall | OPNsense | 4 GB | Firewall, NAT y Suricata (IDS/IPS) | VMnet4 (WAN) VMnet2 (LAN) VMnet3 (DMZ) | 203.0.113.2/24 192.168.10.2/24 192.168.20.2/24 |
| WAN-TEST | Ubuntu Server | 1 GB | Cliente externo simulado | VMnet4 | 203.0.113.10/24 |

*Tabla 3. Máquinas del laboratorio y recursos asignados*

Plan de direccionamiento y redes virtuales

Cada zona utiliza una red virtual de VMware independiente y una subred /24 propia. Las zonas internas emplean direccionamiento privado (RFC 1918) y la WAN simulada utiliza el rango 203.0.113.0/24, un bloque TEST-NET reservado para documentación y ejemplos (Arkko et al., 2010) que aquí se usa únicamente como direccionamiento de un laboratorio aislado: no debe anunciarse ni emplearse en una red productiva ni representa Internet real.

| Red virtual | Zona | Tipo | Subred | DHCP de VMware | Adaptador del anfitrión |
| --- | --- | --- | --- | --- | --- |
| VMnet2 | LAN | Host-only | 192.168.10.0/24 | Desactivado | Conectado (.1) |
| VMnet3 | DMZ | Host-only | 192.168.20.0/24 | Desactivado | Conectado (.1) |
| VMnet4 | WAN simulada | Host-only | 203.0.113.0/24 | Desactivado | Conectado (.1) |

*Tabla 4. Redes virtuales de VMware del laboratorio*

En la Figura 6, el Virtual Network Editor confirma que las redes VMnet2, VMnet3 y VMnet4 existen como redes Host-only con las subredes 192.168.10.0/24, 192.168.20.0/24 y 203.0.113.0/24, es decir, las de la LAN, la DMZ y la WAN simulada.

<figure><img src="../.gitbook/assets/practica-5-06.png" alt=""><figcaption>Figura 6. Redes virtuales de VMware con las subredes de cada zona</figcaption></figure>

Política de seguridad entre zonas

Antes de configurar nada se define qué tráfico debe permitirse entre zonas. La política sigue el principio de mínimo privilegio: todo lo que no se permite expresamente queda denegado, y la DMZ, al ser la zona expuesta, nunca puede iniciar conexiones hacia la LAN.

| Origen \ Destino | LAN | DMZ | WAN |
| --- | --- | --- | --- |
| LAN | — | Solo ping y web (80/443) hacia el servidor DMZ; SSH solo desde Kali | Solo web (80/443) hacia WAN- TEST, con NAT |
| DMZ | Denegado | — | Solo DNS/NTP y web hacia WAN-TEST (opcional) |
| WAN | Denegado | Solo TCP/8080, redirigido al puerto 80 del servidor web de la DMZ | — |

*Tabla 5. Política de filtrado entre zonas*

### 3. CONFIGURACIÓN DE LAS REDES VIRTUALES EN VMWARE

Creación de las redes virtuales

Cada zona se corresponde con una red virtual de VMware independiente, equivalente a las redes internas Lab-WAN (VMnet4), Lab-LAN (VMnet2) y Lab-DMZ (VMnet3) del enunciado. Se emplean redes de tipo host-only sin servicio DHCP: no se usa adaptador puente y las redes no tienen salida a Internet. El equipo anfitrión mantiene su adaptador virtual en cada VMnet con la dirección .1 de la subred, por lo que el firewall utiliza la .2 en cada zona para evitar colisiones.

1. Apagar todas las máquinas virtuales del laboratorio.

2. En VMware Workstation, abrir Edit → Virtual Network Editor y pulsar Change Settings para obtener permisos de administrador.

3. Pulsar Add Network… y seleccionar VMnet2. Repetir la operación para VMnet3 y VMnet4 (si alguna ya existe, puede reutilizarse tras revisar su configuración).

4. Para cada una de las tres redes: seleccionar el tipo Host-only, dejar marcado Connect a host virtual adapter to this network (el adaptador del anfitrión toma la dirección .1 de la subred), desmarcar Use local DHCP service to distribute IP address to VMs e indicar la Subnet IP y la Subnet mask según la Tabla 4.

5. Pulsar Apply y OK para guardar los cambios.

En la Figura 7, se muestra el adaptador de Kali Linux: en Edit virtual machine settings → Network Adapter se selecciona Custom: Specific virtual network y se elige vmnet2, de modo que el equipo quede dentro de la LAN.

<figure><img src="../.gitbook/assets/practica-5-07.png" alt=""><figcaption>Figura 7. Adaptador de red de Kali Linux conectado a VMnet2 (LAN)</figcaption></figure>

En la Figura 8, se repite el procedimiento en WAN-TEST, cuyo único adaptador se asocia a vmnet4, la red de la WAN simulada.

<figure><img src="../.gitbook/assets/practica-5-08.png" alt=""><figcaption>Figura 8. Adaptador de red de WAN-TEST conectado a VMnet4 (WAN)</figcaption></figure>

En la Figura 9, el servidor de la DMZ queda conectado a vmnet3, que es la red 192.168.20.0/24 de la zona desmilitarizada.

<figure><img src="../.gitbook/assets/practica-5-09.png" alt=""><figcaption>Figura 9. Adaptador de red de Ubuntu-DMZ conectado a VMnet3 (DMZ)</figcaption></figure>

{% hint style="info" %}
Nota. Si la edición de VMware utilizada no dispone de Virtual Network Editor, el mismo aislamiento puede lograrse con LAN Segments (en los ajustes del adaptador de red de cada máquina, opción LAN Segment), creando un segmento por cada zona.
{% endhint %}

{% hint style="warning" %}
Importante. Al crear una red host-only, VMware conecta por defecto un adaptador virtual del propio equipo anfitrión (VMnet2, VMnet3, VMnet4) y le asigna la dirección .1 de cada subred. Para evitar una colisión de direcciones, el firewall OPNsense utiliza la .2 en cada zona (192.168.10.2 en la LAN, 192.168.20.2 en la DMZ y 203.0.113.2 en la WAN), y la .1 queda para el anfitrión. El resto de equipos usan direcciones a partir de la .10: Kali Linux la 192.168.10.20, el servidor DMZ la 192.168.20.30 y WAN-TEST la 203.0.113.10.
{% endhint %}

Desactivar tambien el DHCP de las “vmnet” ya que si no, puede haber colisiones con la asignacion de IPs, pero como a veces las interfaces se cambian en el OPNsense, podremos dejar activado el DHCP para que lo asigne automaticamente y asi saber como se estan aplicando las interfaces, despues desactivarlo cuando los rangos esten bien, eso es muy importante saberlo antes de hacer nada de esto.

Asignación de los adaptadores de red a cada máquina

Cada máquina se conecta a la red virtual que le corresponde según la Tabla 6. En OPNsense el orden de los adaptadores es importante: el primero será la WAN, el segundo la LAN y el tercero la DMZ, lo que facilita después la asignación de interfaces desde la consola.

| Máquina | Adaptador 1 | Adaptador 2 | Adaptador 3 |
| --- | --- | --- | --- |
| OPNsense | VMnet4 (WAN) | VMnet2 (LAN) | VMnet3 (DMZ) |
| Kali Linux | VMnet2 | — | — |
| Ubuntu Server (DMZ) | VMnet3 | — | — |
| Ubuntu Server (WAN) | VMnet4 | — | — |

*Tabla 6. Adaptadores de red de cada máquina virtual*

1. Seleccionar la máquina OPNsense y abrir Edit virtual machine settings.

2. En Network Adapter, elegir Custom: Specific virtual network y seleccionar VMnet4.

3. Pulsar Add… → Network Adapter → Finish y asignar VMnet2. Repetir el proceso para añadir un tercer adaptador conectado a VMnet3.

4. Repetir el procedimiento en el resto de máquinas, que solo necesitan un adaptador conectado a su VMnet.

<figure><img src="../.gitbook/assets/practica-5-10.png" alt=""><figcaption>Figura 10. Adaptadores de red de la máquina virtual OPNsense</figcaption></figure>

{% hint style="warning" %}
Aviso. Las dos máquinas Ubuntu Server permanecen siempre conectadas a su red Host-Only (VMnet3 y VMnet4): no se utiliza NAT ni acceso a Internet. Como el DHCP de las VMnet está desactivado, en las secciones 7 y 8 lo primero es configurar a mano la IP local de cada máquina; el software necesario (Apache, nmap, curl…) debe estar ya instalado en ellas. Así el laboratorio queda aislado en todo momento.
{% endhint %}

### 4. CONFIGURACIÓN BÁSICA DE OPNSENSE DESDE LA CONSOLA

Primer arranque y acceso

Se enciende la máquina OPNsense y se espera a que aparezca el menú de la consola. Si solicita autenticación, se accede con el usuario root y la contraseña por defecto opnsense (el usuario installer solo sirve para lanzar el instalador desde la ISO). La documentación oficial de la plataforma recoge este procedimiento (Deciso B.V., s. f.).

En la Figura 11, al arrancar la ISO de OPNsense aparece la consola de acceso; se entra con el usuario installer para lanzar el instalador.

<figure><img src="../.gitbook/assets/practica-5-11.png" alt=""><figcaption>Figura 11. Inicio de sesión como installer en la consola de OPNsense</figcaption></figure>

En la Figura 12, el instalador pregunta por el mapa de teclado y se selecciona Spanish.

<figure><img src="../.gitbook/assets/practica-5-12.png" alt=""><figcaption>Figura 12. Selección de la distribución de teclado</figcaption></figure>

En la Figura 13, se confirma la opción Continue with es.kbd keymap para usar el teclado en español durante el resto de la instalación.

<figure><img src="../.gitbook/assets/practica-5-13.png" alt=""><figcaption>Figura 13. Confirmación del mapa de teclado</figcaption></figure>

En la Figura 14, entre las tareas del instalador se elige Install (ZFS) GPT/UEFI Hybrid para instalar el sistema en el disco virtual.

<figure><img src="../.gitbook/assets/practica-5-14.png" alt=""><figcaption>Figura 14. Menú de tareas del instalador de OPNsense</figcaption></figure>

En la Figura 15, como la máquina solo tiene un disco, se deja el tipo stripe, sin redundancia.

<figure><img src="../.gitbook/assets/practica-5-15.png" alt=""><figcaption>Figura 15. Tipo de dispositivo virtual ZFS</figcaption></figure>

En la Figura 16, se marca el disco ada0 sobre el que se creará el zpool de ZFS.

<figure><img src="../.gitbook/assets/practica-5-16.png" alt=""><figcaption>Figura 16. Selección del disco de destino</figcaption></figure>

En la Figura 17, el instalador avisa de que se destruirá el contenido del disco; se confirma con YES porque es un disco virtual nuevo.

<figure><img src="../.gitbook/assets/practica-5-17.png" alt=""><figcaption>Figura 17. Confirmación del borrado del disco</figcaption></figure>

En la Figura 18, comienza la copia del sistema al disco y solo hay que esperar a que la barra de progreso termine.

<figure><img src="../.gitbook/assets/practica-5-18.png" alt=""><figcaption>Figura 18. Progreso de la instalación</figcaption></figure>

En la Figura 19, al terminar se ofrece cambiar la contraseña de root; se deja la de por defecto (opnsense), que se cambiará más adelante desde la interfaz web.

<figure><img src="../.gitbook/assets/practica-5-19.png" alt=""><figcaption>Figura 19. Configuración final: contraseña de root</figcaption></figure>

En la Figura 20, se selecciona Complete install para cerrar la configuración e iniciar el último paso.

<figure><img src="../.gitbook/assets/practica-5-20.png" alt=""><figcaption>Figura 20. Finalización de la configuración</figcaption></figure>

En la Figura 21, la instalación ha terminado y se elige Reboot now, retirando antes la ISO del lector virtual para que la máquina arranque desde el disco.

<figure><img src="../.gitbook/assets/practica-5-21.png" alt=""><figcaption>Figura 21. Instalación completada</figcaption></figure>

Asignación de interfaces (opción 1)

OPNsense detecta los tres adaptadores con nombres como vmx0, vmx1 y vmx2 (o em0, em1 y em2, según el tipo de adaptador). Para no confundirlos se identifican por su dirección MAC, que puede consultarse en VMware (Network Adapter → Advanced → MAC Address) y que la propia consola muestra al asignar las interfaces. Por el orden de conexión definido, el primer adaptador será WAN, el segundo LAN y el tercero DMZ (OPT1).

```text
●  ●  ●     OPNsense · consola · opción 1
Enter an option: 1
Do you want to configure LAGGs now? [y/N]: n
Do you want to configure VLANs now? [y/N]: n
Enter the WAN interface name: em0
Enter the LAN interface name: em1
Enter the Optional interface 1 name: em2
Enter the Optional interface 2 name: [Intro]
Do you want to proceed? [y/N]: y
```

{% hint style="info" %}
Nota. El texto exacto de las preguntas puede variar ligeramente según la versión de OPNsense, pero el orden es siempre el mismo: LAGG, VLAN, interfaz WAN, interfaz LAN, interfaces opcionales y confirmación.
{% endhint %}

<figure><img src="../.gitbook/assets/practica-5-22.png" alt=""><figcaption>Figura 22. Asignación de interfaces desde la consola de OPNsense</figcaption></figure>

Direccionamiento IP de las interfaces (opción 2)

Con la opción 2 del menú se configura la dirección IP de cada interfaz, desactivando DHCP en todas ellas. Primero la LAN, que será desde donde se administrará el firewall; después la WAN, sin puerta de enlace (no hay router exterior) y, por último, la DMZ (OPT1).

```text
●  ●  ●     OPNsense · consola · opción 2 · LAN
Enter an option: 2
Enter the number of the interface to configure: 1
Configure IPv4 address LAN interface via DHCP? [y/N]: n
Enter the new LAN IPv4 address. Press <ENTER> for none: 192.168.10.2
Enter the new LAN IPv4 subnet bit count (1 to 32): 24
Enter the new LAN IPv4 upstream gateway address (LAN: none): [Intro]
Configure IPv6 address LAN interface via WAN tracking? [Y/n]: n
Enter the new LAN IPv6 address. Press <ENTER> for none: [Intro]
Do you want to enable the DHCP server on LAN? [y/N]: n
Do you want to change the web GUI protocol from HTTPS to HTTP?: n
●  ●  ●     OPNsense · consola · opción 2 · WAN
Enter an option: 2
Enter the number of the interface to configure: 2
Configure IPv4 address WAN interface via DHCP? [Y/n]: n
Enter the new WAN IPv4 address. Press <ENTER> for none: 203.0.113.2
Enter the new WAN IPv4 subnet bit count (1 to 32): 24
Enter the new WAN IPv4 upstream gateway address: 203.0.113.10
Configure IPv6 address WAN interface via DHCP6? [Y/n]: n
Enter the new WAN IPv6 address. Press <ENTER> for none: [Intro]
●  ●  ●     OPNsense · consola · opción 2 · OPT1 (DMZ)
Enter an option: 2
Enter the number of the interface to configure: 3
Configure IPv4 address OPT1 interface via DHCP? [y/N]: n
Enter the new OPT1 IPv4 address. Press <ENTER> for none: 192.168.20.2
Enter the new OPT1 IPv4 subnet bit count (1 to 32): 24
Enter the new OPT1 IPv4 upstream gateway address (DMZ: none): [Intro]
Configure IPv6 address OPT1 interface via WAN tracking? [Y/n]: n
```

Al terminar, el menú principal de la consola debe mostrar las tres interfaces con sus direcciones IP.

Como comprobación, se abre la opción 8) Shell y se ejecutan ifconfig y netstat -rn, saliendo después con exit. Las tres interfaces deben aparecer activas con las direcciones 203.0.113.2,

192.168.10.2 y 192.168.20.2 (todas /24). En la WAN no se configura puerta de enlace por defecto: en esta topología no existe un router exterior ni acceso a Internet, y la red WAN es directamente conectada.

<figure><img src="../.gitbook/assets/practica-5-23.png" alt=""><figcaption>Figura 23. Consola de OPNsense con las tres interfaces configuradas</figcaption></figure>

### 5. CONFIGURACIÓN DEL EQUIPO LAN (KALI LINUX)

Kali Linux es la estación de trabajo de la LAN y el punto desde el que se administrará OPNsense a través de su interfaz web. Se le asigna una dirección IP estática dentro de la subred 192.168.10.0/24, con el firewall como puerta de enlace y servidor DNS. La máquina debe tener su adaptador conectado a VMnet2.

Dirección IP estática con NetworkManager

Primero se identifica el nombre de la conexión de red y, a continuación, se configura con nmcli:

```bash
●  ●  ●     Kali Linux · terminal
$ nmcli con show
NAME                UUID                                  TYPE      DEVICE
Wired connection 1  xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  ethernet  eth0
# Configurar IP estática, puerta de enlace y DNS (sustituir el nombre si es otro)
$ sudo nmcli con mod "Wired connection 1" ipv4.method manual \
    ipv4.addresses 192.168.10.20/24 ipv4.gateway 192.168.10.2 \
    ipv4.dns 192.168.10.2
$ sudo nmcli con up "Wired connection 1"
```

Comprobación de la conectividad con el firewall

```text
●  ●  ●     Kali Linux · terminal
$ ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.10.20/24
$ ip route
default via 192.168.10.2 dev eth0 proto static metric 100
$ ping -c 3 192.168.10.2
3 packets transmitted, 3 received, 0% packet loss, time 2004ms
```

<figure><img src="../.gitbook/assets/practica-5-24.png" alt=""><figcaption>Figura 24. Configuración de red de Kali Linux y ping al firewall</figcaption></figure>

### 6. CONFIGURACIÓN WEB DE OPNSENSE: ZONAS, NAT Y ALIAS

Acceso a la interfaz web

1. Desde Kali, abrir el navegador y acceder a https://192.168.10.2. Aceptar la advertencia del certificado autofirmado, que es normal en la primera conexión.

<figure><img src="../.gitbook/assets/practica-5-25.png" alt=""><figcaption>Figura 25. Pantalla de inicio de sesión de OPNsense</figcaption></figure>

2. Iniciar sesión con el usuario root y la contraseña opnsense.

<figure><img src="../.gitbook/assets/practica-5-26.png" alt=""><figcaption>Figura 26. Asistente de configuración inicial de OPNsense</figcaption></figure>

3. Cambiar la contraseña por defecto en System → Access → Users → root → Edit → Password.

<figure><img src="../.gitbook/assets/practica-5-27.png" alt=""><figcaption>Figura 27. Cambio de la contraseña del usuario root</figcaption></figure>

4. Como ha estado dando problemas entre interfaces, OPNsense tiene por defecto capado la comunicacion entre interfaces, por lo que nos iremos de forma temporal a las reglas de firewall para permitir dicho trafico. (Opcional por si diera problemas)

<figure><img src="../.gitbook/assets/practica-5-28.png" alt=""><figcaption>Figura 28. Reglas de firewall temporales para permitir el tráfico entre interfaces</figcaption></figure>

5. En System → Settings → General indicar el nombre del equipo (fw-opnsense), el dominio (lab.local) y la zona horaria (Europe/Madrid). Pulsar Save.

<figure><img src="../.gitbook/assets/practica-5-29.png" alt=""><figcaption>Figura 29. Ajustes generales del sistema: nombre del equipo, dominio y zona horaria</figcaption></figure>

Interfaz WAN (sin puerta de enlace)

Como la WAN simulada usa direcciones reservadas para documentación, OPNsense podría considerarlas redes bogon y descartar su tráfico, por lo que se desactiva ese bloqueo. En cambio, Block private networks se mantiene activado: es la protección antispoofing que impide que entren por la WAN paquetes con direcciones privadas (RFC 1918), tal y como recomienda el tema. La WAN simulada usa direcciones públicas (203.0.113.0/24), así que no se ve afectada.

1. Ir a Interfaces → [WAN] y comprobar que el tipo de configuración IPv4 es Static IPv4 con la dirección 203.0.113.2/24.

<figure><img src="../.gitbook/assets/practica-5-30.png" alt=""><figcaption>Figura 30. Configuración IPv4 estática de la interfaz WAN</figcaption></figure>

2. Dejar marcado Block private networks (antispoofing) y desmarcar únicamente Block bogon networks; pulsar Save → Apply changes.

<figure><img src="../.gitbook/assets/practica-5-31.png" alt=""><figcaption>Figura 31. Opciones Block private networks y Block bogon networks de la WAN</figcaption></figure>

3. Ir a System → Gateways → Configuration y comprobar que no existe ninguna puerta de enlace para la WAN: en esta topología la WAN es una red directamente conectada, sin router upstream ni Internet. Si el asistente hubiera creado alguna, se elimina.

<figure><img src="../.gitbook/assets/practica-5-32.png" alt=""><figcaption>Figura 32. Sin puertas de enlace configuradas para la WAN en System → Gateways</figcaption></figure>

Activación de la interfaz DMZ

1. Ir a Interfaces → Assignments, localizar OPT1 y pulsarla para editarla.

<figure><img src="../.gitbook/assets/practica-5-33.png" alt=""><figcaption>Figura 33. Interfaces asignadas en Interfaces → Assignments</figcaption></figure>

2. Marcar Enable Interface, escribir DMZ en Description, elegir Static IPv4 y verificar la dirección

```text
192.168.20.2/24.
```

3. Pulsar Save → Apply changes. A partir de ahora la interfaz aparecerá como DMZ en el menú de reglas.

<figure><img src="../.gitbook/assets/practica-5-34.png" alt=""><figcaption>Figura 34. Activación de la interfaz OPT1 como DMZ</figcaption></figure>

NAT de salida

Para que la LAN y la DMZ puedan salir hacia la WAN, OPNsense debe traducir sus direcciones privadas a la dirección de la WAN (203.0.113.2). En Firewall → NAT → Source NAT se mantiene el modo Automatic Source NAT rule generation (opción por defecto; también sería válido el modo híbrido), que crea automáticamente una regla de enmascaramiento para cada red interna. Debe comprobarse que en la lista aparecen las redes 192.168.10.0/24 y 192.168.20.0/24 con destino la interfaz WAN.

<figure><img src="../.gitbook/assets/practica-5-35.png" alt=""><figcaption>Figura 35. NAT de salida automático en OPNsense</figcaption></figure>

Alias de red y de puertos

Los alias permiten dar nombre a direcciones y redes para que las reglas sean más legibles y fáciles de mantener. Se crean en Firewall → Aliases → Add y se aplican con Save → Apply. Las reglas de los apartados siguientes utilizan los nombres de la Tabla 7.

| Nombre | Tipo | Contenido | Uso |
| --- | --- | --- | --- |
| Kali_LAN | Host(s) | 192.168.10.20 | Equipo de administración (Kali) |
| Web_DMZ | Host(s) | 192.168.20.30 | Servidor web de la DMZ (Ubuntu- DMZ) |
| WAN_TEST | Host(s) | 203.0.113.10 | Cliente externo simulado (WAN- TEST) |
| RFC1918 | Network(s) | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | Destinos privados (bloqueo final de la LAN) |

*Tabla 7. Alias definidos en OPNsense*

En la Figura 36, se muestra el formulario de alta de un alias en Firewall → Aliases: se indica el nombre, el tipo Host, la dirección IP y una descripción; en este caso se crea Kali_LAN con la IP del equipo de administración.

<figure><img src="../.gitbook/assets/practica-5-36.png" alt=""><figcaption>Figura 36. Alta del alias Kali_LAN</figcaption></figure>

En la Figura 37, una vez creados, la lista de Firewall → Aliases muestra los alias Kali_LAN, RFC1918, WAN_TEST y Web_DMZ, que se utilizan después en las reglas.

<figure><img src="../.gitbook/assets/practica-5-37.png" alt=""><figcaption>Figura 37. Listado de alias definidos en OPNsense</figcaption></figure>

### 7. CONFIGURACIÓN DEL SERVIDOR DMZ (UBUNTU-DMZ)

Ubuntu-DMZ aloja un servidor web Apache con una página de prueba sencilla: es el servicio que se protege en la DMZ y el que después se publica hacia la WAN simulada. DVWA, una aplicación vulnerable por diseño, es opcional y se trata como extra (apartado «EXTRA 2»); debe mantenerse siempre dentro del laboratorio aislado.

Fase previa: dirección IP local en la red Host-Only

Ubuntu-DMZ permanece siempre conectada a su red Host-Only (VMnet3); no se utiliza NAT ni acceso a Internet. Como el DHCP de VMnet3 está desactivado, la máquina no recibe dirección automáticamente y su IP local se configura a mano. En Edit virtual machine settings → Network

Adapter se comprueba que el adaptador está en Custom: VMnet3 y, tras arrancar, se localiza el nombre de la interfaz y el fichero de configuración de Netplan (Canonical Ltd., s. f.):

```bash
●  ●  ●     Ubuntu-DMZ · terminal
$ ip -br a
$ ls /etc/netplan/
$ sudo nano /etc/netplan/50-cloud-init.yaml
```

En la Figura 38, con ip -br a se identifica la interfaz (ens33, en estado UP) y con ls -la /etc/netplan/ el fichero de configuración 50-cloud-init.yaml, que se editará a continuación.

<figure><img src="../.gitbook/assets/practica-5-38.png" alt=""><figcaption>Figura 38. Interfaz de red y fichero de Netplan en Ubuntu-DMZ</figcaption></figure>

Se sustituye el contenido por la configuración estática (ajustando ens33 al nombre real de la interfaz y respetando la sangría con espacios):

```text
●  ●  ●     /etc/netplan/50-cloud-init.yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.20.30/24
      routes:
        - to: default
          via: 192.168.20.2
      nameservers:
        addresses: [192.168.20.2]
```

En la Figura 39, el editor nano muestra la configuración ya escrita: ens33 con dhcp4: false, la dirección 192.168.20.30/24, la ruta por defecto vía 192.168.20.2 y el DNS 192.168.20.2.

<figure><img src="../.gitbook/assets/practica-5-39.png" alt=""><figcaption>Figura 39. Configuración estática de Netplan en Ubuntu-DMZ</figcaption></figure>

```bash
●  ●  ●     Ubuntu-DMZ · terminal
# Impedir que cloud-init sobrescriba la red y aplicar los cambios
$ echo 'network: {config: disabled}' | sudo tee \
    /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
$ sudo netplan apply
$ sudo hostnamectl set-hostname ubuntu-dmz
$ ping -c 3 192.168.20.2
```

En la Figura 40, tras aplicar la configuración con netplan apply, el ping al firewall (192.168.20.2) responde y ip a muestra la dirección 192.168.20.30/24 en la interfaz ens33.

<figure><img src="../.gitbook/assets/practica-5-40.png" alt=""><figcaption>Figura 40. Configuración de red del servidor DMZ y ping al firewall</figcaption></figure>

Instalación de Apache y página de prueba

Se instala Apache y se crea una página de prueba sencilla con el texto que se comprobará después con

```text
curl:
```

➢Para esta parte pondremos de forma temporal la interfaz de DMZ a NAT para salir a internet e instalar todo esto.

```bash
●  ●  ●     Ubuntu-DMZ · terminal
$ sudo apt update && sudo apt -y upgrade
$ sudo apt install -y apache2 curl
$ echo 'Servidor DMZ - laboratorio OPNsense' | sudo tee \
    /var/www/html/index.html
$ sudo systemctl enable --now apache2
$ systemctl is-active apache2
```

`active`

En la Figura 41, se crea la página de prueba y se habilita Apache con systemctl enable --now apache2; el comando is-active devuelve active.

<figure><img src="../.gitbook/assets/practica-5-41.png" alt=""><figcaption>Figura 41. Instalación y activación de Apache en Ubuntu-DMZ</figcaption></figure>

Comprobación del servidor web con curl

Con la máquina ya en la DMZ, se comprueba el servidor web desde el propio equipo: debe devolver una respuesta HTTP 200 y el texto «Servidor DMZ - laboratorio OPNsense». Si falla, se revisan el estado de Apache, la dirección IP, la puerta de enlace y la regla correspondiente de la LAN.

```bash
●  ●  ●     Ubuntu-DMZ · terminal
$ systemctl is-active apache2
```

`active`

```bash
$ curl -I http://localhost
HTTP/1.1 200 OK
$ curl http://localhost
Servidor DMZ - laboratorio OPNsense
```

En la Figura 42, curl -I contra localhost devuelve HTTP/1.1 200 OK y el contenido de la página es el texto de prueba, lo que confirma que Apache sirve correctamente.

<figure><img src="../.gitbook/assets/practica-5-42.png" alt=""><figcaption>Figura 42. Servidor web Apache de la DMZ respondiendo con HTTP 200</figcaption></figure>

### 8. CONFIGURACIÓN DE LA WAN SIMULADA (WAN-TEST)

Este servidor es WAN-TEST, el cliente externo simulado: publica una página web de prueba y dispone de herramientas (curl, nmap) para actuar desde el exterior. No es una pasarela de OPNsense ni da acceso a Internet: la WAN es una red directamente conectada y no existe ningún router upstream. Al igual que Ubuntu-DMZ, permanece siempre en su red Host-Only (VMnet4), por lo que su IP local se configura a mano desde el principio.

Fase previa: dirección IP local en la red Host-Only

WAN-TEST permanece en su red Host-Only (VMnet4), sin NAT. Como el DHCP de VMnet4 está desactivado, tras arrancar se edita Netplan para asignar la IP local. En este caso no se configura puerta de enlace: la WAN es una red directamente conectada y el único equipo con el que se comunica es OPNsense, que está en su misma subred.

```text
●  ●  ●     /etc/netplan/50-cloud-init.yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 203.0.113.10/24
```

En la Figura 43, en WAN-TEST se edita Netplan con dhcp4: false y la dirección 203.0.113.10/24, sin puerta de enlace ni DNS porque la WAN simulada no tiene salida a Internet.

<figure><img src="../.gitbook/assets/practica-5-43.png" alt=""><figcaption>Figura 43. Configuración de Netplan en WAN-TEST</figcaption></figure>

```bash
●  ●  ●     WAN-TEST · terminal
$ echo 'network: {config: disabled}' | sudo tee \
    /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
$ sudo netplan apply
$ ping -c 3 203.0.113.2
```

En la Figura 44, se desactiva la gestión de red de cloud-init, se aplica Netplan y el ping a 203.0.113.2 responde sin pérdida de paquetes, por lo que WAN-TEST ya llega al firewall.

<figure><img src="../.gitbook/assets/practica-5-44.png" alt=""><figcaption>Figura 44. Configuración del servidor WAN simulada</figcaption></figure>

Instalación de paquetes y página de prueba

Con la IP local ya configurada, se instalan Apache, nmap y curl, y se crea una página de inicio identificable que se comprueba con curl:

➢Hacemos lo mismo que con la maquina anterior, lo establecemos en NAT para poder descargar todo esto y despues volvemos a poner la interfaz correcta

```bash
●  ●  ●     WAN-TEST · terminal
$ sudo apt update && sudo apt -y upgrade
$ sudo apt install -y apache2 nmap curl
$ echo '<h1>Internet simulado - 203.0.113.10</h1>' | sudo tee \
    /var/www/html/index.html
$ sudo hostnamectl set-hostname wan-test
$ curl http://localhost
<h1>Internet simulado - 203.0.113.10</h1>
```

En la Figura 45, se crea un index.html con el texto «Internet simulado - 203.0.113.10» y curl a localhost lo devuelve, lo que comprueba que el servidor web de WAN-TEST responde.

<figure><img src="../.gitbook/assets/practica-5-45.png" alt=""><figcaption>Figura 45. Página de prueba del servidor WAN-TEST</figcaption></figure>

### 9. REGLAS DE FIREWALL Y NAT

Principios de funcionamiento

OPNsense evalúa las reglas de cada interfaz de arriba abajo y aplica la primera que coincide; si ninguna coincide, el tráfico se deniega por defecto. Las reglas de una interfaz se aplican al tráfico que entra por ella, por lo que las reglas de la LAN controlan lo que inician los equipos de la LAN, las de la DMZ lo que inician los de la DMZ y las de la WAN lo que llega desde el exterior. Todas se crean en Firewall → Rules y los cambios solo se activan al pulsar Apply changes.

El diseño de la política sigue los seis principios de una buena política de filtrado:

- Denegar por defecto: cada interfaz solo permite lo que se declara expresamente; todo lo demás cae en el bloqueo final.
- Mínimo privilegio: las reglas indican origen, destino, protocolo y puerto concretos; se evita any any salvo en la última regla de bloqueo.
- El orden importa: las excepciones más específicas (por ejemplo, LAN hacia Web_DMZ) se colocan antes que los bloqueos generales.
- Filtrar la salida (egress filtering): ni la LAN ni la DMZ pueden salir por cualquier puerto; solo se permite el tráfico de salida necesario.
- Registrar: las reglas de bloqueo activan el registro (Log) para poder auditar los intentos descartados.
- Documentar y revisar: cada regla incluye una descripción con su motivo, y la política se revisa en prácticas posteriores. Redirección de puertos (DNAT): publicación del servidor DMZ

Para que WAN-TEST acceda al servidor web de la DMZ a través de la dirección IP de la WAN de OPNsense se crea una redirección de puerto en Firewall → NAT → Destination NAT → Add. No es una publicación en Internet real: el cliente exterior solo existe dentro del laboratorio.

- Interface: WAN · Protocol: TCP
- Destination: WAN address · Destination port range: 8080 (puerto alternativo visible desde la WAN)
- Redirect target IP: Web_DMZ · Redirect target port: HTTP (80)
- Description: Publicación servidor DMZ · Filter rule association: Add associated filter rule (la regla asociada se crea solo una vez)

En la Figura 46, en Firewall → NAT → Port Forward se crea la regla con la descripción «Publicación servidor DMZ», la interfaz WAN, IPv4 y el protocolo TCP.

<figure><img src="../.gitbook/assets/practica-5-46.png" alt=""><figcaption>Figura 46. Regla de redirección de puertos: datos generales</figcaption></figure>

En la Figura 47, como destino se indica la dirección de la WAN y el puerto 8080; la traducción apunta al alias Web_DMZ en el puerto 80 (HTTP).

<figure><img src="../.gitbook/assets/practica-5-47.png" alt=""><figcaption>Figura 47. Regla de redirección de puertos: destino y traducción</figcaption></figure>

En la Figura 48, la regla queda registrada en la lista de Destination NAT y los cambios se aplican con Apply changes.

<figure><img src="../.gitbook/assets/practica-5-48.png" alt=""><figcaption>Figura 48. Regla de redirección en la lista de Destination NAT</figcaption></figure>

Reglas de la LAN

OPNsense filtra normalmente el tráfico en la interfaz por la que entra al firewall: una conexión iniciada por Kali hacia Ubuntu-DMZ se controla en la LAN, una iniciada por Ubuntu-DMZ hacia Kali se controla en la DMZ y una iniciada por WAN-TEST hacia la IP de la WAN se controla en la WAN. Las respuestas de conexiones permitidas se gestionan mediante estados. La instalación por defecto incluye la regla «Default allow LAN to any»: si se mantiene activa, la política no será de mínimo privilegio. Por ello se crean primero las reglas explícitas de la Tabla 8 y después se desactiva (o se elimina) la regla general, conservando la anti-lockout. Conviene hacerlo con una sesión de consola abierta para recuperar el acceso si se comete un error. Las reglas específicas se colocan antes que cualquier regla general y las de bloqueo llevan el registro (Log) activado.

| ID | Acción | Protocolo | Origen | Destino | Puerto | Objetivo |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Pass | TCP | any | LAN address | 22, 80, 443 | Anti-lockout (automática, no se toca) |
| 2 | Pass | ICMP echo | LAN net | LAN address | – | Ping al firewall (nueva) |
| 3 | Pass | TCP/UDP | LAN net | LAN address | 53 | DNS (si se usa Unbound) |
| 4 | Pass | ICMP echo | Kali_LAN | Web_DMZ | – | Ping a la DMZ |
| 5 | Pass | TCP | LAN net | Web_DMZ | 80, 443 | Acceso web a la DMZ |
| 6 | Pass | TCP | Kali_LAN | Web_DMZ | 22 | SSH solo desde el equipo de administración |
| 7 | Pass | TCP | LAN net | WAN_TEST | 80, 443 | Salida «a Internet» simulada |
| 8 | Block (log) | any | LAN net | RFC1918 | any | Registrar cualquier otro destino privado |

*Tabla 8. Reglas explícitas de la interfaz LAN*

En la Figura 49, se muestra el conjunto de reglas de la interfaz LAN tal y como queda tras crear las reglas de la tabla anterior.

<figure><img src="../.gitbook/assets/practica-5-49.png" alt=""><figcaption>Figura 49. Reglas de la interfaz LAN</figcaption></figure>

Reglas de la DMZ

La DMZ es la zona expuesta, por lo que se crea una regla que impide que un equipo de la DMZ inicie conexiones hacia la LAN. Esto no bloquea las respuestas de una conexión iniciada desde la LAN: el firewall es stateful y permite el tráfico de retorno de las sesiones autorizadas. Las reglas de la Tabla 9 se evalúan en ese orden y las de bloqueo llevan registro. No se crea ninguna regla DMZ → any sin justificación: si se desea que el servidor descargue actualizaciones, se añaden de forma temporal reglas específicas de DNS (UDP/TCP 53) y HTTP/HTTPS (TCP 80/443) hacia los destinos necesarios y se retiran al terminar.

| ID | Acción | Protocolo | Origen | Destino | Puerto | Objetivo |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Pass | UDP | DMZ net | DMZ address | 53, 123 | DNS/NTP (opcional) |
| 2 | Block (log) | any | DMZ net | LAN net | any | Regla clave: la DMZ no inicia conexiones hacia la LAN |
| 3 | Block (log) | any | DMZ net | This Firewall | any | Proteger el firewall (GUI, SSH, ICMP...) |
| 4 | Pass | TCP | Web_DMZ | WAN_TEST | 80, 443 | Actualizaciones simuladas (opcional) |

*Tabla 9. Reglas de la interfaz DMZ*

En la Figura 50, se muestra el conjunto de reglas de la interfaz DMZ una vez creadas las reglas de la tabla anterior y aplicados los cambios.

<figure><img src="../.gitbook/assets/practica-5-50.png" alt=""><figcaption>Figura 50. Reglas de la interfaz DMZ</figcaption></figure>

Reglas de la WAN

Las conexiones iniciadas por WAN-TEST hacia la IP de la WAN se controlan en la interfaz WAN. Solo se permite el tráfico asociado a la redirección de puerto y, de forma opcional, el ping de prueba; el resto se deniega y se registra. La regla 1 la genera OPNsense con la opción Add associated filter rule del DNAT y debe crearse una sola vez; se escribe con la IP de la DMZ y el puerto 80 porque el filtrado se aplica sobre el paquete ya traducido.

| ID | Acción | Protocolo | Origen | Destino | Puerto | Objetivo |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Pass | TCP | any | Web_DMZ | 80 | Regla asociada al DNAT 8080 → 80 (crearla solo una vez) |
| 2 | Pass | ICMP echo | WAN_TEST | WAN address | – | Opcional: prueba de conectividad |
| 3 | Block (log) | any | any | any | any | Denegar el resto, registrado |

*Tabla 10. Reglas de la interfaz WAN*

En la Figura 51, se muestra el conjunto de reglas de la interfaz WAN, con la regla que permite la redirección hacia el servidor web de la DMZ.

<figure><img src="../.gitbook/assets/practica-5-51.png" alt=""><figcaption>Figura 51. Reglas de la interfaz WAN</figcaption></figure>

{% hint style="info" %}
Nota. La protección antispoofing frente a direcciones privadas falsificadas ya se aplicó en el apartado 6 (Block private networks en la interfaz WAN); por eso no se repite aquí como regla independiente. Esta es la política base de partida del laboratorio: se irá refinando en prácticas posteriores.
{% endhint %}

### 10. ACTIVACIÓN DE SURICATA EN MODO IDS

OPNsense incluye Suricata como motor de detección y prevención de intrusiones (Open Information Security Foundation [OISF], s. f.). Como forma parte del propio firewall, únicamente es necesario activarlo y configurarlo desde Services → Intrusion Detection. En esta fase se trabaja en modo IDS: Suricata inspecciona el tráfico y genera alertas, pero no descarta paquetes. La conversión a prevención (modo IPS) se desarrolla como extra.

Diferencia esencial. El firewall decide permitir o bloquear flujos según reglas de red (IP, protocolo, puertos, interfaces). Un IDS identifica patrones y alerta; un IPS inspecciona en línea y puede descartar el tráfico que coincide con una regla de bloqueo.

Instantánea. Antes de activar Suricata se hace una instantánea (snapshot) de cada máquina virtual, de modo que sea posible volver al estado anterior si algo falla.

Ajustes generales

1. Ir a Services → Intrusion Detection → Administration → Settings y marcar Enabled. IPS mode se deja desmarcado: en esta fase Suricata solo alerta.

<figure><img src="../.gitbook/assets/practica-5-52.png" alt=""><figcaption>Figura 52. Activación de Suricata en el modo IDS</figcaption></figure>

2. En Interfaces seleccionar LAN y DMZ. Suricata se despliega en la LAN para ver la dirección IP original de Kali antes de que el NAT la traduzca (se justifica en la pregunta 4); la DMZ permite inspeccionar el tráfico que llega al servidor web. No se activa sobre la WAN.

<figure><img src="../.gitbook/assets/practica-5-53.png" alt=""><figcaption>Figura 53. Selección de las interfaces LAN y DMZ para Suricata</figcaption></figure>

3. En Home networks indicar 192.168.10.0/24, 192.168.20.0/24.

4. Marcar Enable syslog alerts y pulsar Apply.

<figure><img src="../.gitbook/assets/practica-5-54.png" alt=""><figcaption>Figura 54. Ajustes generales de Suricata en OPNsense</figcaption></figure>

Descarga de reglas

1. En la pestaña Download, seleccionar los conjuntos de reglas orientados a servidores web, por ejemplo ET open/emerging-scan, emerging-sql, emerging-web_server, emerging-

```text
web_specific_apps y emerging-exploit.
```

<figure><img src="../.gitbook/assets/practica-5-55.png" alt=""><figcaption>Figura 55. Activación de un conjunto de reglas de Suricata</figcaption></figure>

Hacemos con todas lo mismo.

2. Pulsar Enable selected y, a continuación, Download & Update Rules.

<figure><img src="../.gitbook/assets/practica-5-56.png" alt=""><figcaption>Figura 56. Conjuntos de reglas de Suricata seleccionados</figcaption></figure>

### 11. PRUEBAS DE BLOQUEO Y REGISTROS

Batería de pruebas de conectividad

Con todo configurado se ejecutan las pruebas de la Tabla 11, que comprueban que la política de filtrado y el NAT se comportan según lo diseñado.

| Nº | Origen | Prueba | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Kali | ping -c 3 192.168.10.2 | Respuesta del firewall (regla 2 de la LAN) |
| 2 | Kali | ping -c 3 192.168.20.30 | Respuesta de Ubuntu-DMZ (regla 4 de la LAN) |
| 3 | Kali | curl -I http://192.168.20.30 | HTTP 200: acceso web a la DMZ permitido |
| 4 | Kali | curl http://203.0.113.10 | Respuesta de WAN-TEST (salida simulada con NAT) |
| 5 | Ubuntu-DMZ | ping -c 3 192.168.10.20 | Sin respuesta: la DMZ no puede iniciar hacia la LAN |
| 6 | Ubuntu-DMZ | ping -c 3 192.168.10.2 | Sin respuesta: el firewall queda protegido desde la DMZ |
| 7 | WAN-TEST | curl -I http://203.0.113.2:8080 | HTTP 200: redirección 8080 → 80 hacia la DMZ |
| 8 | WAN-TEST | ping -c 3 192.168.10.20 (con ruta temporal) | Sin respuesta: la WAN no accede a la LAN |

*Tabla 11. Pruebas de verificación del escenario*

En la Figura 57, desde Kali el ping al firewall (192.168.10.2) y a Ubuntu-DMZ (192.168.20.30) responde y curl http://192.168.20.30 devuelve HTTP/1.1 200 OK: la LAN llega al firewall y al servidor web de la DMZ.

<figure><img src="../.gitbook/assets/practica-5-57.png" alt=""><figcaption>Figura 57. Pruebas desde Kali hacia el firewall y la DMZ</figcaption></figure>

En la Figura 58, desde Ubuntu-DMZ el ping a Kali (192.168.10.20) y al firewall por su interfaz LAN (192.168.10.2) pierde el 100 % de los paquetes: la DMZ no puede iniciar conexiones hacia la LAN.

<figure><img src="../.gitbook/assets/practica-5-58.png" alt=""><figcaption>Figura 58. Pruebas desde Ubuntu-DMZ hacia la LAN</figcaption></figure>

En la Figura 59, WAN-TEST accede al servidor web a través de la redirección (curl http://203.0.113.2:8080 devuelve HTTP/1.1 200 OK), pero no alcanza la LAN: el ping a 192.168.10.20 devuelve «Network is unreachable».

<figure><img src="../.gitbook/assets/practica-5-59.png" alt=""><figcaption>Figura 59. Pruebas desde WAN-TEST</figcaption></figure>

Para la prueba 8, WAN-TEST no tiene por defecto ruta hacia la LAN, por lo que se añade una ruta temporal que simule a un atacante que conoce el direccionamiento interno. Así se comprueba que es el firewall, y no la falta de ruta, el que bloquea el tráfico.

```bash
●  ●  ●     WAN-TEST · terminal
$ sudo ip route add 192.168.10.0/24 via 203.0.113.2
$ ping -c 3 192.168.10.20
3 packets transmitted, 0 received, 100% packet loss, time 2046ms
$ sudo ip route del 192.168.10.0/24
```

<figure><img src="../.gitbook/assets/practica-5-60.png" alt=""><figcaption>Figura 60. Prueba 8: ping de WAN-TEST hacia la LAN con la ruta añadida</figcaption></figure>

Prueba 1: bloquear el acceso HTTP desde la LAN a la DMZ

Se desactiva la regla 5 de la LAN (acceso web a la DMZ), o se coloca encima una regla Block (log) TCP 80/443 de LAN net a Web_DMZ, y se pulsa Apply changes. Desde Kali, curl -I --max-time 5 http://192.168.20.30 ya no obtiene respuesta y el intento queda registrado por el firewall. Después se restablece la regla original.

<figure><img src="../.gitbook/assets/practica-5-61.png" alt=""><figcaption>Figura 61. Bloqueo del acceso HTTP desde la LAN a la DMZ</figcaption></figure>

Prueba 2: aislamiento de la DMZ hacia la LAN

Desde Ubuntu-DMZ se intenta iniciar una conexión hacia Kali (ping -c 3 192.168.10.20 o nc -zv

192.168.10.20 22): no hay respuesta, porque la regla 2 de la DMZ bloquea el inicio de conexiones hacia la LAN. En cambio, una conexión iniciada desde Kali hacia el servidor sigue funcionando, porque el firewall es stateful y admite el tráfico de retorno de las sesiones autorizadas.

En la Figura 62, desde Ubuntu-DMZ se lanza un ping a Kali (192.168.10.20) y se pierde el 100 % de los paquetes, porque la regla de la DMZ bloquea el tráfico hacia la LAN.

<figure><img src="../.gitbook/assets/practica-5-62.png" alt=""><figcaption>Figura 62. Ping de Ubuntu-DMZ hacia Kali sin respuesta</figcaption></figure>

En la Figura 63, como contraste, desde la propia Kali el ping a 192.168.10.20 responde con normalidad, lo que demuestra que el fallo anterior se debe al firewall y no al equipo.

<figure><img src="../.gitbook/assets/practica-5-63.png" alt=""><figcaption>Figura 63. Ping a la dirección de Kali desde la propia Kali</figcaption></figure>

Prueba 3: registros del firewall

Los paquetes descartados se consultan en Firewall → Log Files → Live View, filtrando por acción de bloqueo. Deben aparecer los intentos de las pruebas anteriores: el HTTP bloqueado desde la LAN y el tráfico iniciado desde la DMZ hacia la LAN.

<figure><img src="../.gitbook/assets/practica-5-64.png" alt=""><figcaption>Figura 64. Registro en vivo del firewall con tráfico bloqueado</figcaption></figure>

Comprobación del NAT en los registros de Apache

Los registros de Apache permiten verificar la traducción de direcciones. En la WAN simulada, el acceso realizado desde Kali debe aparecer con la IP de la WAN del firewall (203.0.113.2) y no con la IP privada de Kali. En el servidor DMZ, el acceso realizado desde la WAN debe aparecer con la IP

```bash
203.0.113.10.
    ●  ●  ●     WAN-TEST · terminal
    $ sudo tail -n 3 /var/log/apache2/access.log
    203.0.113.2 - - [..] "GET / HTTP/1.1" 200 ...
```

<figure><img src="../.gitbook/assets/practica-5-65.png" alt=""><figcaption>Figura 65. Verificación del NAT en el registro de Apache</figcaption></figure>

Prueba 4: Suricata en modo IDS

Desde Kali se lanza un escaneo contra el servidor web de la DMZ, que debe generar alertas (en modo IDS Suricata solo alerta, no bloquea):

```bash
●  ●  ●     Kali Linux · terminal
$ nmap -sV -p 80 --script http-enum 192.168.20.30
$ nmap -sS -p 1-1000 192.168.20.30
```

Las alertas se consultan en Services → Intrusion Detection → Alerts, donde se pueden analizar la firma que saltó, el origen, el destino y la acción. Como Suricata está desplegado en la LAN, el origen que aparece es la dirección real de Kali (192.168.10.20).

➢Tendremos que añadir una regla, ya que a veces no se añaden de forma automatica (Services → Intrusion Detection → Administration → User defined)

En la Figura 66, en la pestaña Rules se abre el detalle de una regla de usuario: origen cualquiera, destino el servidor de la DMZ, acción Alert y una descripción identificativa.

<figure><img src="../.gitbook/assets/practica-5-66.png" alt=""><figcaption>Figura 66. Alta de una regla propia en Suricata</figcaption></figure>

En la Figura 67, la regla creada aparece en la lista de reglas de usuario y se activa con Apply.

<figure><img src="../.gitbook/assets/practica-5-67.png" alt=""><figcaption>Figura 67. Regla de usuario en la lista de Suricata</figcaption></figure>

En la Figura 68, al lanzar el escaneo desde Kali, la pestaña Alerts de Suricata registra las alertas, mostradas junto a la salida de nmap en el terminal de Kali.

<figure><img src="../.gitbook/assets/practica-5-68.png" alt=""><figcaption>Figura 68. Alertas de Suricata durante el escaneo con nmap</figcaption></figure>

Preguntas del enunciado

1. ¿Qué cambia si se usa Reject en lugar de Block en la regla DMZ → LAN? Compáralo con nmap. Con Block el firewall descarta el paquete en silencio: el cliente no recibe nada y espera hasta agotar el tiempo, por lo que nmap marca los puertos como «filtered» y el escaneo es lento. Con Reject el firewall responde (TCP RST o ICMP port unreachable), de modo que el rechazo es inmediato y nmap marca los puertos como «closed», más rápido y menos ambiguo. En la regla DMZ → LAN es preferible Block, porque no revela a un posible atacante que hay un firewall filtrando ni qué puertos se bloquean; Reject resulta más cómodo en redes de confianza, donde interesa que el fallo sea inmediato.

2. ¿Por qué la regla del DNAT se escribe con la IP de la DMZ y el puerto 80, y no con el 8080? Porque la redirección de puertos traduce el destino antes de que se evalúen las reglas de filtrado: cuando el paquete llega a la regla de la WAN ya no va dirigido a 203.0.113.2:8080, sino a

192.168.20.30:80 (Web_DMZ). El 8080 es solo el puerto que ve el cliente exterior; la regla debe describir el flujo ya traducido.

3. ¿Qué ocurre si se mueve la regla de bloqueo DMZ → LAN por debajo de una regla pass any? Las reglas se evalúan de arriba abajo y gana la primera coincidencia. Si el bloqueo queda por debajo de una regla pass any, el tráfico de la DMZ coincide antes con la regla de permitir y el bloqueo no llega a evaluarse: la DMZ podría iniciar conexiones hacia la LAN y se perdería el aislamiento. Por eso las reglas de bloqueo específicas deben ir antes que cualquier regla general.

4. ¿Por qué Suricata ve la IP real de Kali en LAN y no en WAN? Porque el NAT de salida se aplica cuando el paquete sale por la WAN: en la interfaz LAN el paquete conserva todavía la dirección origen real de Kali (192.168.10.20), mientras que al pasar a la WAN el firewall la sustituye por su propia IP (203.0.113.2). Suricata ve el tráfico en la interfaz donde está desplegado, así que en la LAN identifica el equipo origen real y en la WAN solo vería la IP del firewall.

Con estas pruebas quedan verificados el filtrado y el NAT de OPNsense y la detección de Suricata en modo IDS. Los apartados siguientes recogen los extras: prevención (IPS), DVWA, reglas adicionales y Fail2ban.

### 12. EXTRA 1: SURICATA EN MODO IPS

Como mejora, la detección se convierte en prevención: en modo IPS Suricata inspecciona el tráfico en línea y puede descartar el que coincide con una regla de bloqueo. Para ello se marca IPS mode junto a Enabled en Services → Intrusion Detection → Administration → Settings, se mantienen las interfaces LAN y DMZ y se pulsa Apply.

Política de actuación: de alertar a bloquear

Por defecto la mayoría de reglas solo generan alertas. Una vez observadas las alertas y descartados los falsos positivos, se pasa a prevención: en la pestaña Policy se añade una política con Rulesets igual a los conjuntos descargados, Action Alert y New action Drop. Tras guardar, se pulsa Apply para activarla.

En la Figura 69, en Policy se crea una política con acción Alert y nueva acción Drop, de modo que las alertas pasan a bloquear el tráfico.

<figure><img src="../.gitbook/assets/practica-5-69.png" alt=""><figcaption>Figura 69. Edición de la política de Suricata</figcaption></figure>

En la Figura 70, la política queda activa en la lista y se aplica con Apply.

<figure><img src="../.gitbook/assets/practica-5-70.png" alt=""><figcaption>Figura 70. Política de Suricata creada</figcaption></figure>

{% hint style="warning" %}
Aviso. El modo IPS utiliza netmap, que depende del controlador de red de la máquina virtual. Si Suricata no arranca en modo IPS, debe revisarse Services → Intrusion Detection → Log File y, si es necesario, cambiar el tipo de adaptador de OPNsense a Intel e1000 en el fichero .vmx de la máquina virtual (ethernetN.virtualDev = "e1000") o desactivar temporalmente IPS mode para trabajar solo como IDS.
{% endhint %}

Precaución. El modo IPS (netmap) puede interrumpir el tráfico o dejar inaccesible la interfaz inspeccionada si el controlador virtual no es compatible. Se mantiene abierta la consola de la máquina virtual y una vía de administración alternativa, y no se activa el IPS sobre la WAN en este ejercicio.

### 13. EXTRA 2: DVWA EN LA DMZ

DVWA es una aplicación deliberadamente vulnerable (Digininja, s. f.). Se instala solo en Ubuntu-DMZ dentro del laboratorio aislado, no se expone a Internet ni a otras redes y, al finalizar, se elimina la redirección NAT hacia ella. Ubuntu-DMZ permanece en su red Host-Only (VMnet3), por lo que los paquetes necesarios deben estar ya instalados en la máquina.

Pero si no estan instalados tendremos que cambiar la interfaz a NAT, instalar todo y despues volverla a poner en su respectiva “vmnet”.

Instalación de la pila LAMP, SSH y Fail2ban

```bash
●  ●  ●     Ubuntu-DMZ · terminal
$ sudo apt update && sudo apt -y upgrade
$ sudo apt install -y apache2 mariadb-server php php-mysql php-gd \
    libapache2-mod-php git openssh-server fail2ban python3-systemd
$ sudo systemctl enable --now apache2 mariadb ssh fail2ban
$ systemctl is-active apache2 mariadb ssh fail2ban
```

`active`

`active`

`active`

`active`

Junto a la pila LAMP (Apache, MariaDB y PHP) se instalan el servidor SSH, para la administración remota desde la LAN, y Fail2ban, que se configura en el apartado «EXTRA 4»; deben estar disponibles en la máquina antes de aislarla en la DMZ.

En la Figura 71, se instalan y habilitan MariaDB, SSH y Fail2ban, y la comprobación final con systemctl is-active devuelve active para cada servicio.

<figure><img src="../.gitbook/assets/practica-5-71.png" alt=""><figcaption>Figura 71. Instalación de los servicios de la pila LAMP, SSH y Fail2ban</figcaption></figure>

Descarga y configuración de DVWA

```bash
●  ●  ●     Ubuntu-DMZ · terminal
$ cd /var/www/html
$ sudo git clone https://github.com/digininja/DVWA.git dvwa
$ sudo cp dvwa/config/config.inc.php.dist dvwa/config/config.inc.php
$ sudo nano /var/www/html/dvwa/config/config.inc.php
```

En el fichero de configuración se comprueba que los datos de acceso a la base de datos coinciden con los que se crearán a continuación y se establece el nivel de seguridad inicial en low:

En la Figura 72, git clone descarga DVWA en /var/www/html y se copia config.inc.php.dist como config.inc.php, que es el fichero que utiliza la aplicación.

<figure><img src="../.gitbook/assets/practica-5-72.png" alt=""><figcaption>Figura 72. Descarga de DVWA y copia del fichero de configuración</figcaption></figure>

```text
●  ●  ●     config.inc.php
$_DVWA[ 'db_server' ]   = '127.0.0.1';
$_DVWA[ 'db_database' ] = 'dvwa';
$_DVWA[ 'db_user' ]     = 'dvwa';
$_DVWA[ 'db_password' ] = 'p@ssw0rd';
$_DVWA[ 'default_security_level' ] = 'low';
```

En la Figura 73, se revisan los datos de acceso a la base de datos (servidor 127.0.0.1, base dvwa, usuario dvwa y su contraseña) y se establece default_security_level en low.

<figure><img src="../.gitbook/assets/practica-5-73.png" alt=""><figcaption>Figura 73. Fichero config.inc.php abierto en nano</figcaption></figure>

{% hint style="warning" %}
Aviso. La contraseña p@ssw0rd es la que trae DVWA por defecto y es débil de forma deliberada. Es aceptable en este laboratorio aislado, pero nunca debe reutilizarse en sistemas reales.
{% endhint %}

Creación de la base de datos

MariaDB permite al usuario root del sistema entrar sin contraseña mediante sudo mysql. Dentro del cliente se crean la base de datos y el usuario que utilizará DVWA:

```bash
●  ●  ●     MariaDB · cliente SQL
$ sudo mysql
MariaDB [(none)]> CREATE DATABASE dvwa;
MariaDB [(none)]> CREATE USER 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON dvwa.* TO 'dvwa'@'localhost';
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> EXIT;
```

En la Figura 74, con sudo mysql se entra en MariaDB y se crean la base de datos dvwa y el usuario dvwa@localhost con su contraseña.

<figure><img src="../.gitbook/assets/practica-5-74.png" alt=""><figcaption>Figura 74. Creación de la base de datos de DVWA en MariaDB</figcaption></figure>

En la Figura 75, se conceden todos los privilegios sobre dvwa.*, se recargan con FLUSH PRIVILEGES y se sale del cliente con EXIT.

<figure><img src="../.gitbook/assets/practica-5-75.png" alt=""><figcaption>Figura 75. Permisos del usuario sobre la base de datos</figcaption></figure>

Ajustes de PHP y permisos

DVWA necesita que PHP permita ciertas funciones (allow_url_include, allow_url_fopen y display_errors) y que Apache pueda escribir en las carpetas de subida y de configuración. Los comandos utilizan un comodín en la ruta para funcionar con cualquier versión de PHP instalada:

```bash
●  ●  ●     Ubuntu-DMZ · terminal
$ sudo sed -i 's/^allow_url_include = .*/allow_url_include = On/' \
    /etc/php/*/apache2/php.ini
$ sudo sed -i 's/^allow_url_fopen = .*/allow_url_fopen = On/' \
    /etc/php/*/apache2/php.ini
$ sudo sed -i 's/^display_errors = .*/display_errors = On/' \
    /etc/php/*/apache2/php.ini
$ sudo chown -R www-data:www-data /var/www/html/dvwa
$ sudo chmod -R 775 /var/www/html/dvwa/hackable/uploads \
    /var/www/html/dvwa/config
$ sudo systemctl restart apache2
```

<figure><img src="../.gitbook/assets/practica-5-76.png" alt=""><figcaption>Figura 76. Ajustes de PHP y permisos de DVWA en el servidor DMZ</figcaption></figure>

{% hint style="info" %}
Nota. La inicialización de la base de datos de DVWA mediante su página setup.php se realiza desde Kali cuando las reglas del firewall ya permiten el acceso web a la DMZ.
{% endhint %}

Inicialización de DVWA desde Kali

1. Desde Kali, abrir http://192.168.20.30/dvwa/setup.php en el navegador.

<figure><img src="../.gitbook/assets/practica-5-77.png" alt=""><figcaption>Figura 77. Página de instalación de DVWA (setup.php)</figcaption></figure>

2. Comprobar que todos los requisitos aparecen en verde y pulsar Create / Reset Database.

<figure><img src="../.gitbook/assets/practica-5-78.png" alt=""><figcaption>Figura 78. Pantalla de inicio de sesión de DVWA tras crear la base de datos</figcaption></figure>

3. Iniciar sesión con el usuario admin y la contraseña password.

<figure><img src="../.gitbook/assets/practica-5-79.png" alt=""><figcaption>Figura 79. Panel de bienvenida de DVWA tras iniciar sesión</figcaption></figure>

4. En DVWA Security seleccionar el nivel Low y pulsar Submit.

<figure><img src="../.gitbook/assets/practica-5-80.png" alt=""><figcaption>Figura 80. DVWA operativa en la DMZ</figcaption></figure>

Al terminar, se elimina la redirección de puertos 8080 → 80 y su regla asociada en la WAN (o se desactivan) para que DVWA deje de ser alcanzable desde fuera de la LAN.

### 14. EXTRA 3: REGLAS ADICIONALES

Como ampliación se añaden reglas diferentes con el registro activado y se comprueba su funcionamiento en Firewall → Log Files → Live View. Se proponen las siguientes:

- Bloquear el ping de Kali hacia la DMZ con una regla Block (log) colocada por encima de la regla 4 de la LAN: ping -c 3 192.168.20.30 deja de responder y la regla aparece en el registro.

En la Figura 81, en Firewall → Rules → LAN aparece resaltada la regla Block del ping de Kali, colocada por encima de la regla 4, y los cambios se aplican con Apply changes.

<figure><img src="../.gitbook/assets/practica-5-81.png" alt=""><figcaption>Figura 81. Reglas de la LAN con la nueva regla de bloqueo</figcaption></figure>

En la Figura 82, la regla usa la acción Block, el protocolo ICMP (Echo Request), como origen Kali_LAN, como destino la red de la DMZ y tiene activado el registro (Log).

<figure><img src="../.gitbook/assets/practica-5-82.png" alt=""><figcaption>Figura 82. Parámetros de la regla de bloqueo del ping</figcaption></figure>

En la Figura 83, con la regla activa, ping -c 1 192.168.20.30 desde Kali pierde el 100 % de los paquetes.

<figure><img src="../.gitbook/assets/practica-5-83.png" alt=""><figcaption>Figura 83. Ping bloqueado desde Kali</figcaption></figure>

- Comprobar que el SSH está restringido al equipo de administración: la regla 6 solo permite el puerto 22 desde Kali_LAN, de modo que otro origen de la LAN no llega al servidor.
- Permitir de forma temporal DNS y HTTP/HTTPS de la DMZ hacia WAN-TEST para actualizar paquetes y retirar esas reglas al terminar, para no dejar una salida DMZ → any.

<figure><img src="../.gitbook/assets/practica-5-84.png" alt=""><figcaption>Figura 84. Reglas temporales de la DMZ hacia WAN-TEST</figcaption></figure>

### 15. EXTRA 4: PROTECCIÓN HIDS EN LA DMZ CON FAIL2BAN

El firewall protege el perímetro, pero no ve lo que ocurre dentro de una conexión ya permitida: un atacante puede probar miles de contraseñas por SSH o contra el formulario de login de DVWA sin que OPNsense detecte nada anómalo, porque el tráfico circula por un puerto autorizado. Siguiendo el modelo de defensa en profundidad del tema, se añade una capa de host (HIDS/HIPS) en el propio servidor de la DMZ con Fail2ban: vigila los registros del sistema y, al detectar un número de fallos sospechoso en poco tiempo, bloquea la IP de origen con una regla de cortafuegos local.

Ajuste general: jail.local

Fail2ban y SSH ya se instalaron en el EXTRA 2. Nunca se edita el fichero jail.conf original, porque una actualización del paquete lo sobrescribe; los ajustes propios se colocan en jail.local, que tiene prioridad:

```bash
●  ●  ●     Ubuntu-DMZ · terminal
$ sudo nano /etc/fail2ban/jail.local
●  ●  ●     /etc/fail2ban/jail.local
[DEFAULT]
ignoreip = 127.0.0.1/8 192.168.20.2
bantime  = 1h
findtime = 10m
maxretry = 5
[sshd]
enabled = true
backend = systemd
```

<figure><img src="../.gitbook/assets/practica-5-85.png" alt=""><figcaption>Figura 85. Fichero jail.local con la sección DEFAULT y la jaula sshd</figcaption></figure>

*Figura 85. Fichero jail.local con la sección [DEFAULT] y la jaula sshd*

ignoreip evita banear al propio firewall (192.168.20.2), desde donde se administra la máquina;

bantime, findtime y maxretry son los valores por defecto (5 fallos en 10 minutos se castigan con 1 hora de bloqueo) y se heredan en todas las jaulas que no los redefinan.

Filtro y jaula a medida para el login de DVWA

El jail sshd viene incluido en Fail2ban, pero DVWA no, así que se crea un filtro propio que reconoce los intentos de acceso al formulario de login en el registro de Apache:

```bash
●  ●  ●     Ubuntu-DMZ · terminal
$ sudo nano /etc/fail2ban/filter.d/dvwa-login.conf
●  ●  ●     /etc/fail2ban/filter.d/dvwa-login.conf
[Definition]
failregex = ^<HOST> .* POST /dvwa/login\.php
ignoreregex =
```

<figure><img src="../.gitbook/assets/practica-5-86.png" alt=""><figcaption>Figura 86. Filtro dvwa-login.conf de Fail2ban</figcaption></figure>

Y se añade la jaula correspondiente, también en jail.local, debajo del bloque [sshd], con un umbral más estricto por tratarse de un formulario público:

```ini
●  ●  ●     /etc/fail2ban/jail.local
[dvwa-login]
enabled  = true
port     = http,https
filter   = dvwa-login
logpath  = /var/log/apache2/access.log
findtime = 1m
maxretry = 5
bantime  = 10m
```

<figure><img src="../.gitbook/assets/practica-5-87.png" alt=""><figcaption>Figura 87. Jaula dvwa-login añadida en jail.local</figcaption></figure>

{% hint style="info" %}
Nota. El filtro se puede comprobar sin arrancar Fail2ban, lanzándolo contra el propio registro con sudo fail2ban-regex /var/log/apache2/access.log /etc/fail2ban/filter.d/dvwalogin.conf; si el patrón es correcto, el resumen final indica cuántas líneas ha emparejado.
{% endhint %}

Aplicar la configuración

```bash
●  ●  ●     Ubuntu-DMZ · terminal
$ sudo fail2ban-client -t
OK: configuration test is successful
$ sudo systemctl restart fail2ban
$ sudo fail2ban-client status
```

`Status`

```text
|- Number of jail:      2
`- Jail list:   sshd, dvwa-login
```

<figure><img src="../.gitbook/assets/practica-5-88.png" alt=""><figcaption>Figura 88. Fail2ban activo con las jaulas sshd y dvwa-login</figcaption></figure>

| Jaula | Qué vigila | Umbral | Bloqueo | Acción |
| --- | --- | --- | --- | --- |
| sshd | Intentos de login SSH fallidos | 5 fallos / 10 min | 1 hora | Bloquea la IP con una regla de firewall local |
| dvwa-login | POST a /dvwa/login.php | 5 fallos / 1 min | 10 minutos | Bloquea la IP en el puerto web (80/443) |

*Tabla 12. Jaulas de Fail2ban configuradas en el servidor DMZ*

Prueba: forzar un bloqueo y comprobarlo

Desde Kali se simulan varios intentos fallidos contra el SSH de la DMZ para provocar el baneo:

```bash
●  ●  ●     Kali Linux · terminal
$ hydra -l admin -P /usr/share/wordlists/rockyou.txt ssh://192.168.20.30 -t 64 -I
●  ●  ●     Ubuntu-DMZ · terminal
$ sudo fail2ban-client status sshd
Status for the jail: sshd
|- Currently banned: 1
`- Banned IP list:   192.168.10.20
```

En la Figura 89, hydra lanza intentos de inicio de sesión SSH contra 192.168.20.30 con el diccionario rockyou.txt hasta que Fail2ban bloquea la IP de origen.

<figure><img src="../.gitbook/assets/practica-5-89.png" alt=""><figcaption>Figura 89. Ataque de fuerza bruta con hydra desde Kali</figcaption></figure>

En la Figura 90, fail2ban-client status sshd muestra un baneo activo y la IP de Kali (192.168.10.20) en Banned IP list.

<figure><img src="../.gitbook/assets/practica-5-90.png" alt=""><figcaption>Figura 90. IP de Kali bloqueada en la jaula sshd</figcaption></figure>

Mientras dure el bloqueo, cualquier petición de Kali a SSH se descarta a nivel de red en el propio servidor.

Para no esperar a que expire el bloqueo durante las pruebas, se puede desbanear manualmente:

```bash
●  ●  ●     Ubuntu-DMZ · terminal
$ sudo fail2ban-client set sshd unbanip 192.168.10.20
```

<figure><img src="../.gitbook/assets/practica-5-91.png" alt=""><figcaption>Figura 91. Desbaneo manual de la IP de Kali en la jaula sshd</figcaption></figure>

{% hint style="warning" %}
Aviso. El filtro de DVWA busca intentos de login por su método y ruta (POST /dvwa/login.php), no el resultado de la autenticación, por lo que varios inicios de sesión correctos seguidos también podrían sumar al contador. Es una limitación conocida de filtrar únicamente por el registro de acceso de Apache, sin acceso al código de la aplicación.
{% endhint %}

## Conclusiones

La práctica ha permitido construir desde cero un laboratorio de seguridad perimetral completo, formado por cuatro máquinas virtuales interconectadas a través de un firewall OPNsense con tres interfaces (WAN, LAN y DMZ). El escenario reproduce la arquitectura de muchas organizaciones reales y constituye una base sólida para las prácticas posteriores de reglas de firewall y de detección de intrusiones. Las principales conclusiones son las siguientes:

- La segmentación reduce el impacto de un compromiso. Al ubicar el servidor web en una DMZ y bloquear el tráfico iniciado desde ella hacia la LAN, un atacante que lograse explotar DVWA no tendría acceso directo a la red interna.
- El orden de las reglas importa. El firewall evalúa las reglas de arriba abajo y aplica la primera coincidencia, por lo que las excepciones específicas deben colocarse antes que las reglas generales y todo lo que no esté permitido de forma expresa debe quedar denegado.
- NAT y redirección de puertos. El NAT de salida oculta el direccionamiento interno tras la dirección de la WAN, y la redirección de puertos permite publicar un único servicio de la DMZ sin exponer el resto de la infraestructura.
- El IDS complementa al firewall, pero no lo sustituye. El filtrado por direcciones y puertos no detecta ataques que viajan dentro de tráfico permitido (por ejemplo, una inyección SQL sobre HTTP); la inspección de contenido de Suricata aporta esa capa adicional. En modo IDS solo alerta; el modo IPS (extra) puede además bloquear, aunque exige un ajuste cuidadoso para evitar falsos positivos.
- Aislamiento y buenas prácticas. DVWA (extra) es vulnerable de forma intencionada, por lo que solo debe desplegarse en redes aisladas como esta y nunca expuesta a Internet real. Del mismo modo, detalles como desactivar el bloqueo de redes bogon en la WAN simulada o no configurar puerta de enlace en la WAN resultan determinantes para que el laboratorio funcione.
- La defensa en profundidad no termina en el firewall. Fail2ban (extra) añade una capa de host (HIDS) dentro de la propia DMZ: donde el firewall ya no distingue un login legítimo de uno por fuerza bruta porque el tráfico circula por un puerto permitido, Fail2ban sí lo detecta a partir de los registros del servidor y actúa bloqueando la IP de origen.

Como líneas de continuación, el laboratorio queda preparado para endurecer la política de filtrado, registrar y analizar los eventos del firewall y del IPS, lanzar ataques controlados contra el servidor de la DMZ desde la LAN y desde la WAN, y evaluar la eficacia de cada medida de protección.
