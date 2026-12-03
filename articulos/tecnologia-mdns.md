---
icon: server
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

# Tecnología mDNS

## mDNS: Multicast DNS

mDNS (Multicast DNS) es el protocolo que permite resolver nombres de host y descubrir servicios dentro de una red local sin necesidad de un servidor DNS, de configuración manual ni de un directorio central. Está definido en el RFC 6762 y se apoya en DNS-SD (DNS-Based Service Discovery, RFC 6763) para publicar y localizar servicios.

Este documento explica su funcionamiento, los registros que utiliza, cómo observarlo y publicar servicios con herramientas reales, y qué implicaciones tiene en seguridad.

### 1. Qué es mDNS

mDNS reutiliza el formato de mensajes de DNS y lo transporta sobre UDP multicast dentro del enlace local. Cualquier equipo de la red puede preguntar por un nombre terminado en `.local` y el propio equipo que lo posee responde con su dirección IP, sin intermediarios.

#### 1.1. El problema que resuelve

En una red doméstica, de laboratorio o de una oficina pequeña no suele haber un servidor DNS autoritativo, y mucho menos zonas dinámicas actualizadas por DHCP. Sin mDNS, localizar una impresora, un NAS, un servidor de desarrollo o una Raspberry Pi obliga a:

* Conocer de antemano su dirección IP.
* Mantener un fichero `/etc/hosts` en cada máquina.
* Configurar un DNS interno y registrar manualmente cada equipo.

mDNS elimina esa fricción: el dispositivo se anuncia a sí mismo con un nombre estable (`impresora.local`, `nas.local`) y responde a quien pregunte por él. El resultado se conoce habitualmente como _zero-configuration networking_ (zeroconf), junto con la autoconfiguración de direcciones IPv4 link-local (APIPA/169.254.0.0/16) y la selección automática de direcciones.

#### 1.2. Relación con DNS-SD

Son dos piezas complementarias y conviene no confundirlas:

| Protocolo | Función                                                               | RFC      |
| --------- | --------------------------------------------------------------------- | -------- |
| mDNS      | Resolver nombres y transportar consultas/respuestas DNS por multicast | RFC 6762 |
| DNS-SD    | Convención de nombres y registros para descubrir servicios            | RFC 6763 |

DNS-SD no define un protocolo de red propio: describe cómo usar registros `PTR`, `SRV` y `TXT` (sobre DNS normal o sobre mDNS) para enumerar servicios. mDNS es el transporte que hace que ese descubrimiento funcione sin servidor.

### 2. Cómo funciona

#### 2.1. Direcciones y puerto

| Elemento               | Valor                       |
| ---------------------- | --------------------------- |
| Puerto UDP             | `5353`                      |
| Grupo multicast IPv4   | `224.0.0.251`               |
| Grupo multicast IPv6   | `ff02::fb`                  |
| TTL de los paquetes IP | `255` (obligatorio en mDNS) |
| Ámbito                 | Enlace local (no se enruta) |

El TTL 255 en la cabecera IP es un requisito del RFC 6762: un receptor puede descartar paquetes mDNS con TTL menor, lo que evita que tráfico mDNS reenviado por un router se confunda con tráfico legítimo del enlace.

#### 2.2. Dominio `.local` y alcance

El dominio reservado para mDNS es `.local`. Un nombre como `servidor.local` solo tiene sentido dentro del enlace donde ese equipo está anunciado. No existe delegación jerárquica ni resolución recursiva: si el equipo no está en el mismo segmento L2 (o no hay un reflector mDNS configurado), el nombre no resolverá.

Esto tiene dos consecuencias prácticas:

* mDNS no sustituye a un DNS corporativo ni resuelve nombres de Internet.
* En redes segmentadas por VLAN, un servicio anunciado en una VLAN no se ve desde otra salvo que se configure un repetidor/reflector mDNS de forma deliberada.

#### 2.3. Ciclo de vida de una consulta

