---
icon: usb-drive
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

# EvilDuck

*Emulador de teclado (BadUSB) con panel de control por WiFi.*

Réplica de un USB Rubber Ducky sobre ESP32-S3, con panel web WiFi para lanzar scripts de teclado sin tocar el dispositivo. Guía completa: soldadura, firmware y flasheo.

`ESP32-S3-WROOM-1U-N16` · `Hardware` · `Seguridad` · [Repositorio en GitHub](https://github.com/cifertech/evilduck)

> 🛡️ Este proyecto está basado en el diseño de hardware abierto EvilDuck S3, creado originalmente por [CiferTech](https://github.com/cifertech/EvilDuck/tree/main).

> 🎥 **Vídeo del montaje completo** — próximamente en el canal de YouTube.

## Índice

- [¿Qué es EvilDuck S3?](#qué-es-evilduck-s3)
- [Materiales necesarios (BOM)](#materiales-necesarios-bom)
- [Herramientas e instrumental](#herramientas-e-instrumental)
- [Esquemático y PCB](#esquemático-y-pcb)
- [Montaje y soldadura, paso a paso](#montaje-y-soldadura-paso-a-paso)
- [Modelo 3D del USB (proyecto Blender)](#modelo-3d-del-usb-proyecto-blender)
- [Desglose de componentes sobre el modelo 3D](#desglose-de-componentes-sobre-el-modelo-3d)
- [Vídeo corto del proyecto en Blender](#vídeo-corto-del-proyecto-en-blender)
- [Descarga el proyecto Blender y el modelo 3D](#descarga-el-proyecto-blender-y-el-modelo-3d)
- [Qué hace el firmware](#qué-hace-el-firmware)
- [Instalación automática — un clic desde el navegador](#instalación-automática-un-clic-desde-el-navegador)
- [Instalación manual — Arduino IDE, paso a paso (opcional)](#instalación-manual-arduino-ide-paso-a-paso-opcional)
- [Solución de problemas](#solución-de-problemas)
- [📥 Descargas y recursos](#descargas-y-recursos)
- [⚖️ Aviso legal y uso ético](#aviso-legal-y-uso-ético)

## ¿Qué es EvilDuck S3?

EvilDuck S3 es un dispositivo tipo USB Rubber Ducky construido sobre un ESP32-S3: por fuera parece un pendrive normal, pero por dentro es un emulador de teclado (HID) capaz de "escribir" scripts de teclado a máxima velocidad en cuanto se conecta a un ordenador. A diferencia de un Rubber Ducky clásico, este lleva WiFi: crea su propio punto de acceso y sirve un panel web (http://192.168.4.1) desde el que se eligen y lanzan los scripts sin tocar el propio dispositivo, además de soporte para tarjeta microSD, LED RGB de estado y dos botones físicos.

> ⚠️ **Uso ético y legal**
>
> Este proyecto es una herramienta de pruebas de seguridad y concienciación. Úsalo únicamente en equipos propios o con autorización explícita por escrito. El uso no autorizado de dispositivos de inyección de teclado sobre equipos de terceros puede ser constitutivo de delito.

## Materiales necesarios (BOM)

Esta es la lista de componentes de la PCB, extraída directamente del esquemático. La mayoría son SMD de tamaño 0805, pensados para soldar con soldador de punta fina o estación de aire caliente.

| Referencia | Componente | Descripción | Cantidad |
|---|---|---|---|
| B1, B2 | Pulsador SMD 4 pines | Botón táctil | 2 |
| C1, C2, C3 | Condensador 100nF | SMD 0805 | 3 |
| C4, C5 | Condensador 10µF | SMD 0805 | 2 |
| D1 | WS2812B-2020 | LED RGB direccionable SMD | 1 |
| IC1 | LM1117 (3.3V) | Regulador LDO SOT-223 | 1 |
| P1 | Conector USB-A | Ángulo recto, macho | 1 |
| R1, R2, R3 | Resistencia 1kΩ | SMD 0805 | 3 |
| R4, R5, R6, R7 | Resistencia 10kΩ | SMD 0805 | 4 |
| R8, R11 | Resistencia 4.7kΩ | SMD 0805 | 2 |
| R10 | Resistencia 330Ω | SMD 0805 | 1 |
| RX, TX | LED | SMD 0603, indicador serie | 2 |
| U1 | Zócalo microSD | SPI mode | 1 |
| U2 | ESP32-S3-WROOM-1U-N16 | Módulo WiFi/BLE, antena externa (U.FL) | 1 |

Tienes la lista completa descargable en formato .xls al final de esta página, además del esquemático y las gerbers de la PCB para fabricarla en JLCPCB, PCBWay o el fabricante que prefieras.

## Herramientas e instrumental

- Estación de soldadura con punta fina (o soldador de precisión de al menos 60W con punta cónica pequeña)
- Estación de aire caliente (muy recomendable para el módulo ESP32-S3-WROOM y el LM1117)
- Estaño con núcleo de flux, 0.5–0.6mm
- Flux líquido o en gel adicional para SMD
- Pinzas antiestáticas de precisión
- Multímetro (para comprobar continuidad y detectar puentes de estaño)
- Alcohol isopropílico (90%+) y brocha pequeña para limpiar restos de flux
- Lupa o microscopio USB (los footprints 0805/0603 son pequeños)
- Malla desoldadora, por si hay que corregir algún puente
- PCB fabricada a partir de las gerbers, más los componentes de la BOM

## Esquemático y PCB

El diseño completo: a la izquierda el ESP32-S3-WROOM con sus pull-ups y botones de RESET/GPIO0, el lector de microSD en modo SPI, el regulador LM1117 a 3.3V, el LED RGB WS2812B y el conector USB-A que hace de "cuerpo" del pendrive.

![Esquemático eléctrico completo de EvilDuck S3](https://d1se0.github.io/hardwarehacking/images/evilduck/schematic.jpg)

*Esquemático eléctrico completo de EvilDuck S3*

![Diseño de la PCB (silkscreen con el pato característico del proyecto)](https://d1se0.github.io/hardwarehacking/images/evilduck/pcb.jpg)

*Diseño de la PCB (silkscreen con el pato característico del proyecto)*

## Montaje y soldadura, paso a paso

El orden que mejor funciona en la práctica es soldar primero los componentes más bajos y menos sensibles al calor, dejando el módulo ESP32-S3 y el conector USB para el final, ya que son los más voluminosos y los que más tapan el acceso a las pistas cercanas.

1. **Prepara la PCB y fija el conector USB**
   Sujeta la PCB en un tercera mano o mordaza (como en la imagen). Alinea el conector USB-A de ángulo recto en el extremo de la placa y suelda primero dos pines opuestos para fijarlo antes de soldar el resto — así evitas que quede torcido.

   ![Prepara la PCB y fija el conector USB](https://d1se0.github.io/hardwarehacking/images/evilduck/progreso-1.jpg)

   *Prepara la PCB y fija el conector USB*

2. **Comprueba continuidad con el multímetro**
   Antes de seguir soldando componentes, usa el multímetro en modo continuidad para verificar que el USB no tiene ningún puente de estaño entre pines contiguos (D+, D-, VCC, GND).

   ![Comprueba continuidad con el multímetro](https://d1se0.github.io/hardwarehacking/images/evilduck/progreso-2.jpg)

   *Comprueba continuidad con el multímetro*

3. **Suelda resistencias, condensadores y LEDs SMD**
   Con flux y la punta fina, suelda las resistencias (R1-R11), condensadores (C1-C5), el LED RGB WS2812B y los LEDs indicadores RX/TX. Al ser SMD 0805/0603, aplica primero un punto de estaño en un pad, coloca el componente con las pinzas y fija el segundo extremo.

   ![Suelda resistencias, condensadores y LEDs SMD](https://d1se0.github.io/hardwarehacking/images/evilduck/progreso-3.jpg)

   *Suelda resistencias, condensadores y LEDs SMD*

4. **Suelda el regulador LM1117 y el zócalo de microSD**
   El LM1117 (SOT-223) se beneficia de aire caliente para evitar puentes en sus 4 pines juntos. El zócalo de microSD tiene pines más grandes y es más tolerante a soldador convencional.

   ![Suelda el regulador LM1117 y el zócalo de microSD](https://d1se0.github.io/hardwarehacking/images/evilduck/progreso-4.jpg)

   *Suelda el regulador LM1117 y el zócalo de microSD*

5. **Suelda los dos pulsadores (RESET y GPIO0/BOOT)**
   Los pulsadores SMD de 4 pines van sobre sus footprints correspondientes. Verifica que queden bien asentados y a ras de la PCB antes de fijarlos del todo — si quedan torcidos, luego cuesta pulsarlos limpiamente por el USB.

   ![Suelda los dos pulsadores (RESET y GPIO0/BOOT)](https://d1se0.github.io/hardwarehacking/images/evilduck/progreso-5.jpg)

   *Suelda los dos pulsadores (RESET y GPIO0/BOOT)*

6. **Suelda el módulo ESP32-S3-WROOM-1U y limpia con alcohol**
   Deja el módulo WiFi para el final: es el componente más grande y el que más pines tiene pegados entre sí. Usa aire caliente con cuidado de no recalentar los componentes vecinos ya soldados. Termina limpiando toda la placa con alcohol isopropílico y una brocha para retirar los restos de flux.

   ![Suelda el módulo ESP32-S3-WROOM-1U y limpia con alcohol](https://d1se0.github.io/hardwarehacking/images/evilduck/progreso-6.jpg)

   *Suelda el módulo ESP32-S3-WROOM-1U y limpia con alcohol*

**Galería del montaje terminado:**

![EvilDuck S3 terminada, junto a otra unidad más antigua — lista para usar](https://d1se0.github.io/hardwarehacking/images/evilduck/terminado-presentacion.jpg)

*EvilDuck S3 terminada, junto a otra unidad más antigua — lista para usar*

![Vista frontal: el pato característico del proyecto en el silkscreen](https://d1se0.github.io/hardwarehacking/images/evilduck/terminado-frontal.jpg)

*Vista frontal: el pato característico del proyecto en el silkscreen*

![Vista trasera: módulo ESP32-S3-WROOM-1U y zócalo microSD](https://d1se0.github.io/hardwarehacking/images/evilduck/terminado-trasera.jpg)

*Vista trasera: módulo ESP32-S3-WROOM-1U y zócalo microSD*

## Modelo 3D del USB (proyecto Blender)

Antes de fabricar la PCB o de ponerte a soldar, este es el réplica 1:1 de la EvilDuck S3 modelada en Blender — el mismo pato del silkscreen, el conector USB-A, los botones y hasta la etiqueta "Raspberry Pi Pico" reproducidos en 3D. Es contenido opcional, pensado para verla desde cualquier ángulo antes de decidirte a montarla, para hacerte una idea de las proporciones reales, o simplemente por curiosidad. No hace falta para nada del montaje en sí.

🧊 **Modelo 3D interactivo** — arrastra para rotar, rueda del ratón o pellizco para hacer zoom. Archivo: [`USB_EvilDuckS3_Model.glb`](https://d1se0.github.io/hardwarehacking/models/evilduck/USB_EvilDuckS3_Model.glb) (ver también la sección de [Descargas y recursos](#descargas-y-recursos)).

*Modelo 3D interactivo — arrastra para rotar, rueda del ratón o pellizco para hacer zoom*

> ℹ️ **Si no ves el visor**
>
> El visor 3D necesita un navegador con WebGL (cualquier navegador de escritorio o móvil moderno lo soporta). Si por lo que sea no carga, tienes el archivo .glb y el proyecto Blender completo descargables al final de esta sección.

## Desglose de componentes sobre el modelo 3D

Las mismas anotaciones que uso yo para no perderme al soldar, pero sobre el modelo 3D en vez de sobre la PCB física — útil para ubicar cada referencia antes de tenerla delante con el soldador en la mano.

![Cara superior: resistencias, LEDs, LED RGB WS2812B, condensadores, módulo ESP32-S3-WROOM-1U y zócalo microSD](https://d1se0.github.io/hardwarehacking/images/evilduck/model-labels-front.jpg)

*Cara superior: resistencias, LEDs, LED RGB WS2812B, condensadores, módulo ESP32-S3-WROOM-1U y zócalo microSD*

![Cara inferior: zócalo microSD, pulsadores, regulador LM1117 3.3V y conector USB-A](https://d1se0.github.io/hardwarehacking/images/evilduck/model-labels-back.jpg)

*Cara inferior: zócalo microSD, pulsadores, regulador LM1117 3.3V y conector USB-A*

## Vídeo corto del proyecto en Blender

🎬 [Ver vídeo: vista previa del modelo girando en el viewport de Blender](https://d1se0.github.io/hardwarehacking/videos/evilduck/blender-turntable.mp4)

*Vista previa del modelo girando en el viewport de Blender*

(Imagen de previsualización: ![poster del vídeo](https://d1se0.github.io/hardwarehacking/images/evilduck/blender-turntable-poster.jpg))

## Descarga el proyecto Blender y el modelo 3D

El .blend original (con materiales, texturas y las dos variantes de PCB — cara superior e inferior — tal como se modelaron) y, por separado, el .glb ya optimizado para web que usa el visor de arriba, por si quieres reutilizarlo en tu propio proyecto, imprimirlo en 3D como referencia de tamaño, o simplemente cotillear cómo está montada la escena.

*(Enlaces de descarga del modelo 3D y el proyecto Blender disponibles en la sección [📥 Descargas y recursos](#descargas-y-recursos), al final de esta página.)*

> ℹ️ **Por qué estos enlaces van a GitHub Releases y no al propio sitio**
>
> Son archivos grandes (decenas de MB hasta un par de cientos) — alojarlos junto al resto del sitio hacía que el paquete publicado en GitHub Pages superara su límite de 1GB por despliegue. GitHub Releases no tiene ese problema (hasta 2GB por archivo, y no cuenta para el tamaño del despliegue de Pages), así que es donde viven estos dos. El resto de descargas de este artículo siguen sirviéndose desde el propio sitio con normalidad.

## Qué hace el firmware

El firmware (Arduino/C++) se organiza en varios módulos: `duckscript.cpp` interpreta los payloads (sintaxis tipo Ducky Script, con variables, condicionales y bucles), `hid_backend.cpp` emula el teclado USB, `attackmode.cpp` controla el modo de ataque activo, `webserver.cpp` sirve el panel de control por WiFi, `sd_card.cpp` / `spiffs.cpp` gestionan el almacenamiento de scripts, y `keyboard_locale.cpp` permite cambiar la distribución de teclado (US, DE, y las que añadas). Los scripts de ejemplo vienen organizados por categorías: windows, linux, macos, demos y advanced.

## Instalación automática — un clic desde el navegador

La forma más rápida de flashear el dispositivo: sin instalar nada, directamente desde esta página, usando WebSerial (disponible en Chrome, Edge y Opera de escritorio). Conecta tu EvilDuck S3 por USB y pulsa el botón.

🔌 **Flasher web integrado** — detecta y flashea automáticamente la EvilDuck S3 a partir del manifiesto de firmware: [`manifest.json`](https://d1se0.github.io/hardwarehacking/downloads/evilduck/firmware/manifest.json).

> ℹ️ **Alternativa oficial**
>
> CiferTech también mantiene su propia herramienta de flasheo web para todos sus proyectos, incluido este, en cifertech.github.io/FirmwareHub — puedes usarla igualmente si lo prefieres. En Diseo también tienes tu propio instalador dedicado, con el mismo firmware, en la página FirmwareHub del sitio.

## Instalación manual — Arduino IDE, paso a paso (opcional)

Si prefieres compilar el firmware tú mismo (por ejemplo, para modificar el código o añadir tus propios payloads antes de flashear), esta es la vía manual completa.

1. **Instala Arduino IDE 1.8.19 (no la versión 2.x)**
   El plugin que necesitas en el paso 3 (ESP32 Sketch Data Upload) solo funciona en la rama 1.8.x del IDE clásico. Descarga específicamente la versión 1.8.19 desde la web oficial de Arduino e instálala (puedes tener también la 2.x en paralelo, no hay conflicto).

2. **Instala el soporte de placas ESP32**
   En Arduino IDE, ve a Archivo → Preferencias y añade la URL del gestor de placas de Espressif. Después, en Herramientas → Placa → Gestor de placas, busca "esp32" e instala el paquete de Espressif Systems.

3. **Descarga el código fuente y ábrelo en el IDE**
   Descarga el código fuente completo (enlace en la sección de Descargas, al final de esta página) o clónalo desde el repositorio original de CiferTech. Descomprime la carpeta EvilDuckS3 y haz doble clic en EvilDuckS3.ino — Arduino IDE cargará automáticamente todos los .cpp/.h del proyecto en pestañas.

4. **Instala el plugin "ESP32 Sketch Data Upload"**
   Este proyecto guarda sus payloads en SPIFFS (no LittleFS), así que necesitas el plugin me-no-dev/arduino-esp32fs-plugin. Descarga el .jar y colócalo en la ruta `Documentos/Arduino/tools/ESP32FS/tool/esp32fs.jar` (crea las carpetas que falten). Reinicia Arduino IDE — deberías ver "ESP32 Sketch Data Upload" en el menú Herramientas.

5. **Sincroniza los scripts a la carpeta data/**
   Abre PowerShell, sitúate en la carpeta scripts/ del proyecto y ejecuta `.\sync_to_data.ps1`. Este script (incluido en el repositorio) copia y ordena todos los payloads de ejemplo dentro de la carpeta data/, que es la que luego se sube al ESP32. Deberías ver un mensaje del tipo "Copied XX script(s) to ...\data". Opcionalmente, dentro de locale/ puedes ejecutar también `.\fetch_locales.ps1` para añadir distribuciones de teclado adicionales.

   ```powershell
   cd EvilDuckS3\scripts
   .\sync_to_data.ps1

   # Opcional — más distribuciones de teclado:
   cd ..\locale
   .\fetch_locales.ps1
   ```

6. **Conecta la placa y configura el menú Herramientas**
   Con la EvilDuck S3 conectada por USB, configura en el menú Herramientas: Placa = "ESP32S3 Dev Module", USB Mode = "USB-OTG (TinyUSB)", USB CDC On Boot = "Enabled", Partition Scheme = uno que incluya SPIFFS (por ejemplo "Default 4MB with spiffs (1.2MB APP/1.5MB SPIFFS)"), y en Puerto selecciona el COM donde aparece la placa. Si no aparece ningún puerto: mantén pulsado BOOT, pulsa RESET brevemente y suelta BOOT (modo bootloader manual).

7. **Compila y sube el código (Upload)**
   Pulsa el botón de flecha (Upload). La primera compilación puede tardar varios minutos porque incluye WiFi, servidor web, USB HID y SD a la vez. No hace falta tener la microSD insertada para este paso.

8. **Sube los datos a SPIFFS**
   Ve a Herramientas → ESP32 Sketch Data Upload. Esto sube el contenido de data/ (ya sincronizado en el paso 5) directamente a la memoria flash interna. Cierra el Monitor Serie antes de hacer esto o la subida fallará. Tampoco hace falta la microSD insertada en este paso.

9. **Primer arranque**
   Desconecta el USB. Si quieres usar también la microSD, insértala ahora (formateada en FAT32). Vuelve a conectar el USB: deberías ver la secuencia de LED rojo → verde → azul. Desde tu móvil u ordenador, busca la red WiFi que crea el dispositivo, conéctate, y abre http://192.168.4.1 en el navegador para ver el panel de control con la librería de scripts ya disponible.

## Solución de problemas

| Problema | Causa probable / solución |
|---|---|
| No aparece "ESP32 Sketch Data Upload" en Herramientas | El plugin no está en Documentos/Arduino/tools/ESP32FS/tool/esp32fs.jar, o no reiniciaste Arduino IDE después de colocarlo |
| No compila | Revisa el error exacto en la consola — normalmente señala un #include o librería que falta |
| No aparece el puerto COM | Instala el driver USB-UART correspondiente (CP210x o CH340) según el chip de tu placa |
| Compila y sube, pero el panel web sale vacío | El paso 5 (sync_to_data.ps1) no copió archivos correctamente antes de subir a SPIFFS — repite el paso 5 y 8 |
| No aparece la red WiFi al encender | Revisa el log por Herramientas → Monitor Serie para ver en qué punto falla el arranque |

## 📥 Descargas y recursos

Todo lo necesario para replicar este proyecto de principio a fin: firmware ya compilado (para el flasheo automático o con esptool), código fuente completo, diseño de PCB, lista de materiales, el modelo 3D y el proyecto Blender original.

- **[Firmware compilado (.bin)](https://d1se0.github.io/hardwarehacking/downloads/evilduck/evilduck-firmware-bin.zip)** — bootloader + partitions + app, listos para esptool
- **[Código fuente completo](https://d1se0.github.io/hardwarehacking/downloads/evilduck/evilduck-source-code.zip)** — Sketch de Arduino IDE (.ino + .cpp/.h + payloads)
- **[Gerbers de la PCB](https://d1se0.github.io/hardwarehacking/downloads/evilduck/evilduck-pcb-gerbers.rar)** — Listos para fabricar (JLCPCB, PCBWay, etc.)
- **[Lista de materiales (BOM)](https://d1se0.github.io/hardwarehacking/downloads/evilduck/evilduck-bom.xls)** — Excel con todos los componentes y cantidades
- **[Esquemático (imagen)](https://d1se0.github.io/hardwarehacking/images/evilduck/schematic.jpg)** — Diagrama eléctrico en alta resolución
- **[Modelo 3D optimizado para web (.glb)](https://d1se0.github.io/hardwarehacking/models/evilduck/USB_EvilDuckS3_Model.glb)** — El mismo archivo que usa el visor de esta página — geometría comprimida (Draco) y texturas en WebP
- **[Proyecto Blender (.zip)](https://github.com/D1se0/hardwarehacking/releases/download/3d-assets-v1/evilduck-blender-project.zip)** — evilduck-blender-project.zip (147MB) — proyecto original con materiales, texturas y las dos variantes de PCB tal como se modelaron. Alojado en GitHub Releases.
- **[Repositorio del proyecto en GitHub](https://github.com/cifertech/evilduck)** — código y hardware original

## ⚖️ Aviso legal y uso ético

> ⚠️ **Uso ético y legal**
>
> Este proyecto es una herramienta de pruebas de seguridad y concienciación. Úsalo únicamente en equipos propios o con autorización explícita por escrito. El uso no autorizado de dispositivos de inyección de teclado sobre equipos de terceros puede ser constitutivo de delito.

EvilDuck S3, como cualquier dispositivo de inyección de teclado (BadUSB/Rubber Ducky), está pensado para su uso en auditorías de seguridad autorizadas, formación en concienciación y pruebas sobre equipos propios. Conectarlo a un equipo de un tercero sin autorización explícita por escrito puede constituir un delito, con independencia de la intención con la que se construya o documente el proyecto.

**Atribución del proyecto original:**

> 🛡️ Diseño de hardware, firmware base y proyecto original de [CiferTech — repositorio en GitHub](https://github.com/cifertech/EvilDuck/tree/main).

Este artículo documenta el montaje, firmware y flasheo de una réplica personal de dicho diseño abierto, con fines educativos y de pruebas de seguridad responsables.
