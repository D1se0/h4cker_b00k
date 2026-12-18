---
icon: router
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

# Detector APs físicos

*Localiza APs sospechosos por intensidad de señal, en tiempo real.*

`Chip: ESP32-WROOM-32` · `Categorías: RF · Seguridad` · [Repositorio en GitHub](https://github.com/D1se0/DetectorAPFisico-Gadget-Hacking)

Localizador físico de puntos de acceso Wi-Fi sospechosos mediante intensidad de señal (RSSI) mostrando su cercanía en tiempo real.

## Índice

- [¿Qué es el Detector de APs físicos?](#qué-es-el-detector-de-aps-físicos)
- [Materiales necesarios](#materiales-necesarios)
- [Esquema de conexión](#esquema-de-conexión)
- [Montaje físico, paso a paso](#montaje-físico-paso-a-paso)
- [Qué hace el firmware](#qué-hace-el-firmware)
- [Instalación — Arduino IDE, paso a paso](#instalación--arduino-ide-paso-a-paso)
- [Calibración táctil](#calibración-táctil)
- [Solución de problemas](#solución-de-problemas)
- [📥 Descargas y recursos](#-descargas-y-recursos)
- [⚖️ Aviso legal y uso ético](#️-aviso-legal-y-uso-ético)

---

## Vídeo — montaje y funcionamiento

🎥 **Detector de APs físicos — montaje y funcionamiento**: [ver en YouTube](https://youtu.be/qnXZpA2cCF4)

## ¿Qué es el Detector de APs físicos?

Es un localizador físico de puntos de acceso Wi-Fi construido sobre un ESP32-WROOM-32 con una pantalla táctil TFT ILI9341 de 2.8". El dispositivo escanea continuamente las redes Wi-Fi cercanas y las muestra en una lista con su SSID y su intensidad de señal (RSSI). Al tocar una red de la lista, el ESP32 entra en "modo de proximidad": deja de listar redes y se dedica a medir en bucle la señal de ese punto de acceso concreto, mostrando una barra de color (rojo → amarillo → verde) y el valor exacto en dBm en tiempo real. Caminando con el dispositivo en la mano y observando cómo sube o baja la barra, puedes localizar físicamente dónde está un router o access point — muy útil para auditorías de redes inalámbricas (encontrar un AP no autorizado o "rogue" escondido en un edificio), para depurar zonas con mala cobertura, o simplemente para entender mejor cómo se propaga la señal Wi-Fi en un espacio real.

> ⚠️ **Uso ético y legal**
>
> Esta herramienta solo analiza señal Wi-Fi que ya es públicamente radiada por cualquier punto de acceso (SSID, BSSID, canal y RSSI) — no captura tráfico ni contraseñas. Aun así, localizar físicamente equipos de red en instalaciones que no son tuyas puede no estar autorizado. Úsalo únicamente en tus propias redes o con permiso explícito del responsable de la red/instalación.

## Materiales necesarios

A diferencia de otros proyectos del sitio, aquí no hay una PCB propia — es un montaje directo entre una placa de desarrollo ESP32 y un módulo de pantalla táctil, unidos por cable. Nada de esto requiere soldadura de precisión SMD, aunque sí soldar (o usar dupont) las conexiones de la lista de pines.

| Componente | Descripción | Cantidad |
|---|---|---|
| ESP32-WROOM-32 (placa de desarrollo) | Módulo con WiFi/BLE integrado, 30 o 38 pines según el modelo | 1 |
| Pantalla táctil TFT ILI9341 de 2.8" (240×320) | Con controlador táctil resistivo XPT2046 integrado, interfaz SPI | 1 |
| Cable/hilo para las conexiones (o dupont hembra-hembra) | 10 conexiones entre el ESP32 y el módulo de pantalla — ver esquema | ~10 |
| Cable USB (micro-USB o USB-C, según la placa) | Alimentación por USB y flasheo del firmware | 1 |
| Tarjeta microSD (opcional) | El firmware trae soporte opcional para tarjeta SD (pin SD_CS) pensado para guardar redes detectadas — en este montaje no se ha cableado, es una posible mejora futura | 1 (opcional) |

## Esquema de conexión

Todas las conexiones son directas por SPI: el ESP32 comparte el mismo bus (MOSI/MISO/SCK) entre la pantalla y el táctil, y usa líneas de Chip Select independientes para cada uno (CS para la pantalla, T_CS para el táctil).

![Esquema de conexión completo: ESP-WROOM-32 ↔ pantalla ILI9341 ↔ táctil XPT2046](https://d1se0.github.io/hardwarehacking/images/detector-aps-fisicos/conexiones.jpg)

*Esquema de conexión completo: ESP-WROOM-32 ↔ pantalla ILI9341 ↔ táctil XPT2046*

| ESP-WROOM-32 | Pantalla ILI9341 | Táctil XPT2046 |
|---|---|---|
| 3V3 | VCC | — |
| GND | GND | — |
| D15 | CS | — |
| D4 | RESET | — |
| D2 | DC | — |
| D23 | SDI (MOSI) | T_DIN |
| D18 | SCK | T_CLK |
| 3V3 | LED (retroiluminación) | — |
| D19 | SDO (MISO) | T_DO |
| D21 | — | T_CS |
| D22 | — | T_IRQ |

> ℹ️ **Driver necesario antes de flashear**
>
> Muchas placas ESP32-WROOM-32 usan un chip USB-a-serie CP210x de Silicon Labs para comunicarse con el PC. Si al conectar la placa no te aparece ningún puerto COM, instala el driver VCP oficial antes de continuar (enlace en la sección de Instalación más abajo).

## Montaje físico, paso a paso

El montaje es sencillo: no hay PCB que fabricar, solo hay que unir los 10 cables entre el ESP32 y el módulo de pantalla siguiendo el esquema anterior.

1. **Revisa los dos módulos antes de cablear**

   Ten a mano el ESP32-WROOM-32 y el módulo de pantalla ILI9341+XPT2046. Identifica en la parte trasera de la pantalla el conector de pines (VCC, GND, CS, RESET, DC, SDI, SCK, LED, SDO, T_CS, T_IRQ, T_DIN, T_CLK, T_DO) antes de empezar a soldar nada.

   ![Revisa los dos módulos antes de cablear](https://d1se0.github.io/hardwarehacking/images/detector-aps-fisicos/montaje-1.jpg)

   *Revisa los dos módulos antes de cablear*

2. **Conecta cada cable según el esquema**

   Suelda (o usa dupont hembra-hembra) cada una de las 10 conexiones de la tabla anterior. Como el bus SPI se comparte, los pines D23 (MOSI), D18 (SCK) y D19 (MISO) del ESP32 van cada uno a dos destinos a la vez (pantalla y táctil) — puedes usar un cable con dos terminales hembra en el mismo pin, o soldar ambos hilos juntos en el header.

   ![Conecta cada cable según el esquema](https://d1se0.github.io/hardwarehacking/images/detector-aps-fisicos/montaje-2.jpg)

   *Conecta cada cable según el esquema*

3. **Comprueba que no hay pines cambiados antes de dar corriente**

   Antes de alimentar por USB, repasa visualmente (o con el multímetro en modo continuidad) que cada cable llega al pin correcto — en concreto que 3V3 y GND no estén invertidos, ya que alimentar la pantalla al revés puede dañarla.

![El gadget terminado: ESP32 + pantalla táctil, listo para localizar APs por señal](https://d1se0.github.io/hardwarehacking/images/detector-aps-fisicos/gadget-terminado.jpg)

*El gadget terminado: ESP32 + pantalla táctil, listo para localizar APs por señal*

## Qué hace el firmware

El firmware (Arduino/C++) lanza una tarea de FreeRTOS fijada al núcleo 1 (scanTask) que hace WiFi.scanNetworks() en bucle cada 1.5 segundos y guarda el resultado (SSID, BSSID, RSSI y canal de cada red) en una lista protegida por un mutex, para que el núcleo 0 pueda dibujar la pantalla sin bloquearse esperando al escaneo. El bucle principal (loop) decide qué pantalla dibujar según el estado inProximityMode: en modo lista (drawWiFiList) muestra las redes ordenadas con una barra de señal de 4 niveles junto a cada una y botones táctiles UP/DOWN/OK para navegar y seleccionar; en modo proximidad (drawProximityScreen) se queda fijado a un único BSSID y aplica un suavizado EMA (media móvil exponencial, alpha 0.35) sobre su RSSI para que la barra no "tiemble" con cada lectura, coloreándola con un degradado rojo→amarillo→verde según la fuerza de la señal y mostrando el valor exacto en dBm. La lectura táctil (handleTouch) convierte las coordenadas crudas del XPT2046 a coordenadas de pantalla mediante los valores de calibración TS_MINX/TS_MAXX/TS_MINY/TS_MAXY definidos al principio del código.

![Modo lista: redes cercanas ordenadas por SSID, con barra de señal y dBm](https://d1se0.github.io/hardwarehacking/images/detector-aps-fisicos/pantalla-lista-redes.jpg)

*Modo lista: redes cercanas ordenadas por SSID, con barra de señal y dBm*

![Modo proximidad ("TRACKING SIGNAL"): barra de color en vivo y dBm del AP seleccionado](https://d1se0.github.io/hardwarehacking/images/detector-aps-fisicos/pantalla-proximidad.jpg)

*Modo proximidad ("TRACKING SIGNAL"): barra de color en vivo y dBm del AP seleccionado*

> 🙏 **Crédito**: Los colores de fondo usados en el firmware (TFT_BEIGE, TFT_DARKORANGE, TFT_ANTIQUEWHITE) están sacados de esta tabla de referencia de códigos de color RGB565 para pantallas LED: [Gist de Kongduino — códigos de color](https://gist.github.com/Kongduino/36d152c81bbb1214a2128a2712ecdd18)

## Instalación — Arduino IDE, paso a paso

Este proyecto no trae firmware precompilado, así que se instala compilando el .ino directamente desde Arduino IDE.

1. **Instala el driver USB-a-serie CP210x**

   Antes de nada, conecta el ESP32 por USB e instala el driver VCP (Virtual COM Port) de Silicon Labs correspondiente a tu sistema operativo — sin este driver, la placa no aparecerá como puerto COM/tty y Arduino IDE no podrá subir nada. Descárgalo desde la página oficial de Silicon Labs (enlace en Descargas, al final de esta página).

2. **Instala Arduino IDE**

   Descarga e instala Arduino IDE (sirve tanto la versión 1.8.x como la 2.x) desde la web oficial: arduino.cc/en/software.

3. **Añade el soporte de placas ESP32**

   En Arduino IDE, ve a Archivo → Preferencias y añade esta URL en "Gestor de URLs Adicionales de Tarjetas":

   ```
   https://dl.espressif.com/dl/package_esp32_index.json
   ```

4. **Instala el paquete ESP32**

   Ve a Herramientas → Placa → Gestor de tarjetas, busca "esp32" e instala el paquete de Espressif Systems.

5. **Instala las librerías necesarias**

   Desde Programa → Incluir Librería → Gestionar Bibliotecas, busca e instala: Adafruit GFX Library, Adafruit ILI9341 y XPT2046_Touchscreen. Las librerías SD y SPI ya vienen incluidas con el propio ESP32 core.

6. **Comprueba que tienes la fuente Org_01**

   El firmware usa una fuente monoespaciada con estilo "hacker" (Fonts/Org_01.h) que viene incluida dentro de la propia librería Adafruit GFX — no hace falta instalar nada aparte, solo confirma que existe en la ruta …/Adafruit_GFX_Library/Fonts/Org_01.h dentro de tu carpeta de librerías de Arduino.

7. **Abre el sketch y revisa los pines**

   Descarga el código fuente (enlace en Descargas) y ábrelo en Arduino IDE. Si tu cableado coincide exactamente con el esquema de esta página, los pines ya vienen bien puestos por defecto (TFT_CS 15, TFT_DC 2, TFT_RST 4, TOUCH_CS 21, TOUCH_IRQ 22) — si cambiaste algún pin al montar el hardware, ajusta estas líneas al principio del código antes de compilar.

   ```cpp
   #define TFT_CS   15
   #define TFT_DC   2
   #define TFT_RST  4
   #define TOUCH_CS 21
   #define TOUCH_IRQ 22
   #define SD_CS    5 // opcional, ajusta según tu conexión si usas tarjeta SD
   ```

8. **Selecciona placa y puerto, y sube el código**

   En Herramientas → Placa, elige "ESP32 Dev Module". En Herramientas → Puerto, selecciona el puerto COM/tty que apareció al instalar el driver CP210x. Pulsa el botón de subir (→). Si tu placa no entra sola en modo de carga, mantén pulsado BOOT, pulsa RESET brevemente y suelta BOOT justo cuando empiece a compilar.

9. **Primer arranque**

   Al terminar de subir, el ESP32 se reiniciará solo. Verás primero el banner de bienvenida ("Creado por d1se0 — Detector de Wifi cercano") y después la lista de redes Wi-Fi detectadas cerca de ti, ya lista para tocar y empezar a rastrear cualquier AP.

## Calibración táctil

Si al tocar la pantalla el punto detectado no coincide con donde has tocado realmente, el táctil necesita recalibrarse. Abre el Monitor Serie a 115200 baudios: el firmware imprime por cada toque el valor "Raw touch: X=... Y=...". Toca las cuatro esquinas de la pantalla y anota los valores mínimo y máximo de X e Y que veas, y ajústalos en estas cuatro constantes al principio del código:

```cpp
#define TS_MINX 1070
#define TS_MAXX 3240
#define TS_MINY 610
#define TS_MAXY 710
```

## Solución de problemas

| Problema | Causa probable / solución |
|---|---|
| No aparece ningún puerto COM al conectar el ESP32 | Falta el driver CP210x — instálalo y reconecta el cable USB |
| Compila pero la pantalla se queda en negro | Revisa 3V3/GND y el pin LED (retroiluminación) — si LED no llega a 3V3, la pantalla no se ilumina aunque funcione |
| "Touch init failed!" en el Monitor Serie | T_CS o T_IRQ mal conectados, o cambiados entre sí — repasa esas dos líneas en el esquema |
| El touch responde, pero en el punto equivocado | Falta calibrar TS_MINX/TS_MAXX/TS_MINY/TS_MAXY — ver sección de Calibración táctil arriba |
| Error de compilación con Fonts/Org_01.h | La librería Adafruit GFX no está instalada correctamente, o es una versión antigua que no incluye esa fuente — reinstala la librería desde el Gestor de Bibliotecas |
| La lista de redes tarda en aparecer o se queda vacía | Normal las primeras 1-2 pasadas (WiFi.scanNetworks() tarda unos segundos); si sigue vacía, revisa que el ESP32 no esté en un lugar sin ninguna red Wi-Fi alrededor |

## 📥 Descargas y recursos

Todo lo necesario para replicar este proyecto: el código fuente del firmware, la imagen del esquema de conexión, y el driver USB-a-serie que necesitas antes de flashear.

- **[Código fuente (.ino)](https://d1se0.github.io/hardwarehacking/downloads/detector-aps-fisicos/DetectorWifiMovil_v1.0.ino)** — Sketch completo de Arduino IDE, listo para abrir y compilar
- **[Esquema de conexión (imagen)](https://d1se0.github.io/hardwarehacking/images/detector-aps-fisicos/conexiones.jpg)** — Diagrama de cableado ESP32 ↔ pantalla ↔ táctil en alta resolución
- **[Driver USB-a-serie CP210x (Silicon Labs)](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)** — Página oficial de descarga — necesario para que el ESP32 aparezca como puerto COM
- **[Repositorio del proyecto en GitHub](https://github.com/D1se0/DetectorAPFisico-Gadget-Hacking)** — código fuente y materiales del proyecto completo

## ⚖️ Aviso legal y uso ético

🛡️ Este dispositivo escanea exclusivamente información que los puntos de acceso Wi-Fi ya radian públicamente (SSID, BSSID, canal y RSSI). **No captura tráfico de red, no descifra contraseñas y no interactúa activamente con ningún equipo** — es un receptor pasivo de la intensidad de señal.

Aun así, localizar físicamente la ubicación de un router o access point dentro de una instalación que no es tuya puede estar sujeto a restricciones legales o de propiedad, especialmente en entornos corporativos, públicos o de terceros.

> ⚠️ **Úsalo únicamente en tus propias redes y espacios, o con autorización explícita y por escrito del responsable de la red o de la instalación (por ejemplo, en el marco de una auditoría de seguridad inalámbrica contratada o un pentest autorizado).** El autor del proyecto no se hace responsable del uso indebido de esta herramienta.

Este proyecto se comparte con fines educativos y de investigación en seguridad (auditoría de redes Wi-Fi propias, detección de puntos de acceso no autorizados/"rogue" en infraestructuras que administras, y estudio de propagación de señal), siguiendo buenas prácticas de hacking ético y divulgación responsable.