1. Un cliente necesita resolver `nas.local` y envía una consulta DNS (tipo `A` o `AAAA`) a `224.0.0.251:5353`.
2. Todos los equipos del enlace reciben la consulta; solo responde el que considera que el nombre es suyo.
3. La respuesta se envía también por multicast (no unicast), de modo que el resto de equipos pueda cachearla. El bit _cache-flush_ de la clase del registro indica a las cachés que descarten valores antiguos de ese registro.
4. Los clientes guardan el resultado en su caché local durante el TTL indicado y lo reutilizan sin volver a preguntar.
5. Cuando un equipo cambia de IP o arranca una interfaz, envía respuestas no solicitadas (_gratuitous responses_) para que las cachés se actualicen sin esperar a que expire el TTL.

#### 2.4. Registros DNS empleados

mDNS usa los mismos tipos de registro que DNS, con estos usos habituales:

| Registro | Contenido                                                       | Ejemplo                                               |
| -------- | --------------------------------------------------------------- | ----------------------------------------------------- |
| `A`      | Dirección IPv4 del host                                         | `nas.local. 120 IN A 192.168.1.50`                    |
| `AAAA`   | Dirección IPv6 del host                                         | `nas.local. 120 IN AAAA fe80::1c2b:...`               |
| `PTR`    | Puntero de un tipo de servicio a una instancia                  | `_http._tcp.local. PTR "NAS Web"._http._tcp.local.`   |
| `SRV`    | Host y puerto de una instancia de servicio                      | `"NAS Web"._http._tcp.local. SRV 0 0 5000 nas.local.` |
| `TXT`    | Pares clave-valor con metadatos del servicio                    | `path=/admin`, `version=2.1`                          |
| `HINFO`  | Información de CPU y sistema operativo (opcional)               | `cpu=x86_64 os=Linux`                                 |
| `NSEC`   | Respuesta negativa explícita (registros que existen/no existen) | —                                                     |

En mDNS no se usan `CNAME` ni delegaciones `NS`: un alias complicaría la detección de conflictos de nombres.

#### 2.5. Resolución de conflictos de nombres

Dos equipos no pueden anunciar el mismo nombre en el mismo enlace. El RFC 6762 define un mecanismo en tres fases:

1. **Probing**: antes de anunciarse, el equipo envía tres consultas consecutivas (separadas unos 250 ms) por el nombre que quiere usar. Si nadie responde, el nombre está libre.
2. **Announcing**: el equipo publica sus registros por multicast, repitiendo el anuncio varias veces para tolerar pérdidas.
3. **Conflicto**: si otro equipo responde durante el _probing_ o después, el recién llegado debe renunciar al nombre y elegir otro (habitualmente `nombre-2.local`). Un conflicto posterior provoca que ambos vuelvan a comprobar y uno de ellos cambie.

Este comportamiento explica un detalle muy común en la práctica: dos dispositivos con el mismo nombre de fábrica terminan apareciendo como `dispositivo.local` y `dispositivo-2.local`.

#### 2.6. Caché y TTL

mDNS es agresivo en el uso de caché porque el multicast no escala: cada consulta la recibe toda la red. Los valores recomendados por el RFC 6762 son:

| Tipo de registro                                               | TTL recomendado |
| -------------------------------------------------------------- | --------------- |
| Registros que contienen un nombre de host (`A`, `AAAA`, `SRV`) | `120` segundos  |
| Resto de registros (`PTR`, `TXT`, etc.)                        | `4500` segundos |

El TTL bajo en los registros de host permite que un cambio de IP se propague rápido sin generar consultas constantes. Además, las respuestas no solicitadas permiten invalidar cachés antes de que expire el TTL.

#### 2.7. Variantes de consulta

* **Consultas con bit QU**: el bit superior del campo de clase (`QU`) pide que la respuesta sea unicast en lugar de multicast. Se usa cuando un único cliente pregunta y no interesa inundar el enlace.
* **Consultas unicast heredadas (**_**legacy unicast**_**)**: un programa que no implementa mDNS (por ejemplo, un resolutor DNS clásico apuntando a `224.0.0.251`) envía la consulta desde un puerto efímero. El respondedor debe contestar por unicast con TTL máximo de 10 segundos para no contaminar cachés ajenas.
* **Supresión de respuestas conocidas (**_**known-answer suppression**_**)**: si el cliente incluye en la consulta las respuestas que ya conoce, los respondedores omiten esa información, reduciendo el tráfico.

### 3. Nombres de servicio (DNS-SD)

