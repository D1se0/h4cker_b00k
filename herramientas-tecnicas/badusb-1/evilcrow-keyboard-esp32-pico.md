---
icon: keyboard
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

# EvilCrow Keyboard ESP32 Pico

*Keylogger físico USB con doble microcontrolador: intercepta el teclado sin que se note y expone el registro por WiFi.*

**Chip:** ESP32-PICO-D4 + ATmega32u4 + MAX3421E (USB Host)  ·  **Categorías:** Hardware · Seguridad  ·  **Repositorio:** [joelsernamoreno/EvilCrow-Keylogger](https://github.com/joelsernamoreno/EvilCrow-Keylogger)

---

## Índice

- [¿Qué es el EvilCrow Keyboard ESP32-Pico?](#qué-es-el-evilcrow-keyboard-esp32-pico)
- [Qué se puede hacer con este aparato (resumen)](#qué-se-puede-hacer-con-este-aparato-resumen)
- [Anatomía de la placa](#anatomía-de-la-placa)
- [Cómo comprarlo (opción recomendada)](#cómo-comprarlo-opción-recomendada)
- [Opción casera (DIY): montarlo con componentes sueltos](#opción-casera-diy-montarlo-con-componentes-sueltos)
- [Modelo 3D del EvilCrow Keyboard ESP32-Pico (proyecto Blender)](#modelo-3d-del-evilcrow-keyboard-esp32-pico-proyecto-blender)
- [Primer uso](#primer-uso)
- [Panel web: Home, Log Viewer y Config](#panel-web-home-log-viewer-y-config)
- [Registro en microSD](#registro-en-microsd)
- [Firmware: arquitectura y por qué está programado así](#firmware-arquitectura-y-por-qué-está-programado-así)
- [Cómo compilar y flashear el firmware manualmente (Arduino IDE)](#cómo-compilar-y-flashear-el-firmware-manualmente-arduino-ide)
- [Cambiar el layout de teclado (ES, DE, FR...)](#cambiar-el-layout-de-teclado-es-de-fr)
- [Desbrickeo con el sensor Hall](#desbrickeo-con-el-sensor-hall)
- [Solución de problemas](#solución-de-problemas)
- [📥 Descargas y recursos](#-descargas-y-recursos)
- [⚖️ Aviso legal y uso ético](#️-aviso-legal-y-uso-ético)

---

> Este proyecto documenta el hardware y firmware de código abierto EvilCrow-Keylogger, creado originalmente por **[Joel Serna (@JoelSernaMoreno) & Ernesto Sánchez (@ernesto_xload)](https://github.com/joelsernamoreno/EvilCrow-Keylogger)**.

> 🎥 Vídeo de montaje y flasheo — próximamente en el canal de YouTube.

## ¿Qué es el EvilCrow Keyboard ESP32-Pico?

Sus creadores lo llaman oficialmente EvilCrow-Keylogger: un keylogger físico — no un inyector de teclado tipo Rubber Ducky — que se coloca entre un teclado USB real y el ordenador. Por fuera es un adaptador USB-A macho/hembra del tamaño de un pendrive corto; por dentro lleva dos microcontroladores independientes que se reparten el trabajo: un ATmega32u4 (el mismo chip que monta un Arduino Leonardo) que actúa como host USB del teclado físico y como teclado HID nativo hacia el PC al mismo tiempo, y un módulo ESP32-PICO que añade WiFi para poder revisar el registro capturado desde el navegador, sin tener que recuperar el dispositivo físicamente.

El truco central está en el ATmega32u4: usando un controlador USB Host MAX3421E (a través de la librería USB_Host_Shield_2.0) lee cada informe HID que manda el teclado conectado a su puerto USB-A hembra, y en el mismo instante lo retransmite tal cual hacia el PC por su propio puerto USB nativo, emulando un teclado normal con la librería Keyboard. Para quien está tecleando, el keylogger es completamente transparente — el teclado responde exactamente igual que si estuviera enchufado directamente. Mientras tanto, cada pulsación se traduce a texto y se guarda en la tarjeta microSD (fichero logs.txt) y se reenvía por un puerto serie interno al ESP32-PICO, que la va acumulando en su propia memoria flash (SPIFFS) y la sirve a través de un punto de acceso WiFi propio con un panel web sencillo.

> **⚠️ Esto es un keylogger real — trátalo como lo que es**
>
> A diferencia de un BadUSB (que ejecuta scripts), este dispositivo intercepta y guarda literalmente todo lo que se teclea — contraseñas, mensajes privados, datos bancarios — de forma completamente invisible para quien lo usa. Conectarlo entre el teclado y el ordenador de otra persona sin su autorización explícita y por escrito es, como mínimo en España, un delito de descubrimiento y revelación de secretos (art. 197 del Código Penal), con penas de hasta 4 años de prisión, al margen de la normativa de protección de datos que también se vería comprometida. Los propios autores del proyecto lo dejan claro en su README: recomiendan usarlo para pruebas, aprendizaje y en auditorías de seguridad autorizadas — nunca contra equipos o personas sin su consentimiento. Este artículo documenta un proyecto de hardware público con fines educativos; el criterio de uso es siempre responsabilidad de quien lo monta y lo conecta.

## Qué se puede hacer con este aparato (resumen)

Todo el conjunto de funciones gira en torno a la interceptación silenciosa y su consulta remota — no tiene módulo de inyección de payloads como un BadUSB.

| Función | Qué hace |
|---|---|
| Interceptación transparente | El teclado conectado sigue funcionando con normalidad en el PC — el keylogger solo escucha y retransmite, no bloquea ni añade retardo perceptible |
| Registro en microSD | Cada pulsación se escribe en /logs.txt de la tarjeta, con apertura/cierre del fichero en cada tecla para no perder nada ante un corte de corriente |
| Registro accesible por WiFi | El ESP32-PICO expone un punto de acceso propio con un panel web para leer, y borrar, el registro capturado sin desmontar el dispositivo |
| Soporte multi-idioma de teclado | 11 distribuciones distintas (ES, EN, DE, FR, IT, PT, DA, FI, CZ, TR, BE), fijadas en tiempo de compilación |
| Reconfiguración de WiFi desde el panel | SSID y contraseña del punto de acceso configurables sin volver a flashear, persistentes en la memoria del ESP32 |
| Desbrickeo con sensor Hall | Un sensor magnético hace de "botón de reset" oculto — se activa acercando un imán, sin necesidad de un pulsador físico visible |

## Anatomía de la placa

Toda la electrónica vive en una única PCB de dos capas, diseñada y fabricada por April Brother, con conector USB-A macho en un extremo (va al PC) y USB-A hembra en el otro (aquí se conecta el teclado físico) — el propio cuerpo de los conectores sujeta la placa, sin carcasa adicional.

![Cara superior de la placa: USB-A macho (arriba, hacia el PC) y USB-A hembra con ranura microSD justo detrás (abajo, para el teclado)](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/board-front.jpg)

*Cara superior de la placa: USB-A macho (arriba, hacia el PC) y USB-A hembra con ranura microSD justo detrás (abajo, para el teclado)*

![Cara inferior: aquí viven el ATmega32u4, el controlador USB Host MAX3421E y el módulo ESP32-PICO-D4](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/board-back.png)

*Cara inferior: aquí viven el ATmega32u4, el controlador USB Host MAX3421E y el módulo ESP32-PICO-D4*

![Pines de programación expuestos en la placa oficial — a la izquierda las señales del puerto USB hembra (5V, FD-, FD+, GND) que alimentan el circuito USB Host; a la derecha los pines de programación del ESP32-PICO (VCC, GPIO2, GPIO0, TX, RX, RST, EN, GND) más el header P1 y las señales USB nativas del ATmega32u4 (REST, D+, D-)](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/pinout-placa.png)

*Pines de programación expuestos en la placa oficial — a la izquierda las señales del puerto USB hembra (5V, FD-, FD+, GND) que alimentan el circuito USB Host; a la derecha los pines de programación del ESP32-PICO (VCC, GPIO2, GPIO0, TX, RX, RST, EN, GND) más el header P1 y las señales USB nativas del ATmega32u4 (REST, D+, D-)*

| Pin | Pertenece a | Función |
|---|---|---|
| 5V / FD- / FD+ / GND | Puerto USB hembra (host) | Alimentación y datos D+/D- hacia el teclado físico conectado, gestionados por el MAX3421E |
| VCC / GND | ESP32-PICO | Alimentación del módulo WiFi |
| GPIO0 | ESP32-PICO | A GND fuerza el modo de arranque en bootloader — imprescindible para flashear, tanto en modo automático (jumper) como manual |
| GPIO2, EN | ESP32-PICO | Strapping pins estándar del ESP32 — EN es el reset del módulo |
| TX / RX | ESP32-PICO | UART hacia el ATmega32u4 — por aquí llega cada tecla ya traducida a texto (y por aquí se programa el ESP32 con un adaptador serie) |
| RST, D+, D- | ATmega32u4 (puerto USB nativo) | Reset y señales USB nativas del ATmega32u4, el mismo puerto que ve el PC como teclado HID |
| P1 (header 6 pines) | — | Header adicional sin documentar en el propio esquema serigrafiado; no es necesario para flashear ninguno de los dos chips |

## Cómo comprarlo (opción recomendada)

Es una PCB de doble microcontrolador con un controlador USB Host dedicado — replicarla desde cero no compensa frente a comprarla ya fabricada y con el firmware oficial preflasheado (todas las unidades salen de fábrica con EvilCrow-Keylogger ya instalado).

- 🛒 [Comprar EvilCrow-Keylogger en AliExpress](https://s.click.aliexpress.com/e/_EyZZ9YQ)

El fabricante (April Brother) también lo distribuye a través de otras tiendas, según desde dónde te convenga que te llegue el envío:

| Tienda | Envío desde | Enlace |
|---|---|---|
| Tindie | China | `tindie.com/products/aprbrother/evilcrow-keylogger` |
| SAPSAN Cybersec & Military | Polonia (UE) | `sapsan-sklep.pl/en/products/evilcrow-hardware-keylogger` |
| KSEC Worldwide | Reino Unido | `labs.ksec.co.uk/product/evilcrow-keylogger-wifi-keylogger-with-micro-sd-slot` |
| Tienda Espía | México | `tiendaespia.com.mx/producto/evil-crow-keylogger-wifi` |

![Dos unidades reales del EvilCrow-Keylogger — el tamaño real es apenas mayor que un pendrive corto](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/comparativa-dos-unidades.png)

*Dos unidades reales del EvilCrow-Keylogger — el tamaño real es apenas mayor que un pendrive corto*

## Opción casera (DIY): montarlo con componentes sueltos

April Brother no publica las gerbers de esta PCB en el repositorio (a diferencia de otros proyectos de este blog), así que no hay un "clon exacto" que fabricar. Lo que sí es completamente reproducible es la arquitectura: el firmware entero está pensado para un ATmega32u4 + un USB Host Shield (MAX3421E) + una tarjeta microSD + cualquier placa ESP32 — todo hardware genérico que se vende suelto para exactamente este propósito (la propia librería USB_Host_Shield_2.0 que usa el firmware es la que hace hablar a un Arduino con un USB Host Shield estándar).

| Componente | Función | Dónde conseguirlo | Notas |
|---|---|---|---|
| Arduino Leonardo / Pro Micro (ATmega32u4) | Microcontrolador principal — USB Host + teclado HID nativo simultáneos | Amazon, AliExpress, tiendas de electrónica | Tiene que ser ATmega32u4 (o 32u2/AT90USB con USB nativo) — un Uno/Nano con ATmega328 no vale, no tiene USB nativo |
| USB Host Shield 2.0 (basado en MAX3421E) | Controlador USB Host — permite al Arduino leer un teclado USB como si fuera un PC | AliExpress, Amazon — buscar "USB Host Shield MAX3421E" | Se apila directamente sobre un Leonardo; en un Pro Micro hace falta cablearlo a mano por SPI |
| Módulo lector microSD (SPI) | Almacenamiento del logs.txt | Cualquier tienda de electrónica/Arduino | El firmware usa `SD.begin(5)` — cablea su CS al pin 5, y MOSI/MISO/SCK al bus SPI por defecto del ATmega32u4 |
| Cualquier placa ESP32 (dev kit genérico o un ESP32-PICO-D4 suelto) | WiFi + panel web del registro | AliExpress, Amazon | No hace falta que sea específicamente el módulo PICO — cualquier ESP32 con UART libre sirve |
| Conector USB-A macho + USB-A hembra | Puerto hacia el PC y puerto hacia el teclado | Tiendas de electrónica | En la placa oficial estos dos conectores hacen también de soporte físico del dispositivo |

> **⚠️ Detalles que hay que respetar en el montaje DIY**
>
> 1) El puente entre el ATmega32u4 y el ESP32 es un UART simple a 38400 baudios (Serial1 en el ATmega, Serial en el ESP32) — conecta TX del uno a RX del otro y viceversa. 2) El ATmega32u4 trabaja a 5V lógicos y el ESP32 a 3.3V — la línea que va DESDE el Arduino HACIA el ESP32 (TX del Arduino → RX del ESP32) necesita un divisor de tensión o un level-shifter; la que va del ESP32 al Arduino no lo necesita, el ESP32 ya reconoce un HIGH de 3.3V sin problema en la mayoría de placas. La PCB oficial evita este problema alimentando ambos chips a 3.3V desde el diseño. 3) El pin CS de la SD (5) y el resto de asignaciones de pines están escritos literalmente en el código fuente (`ATMEGA32U4.ino`) — si cambias de placa, ajusta esos números antes de compilar.

## Modelo 3D del EvilCrow Keyboard ESP32-Pico (proyecto Blender)

Antes de comprarlo o de ponerte con el firmware, esta es la réplica 1:1 del dispositivo modelada en 3D — los dos conectores USB-A, la ranura microSD y la disposición de componentes reproducidos a escala. Es contenido opcional, pensado para verlo desde cualquier ángulo y hacerte una idea de las proporciones reales antes de decidirte, o simplemente por curiosidad. No hace falta para nada de la compra ni del flasheo en sí.

> **⚠️ Este modelo 3D corresponde a una revisión de hardware distinta**
>
> El renderizado muestra serigrafiados CH32V003 (microcontrolador RISC-V) y ESP8285, distintos del ATmega32u4 + ESP32-PICO documentados en el resto de este artículo a partir del repositorio EvilCrow-Keylogger. Probablemente corresponde a otra revisión o variante de la familia EvilCrow — el tamaño y la disposición general (dos USB-A, microSD) son representativos del dispositivo, pero no lo uses como referencia exacta de los chips que monta la unidad que vas a comprar.

![Renderizado del modelo en Blender — vista en perspectiva de ambas caras de la placa](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/render-blender-perspectiva.png)

*Renderizado del modelo en Blender — vista en perspectiva de ambas caras de la placa*

🧊 **Modelo 3D descargable:** [EvilCrow_Keyboard_Model.glb](https://d1se0.github.io/hardwarehacking/models/evilcrow-keyboard-esp32-pico/EvilCrow_Keyboard_Model.glb) — *Modelo 3D interactivo — arrastra para rotar, rueda del ratón o pellizco para hacer zoom*

> **ℹ️ Si no ves el visor**
>
> El visor 3D necesita un navegador con WebGL (cualquier navegador de escritorio o móvil moderno lo soporta). Si por lo que sea no carga, tienes el archivo .glb, el modelo OBJ y el proyecto Blender completo descargables al final de esta sección.

### Descarga el modelo 3D y el proyecto Blender

Tres formatos distintos según lo que necesites: el .glb ya optimizado para web (el mismo que usa el visor de arriba), el modelo en formato OBJ con sus texturas por si quieres abrirlo en otro software 3D, y el proyecto Blender original completo con materiales y escena tal cual se modeló.

- 🧊 [Modelo 3D optimizado para web (.glb)](https://d1se0.github.io/hardwarehacking/models/evilcrow-keyboard-esp32-pico/EvilCrow_Keyboard_Model.glb) — El mismo archivo que usa el visor de esta página — geometría comprimida (Draco) y texturas en WebP
- 📦 [Modelo OBJ + texturas (.zip)](https://github.com/D1se0/hardwarehacking/releases/download/3d-assets-v1/evilcrow-keyboard-esp32-pico-obj-model.zip) — evilcrow-keyboard-esp32-pico-obj-model.zip (93.5MB) — model.obj + model.mtl + texturas, sin optimizar, para usar en otro software 3D. Alojado en GitHub Releases (ver nota debajo)
- 📦 [Proyecto Blender (.zip)](https://github.com/D1se0/hardwarehacking/releases/download/3d-assets-v1/evilcrow-keyboard-esp32-pico-blender-project.zip) — evilcrow-keyboard-esp32-pico-blender-project.zip (160.7MB) — proyecto original con materiales y escena tal cual se modeló. Alojado en GitHub Releases (ver nota debajo)

> **ℹ️ Por qué estos enlaces van a GitHub Releases y no al propio sitio**
>
> Son archivos grandes (decenas de MB hasta un par de cientos) — alojarlos junto al resto del sitio hacía que el paquete publicado en GitHub Pages superara su límite de 1GB por despliegue. GitHub Releases no tiene ese problema (hasta 2GB por archivo, y no cuenta para el tamaño del despliegue de Pages), así que es donde viven estos dos. El resto de descargas de este artículo siguen sirviéndose desde el propio sitio con normalidad.

## Primer uso

Todas las unidades salen de fábrica con el firmware EvilCrow-Keylogger ya flasheado — no hace falta compilar nada para probarlo por primera vez.

1. **Conecta un teclado al puerto USB hembra del keylogger** — Ese es el "puerto host" — aquí va el teclado físico que quieres que siga funcionando con normalidad.
2. **Conecta el keylogger al ordenador por el puerto USB macho** — El PC lo reconocerá como un teclado HID normal — no aparece como unidad de almacenamiento ni como ningún otro dispositivo llamativo.
3. **Escribe algo con el teclado conectado** — Abre un editor de texto cualquiera y teclea una frase de prueba — debería aparecer con normalidad, sin retardo perceptible.
4. **Busca la red WiFi del keylogger** — SSID por defecto: "Evil Crow Keylogger". Contraseña por defecto: "123456789ECKeylogger".
5. **Abre el panel web** — Con el WiFi conectado, entra en http://192.168.4.1/ o en http://evilcrow-keylogger.local/ desde el navegador.

> **ℹ️ Si el nombre .local no resuelve (Linux)**
>
> Usa directamente http://192.168.4.1/. Si prefieres arreglar el mDNS: comprueba que avahi-daemon está instalado y en marcha (`sudo systemctl status avahi-daemon`); si no lo está, instálalo con tu gestor de paquetes (apt, dnf, pacman...) y arráncalo con `sudo systemctl start avahi-daemon && sudo systemctl enable avahi-daemon`.

## Panel web: Home, Log Viewer y Config

El ESP32 sirve tres páginas, todas embebidas como texto plano en el propio firmware (no hace falta ninguna tarjeta SD para el panel web, solo para el registro duplicado en microSD).

![Home — estado de conexión, versión de firmware, uptime, temperatura de la CPU, frecuencias de los dos núcleos y memoria libre (SPIFFS y RAM)](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/webui-home.png)

*Home — estado de conexión, versión de firmware, uptime, temperatura de la CPU, frecuencias de los dos núcleos y memoria libre (SPIFFS y RAM)*

![Log Viewer — el registro de teclas capturado hasta el momento, con botón para borrarlo](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/webui-logviewer.png)

*Log Viewer — el registro de teclas capturado hasta el momento, con botón para borrarlo*

![Config — cambiar el SSID/contraseña del WiFi, borrar esa configuración, limpiar caché de CSS/JS o reiniciar el dispositivo](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/webui-config.png)

*Config — cambiar el SSID/contraseña del WiFi, borrar esa configuración, limpiar caché de CSS/JS o reiniciar el dispositivo*

| Ruta | Qué hace |
|---|---|
| `/` | Página Home |
| `/viewlog` | Página Log Viewer |
| `/logs` | Devuelve el contenido de logs.txt en crudo (la que consume la página anterior) |
| `/delete` | Borra logs.txt |
| `/config` | Página de configuración de WiFi |
| `/updatewifi` | POST con ssid/password — guarda la nueva configuración en SPIFFS y reinicia el dispositivo |
| `/deletewificonfig` | Borra la configuración de WiFi guardada, vuelve a los valores por defecto |
| `/stats` | JSON con uptime, frecuencias de CPU, temperatura, memoria SPIFFS y RAM libres |
| `/reboot` | Reinicia el ESP32 |
| `/connectioncheck` | Ping simple usado por el panel para el indicador de estado online/offline |
| `/javascript.js`, `/style.css` | JS y CSS del panel, servidos también desde el propio firmware |

## Registro en microSD

Además del registro que sirve el ESP32 por WiFi (guardado en su memoria flash interna, SPIFFS), el ATmega32u4 escribe una copia independiente en la tarjeta microSD, en un fichero llamado `logs.txt`. Son dos copias separadas del mismo dato: si el ESP32 se queda sin memoria SPIFFS o se borra el registro desde el panel web, la copia en la microSD sigue intacta — hay que sacar la tarjeta físicamente para leerla en un ordenador.

## Firmware: arquitectura y por qué está programado así

La razón de que este proyecto lleve dos microcontroladores en vez de uno es sencilla: ningún ESP32 tiene modo USB Host nativo asequible para leer un teclado USB externo mientras a la vez habla WiFi, y el ATmega32u4 no tiene WiFi. La solución es repartir el trabajo: el ATmega32u4 (con el MAX3421E como coprocesador USB Host) hace la parte que tiene que ser en tiempo real — leer el teclado e imitarlo hacia el PC sin que se note ningún retardo — y el ESP32-PICO hace la parte que puede permitirse ser "lenta": acumular el registro y servirlo por WiFi cuando alguien lo pida.

```text
  [Teclado USB físico]
          │  informes HID estándar
          ▼
  ┌────────────────────────────┐
  │  MAX3421E (USB Host)        │  ← el ATmega32u4 hace de "host" USB
  │  vía USB_Host_Shield_2.0    │     para poder leer el teclado
  └──────────────┬───────────────┘
                 │ HidKeyboard.SetReportParser(&Prs)
                 ▼
  ┌──────────────────────────────────────────────┐
  │  ATmega32u4 — clase KbdRptParser               │
  │ ────────────────────────────────────────────── │
  │  OnControlKeysChanged()  → estado modificadores │
  │  OnKeyDown()  → Keyboard.rawpress()  ───────────┼──► [PC] por USB nativo
  │                                                  │     (teclado HID emulado,
  │  OnKeyUp()    → SetModifiersArd()               │      "pasa" sin que se note)
  │               → busca en _asciimap[] (PROGMEM)  │
  │               → SDlog.write()  ─────────────────┼──► [MicroSD] logs.txt
  │               → Serial1.write()  ───────────────┼──┐
  └────────────────────────────────────────────────┘  │
                                                        │ UART, 38400 baudios
                                                        ▼
                                    ┌───────────────────────────────────┐
                                    │  ESP32-PICO — loop()                │
                                    │  Serial.available() → logs.write()  │
                                    │  (SPIFFS: /logs.txt)                │
                                    └──────────────────┬───────────────────┘
                                                         │
                                       WiFi AP "Evil Crow Keylogger"
                                       WebServer :80  (/, /viewlog, /config...)
                                                         ▼
                                          [Navegador de quien recupera el registro]
```

### El intérprete de teclado (KbdRptParser) — por qué registra en OnKeyUp y no en OnKeyDown

La librería USB_Host_Shield_2.0 llama a `OnKeyDown()` en cuanto detecta una tecla pulsada y a `OnKeyUp()` cuando se suelta. El firmware usa `OnKeyDown()` únicamente para retransmitir la pulsación al PC (`Keyboard.rawpress()`, con la máxima prioridad porque ahí sí importa la latencia) y deja todo el trabajo de traducir y guardar la tecla para `OnKeyUp()`. La razón es de orden: los modificadores (Shift, AltGr...) se actualizan en `OnControlKeysChanged()`, que puede dispararse en cualquier momento respecto a la tecla principal; esperar a que la tecla se suelte garantiza que `SetModifiersArd()` ya ha visto el estado final de los modificadores antes de mirar en la tabla `_asciimap[]` qué carácter ASCII corresponde a esa combinación exacta de tecla + modificador. Registrar en el momento de bajar la tecla podría capturar un estado de Shift a medio actualizar y guardar el carácter equivocado.

La búsqueda en `_asciimap[]` es un barrido lineal de las 256 posiciones de la tabla (definida en la librería Keyboard incluida en el repositorio) comparando byte a byte hasta encontrar el que coincide con `key | modifiersard` — nada sofisticado, pero de sobra para un microcontrolador de 8 bits sin apenas otra carga de trabajo entre pulsación y pulsación. Si una tecla no tiene equivalente ASCII directo (flechas, F1-F12, Inicio, Supr...), cae al `switch` de `KeysChar()`, que devuelve una etiqueta de texto como `[F5]` o `[DELETE]` para que quede constancia en el registro sin intentar forzarla a un carácter que no existe.

El fichero de la microSD se abre y se cierra en cada pulsación (`SD.open(...)` al principio de `OnKeyUp()`, `SDlog.close()` al final) en vez de mantenerlo abierto todo el tiempo. Es más lento y desgasta algo más la tarjeta, pero significa que si el dispositivo se desenchufa en mitad de una sesión de tecleo, el registro solo pierde como mucho la última pulsación en curso — nunca deja el fichero corrupto o a medio escribir por un cierre limpio pendiente que nunca llegó a ejecutarse.

### Por qué el layout de teclado se fija en tiempo de compilación

La tabla `_asciimap[]` no es una sola tabla universal — la librería Keyboard incluida trae un fichero de cabecera distinto por cada idioma (`en_us.h`, `es_es.h`, `de_de.h`...), y cuál de ellos se usa se decide con una macro `#define` en `Keyboard.cpp` que se resuelve en tiempo de compilación, no en tiempo de ejecución. Es una limitación real y consciente de diseño: no hay memoria de sobra en un ATmega32u4 para tener las 11 tablas cargadas a la vez ni for para decidir en caliente cuál usar sin complicar mucho el firmware — el compromiso es que cambiar de idioma exige volver a flashear el ATmega32u4 con la macro correcta, no un simple ajuste desde el panel web (que solo controla el WiFi, gestionado por el otro chip).

### El puente ESP32 ↔ ATmega32u4: Serial1 y Serial no son la misma cosa

Es fácil confundirse leyendo los dos ficheros .ino a la vez porque ambos usan objetos que se llaman de forma parecida pero no son el mismo puerto. En `ATMEGA32U4.ino`, `Serial` es el puerto USB nativo (el que usa el propio IDE de Arduino para depurar) y `Serial1` es el UART físico por hardware — es este segundo el que sale por los pines TX/RX hacia el ESP32. En `ESP32.ino`, en cambio, el código simplemente escribe `Serial` a secas (`if(Serial.available()) logs.write(Serial.read());`) porque en un ESP32 el UART0 por defecto ya se llama `Serial` sin más. Son dos convenios de nombres distintos de cada núcleo de Arduino conectados literalmente por el mismo cable físico — el `Serial1.write()` del ATmega32u4 es lo que el `Serial.available()` del ESP32 recibe.

## Cómo compilar y flashear el firmware manualmente (Arduino IDE)

El dispositivo lleva dos firmwares completamente independientes que hay que subir por separado: uno para el ATmega32u4 y otro para el ESP32-PICO. El repositorio también ofrece dos vías de instalación automática (PlatformIO con un script, o un programador dedicado "ESP Flasher" de April Brother) — las explico al final en un desplegable — pero aquí va la vía manual completa, la más lenta pero la que no depende de ninguna herramienta de terceros más allá del propio IDE de Arduino.

### Preparación común: instala el IDE y las librerías

1. **Instala el IDE de Arduino** — Descárgalo desde arduino.cc/en/software si no lo tienes ya.
2. **Añade el gestor de placas de Espressif** — Archivo → Preferencias → "Gestor de URLs Adicionales de Tarjetas", pega esta URL:

   ```
   https://dl.espressif.com/dl/package_esp32_index.json
   ```

3. **Instala el core ESP32** — Herramientas → Placa → Gestor de tarjetas, busca "esp32" (by Espressif Systems) e instala la versión 1.0.3 — es la que el propio README del proyecto indica como probada.
4. **Descarga o clona el repositorio** — Desde github.com/joelsernamoreno/EvilCrow-Keylogger, botón "Code" → "Download ZIP", o clónalo con git.
5. **Copia las librerías incluidas a tu carpeta de librerías de Arduino** — El repositorio trae dentro de libraries/ una versión modificada de Keyboard y la librería completa USB_Host_Shield_2.0 — cópialas tal cual a tu carpeta Arduino/libraries. La versión de Keyboard incluida es imprescindible: la de fábrica del IDE no sirve, EvilCrow-Keylogger necesita los métodos rawpress/rawrelease que solo trae esta versión modificada.

### Paso A — Sube el firmware al ATmega32u4

Este es el chip más sencillo de flashear: se programa directamente por el mismo puerto USB con el que el dispositivo se conecta normalmente al PC.

![Detalle de la placa — el pequeño chip central es el controlador USB Host MAX3421E, entre el conector USB macho y la ranura microSD](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/board-macro-pines.jpg)

*Detalle de la placa — el pequeño chip central es el controlador USB Host MAX3421E, entre el conector USB macho y la ranura microSD*

1. **Conecta el EvilCrow-Keylogger al PC por su puerto USB** — El mismo puerto que normalmente iría hacia el ordenador de la víctima — aquí lo usas simplemente para programarlo.
2. **Abre el sketch ATMEGA32U4.ino** — Está en code/ATMEGA32U4/ATMEGA32U4.ino dentro del repositorio descargado.
3. **Selecciona la placa correcta** — Herramientas → Placa → "Arduino Leonardo" (el propio README del proyecto indica literalmente "Arduino Lilypad USB", pero el bootloader y el chip son compatibles con el perfil estándar de Leonardo si esa placa concreta no aparece en tu instalación).
4. **Selecciona el puerto y sube el código** — Herramientas → Puerto → el que ha aparecido al conectar el dispositivo. Pulsa Subir.

### Paso B — Sube el firmware al ESP32-PICO (flasheo manual con un Arduino externo)

El ESP32-PICO no tiene un puerto USB propio accesible una vez montado en la placa — solo expone las señales de programación por los pines de la imagen de pinout de más arriba (VCC, GPIO0, TX, RX, GND). Para hablar con esos pines desde el ordenador hace falta un adaptador serie; en vez de comprar uno, el método manual usa un Arduino normal (por ejemplo un Uno) como puente USB-serie, aprovechando que su propio chip USB-serie sigue funcionando aunque su microcontrolador principal esté desactivado.

![Montaje real: un Arduino UNO sobre una protoboard, cableado al EvilCrow-Keylogger para flashear el ESP32-PICO manualmente](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/flasheo-manual-arduino.jpg)

*Montaje real: un Arduino UNO sobre una protoboard, cableado al EvilCrow-Keylogger para flashear el ESP32-PICO manualmente*

| Arduino | Keylogger (pines ESP32) |
|---|---|
| VCC | VCC |
| GND | GND |
| GPIO0 | GND |
| TX | TX |
| RX | RX |

![La misma tabla de conexiones tal como la publica el repositorio oficial — incluye además el puente RST→GND en el propio Arduino](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/tabla-pines-arduino.png)

*La misma tabla de conexiones tal como la publica el repositorio oficial — incluye además el puente RST→GND en el propio Arduino*

1. **Desactiva el microcontrolador del Arduino puente** — Puentea el pin RST del Arduino a GND (en el propio Arduino, no en el keylogger). Esto mantiene su ATmega en reset permanente, así que su chip USB-serie queda actuando como un adaptador USB-TTL puro, sin que el propio Arduino interfiera en la comunicación.
2. **Cablea el Arduino al keylogger según la tabla de arriba** — VCC-VCC, GND-GND, TX-TX, RX-RX, y GPIO0 del keylogger a GND — este último puente es el que fuerza al ESP32-PICO a arrancar en modo bootloader en vez de ejecutar el firmware normal.
3. **Conecta el Arduino al PC por USB** — Es el propio Arduino el que aparece como puerto serie en el sistema, no el keylogger.
4. **Abre ESP32.ino en el Arduino IDE** — Está en code/ESP32/ESP32.ino. Selecciona Herramientas → Placa → "ESP32 Dev Module", Flash Size → "4MB (32Mb)", CPU Frequency → "80MHz".
5. **Selecciona el puerto del Arduino puente y sube el código** — Selecciona el puerto serie que corresponde al Arduino (no habrá ningún puerto nuevo del keylogger, es el Arduino quien hace de pasarela). Pulsa Subir.
6. **Quita el puente GPIO0-GND y reinicia** — Con el flasheo terminado, retira el cable que iba de GPIO0 a GND y desconecta/reconecta el keylogger para que arranque el firmware recién grabado en modo normal.

> **⚠️ Errores típicos de este flasheo**
>
> Si la subida falla con un timeout de sincronización, casi siempre es el puente GPIO0-GND que falta o está mal hecho — sin él, el ESP32 arranca el firmware normal en vez de esperar datos por el bootloader. Si sube pero el dispositivo no vuelve a responder, revisa que hayas quitado ese mismo puente antes de reiniciar — dejarlo puesto mantiene el ESP32 permanentemente en modo bootloader.

### Vías alternativas de flasheo: automática por PlatformIO o con un ESP Flasher dedicado

*más rápidas, requieren herramientas extra*

El repositorio oficial ofrece dos atajos si no te apetece cablear un Arduino puente cada vez.

#### Automática con PlatformIO

Usa keylogger-pio, una migración no oficial de este mismo proyecto a PlatformIO, con un script que flashea los dos chips de una sola pasada. Necesitas puentear GPIO0 a GND en el ESP32-PICO igual que en el método manual (por eso hace falta el mismo tipo de acceso a esos pines):

![Puente GPIO0-GND en la propia placa, necesario para el modo automático de PlatformIO](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/jumper-gpio0-gnd.jpg)

*Puente GPIO0-GND en la propia placa, necesario para el modo automático de PlatformIO*

```bash
# Instala Platformio Core: https://docs.platformio.org/en/latest/core/index.html
git clone https://github.com/volca/keylogger-pio.git
git clone https://github.com/joelsernamoreno/EvilCrow-Keylogger.git
# ambas carpetas al mismo nivel
cd keylogger-pio
./flash.sh      # o flash.bat en Windows
```

Nota del propio autor: si necesitas repetir el flasheo, desconecta y vuelve a conectar el keylogger primero — el script no puede resetear el ESP32-PICO a modo programación por software.

#### Automática con un ESP Flasher dedicado

April Brother vende por separado un adaptador "ESP Flasher" pensado justo para esto — evita tener que cablear nada a mano. Se conecta al keylogger con el cableado de la imagen y luego se sigue el mismo procedimiento de keylogger-pio de arriba.

![EvilCrow-Keylogger conectado a un ESP Flasher dedicado, listo para el flasheo automático](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/flasheo-esp-flasher.jpg)

*EvilCrow-Keylogger conectado a un ESP Flasher dedicado, listo para el flasheo automático*

## Cambiar el layout de teclado (ES, DE, FR...)

Por defecto el firmware usa el layout en_us. Para capturar correctamente un teclado con otra distribución, hay que decírselo al ATmega32u4 antes de compilar.

- `kbd_be_be` — belga
- `kbd_cz_cz` — checo
- `kbd_da_dk` — danés
- `kbd_de_de` — alemán
- `kbd_en_us` — inglés (EE. UU., por defecto)
- `kbd_es_es` — español
- `kbd_fi_fi` — finlandés
- `kbd_fr_fr` — francés
- `kbd_it_it` — italiano
- `kbd_pt_pt` — portugués
- `kbd_tr_tr` — turco

1. **Abre Keyboard/src/Keyboard.cpp con un editor de texto** — Dentro de la carpeta de librerías donde copiaste la Keyboard modificada.
2. **Cambia la macro del layout** — Sustituye #define kbd_en_us por el layout que necesites, por ejemplo #define kbd_es_es.
3. **Guarda y vuelve a subir el firmware del ATmega32u4** — Repite el Paso A de la sección de flasheo — solo hace falta recompilar y resubir el firmware del ATmega32u4, el ESP32 no se ve afectado por este cambio.

## Desbrickeo con el sensor Hall

El ATmega32u4 no tiene un botón de reset físico visible en la placa — en su lugar usa un sensor Hall (magnético) escondido bajo la serigrafía, en la esquina inferior izquierda de la cara donde vive el propio chip. Si el dispositivo deja de responder, se puede forzar el modo bootloader acercando un imán a esa zona dos veces seguidas, imitando una doble pulsación de reset.

![Ubicación exacta del sensor Hall en la PCB — ahí es donde hay que acercar el imán](https://d1se0.github.io/hardwarehacking/images/evilcrow-keyboard-esp32-pico/hall-sensor.png)

*Ubicación exacta del sensor Hall en la PCB — ahí es donde hay que acercar el imán*

1. **Abre el sketch ATMEGA32U4.ino en el Arduino IDE** — Déjalo listo para subir, sin pulsar Subir todavía.
2. **Conecta el keylogger al PC por USB** — El puerto solo será visible como bootloader durante una ventana muy corta.
3. **Activa el bootloader con un imán: acércalo-aléjalo-acércalo-aléjalo, rápido** — Dos pasadas seguidas del imán sobre la zona marcada simulan una doble pulsación de reset. Tienes unos 8 segundos de margen para seleccionar el puerto correcto en Herramientas → Puerto (aparecerá como puerto de bootloader) antes de que se cierre la ventana.
4. **Pulsa Subir en cuanto selecciones el puerto de bootloader** — Si se cierra la ventana de 8 segundos sin subir, repite el paso del imán.

## Solución de problemas

| Síntoma | Causa probable / solución |
|---|---|
| El teclado conectado no escribe nada en el PC | Revisa que el ATmega32u4 tenga el firmware EvilCrow-Keylogger flasheado y que el teclado esté en el puerto USB hembra (host), no en el macho |
| No aparece la red WiFi "Evil Crow Keylogger" | El ESP32-PICO no tiene firmware, o falló el flasheo — repite el Paso B comprobando el puente GPIO0-GND |
| evilcrow-keylogger.local no resuelve | Instala/arranca avahi-daemon si estás en Linux, o usa directamente http://192.168.4.1/ |
| La subida del ESP32 falla con timeout de sincronización | Falta el puente GPIO0-GND, o el puente RST-GND del Arduino puente no está bien hecho |
| El dispositivo dejó de responder tras un flasheo | Comprueba que quitaste el puente GPIO0-GND antes de reiniciar — si se queda puesto, el ESP32 arranca siempre en modo bootloader |
| Letras o símbolos incorrectos en el registro | El layout de teclado compilado no coincide con el teclado físico conectado — recompila el ATmega32u4 con el #define correcto en Keyboard.cpp |
| El dispositivo no responde a nada, ni el WiFi ni el paso-through | Usa el desbrickeo por sensor Hall (imán) para forzar el bootloader del ATmega32u4 y volver a flashear |

Todo el código fuente y las librerías modificadas viven en el repositorio oficial — este artículo no redistribuye el firmware, compílalo siempre desde la fuente original.

---

## 📥 Descargas y recursos

**Repositorio y código fuente**

- 💻 [Repositorio oficial en GitHub (código fuente completo)](https://github.com/joelsernamoreno/EvilCrow-Keylogger)

**Comprar el dispositivo**

- 🛒 [Comprar EvilCrow-Keylogger en AliExpress](https://s.click.aliexpress.com/e/_EyZZ9YQ) (opción recomendada)
- 🛒 Tindie (envío desde China) — `tindie.com/products/aprbrother/evilcrow-keylogger`
- 🛒 SAPSAN Cybersec & Military (envío desde Polonia, UE) — `sapsan-sklep.pl/en/products/evilcrow-hardware-keylogger`
- 🛒 KSEC Worldwide (envío desde Reino Unido) — `labs.ksec.co.uk/product/evilcrow-keylogger-wifi-keylogger-with-micro-sd-slot`
- 🛒 Tienda Espía (envío desde México) — `tiendaespia.com.mx/producto/evil-crow-keylogger-wifi`

**Modelo 3D (proyecto Blender)**

- 🧊 [Modelo 3D optimizado para web (.glb)](https://d1se0.github.io/hardwarehacking/models/evilcrow-keyboard-esp32-pico/EvilCrow_Keyboard_Model.glb) — geometría comprimida (Draco) y texturas en WebP
- 📦 [Modelo OBJ + texturas (.zip, 93.5MB)](https://github.com/D1se0/hardwarehacking/releases/download/3d-assets-v1/evilcrow-keyboard-esp32-pico-obj-model.zip) — model.obj + model.mtl + texturas sin optimizar, alojado en GitHub Releases
- 📦 [Proyecto Blender (.zip, 160.7MB)](https://github.com/D1se0/hardwarehacking/releases/download/3d-assets-v1/evilcrow-keyboard-esp32-pico-blender-project.zip) — proyecto original con materiales y escena, alojado en GitHub Releases

---

**Créditos**

Idea, desarrollo e implementación de EvilCrow-Keylogger: **Joel Serna (@JoelSernaMoreno)** y **Ernesto Sánchez (@ernesto_xload)**. Colaboradores: **Ignacio Díaz (@Nacon_96)** y **Forensic&Security (@ForensicSec)**. Diseño de PCB, fabricación y distribución: **[April Brother](https://github.com/joelsernamoreno/EvilCrow-Keylogger)**.

## ⚖️ Aviso legal y uso ético

> **🛡️ Este es un dispositivo real de registro de teclado oculto (keylogger de hardware). Léelo antes de montarlo, comprarlo o usarlo.**

El EvilCrow-Keylogger no es un juguete ni una simple curiosidad de hardware: intercepta y almacena de forma invisible **todo** lo que se teclea en el equipo donde se conecta — contraseñas, mensajes privados, datos bancarios, credenciales corporativas — sin que la persona que escribe tenga ninguna manera de notarlo a simple vista. A diferencia de un BadUSB, que ejecuta un script puntual, aquí la captura es continua y total mientras el dispositivo permanece conectado.

**Este documento es contenido educativo sobre un proyecto de hardware abierto.** El uso legítimo de este dispositivo se limita a:

- **Equipos propios**, para aprendizaje, pruebas personales o investigación.
- **Entornos de laboratorio controlados**, aislados de terceros.
- **Auditorías de seguridad autorizadas**, con **autorización explícita y por escrito** del propietario del equipo y, cuando aplique, de la organización responsable del sistema auditado.

**Conectarlo a un teclado o equipo de un tercero sin su consentimiento explícito es ilegal en la práctica totalidad de jurisdicciones.** En España, por ejemplo, constituye como mínimo un delito de descubrimiento y revelación de secretos (art. 197 del Código Penal), con penas de hasta 4 años de prisión, además de las infracciones de normativa de protección de datos que conllevaría la captura no consentida de información personal. Los propios autores del proyecto original lo advierten en su repositorio: el dispositivo está pensado para pruebas, aprendizaje y auditorías de seguridad autorizadas — nunca para capturar pulsaciones de personas o equipos sin su consentimiento.

Quien monta, compra o conecta este dispositivo es el único responsable del uso que le dé. Ni este artículo ni sus autores originales se hacen responsables de un uso indebido, no autorizado o contrario a la legislación vigente en tu país.
