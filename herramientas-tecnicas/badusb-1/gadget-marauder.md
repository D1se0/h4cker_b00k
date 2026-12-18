---
icon: tablet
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

# Gadget Marauder

*Auditorías inalámbricas portátiles con firmware Marauder.*

`ESP32-WROOM-32` · `RF` · `Hardware` · Repositorio del firmware: [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder)

> 🛠️ **Proyecto base:** Este proyecto usa el firmware de código abierto ESP32 Marauder, creado por [justcallmekoko](https://github.com/justcallmekoko/ESP32Marauder).

🎥 Vídeo: [Gadget Marauder — montaje y funcionamiento](https://youtu.be/aaxtBVVZYHs)

## Índice

- [¿Qué es el Gadget Marauder?](#que-es-el-gadget-marauder)
- [Qué puede hacer](#que-puede-hacer)
- [Materiales necesarios](#materiales-necesarios)
- [Esquema de conexión](#esquema-de-conexion)
- [Montaje físico, paso a paso](#montaje-fisico-paso-a-paso)
- [Primeras pruebas: así se ve en la práctica](#primeras-pruebas-asi-se-ve-en-la-practica)
- [Instalación automática — un clic desde el navegador](#instalacion-automatica-un-clic-desde-el-navegador)
- [Instalación manual — esptool, paso a paso](#instalacion-manual-esptool-paso-a-paso)
- [Solución de problemas](#solucion-de-problemas)
- [📥 Descargas y recursos](#descargas-y-recursos)
- [⚖️ Aviso legal y uso ético](#aviso-legal-y-uso-etico)

## ¿Qué es el Gadget Marauder?

ESP32 Marauder es una suite completa de herramientas ofensivas y defensivas de WiFi y Bluetooth para ESP32, desarrollada por justcallmekoko. Este gadget monta esa suite sobre la variante "old_hardware": un ESP32-WROOM-32 de placa de desarrollo genérica más una pantalla táctil TFT ILI9341 de 2.8" cableada a mano — el mismo tipo de montaje DIY con el que arrancó el proyecto Marauder original, antes de que existieran las placas oficiales. Todo el manejo se hace tocando directamente la pantalla: no hace falta ordenador ni móvil conectado una vez flasheado.

> ⚠️ **Uso ético y legal**
>
> A diferencia del detector de APs (que solo escucha), el Gadget Marauder incluye funciones de ataque activo reales: deauth, spam de beacons/probe requests, evil portal, captura de handshakes/PMKID, spoofing de Bluetooth LE, etc. Estas funciones interfieren con redes y dispositivos de terceros y pueden ser ilegales fuera de un laboratorio propio o de una auditoría con autorización explícita por escrito. Este proyecto se documenta con fines educativos y de investigación de seguridad — la responsabilidad de su uso es exclusivamente de quien lo opera.

## Qué puede hacer

El firmware organiza sus funciones en dos grandes bloques, navegables desde el propio menú táctil:

| WiFi | Bluetooth |
| --- | --- |
| Sniffers: beacon, deauth, probe request, PMKID/EAPOL, raw capture, wardrive | Sniffers: BLE genérico, Airtag/FindMy, detección de Flipper Zero y Pwnagotchi |
| Ataques: deauth flood, beacon spam (random/lista), probe request flood, evil portal, SAE commit flood, association sleep attack | Ataques: spam BLE (Apple/Samsung/Google/Swiftpair), Sour Apple, spam BLE de Flipper |
| General: añadir/generar/limpiar SSIDs, seleccionar APs y estaciones, ver info de un AP, clonar SSID | General: escaneo y selección de dispositivos BLE cercanos |

Todo, además, con soporte de tarjeta microSD para guardar capturas y listas, y actualización de firmware directamente desde la SD sin volver a pasar por el ordenador.

## Materiales necesarios

Igual que en el Detector de APs, este es un montaje directo sin PCB propia: un ESP32 de placa de desarrollo genérica más un módulo de pantalla táctil.

| Componente | Descripción | Cantidad |
| --- | --- | --- |
| ESP32-WROOM-32 (placa de desarrollo) | Módulo con WiFi/BLE integrado, 30 o 38 pines según el modelo | 1 |
| Pantalla táctil TFT ILI9341 de 2.8" (240×320) | Con controlador táctil resistivo XPT2046 integrado, interfaz SPI | 1 |
| Cable/hilo para las conexiones (o dupont hembra-hembra) | 9-10 conexiones entre el ESP32 y el módulo de pantalla — ver esquema | ~10 |
| Cable USB (micro-USB o USB-C, según la placa) | Alimentación por USB y flasheo del firmware | 1 |
| Tarjeta microSD + adaptador | Para guardar capturas, listas de SSID y actualizar firmware sin PC | 1 (opcional pero recomendada) |
| Puntero/stylus capacitivo o resistivo | Cómodo para navegar el menú táctil sin marcar la pantalla con el dedo | 1 (opcional) |

## Esquema de conexión

El cableado es prácticamente idéntico al del Detector de APs (mismo tipo de pantalla), pero con otra asignación de pines — están sacados directamente de la documentación oficial del proyecto ESP32 Marauder. Si tu placa ESP32 no trae serigrafiados los números GPIO, apóyate en un diagrama de pines genérico como este para localizarlos físicamente.

![Referencia genérica de pinout ESP32 (lastminuteengineers.com) — útil para localizar cada GPIO en tu placa concreta](https://lastminuteengineers.com/wp-content/uploads/iot/ESP32-GPIO-Pins.png)

*Referencia genérica de pinout ESP32 (lastminuteengineers.com) — útil para localizar cada GPIO en tu placa concreta*

| ESP32 | Pantalla ILI9341 / Táctil | Función |
| --- | --- | --- |
| VCC | VCC | Alimentación 3.3V |
| GND | GND | Tierra |
| GPIO17 | CS | Chip Select de la pantalla |
| GPIO5 | RESET | Reset de la pantalla |
| GPIO16 | D/C | Data/Command de la pantalla |
| GPIO23 | MOSI / T_DI | MOSI compartido (pantalla + táctil) |
| GPIO18 | SCK / T_CLK | Reloj SPI compartido (pantalla + táctil) |
| GPIO32 | LED | Retroiluminación |
| GPIO19 | MISO / T_DO | MISO compartido (pantalla + táctil) |
| GPIO21 | T_CS | Chip Select del táctil |
| GPIO12 | SD_CS (si usas microSD) | Chip Select de la tarjeta SD, comparte el mismo bus SPI |

> ℹ️ **Driver necesario antes de flashear**
>
> La mayoría de placas ESP32-WROOM-32 usan un chip USB-a-serie CP210x de Silicon Labs; algunos clones usan en su lugar un CH340. Si al conectar la placa no aparece ningún puerto COM, instala el driver VCP de Silicon Labs (enlace en Descargas) — y si tras instalarlo sigue sin aparecer, prueba con el driver CH340 en su lugar.

## Montaje físico, paso a paso

1. **Conecta cada cable según el esquema**

   Sobre una protoboard (como en la imagen) o soldando directamente, une las 9 conexiones de la tabla anterior entre el ESP32 y el módulo de pantalla. Al compartirse el bus SPI, GPIO23, GPIO18 y GPIO19 van cada uno a dos destinos (pantalla y táctil).

   ![Montaje sobre protoboard del ESP32 y la pantalla ILI9341](https://d1se0.github.io/hardwarehacking/images/gadget-marauder/montaje-breadboard.jpg)

   *Montaje sobre protoboard del ESP32 y la pantalla ILI9341*

2. **Repasa 3V3/GND antes de dar corriente**

   Antes de conectar el USB, comprueba con el multímetro (modo continuidad) que VCC y GND no estén invertidos entre el ESP32 y la pantalla — alimentarla al revés puede dañarla de forma permanente.

3. **Inserta la microSD (opcional) y prueba la alimentación**

   Si vas a usar tarjeta microSD, formatéala en FAT32 e insértala en el módulo antes de encender. Conecta el USB: la pantalla debería encenderse aunque todavía no tenga el firmware de Marauder cargado.

## Primeras pruebas: así se ve en la práctica

![Menú WiFi General: generar/añadir/limpiar SSIDs, seleccionar APs y estaciones, ver info…](https://d1se0.github.io/hardwarehacking/images/gadget-marauder/menu-wifi.jpg)

*Menú WiFi General: generar/añadir/limpiar SSIDs, seleccionar APs y estaciones, ver info…*

![El gadget ya montado, con el firmware Marauder corriendo en la pantalla táctil](https://d1se0.github.io/hardwarehacking/images/gadget-marauder/pantalla-funcionando.jpg)

*El gadget ya montado, con el firmware Marauder corriendo en la pantalla táctil*

![Módulo de pantalla con la microSD y el puntero capacitivo usados para navegar el menú](https://d1se0.github.io/hardwarehacking/images/gadget-marauder/accesorios-sd-stylus.jpg)

*Módulo de pantalla con la microSD y el puntero capacitivo usados para navegar el menú*

## Instalación automática — un clic desde el navegador

La forma más rápida de flashear: sin instalar nada, directamente desde esta página, usando WebSerial (disponible en Chrome, Edge y Opera de escritorio). Conecta el ESP32 por USB y pulsa el botón — esto instala la variante old_hardware del firmware, la correspondiente a este montaje DIY con ESP32-WROOM-32 + ILI9341 suelta.

> 🔌 **Instalador web (WebSerial) para el ESP32 del Gadget Marauder**
>
> En la página original del proyecto hay un instalador de firmware vía navegador (WebSerial) para esta placa, que flashea el manifiesto `manifest.json` correspondiente directamente desde Chrome/Edge/Opera de escritorio, sin necesidad de instalar nada en el ordenador.
> Manifiesto: `https://d1se0.github.io/hardwarehacking/downloads/gadget-marauder/firmware/manifest.json`

> ℹ️ **Este mismo instalador también está en FirmwareHub**
>
> Puedes volver a flashear este firmware en cualquier momento desde la página FirmwareHub del sitio, junto con el resto de firmwares de Diseo.

## Instalación manual — esptool, paso a paso

Si prefieres la vía de línea de comandos (o el flasheo automático no funciona en tu navegador), puedes flashear exactamente los mismos 4 archivos con esptool.py.

1. **Instala Python y esptool**

   Si no los tienes ya, instala Python 3 y luego esptool con pip.

   ```bash
   pip install esptool
   ```

2. **Descarga los 4 archivos de firmware**

   Descarga el ZIP con bootloader.bin, partitions.bin, boot_app0.bin y app.bin desde la sección de Descargas al final de esta página, y descomprímelo.

3. **Conecta el ESP32 e identifica el puerto**

   Conecta el ESP32 por USB (con el driver CP210x/CH340 ya instalado) y anota el puerto: COM3, COM4… en Windows, o /dev/ttyUSB0 / /dev/ttyACM0 en Linux/macOS.

4. **Ejecuta esptool con los 4 archivos y sus offsets**

   Sustituye `<PUERTO>` por el tuyo. Los offsets son los mismos que usa el propio instalador oficial de ESP32 Marauder.

   ```bash
   esptool.py --chip esp32 --port <PUERTO> --baud 921600 \
     --before default_reset --after hard_reset write_flash -z \
     --flash_mode dio --flash_freq 80m --flash_size detect \
     0x1000 bootloader.bin \
     0x8000 partitions.bin \
     0xe000 boot_app0.bin \
     0x10000 app.bin
   ```

5. **Primer arranque**

   Al terminar, el ESP32 se reiniciará solo y arrancará directamente en el menú principal de ESP32 Marauder en la pantalla táctil.

> ℹ️ **¿Quieres compilar el firmware tú mismo?**
>
> ESP32 Marauder también se puede compilar desde el código fuente en Arduino IDE para añadir tus propias modificaciones — requiere instalar más de una decena de librerías de terceros (TFT_eSPI con un User_Setup.h específico, NimBLE, ESPAsyncWebServer…) y definir tu variante de hardware en configs.h. Al ser bastante más largo que un flasheo normal, esa vía está documentada paso a paso en la wiki oficial del proyecto: Installing Firmware From Source.

## Solución de problemas

| Problema | Causa probable / solución |
| --- | --- |
| No aparece ningún puerto COM al conectar el ESP32 | Falta el driver CP210x (o CH340 según tu placa) — instálalo y reconecta el cable USB |
| Pantalla en blanco tras flashear | Repasa GPIO17 (CS), GPIO16 (D/C) y GPIO5 (RESET) — un solo pin mal conectado deja la pantalla sin inicializar |
| El táctil no responde | Revisa GPIO21 (T_CS) — si coincide con otra señal por error, el controlador táctil no arranca |
| "Failed to connect to ESP32" en esptool | Mantén pulsado BOOT (o GPIO0 a GND) mientras esptool intenta conectar, y suéltalo en cuanto empiece a escribir |
| No detecta la microSD | Revisa GPIO12 (SD_CS) y que la tarjeta esté formateada en FAT32; algunas microSD de más de 32GB dan problemas con FAT32 |
| El botón de flasheo automático no aparece o da error de compatibilidad | WebSerial solo funciona en Chrome/Edge/Opera de escritorio sobre HTTPS o localhost — usa la vía manual con esptool en otros navegadores |

## 📥 Descargas y recursos

Los 4 archivos de firmware listos para esptool (o para el flasheo automático de esta misma página), y el driver USB-a-serie que necesitas antes de conectar el ESP32.

- **[Firmware old_hardware (.zip)](https://d1se0.github.io/hardwarehacking/downloads/gadget-marauder/gadget-marauder-firmware-bin.zip)** — bootloader + partitions + boot_app0 + app, listos para esptool
- **[Driver USB-a-serie CP210x (Silicon Labs)](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)** — Página oficial de descarga, necesario para que el ESP32 aparezca como puerto COM
- **[Código fuente completo (GitHub)](https://github.com/justcallmekoko/ESP32Marauder)** — Repositorio oficial ESP32Marauder, para compilar tu propia versión

> 🛠️ **Crédito:** Firmware y proyecto original ESP32 Marauder de [justcallmekoko — repositorio en GitHub](https://github.com/justcallmekoko/ESP32Marauder).

## ⚖️ Aviso legal y uso ético

Este gadget está construido sobre **ESP32 Marauder**, el firmware de código abierto creado por [justcallmekoko](https://github.com/justcallmekoko/ESP32Marauder), e incluye funciones de ataque activo reales sobre redes WiFi y dispositivos Bluetooth (deauth, spam de beacons/probe requests, evil portal, captura de handshakes/PMKID, spoofing de BLE, etc.), además de sus funciones de sniffing y defensa.

> ⚠️ 🛡️ **Recordatorio importante**
>
> Estas funciones interfieren con redes y dispositivos de terceros y pueden ser ilegales fuera de un laboratorio propio o de una auditoría con autorización explícita por escrito. Esta documentación tiene fines exclusivamente educativos y de investigación de seguridad: utiliza este gadget únicamente sobre tus propias redes y dispositivos, o en auditorías de pentesting para las que cuentes con autorización expresa por escrito del propietario.
>
> La responsabilidad de su uso es exclusivamente de quien lo opera. Sigue siempre las buenas prácticas de un pentesting responsable: define el alcance por escrito, no excedas los sistemas autorizados, documenta tus pruebas y notifica los hallazgos de forma responsable.

---

*Documentación basada en el firmware de código abierto [ESP32 Marauder](https://github.com/justcallmekoko/ESP32Marauder) de justcallmekoko.*