#### 3.1. Esquema `_servicio._proto.local`

Las instancias de servicio se nombran con esta estructura:

```
<Nombre de instancia>._<servicio>._<transporte>.local
```

Ejemplos reales:

```
"NAS Web"._http._tcp.local
"HP LaserJet"._ipp._tcp.local
"Sala 3"._airplay._tcp.local
```

* `_servicio`: tipo de servicio normalizado (`_http`, `_ipp`, `_smb`, `_ssh`, `_printer`...).
* `_proto`: `_tcp` o `_udp`.
* El nombre de instancia es libre y puede contener espacios y acentos; se publica escapado en el registro.

#### 3.2. Campos `PTR`, `SRV` y `TXT`

El descubrimiento completo de un servicio requiere tres pasos encadenados:

1. Consultar el `PTR` del tipo (`_http._tcp.local`) para obtener la lista de instancias.
2. Consultar el `SRV` de cada instancia para conocer host y puerto.
3. Consultar el `TXT` de cada instancia para leer metadatos (ruta, versión, modelo, requisitos de autenticación...).

Un `TXT` típico de una impresora puede ser:

```
txtvers=1
qtotal=1
rp=printers/HP
ty=HP LaserJet M404
adminurl=http://192.168.1.60/
note=Sala de reuniones
```

Los valores son cadenas de texto: no hay tipos numéricos ni booleanos, y cada clave debe ser única dentro del registro.

#### 3.3. Descubrimiento de tipos

Existe un nombre especial que permite enumerar todos los tipos de servicio presentes en la red:

```
_services._dns-sd._udp.local
```

Consultarlo devuelve los `PTR` de los tipos anunciados (por ejemplo `_http._tcp.local`, `_ipp._tcp.local`, `_smb._tcp.local`). Es la base de las interfaces de "explorar servicios" y también una fuente de información muy útil en un test de penetración.

### 4. Ejemplos prácticos

#### 4.1. Resolver un nombre `.local`

Con `avahi` instalado y funcionando, cualquier resolución normal ya usa mDNS:

```bash
getent hosts impresora.local
```

Si el sistema no resuelve `.local`, se puede consultar al grupo multicast directamente:

```bash
dig @224.0.0.251 -p 5353 impresora.local A
```

En distribuciones con `systemd-resolved`:

```bash
resolvectl query impresora.local
resolvectl status
```

#### 4.2. Listar servicios con Avahi

`avahi-browse` es la herramienta de referencia en Linux:

```bash
# Todos los servicios, con terminación tras el primer barrido
avahi-browse --all --terminate

# Igual, pero resolviendo host, puerto y TXT
avahi-browse --all --resolve --terminate

# Filtrar por tipo de servicio
avahi-browse _ipp._tcp

# Ignorar los servicios publicados por este mismo equipo
avahi-browse --all --ignore-local --terminate
```

Salida abreviada de ejemplo:

```
+   eth0 IPv4 HP LaserJet M404                     _ipp._tcp            local
+   eth0 IPv4 NAS Web                               _http._tcp           local
=   eth0 IPv4 NAS Web                               _http._tcp           local
   hostname = [nas.local]
   address = [192.168.1.50]
   port = [5000]
   txt = ["path=/admin" "version=2.1"]
```

#### 4.3. Resolver y publicar con Avahi

```bash
# Resolver un nombre a dirección
avahi-resolve --name nas.local

# Resolver inverso: dirección a nombre
avahi-resolve --address 192.168.1.50

# Publicar un servicio temporal
avahi-publish --service "API interna" _http._tcp 8080 path=/api version=1

# Publicar un nombre de host adicional
avahi-publish --address nas-backup.local 192.168.1.51
```

#### 4.4. macOS: `dns-sd`

macOS incluye `dns-sd`, que sirve tanto para navegar como para registrarse:

```bash
# Explorar tipos de servicio
dns-sd -B _services._dns-sd._udp

# Navegar instancias de un tipo
dns-sd -B _http._tcp

# Resolver una instancia concreta
dns-sd -L "NAS Web" _http._tcp local

# Consultar el host
dns-sd -G v4 nas.local

# Registrarse (útil para pruebas)
dns-sd -R "Mi servicio de prueba" _http._tcp local 8080 path=/demo
```

