---
icon: signal-stream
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

# Xiao WiFi Analyzer

*Analizador Wi-Fi autónomo con dashboard web y pantalla táctil circular opcional.*

`Placa: Seeed Studio XIAO ESP32-C5` · `Categorías: Redes, RF` · Repositorio: [D1se0/XIAO-WiFi-Analyzer](https://github.com/D1se0/XIAO-WiFi-Analyzer)

> Analizador Wi-Fi portátil sobre un ESP32-C5: crea su propio AP, escanea 2.4/5GHz y muestra los resultados en un dashboard web, con pantalla táctil opcional.

## Índice

- [🎥 Vídeo de instalación y configuración](#vídeo-de-instalación-y-configuración)
- [¿Qué es XIAO WiFi Analyzer?](#qué-es-xiao-wifi-analyzer)
- [Qué hace exactamente](#qué-hace-exactamente)
- [Hardware necesario y dónde comprarlo](#hardware-necesario-y-dónde-comprarlo)
- [Galería](#galería)
- [Instalación automática — un clic desde el navegador](#instalación-automática-un-clic-desde-el-navegador)
- [Instalación manual — Arduino IDE, paso a paso](#instalación-manual-arduino-ide-paso-a-paso)
- [Pines y hardware interno](#pines-y-hardware-interno)
- [Referencia rápida de la API REST](#referencia-rápida-de-la-api-rest)
- [Solución de problemas](#solución-de-problemas)
- [Créditos y atribuciones](#créditos-y-atribuciones)
- [📥 Descargas y recursos](#-descargas-y-recursos)
- [⚖️ Aviso legal y uso ético](#️-aviso-legal-y-uso-ético)

## 🎥 Vídeo de instalación y configuración

> 🎥 **Vídeo:** [XIAO WiFi Analyzer — instalación y configuración completa](https://youtu.be/u7mg3NY4BCQ)

## ¿Qué es XIAO WiFi Analyzer?

Un analizador Wi-Fi portátil, autónomo y educativo construido sobre una Seeed Studio XIAO ESP32-C5. Crea su propio punto de acceso Wi-Fi, escanea el entorno 2.4GHz/5GHz y muestra los resultados en un dashboard web en tiempo real — sin necesitar router, sin internet, sin Raspberry Pi y sin ordenador conectado una vez cargado el firmware. Conecta cualquier móvil u ordenador al punto de acceso que crea el propio dispositivo y abre el navegador: ahí está todo el análisis.

Existen dos versiones del firmware, pensadas para probarse en este orden: la versión Básica (AP + escáner + dashboard web completo, sin ninguna librería de terceros) y la versión con Pantalla (todo lo anterior más una Round Display circular de 1.28" táctil, con 4 pantallas navegables por gesto). Empieza siempre por la Básica — es más simple de compilar y confirma que tu placa y tu antena funcionan bien antes de meterte con la pantalla, que tiene bastantes más piezas móviles.

> ⚠️ **Alcance ético — léelo antes de usarlo**
>
> Este proyecto es exclusivamente pasivo y educativo. Se limita a mostrar información que cualquier red Wi-Fi anuncia públicamente (SSID, canal, tipo de cifrado anunciado, potencia de señal recibida). No realiza ni implementa deauth/disassociation attacks, evil twin, captura o intercepción de tráfico ajeno, fuerza bruta, explotación de vulnerabilidades, ni jamming. Úsalo únicamente en redes propias o en entornos donde tengas autorización explícita para analizar el espectro Wi-Fi.

## Qué hace exactamente

- Punto de acceso propio: SSID XIAO-WIFI-ANALYZER, IP fija 192.168.4.1, captive portal opcional
- Escaneo asíncrono con barra de progreso real — no bloquea el resto del firmware mientras escanea
- Dashboard completo: redes por banda (2.4/5GHz), distribución de calidad de señal, análisis de canales con recomendación, análisis de seguridad (WPA3/WPA2/WPA/WEP/abiertas), historial de escaneos, estado del dispositivo (RAM libre, uptime, clientes conectados), buscador y ordenación de redes, estimación de distancia por RSSI
- (Versión con pantalla) 4 pantallas físicas navegables por gesto: Home con medidor circular animado y botón de escaneo, lista de redes, análisis de canales, estado del dispositivo
- El dashboard web funciona exactamente igual en ambas versiones — añadir la pantalla no le quita ni le cambia nada al dashboard

## Hardware necesario y dónde comprarlo

| Componente | Notas | Dónde comprarlo |
|---|---|---|
| Seeed Studio XIAO ESP32-C5 | RISC-V, Wi-Fi 6 dual-band real (2.4+5GHz simultáneo), Bluetooth 5 LE, USB-Serial-JTAG nativo | seeedstudio.com |
| Antena externa | Incluida en la caja de la XIAO — crítica, ver aviso debajo | — |
| Round Display for XIAO (1.28") | Solo para la versión con pantalla — táctil, controlador GC9A01 + CHSC6x | seeedstudio.com |
| Cable USB-C de datos | Para alimentar, programar y depurar por Serial — no valen los cables "solo carga" | — |

Los enlaces directos de compra de cada componente están recogidos en la sección [📥 Descargas y recursos](#-descargas-y-recursos), al final de este documento.

> ⚠️ **Aviso crítico: la antena**
>
> La XIAO ESP32-C5 tiene una antena residual mínima integrada en el propio PCB, pensada solo como respaldo de fábrica. Sin la antena externa conectada al conector U.FL, el escaneo detecta muy pocas redes (a veces solo 1-2) y con un RSSI pésimo, y el propio Access Point puede volverse inestable. Antes de reportar cualquier problema de "detecta pocas redes" o "señal débil", confirma que la antena está conectada — es la causa más común y más fácil de pasar por alto. Para conectarla: localiza el conector U.FL (diminuto, tipo "click"), alinea el conector de la antena y presiona con firmeza hasta notar que encaja; evita doblarla mucho o enrollarla, distorsiona su geometría eléctrica.

> ⚠️ **Aviso crítico: soldadura de los pines (solo versión con pantalla)**
>
> Si tu XIAO ESP32-C5 viene sin pines soldados, un puente de estaño entre pines contiguos del conector de 14 pines puede causar fallos muy difíciles de diagnosticar. En el desarrollo de este proyecto, un puente en el pin D1 causó simultáneamente pantalla completamente en negro Y necesidad de reflashear el firmware tras cada reset — porque D1 es a la vez TFT_CS (chip select del LCD) y GPIO0, el pin de arranque del propio chip. Revisa cada pin con lupa o la cámara del móvil en macro tras soldar, y usa un multímetro en modo continuidad entre pines adyacentes si tienes dudas.

## Galería

![Seeed Studio XIAO ESP32-C5 — la placa usada en este proyecto](https://d1se0.github.io/hardwarehacking/images/xiao-wifi-analyzer/xiao-esp32c5-sola.jpg)
*Seeed Studio XIAO ESP32-C5 — la placa usada en este proyecto*

![Round Display for XIAO (1.28", táctil) — foto de producto](https://d1se0.github.io/hardwarehacking/images/xiao-wifi-analyzer/round-display-sola.jpg)
*Round Display for XIAO (1.28", táctil) — foto de producto*

![Round Display — vista trasera: interruptor KE y zócalo de pila botón (RTC, no usado en este firmware)](https://d1se0.github.io/hardwarehacking/images/xiao-wifi-analyzer/montaje-desmontado.jpg)
*Round Display — vista trasera: interruptor KE y zócalo de pila botón (RTC, no usado en este firmware)*

![XIAO ESP32-C5 montada sobre la Round Display — conjunto final](https://d1se0.github.io/hardwarehacking/images/xiao-wifi-analyzer/montaje-completo.jpg)
*XIAO ESP32-C5 montada sobre la Round Display — conjunto final*

![Versión con pantalla en funcionamiento real: medidor circular + botón SCAN](https://d1se0.github.io/hardwarehacking/images/xiao-wifi-analyzer/pantalla-funcionando.jpg)
*Versión con pantalla en funcionamiento real: medidor circular + botón SCAN*

![Dashboard web completo, accesible desde cualquier navegador conectado al punto de acceso](https://d1se0.github.io/hardwarehacking/images/xiao-wifi-analyzer/dashboard-movil.jpg)
*Dashboard web completo, accesible desde cualquier navegador conectado al punto de acceso*

## Instalación automática — un clic desde el navegador

La forma más rápida de flashear cualquiera de las dos versiones: sin instalar nada, directamente desde esta página, usando WebSerial (disponible en Chrome, Edge y Opera de escritorio). Conecta la XIAO ESP32-C5 por USB-C y pulsa el botón de la versión que quieras instalar.

> ℹ️ **Si el flasheo falla con "Failed to start stub flasher"**
>
> Es un comportamiento conocido en placas ESP32 recientes con USB-Serial-JTAG nativo (C3/C5/C6/S3) — el auto-reset hacia modo bootloader no siempre llega a tiempo, tanto desde Arduino IDE como desde el flasheador web. Solución: mantén pulsado el botón físico BOOT, pulsa y suelta RESET, suelta BOOT, y vuelve a pulsar Instalar inmediatamente. Si te pasa siempre, es normal en esta placa — no indica ningún fallo de hardware.

### Versión Básica

AP + escáner + servidor web + dashboard completo. Cero librerías de terceros — recomendada para empezar.

> 🔌 **Instalador web (WebSerial):** en la web original de este proyecto hay un botón **"Instalar versión Básica"** que flashea el firmware directamente desde el navegador por WebSerial, detectando el dispositivo como **"la XIAO ESP32-C5"**. Requiere Chrome, Edge u Opera de escritorio y conexión por USB-C.

### Versión con Pantalla

Todo lo anterior + Round Display for XIAO, con 4 pantallas navegables por gesto. Requiere tener la Round Display ya montada físicamente sobre la XIAO antes de encenderla.

> 🔌 **Instalador web (WebSerial):** en la web original de este proyecto hay un botón **"Instalar versión con Pantalla"** que flashea el firmware directamente desde el navegador por WebSerial, detectando el dispositivo como **"la XIAO ESP32-C5"**. Requiere Chrome, Edge u Opera de escritorio y conexión por USB-C.

## Instalación manual — Arduino IDE, paso a paso

Si prefieres compilar el firmware tú mismo (por ejemplo, para cambiar el SSID/contraseña del AP en config.h antes de flashear, o para modificar el código), esta es la vía manual completa — extraída directamente de la documentación del repositorio, verificada sobre hardware real.

### Preparar el entorno (una sola vez)

1. **Instala Arduino IDE 2.x** — Descarga la versión estable más reciente de Arduino IDE 2.x desde arduino.cc/en/software e instálala con las opciones por defecto.

2. **Añade el paquete de placas de Espressif** — Ve a File → Preferences (Windows/Linux) o Arduino IDE → Settings (macOS). En "Additional boards manager URLs", añade esta URL exacta (sepárala con una coma si ya tienes otras):

   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```

3. **Instala el core esp32 (versión 3.3.11 o superior)** — Ve a Tools → Board → Boards Manager..., busca "esp32" e instala el paquete "esp32" de Espressif Systems. Versión mínima recomendada: 3.3.5 — este proyecto se ha validado con la 3.3.11. Versiones anteriores pueden no reconocer la placa XIAO_ESP32C5 en absoluto, por ser un chip muy reciente. Si tras instalar no aparece esa placa en la lista, actualiza a la versión más reciente disponible del paquete esp32.

4. **Selecciona la placa y el puerto** — Conecta la XIAO ESP32-C5 por USB-C. Ve a Tools → Board → esp32 → XIAO_ESP32C5, y luego a Tools → Port, seleccionando el puerto que ha aparecido (COMx en Windows; /dev/cu.usbmodemXXXX o /dev/ttyACM0 en macOS/Linux).

5. **Prueba mínima antes de continuar** — Pega este sketch en uno nuevo, compílalo y súbelo. Abre el Monitor Serie a 115200 baudios — deberías ver "HOLA" apareciendo una vez por segundo. Si la subida falla con "Failed to start stub flasher", usa el truco BOOT + RESET descrito más abajo en la sección de solución de problemas.

   ```cpp
   void setup() {
     Serial.begin(115200);
     delay(1000);
     Serial.println("HOLA");
   }

   void loop() {
     Serial.println("HOLA");
     delay(1000);
   }
   ```

### Compilar y cargar la versión Básica

1. **Descarga y abre el proyecto** — Descarga la carpeta firmware/XIAO_WiFi_Analyzer_Basico del repositorio (enlace en [📥 Descargas y recursos](#-descargas-y-recursos), al final de esta página) y ábrela con doble clic en XIAO_WiFi_Analyzer.ino. Deberías ver 7 pestañas abiertas: el .ino, config.h, scanner.h/.cpp, api_handlers.h/.cpp y web_content.h. Esta versión no necesita ninguna librería de terceros — solo WiFi.h, WebServer.h y DNSServer.h, incluidas en el propio core esp32.

2. **Configura el SSID y la contraseña (opcional pero recomendado)** — Abre config.h y cambia al menos la contraseña por defecto antes de compilar:

   ```cpp
   #define AP_SSID        "XIAO-WIFI-ANALYZER"
   #define AP_PASSWORD    "analyzer2026"   // Cambia esto por tu propia contraseña
   #define AP_CHANNEL     6
   ```

3. **Compila y sube** — Tools → Board → XIAO_ESP32C5, Tools → Port → tu puerto. Sketch → Verify/Compile (sin librerías de terceros, tarda solo unos segundos a un par de minutos). Sketch → Upload — si falla con "Failed to start stub flasher", usa BOOT + RESET manual (mantén BOOT, pulsa y suelta RESET, suelta BOOT, y pulsa Upload de inmediato).

4. **Comprueba que funciona** — Abre el Monitor Serie a 115200 baudios y pulsa RESET. Deberías ver la secuencia de arranque terminando en "[HTTP] Server started on port 80". Desde tu móvil, busca la red XIAO-WIFI-ANALYZER, conéctate con tu contraseña, acepta la advertencia de "red sin Internet", y abre http://192.168.4.1 si el captive portal no salta solo. Pulsa SCAN NETWORKS y comprueba que aparecen resultados reales.

### Compilar y cargar la versión con Pantalla

> ℹ️ **Confirma primero la versión Básica**
>
> Esta guía añade tres librerías de terceros con dependencias entre sí. Es mucho más fácil depurar un problema si ya sabes que el AP, el escáner y el servidor funcionan bien por separado.

1. **Montaje físico** — Con la XIAO desconectada de USB, encaja la Round Display sobre el conector de 14 pines, presionando con firmeza y alineando bien. El conector USB-C de la XIAO debe quedar orientado hacia el exterior de la Round Display, no hacia el centro. Confirma que el interruptor KE de la Round Display está en posición ON — sin esto, la pantalla no recibe alimentación pase lo que pase con el software. Conecta el USB-C.

   ![Montaje físico de la Round Display sobre la XIAO ESP32-C5](https://d1se0.github.io/hardwarehacking/images/xiao-wifi-analyzer/montaje-completo.jpg)
   *Montaje físico de la Round Display sobre la XIAO ESP32-C5*

2. **Instala Seeed_GFX** — Ve a github.com/Seeed-Studio/Seeed_GFX → Code → Download ZIP → en Arduino IDE, Sketch → Include Library → Add .ZIP Library... Importante: si ya tienes una TFT_eSPI genérica instalada en tu carpeta de librerías (Documents/Arduino/libraries/), sácala por completo de ahí (no hace falta borrarla, solo moverla fuera del árbol de librerías) — si Arduino detecta dos definiciones de TFT_eSPI.h, usará la genérica y la compilación fallará con errores como 'VSPI' was not declared.

3. **Instala SeeedStudio_lvgl — v8.3, NO v9.x** — Ve a github.com/Seeed-Projects/SeeedStudio_lvgl → Code → Download ZIP → Add .ZIP Library... El ejemplo oficial de la pantalla está escrito para LVGL v8; la v9 que instala el Gestor de Librerías por defecto rompe la compatibilidad. Si ya tenías una lvgl genérica instalada desde el Gestor de Librerías, desinstálala primero (Tools → Manage Libraries... → busca lvgl → Remove).

4. **Configura lv_conf.h — paso obligatorio, se salta fácilmente** — Ve a Documents/Arduino/libraries/SeeedStudio_lvgl/, copia (no muevas) el archivo lv_conf.h (o lv_conf_template.h) a Documents/Arduino/libraries/lv_conf.h — como archivo suelto, hermano de la carpeta SeeedStudio_lvgl/, no dentro de ella. Ábrelo y haz estos dos cambios:

   ```cpp
   // Cerca del principio del archivo, cambia:
   #if 0 /*Set it to "1" to enable content*/
   // por:
   #if 1 /*Set it to "1" to enable content*/

   // Un poco mas abajo, cambia:
   #define LV_COLOR_DEPTH 32
   // por:
   #define LV_COLOR_DEPTH 16
   ```

5. **Instala Seeed_Arduino_RoundDisplay** — Ve a github.com/Seeed-Studio/Seeed_Arduino_RoundDisplay → Code → Download ZIP → Add .ZIP Library... Después, cierra y reabre Arduino IDE por completo — el menú File → Examples y la detección de librerías no siempre se refrescan en caliente tras instalar por ZIP.

6. **Verifica la configuración de pines del combo (recomendable la primera vez)** — El proyecto usa el combo 501 ("Round Display for Seeed Studio XIAO, GC9A01"), definido en driver.h. Ese número selecciona automáticamente Documents/Arduino/libraries/Seeed_GFX/User_Setups/Setup501_Seeed_XIAO_Round_Display.h. Si ese archivo tiene la línea #define SMOOTH_FONT sin comentar, coméntala (//#define SMOOTH_FONT) — sin esto, el driver intenta incluir Seeed_Arduino_FS.h, que entra en conflicto con la librería FS/SD que ya trae el core esp32 (necesaria porque este proyecto usa WebServer.h).

7. **Descarga, abre, compila y sube el proyecto completo** — Descarga la carpeta firmware/XIAO_WiFi_Analyzer_Pantalla y ábrela con doble clic en XIAO_WiFi_Analyzer.ino (10 pestañas en total). Tools → Board → XIAO_ESP32C5, Tools → Port → tu puerto. Sketch → Verify/Compile — con LVGL de por medio, la primera compilación puede tardar 7-10 minutos, es normal. Si compila limpio, Sketch → Upload (con BOOT + RESET manual si te lo pide).

8. **Comprueba que funciona** — Monitor Serie a 115200 baudios: deberías ver el arranque del AP y del servidor, seguido de la pantalla iniciando sin errores. En la pantalla física debería aparecer HOME con el título, un punto de estado verde, un anillo circular y el botón SCAN. Tócalo — verás un spinner y "SCANNING...", y al terminar el anillo se anima hasta el número real de redes. Desliza a la izquierda para pasar por NETWORKS, CHANNELS y STATUS. Confirma en paralelo que el dashboard web sigue funcionando exactamente igual que en la versión básica.

   ![Versión con pantalla en funcionamiento real: medidor circular + botón SCAN](https://d1se0.github.io/hardwarehacking/images/xiao-wifi-analyzer/pantalla-funcionando.jpg)
   *Versión con pantalla en funcionamiento real: medidor circular + botón SCAN*

## Pines y hardware interno

Mapeo completo verificado contra el esquemático oficial de Seeed Studio — útil tanto si sueldas tú mismo los pines como si quieres entender qué GPIO real hay detrás de cada nombre Dx.

| Arduino | GPIO real | Función en la Round Display |
|---|---|---|
| D0 | GPIO1 | Lectura de voltaje de batería (circuito propio de la pantalla) |
| D1 | GPIO0 | TFT_CS — también pin de strapping de arranque del chip |
| D2 | GPIO25 | SD_CS (ranura microSD, no usada en este proyecto) |
| D3 | GPIO7 | TFT_DC (data/command del LCD) |
| D4 | GPIO23 | SDA — I2C compartido (táctil + RTC) |
| D5 | GPIO24 | SCL — I2C compartido |
| D6 | GPIO11 | Backlight (retroiluminación) |
| D7 | GPIO12 | TOUCH_INT (interrupción táctil) |
| D8 | GPIO8 | SCK — SPI compartido (LCD + SD) |
| D9 | GPIO9 | MISO — SPI compartido |
| D10 | GPIO10 | MOSI — SPI compartido |

> ℹ️ **D1 = GPIO0 es un pin de strapping**
>
> El ESP32 lo muestrea en el instante del arranque para decidir el modo de boot. El problema real encontrado en este proyecto en ese pin no fue el uso normal como TFT_CS, sino un puente de soldadura — ver el aviso de soldadura más arriba.

## Referencia rápida de la API REST

Todas las rutas las sirve la propia XIAO en http://192.168.4.1, sin autenticación — el propio Access Point ya actúa como control de acceso, ya que solo quien tiene la contraseña Wi-Fi puede llegar a estos endpoints.

| Ruta | Método | Descripción |
|---|---|---|
| / | GET | Dashboard HTML principal |
| /api/status | GET | Estado general: SSID, IP, clientes, RAM libre, uptime |
| /api/config | GET | Configuración activa del Access Point |
| /api/networks | GET | Resultado del último escaneo (no dispara uno nuevo) |
| /api/scan/status | GET | Estado del escaneo asíncrono en curso, para hacer polling |
| /api/scan | POST | Inicia un nuevo escaneo asíncrono, no bloqueante |
| /api/history | GET | Historial en RAM de los últimos escaneos (por defecto 8, se pierde al reiniciar) |

```bash
# Ver estado
curl http://192.168.4.1/api/status

# Lanzar un escaneo
curl -X POST http://192.168.4.1/api/scan

# Esperar y consultar resultados
curl http://192.168.4.1/api/scan/status
curl http://192.168.4.1/api/networks
```

## Solución de problemas

Todos son problemas reales encontrados y resueltos durante el desarrollo sobre una XIAO ESP32-C5 física — no son suposiciones genéricas.

| Problema | Causa / Solución |
|---|---|
| Failed to start stub flasher | El auto-reset a modo bootloader no llega a tiempo en placas con USB-Serial-JTAG nativo. Mantén BOOT, pulsa y suelta RESET, suelta BOOT, y sube/flashea de inmediato. |
| Multiple libraries were found for "TFT_eSPI.h" | Tienes una TFT_eSPI genérica además de Seeed_GFX. Sácala físicamente de la carpeta de librerías de Arduino (no basta con renombrarla) y reinicia el IDE. |
| 'VSPI' was not declared / gpio_out_w1ts_reg_t... | Misma causa que el punto anterior — código de la TFT_eSPI genérica (Xtensa) intentando compilar en el ESP32-C5 (RISC-V). |
| fatal error: ../../lv_conf.h: No such file or directory | Falta copiar lv_conf.h a Documents/Arduino/libraries/ (un nivel por encima de SeeedStudio_lvgl/) y activarlo con #if 1. |
| fatal error: Seeed_Arduino_FS.h: No such file or directory | SMOOTH_FONT está activo en el Setup501 del combo. Coméntalo — el proyecto no usa fuentes suavizadas. |
| multiple definition of 'fs::File::write...' | Instalaste Seeed_Arduino_FS innecesariamente. Desinstálala y comenta SMOOTH_FONT. |
| invalid use of incomplete type 'lv_timer_t' | Tienes LVGL v9.x instalada en vez de v8.3. Desinstala la genérica e instala SeeedStudio_lvgl. |
| Pantalla en negro pero compila y sube bien | Revisa el interruptor KE (debe estar en ON), la orientación del montaje, y fuerza el backlight manualmente (pinMode(D6,OUTPUT); digitalWrite(D6,HIGH);) para descartar que sea solo la retroiluminación. |
| Hay que reflashear tras cada reset / pantalla no responde | Casi siempre un puente de soldadura en D1 (GPIO0, pin de arranque) — revisa con lupa y multímetro en modo continuidad. |
| El táctil no responde | No confíes en lv_xiao_touch_init() — inicializa el táctil a mano y registra un lv_indev propio (ya implementado así en display_ui.cpp de este repositorio). |
| Pocas redes detectadas o señal muy débil | Casi siempre la antena externa sin conectar al conector U.FL — es la causa más común con diferencia. |
| El AP se desconecta o se vuelve inestable | El modo de ahorro de energía del radio Wi-Fi interfiere con el AP. Ya está resuelto en el firmware con WiFi.setSleep(false). |

## Créditos y atribuciones

> 🙏 Librerías Seeed_GFX, SeeedStudio_lvgl y Seeed_Arduino_RoundDisplay, y la propia XIAO ESP32-C5 y Round Display, son de **[Seeed Studio](https://www.seeedstudio.com/)**.

> 🙏 Motor gráfico de la versión con pantalla: **[LVGL](https://lvgl.io/)**.

## 📥 Descargas y recursos

Todo lo necesario para replicar este proyecto de principio a fin: código fuente completo (ambas versiones + documentación), y los binarios sueltos de cada firmware por si prefieres flashear manualmente con esptool.py en vez de usar el instalador web de esta página.

**Compra de hardware**

- [Comprar Seeed Studio XIAO ESP32-C5](https://www.seeedstudio.com/Seeed-Studio-XIAO-ESP32C5-p-6609.html?sensecap_affiliate=w2q4ssn&referring_service=link) — Página oficial del producto en Seeed Studio
- [Comprar Round Display for XIAO (1.28")](https://www.seeedstudio.com/1-28-Round-Touch-Display-for-Seeed-Studio-XIAO-ESP32.html?sensecap_affiliate=w2q4ssn&referring_service=link) — Página oficial del producto en Seeed Studio

**Código fuente y firmware**

- [Código fuente completo](https://d1se0.github.io/hardwarehacking/downloads/xiao-wifi-analyzer/xiao-wifi-analyzer-source-code.zip) — Ambas versiones del firmware + toda la documentación (.md) de este repositorio
- [Firmware Básico (.bin sueltos)](https://d1se0.github.io/hardwarehacking/downloads/xiao-wifi-analyzer/xiao-wifi-analyzer-firmware-basico-bin.zip) — bootloader + partitions + boot_app0 + app, listos para esptool.py
- [Firmware con Pantalla (.bin sueltos)](https://d1se0.github.io/hardwarehacking/downloads/xiao-wifi-analyzer/xiao-wifi-analyzer-firmware-pantalla-bin.zip) — bootloader + partitions + boot_app0 + app, listos para esptool.py

**Repositorio del proyecto**

- [XIAO-WiFi-Analyzer en GitHub](https://github.com/D1se0/XIAO-WiFi-Analyzer) — repositorio oficial, con el código fuente y la documentación original

Para flashear a mano con esptool.py (alternativa al instalador web), cada ZIP incluye también el .bin ya fusionado en un único archivo, que se escribe entero en el offset 0x0 (esto borra y sustituye todo el contenido de la flash, incluida la NVS):

```bash
pip install esptool

# Opción A: cuatro archivos por separado (más rápido, no borra NVS existente)
esptool.py --chip esp32c5 --port COM5 --baud 460800 write_flash \
  0x0 bootloader.bin \
  0x8000 partitions.bin \
  0xe000 boot_app0.bin \
  0x10000 firmware.bin

# Opcion B: un solo archivo fusionado (mas simple, borra toda la flash)
esptool.py --chip esp32c5 --port COM5 --baud 460800 write_flash 0x0 firmware_merged.bin
```

## ⚖️ Aviso legal y uso ético

> ⚠️ **Alcance ético — léelo antes de usarlo**
>
> Este proyecto es exclusivamente pasivo y educativo. Se limita a mostrar información que cualquier red Wi-Fi anuncia públicamente (SSID, canal, tipo de cifrado anunciado, potencia de señal recibida). No realiza ni implementa deauth/disassociation attacks, evil twin, captura o intercepción de tráfico ajeno, fuerza bruta, explotación de vulnerabilidades, ni jamming. Úsalo únicamente en redes propias o en entornos donde tengas autorización explícita para analizar el espectro Wi-Fi.

🛡️ Recuerda además:

- Analiza únicamente redes y espectro radioeléctrico de tu propiedad, o en entornos para los que cuentes con autorización explícita y por escrito del responsable de la red.
- Que una herramienta sea pasiva y de solo lectura no exime de responsabilidad legal si se usa sobre redes ajenas sin permiso: la normativa de telecomunicaciones y protección de datos aplica igualmente al mero escaneo no autorizado.
- Este proyecto, su firmware y esta documentación se publican con fines educativos y de investigación en seguridad de redes/RF (hardware hacking defensivo), nunca para facilitar accesos no autorizados ni actividades maliciosas.
- El autor de este documento y del proyecto original no se hace responsable del uso indebido que terceros puedan dar a esta información, al firmware o al hardware descrito.