En macOS el demonio encargado es `mDNSResponder`, el mismo código de referencia que usa Apple para Bonjour.

#### 4.5. Windows

Windows 10 y posteriores incluyen resolución mDNS nativa para nombres `.local` a través del servicio Cliente DNS:

```powershell
Resolve-DnsName nas.local
Get-Service Dnscache
```

Si la resolución falla, conviene comprobar que el servicio `Dnscache` está en ejecución y que el firewall no bloquea el puerto UDP 5353.

#### 4.6. Inspeccionar el tráfico

Ver mDNS a nivel de paquete es la forma más directa de entender qué se está anunciando:

```bash
sudo tcpdump -i eth0 -n -s 0 udp port 5353
```

Para leer el contenido DNS de forma legible:

```bash
sudo tcpdump -i eth0 -n -vv -s 0 udp port 5353
```

Filtros útiles:

```bash
# Solo consultas
sudo tcpdump -i eth0 -n udp port 5353 and 'udp[10] & 0x80 = 0'

# Solo respuestas
sudo tcpdump -i eth0 -n udp port 5353 and 'udp[10] & 0x80 != 0'
```

#### 4.7. Escaneo de servicios con Nmap

Nmap incluye un script que lanza consultas DNS-SD por unicast contra el puerto 5353 de cada host:

```bash
nmap -sU -p 5353 --script dns-service-discovery 192.168.1.0/24
```

Se puede limitar a un tipo de servicio concreto:

```bash
nmap -sU -p 5353 --script dns-service-discovery --script-args=dns-service-discovery.servicetype=_ipp._tcp 192.168.1.60
```

Este enfoque es más silencioso que el multicast, porque pregunta host por host en lugar de anunciarse a toda la red.

#### 4.8. Navegar servicios en Python

La librería `zeroconf` implementa mDNS y DNS-SD en Python puro:

```python
from zeroconf import ServiceBrowser, Zeroconf


class Listener:
    def add_service(self, zc, type_, name):
        info = zc.get_service_info(type_, name)
        if info:
            print(f"{name} -> {info.parsed_addresses()} puerto {info.port}")

    def update_service(self, zc, type_, name):
        pass

    def remove_service(self, zc, type_, name):
        print(f"Servicio retirado: {name}")


zc = Zeroconf()
browser = ServiceBrowser(zc, "_http._tcp.local.", Listener())
try:
    input("Pulsa Enter para detener el descubrimiento...\n")
finally:
    zc.close()
```

Publicar un servicio desde el mismo script es igual de directo:

```python
from zeroconf import ServiceInfo, Zeroconf
import socket

zc = Zeroconf()
info = ServiceInfo(
    "_http._tcp.local.",
    "Mi API._http._tcp.local.",
    addresses=[socket.inet_aton("192.168.1.50")],
    port=8080,
    properties={"path": "/api", "version": "1"},
    server="api.local.",
)
zc.register_service(info)
```

#### 4.9. Publicar servicios desde un ESP32

En microcontroladores es habitual anunciar el servicio tras conectar a la WiFi:

```cpp
#include <WiFi.h>
#include <ESPmDNS.h>

void setup() {
  Serial.begin(115200);
  WiFi.begin("SSID", "password");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
  }

  if (!MDNS.begin("esp32-sensor")) {
    Serial.println("Error al iniciar mDNS");
  } else {
    MDNS.addService("http", "tcp", 80);
    MDNS.addServiceTxt("http", "tcp", "version", "1.0");
    Serial.println("mDNS activo en esp32-sensor.local");
  }
}
```

Tras el arranque, el dispositivo será accesible como `esp32-sensor.local`.

### 5. Configuración

#### 5.1. `avahi-daemon.conf`

El demonio Avahi es la implementación de referencia en Linux. Su configuración vive en `/etc/avahi/avahi-daemon.conf`:

```ini
[server]
use-ipv4=yes
use-ipv6=yes
allow-interfaces=eth0
deny-interfaces=wlan0
ratelimit-interval-usec=1000000
ratelimit-burst=1000

[publish]
publish-addresses=yes
publish-hinfo=yes
publish-workstation=yes

[reflector]
enable-reflector=no
```

* `allow-interfaces` / `deny-interfaces`: controla en qué interfaces se anuncia. Útil para no exponer servicios en la interfaz de una red no confiable.
* `ratelimit-*`: limita la tasa de respuestas para evitar abusos.
* `enable-reflector`: reenvía mDNS entre interfaces (por ejemplo, entre VLAN). Debe activarse solo si se sabe exactamente por qué; multiplica la superficie de exposición.

Tras editar el fichero:

```bash
sudo systemctl restart avahi-daemon
sudo systemctl status avahi-daemon
journalctl -u avahi-daemon -n 50 --no-pager
```

#### 5.2. `systemd-resolved`

Si no se usa Avahi, `systemd-resolved` puede hacer mDNS por sí mismo. En `/etc/systemd/resolved.conf`:

```ini
[Resolve]
DNS=192.168.1.1
MulticastDNS=yes
LLMNR=no
```

Y después:

```bash
sudo systemctl restart systemd-resolved
resolvectl query nas.local
resolvectl statistics
```

#### 5.3. Publicar un servicio con systemd

Para que un servicio propio se anuncie de forma persistente, se puede encapsular `avahi-publish` en una unidad:

```ini
[Unit]
Description=Publicación mDNS de la API interna
After=network-online.target avahi-daemon.service
Wants=avahi-daemon.service

[Service]
Type=simple
ExecStart=/usr/bin/avahi-publish --service "API interna" _http._tcp 8080 path=/api version=1
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now api-mdns.service
```

### 6. mDNS frente a otras tecnologías

| Tecnología    | Propósito                                | Transporte         | Ámbito       |
| ------------- | ---------------------------------------- | ------------------ | ------------ |
| DNS           | Resolución de nombres jerárquica         | UDP/TCP 53         | Global       |
| mDNS + DNS-SD | Resolución y descubrimiento sin servidor | UDP 5353 multicast | Enlace local |
| LLMNR         | Resolución de nombres de host en Windows | UDP 5355 multicast | Enlace local |
| SSDP/UPnP     | Descubrimiento de dispositivos y control | UDP 1900 multicast | Enlace local |
| NetBIOS-NS    | Resolución de nombres legacy de Windows  | UDP 137            | Enlace local |

Diferencias que importan en la práctica:

* mDNS es el único de estos protocolos que reutiliza el formato DNS completo, con tipos de registro y TTL, lo que permite reutilizar herramientas de análisis.
* LLMNR y NetBIOS-NS solo resuelven nombres de host, no publican metadatos de servicio.
* SSDP no describe el servicio con registros estructurados, sino con documentos XML descargados por HTTP.

### 7. Consideraciones de seguridad

#### 7.1. Superficie de exposición

mDNS es, por diseño, un inventario abierto de la red: cualquiera conectado al mismo segmento puede enumerar hosts, servicios, versiones y a veces rutas internas. Un `avahi-browse --all --resolve` proporciona en segundos información que de otro modo requeriría un escaneo activo.

Riesgos habituales:

* **Fingerprinting**: los registros `TXT` y `HINFO` revelan modelo, sistema operativo y versión de software.
* **Enumeración de servicios internos**: paneles de administración, APIs de desarrollo o impresoras que deberían estar restringidos.
* **Exposición de nombres de host**: los nombres de host internos facilitan ataques posteriores por nombre en lugar de por IP.

#### 7.2. Envenenamiento y suplantación

Al no existir autenticación, cualquier equipo del enlace puede:

* **Suplantar un servicio**: responder a las consultas de `_ipp._tcp` con su propia IP y puerto, de modo que los clientes envíen documentos o credenciales a un servicio falso.
* **Ganar la carrera de respuestas**: responder antes que el servicio legítimo, algo trivial con herramientas como `responder`, que además cubre LLMNR y NBT-NS.
* **Inundar de anuncios**: saturar el enlace con registros falsos para forzar expulsiones de caché o cambios de nombre.

No existe un mecanismo criptográfico en mDNS que permita distinguir un anuncio legítimo de uno falsificado; la confianza se delega por completo en la integridad del segmento de red.

#### 7.3. Buenas prácticas de endurecimiento

*   Deshabilitar Avahi en servidores que no lo necesiten:

    ```bash
    sudo systemctl disable --now avahi-daemon avahi-daemon.socket
    ```
*   Filtrar el puerto 5353 en los límites de confianza:

    ```bash
    sudo nft add rule inet filter input udp dport 5353 drop
    ```
* Restringir mDNS a la interfaz estrictamente necesaria con `allow-interfaces`.
* No publicar `TXT` con información sensible (versiones exactas, rutas internas, usuarios).
* Segmentar invitados y dispositivos IoT en VLAN separadas.
* Monitorizar anuncios inesperados: un registro `_http._tcp` nuevo en la red de servidores merece una revisión.
* Evitar `enable-reflector` salvo necesidad justificada y documentada.

### 8. Resolución de problemas

#### 8.1. Comprobaciones rápidas

```bash
# ¿Está el demonio activo?
systemctl status avahi-daemon

# ¿Responde el nombre?
avahi-resolve --name mi-equipo.local

# ¿Se ve tráfico mDNS en la interfaz correcta?
sudo tcpdump -i eth0 -n udp port 5353

# ¿Qué servicios se anuncian?
avahi-browse --all --resolve --terminate

# ¿El firewall bloquea 5353?
sudo nft list ruleset | grep 5353
```

#### 8.2. Errores frecuentes

| Síntoma                                            | Causa probable                                                         | Comprobación                                     |
| -------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------ |
| `ping: mi-equipo.local: Name or service not known` | `/etc/nsswitch.conf` no incluye `mdns4_minimal` o Avahi no está activo | `grep hosts /etc/nsswitch.conf`                  |
| El nombre resuelve a IPv6 cuando se espera IPv4    | Preferencia de `AAAA` y ausencia de registro `A`                       | `avahi-resolve --name host.local`                |
| No se ven servicios de otra VLAN                   | mDNS no cruza routers                                                  | Revisar reflectores o mover el cliente a la VLAN |
| Puertos duplicados al publicar                     | Otro proceso ya usa el nombre o el puerto                              | `avahi-browse --all --resolve --terminate`       |
| Nombre con sufijo `-2`                             | Conflicto de nombres en el enlace                                      | `avahi-browse --all` y revisar duplicados        |

### 9. Resumen de comandos

| Tarea                   | Comando                                                 |
| ----------------------- | ------------------------------------------------------- |
| Resolver un nombre      | `avahi-resolve --name host.local`                       |
| Resolución inversa      | `avahi-resolve --address 192.168.1.50`                  |
| Listar servicios        | `avahi-browse --all --resolve --terminate`              |
| Filtrar por tipo        | `avahi-browse _ipp._tcp`                                |
| Publicar servicio       | `avahi-publish --service "Web" _http._tcp 8080`         |
| Capturar tráfico        | `sudo tcpdump -i eth0 -n udp port 5353`                 |
| Consultar por multicast | `dig @224.0.0.251 -p 5353 host.local A`                 |
| macOS navegar           | `dns-sd -B _http._tcp`                                  |
| macOS resolver          | `dns-sd -L "Instancia" _http._tcp local`                |
| Windows resolver        | `Resolve-DnsName host.local`                            |
| Escaneo DNS-SD          | `nmap -sU -p 5353 --script dns-service-discovery <red>` |

### 10. Referencias

* RFC 6762 — Multicast DNS: [https://www.rfc-editor.org/rfc/rfc6762](https://www.rfc-editor.org/rfc/rfc6762)
* RFC 6763 — DNS-Based Service Discovery: [https://www.rfc-editor.org/rfc/rfc6763](https://www.rfc-editor.org/rfc/rfc6763)
* RFC 3927 — Dynamic Configuration of IPv4 Link-Local Addresses: [https://www.rfc-editor.org/rfc/rfc3927](https://www.rfc-editor.org/rfc/rfc3927)
* Avahi: [https://avahi.org/](https://avahi.org/)
* Documentación de `systemd-resolved`: [https://www.freedesktop.org/software/systemd/man/systemd-resolved.service.html](https://www.freedesktop.org/software/systemd/man/systemd-resolved.service.html)
* Librería `python-zeroconf`: [https://python-zeroconf.readthedocs.io/](https://python-zeroconf.readthedocs.io/)
