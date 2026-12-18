---
icon: duck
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

# RubberDucky Digispark

*Un Rubber Ducky low-cost sobre Digispark ATtiny85, con variante para PC y para móvil.*

`Hardware` · `BadUSB` · Placa: `Digispark (ATtiny85)` · [Ver guía original en GitBook](https://dise0.gitbook.io/h4cker_b00k/herramientas-tecnicas/badusb/digispark-script)

---

## Índice

- [¿Qué es un Digispark y por qué sirve como Rubber Ducky?](#qué-es-un-digispark-y-por-qué-sirve-como-rubber-ducky)
- [Hardware necesario y dónde comprarlo](#hardware-necesario-y-dónde-comprarlo)
- [Instalación del entorno (una sola vez)](#instalación-del-entorno-una-sola-vez)
- [Versión PC — Rubber Ducky clásico](#versión-pc--rubber-ducky-clásico)
- [Versión Móvil — desbloqueo de PIN con limitaciones](#versión-móvil--desbloqueo-de-pin-con-limitaciones)
- [Referencia rápida: teclas DigiKeyboard](#referencia-rápida-teclas-digikeyboard)
- [Solución de problemas](#solución-de-problemas)
- [Galería](#galería)
- [Descargas](#descargas)
- [📥 Descargas y recursos](#-descargas-y-recursos)
- [⚖️ Aviso legal y uso ético](#️-aviso-legal-y-uso-ético)

---

## ¿Qué es un Digispark y por qué sirve como Rubber Ducky?

El Digispark es una placa de desarrollo minúscula basada en el microcontrolador ATtiny85, con un conector USB-A macho soldado directamente en el propio PCB — no lleva cable, se conecta directo al puerto como un pendrive. Cuesta un par de euros y se vende en cualquier tienda de electrónica genérica (AliExpress, Amazon, eBay...), lo que lo convierte en la forma más barata de construirte un dispositivo tipo USB Rubber Ducky: al conectarlo, el ordenador (o el móvil, con un adaptador OTG) lo reconoce como un teclado HID normal, y el propio chip "teclea" automáticamente la secuencia de teclas que le hayas programado — sin que el usuario toque nada.

Este proyecto tiene dos variantes, pensadas para dos objetivos distintos: una versión para PC (Rubber Ducky clásico: le implementas un payload y se ejecuta solo al insertarlo) y una versión para móvil Android (teclea un PIN numérico para intentar desbloquear el terminal, con limitaciones importantes que se explican más abajo).

> **⚠️ Uso ético y legal**
>
> Este es un dispositivo de inyección de teclado (BadUSB): úsalo únicamente en equipos y móviles propios, o con autorización explícita y por escrito del propietario, en el contexto de una auditoría de seguridad legítima. El uso no autorizado de estas técnicas sobre equipos de terceros puede ser constitutivo de delito.

## Hardware necesario y dónde comprarlo

| Componente | Notas |
| --- | --- |
| Digispark (ATtiny85, clon genérico) | No es un producto de una marca única — se vende como "Digispark Kickstarter" o "Digispark ATtiny85" en cualquier tienda de electrónica genérica. Cualquier clon funciona igual. |
| Cable/adaptador OTG USB-A → USB-C o Micro-USB | Imprescindible solo para la versión móvil — el Digispark es USB-A macho y la mayoría de Android usan USB-C o Micro-USB. |
| Ordenador con Windows/macOS/Linux | Para Arduino IDE. No hace falta después de flashear el payload. |

## Instalación del entorno (una sola vez)

1. **Instala Arduino IDE**
   Descarga Arduino IDE desde arduino.cc/en/software e instálalo con las opciones por defecto.

2. **Instala los drivers del Digispark (solo Windows)**
   El Digispark no usa un chip USB-serie estándar, así que Windows necesita un driver específico (libusb) para reconocerlo durante la subida del firmware — no para su uso normal como teclado después, solo durante el flasheo. Descarga el paquete de drivers de Digistump, extrae el instalador que corresponda a tu arquitectura (32 o 64 bits) y ejecútalo. En Linux y macOS normalmente no hace falta ningún driver adicional, aunque en Linux puede ser necesario añadir una regla udev si el IDE no detecta el dispositivo durante la subida.

3. **Añade el paquete de placas de Digistump**
   Ve a File → Preferences y añade esta URL en "Additional boards manager URLs":

   ```text
   https://raw.githubusercontent.com/digistump/arduino-boards-index/master/package_digistump_index.json
   ```

4. **Instala el core Digistump AVR Boards**
   Ve a Tools → Board → Boards Manager..., busca "digistump" e instala "Digistump AVR Boards by Digistump".

5. **Selecciona la placa correcta**
   Ve a Tools → Board → Digistump AVR Boards → Digispark (Default - 16.5mhz). El Digispark no tiene puerto serie propio mientras no lo conectas en modo bootloader, así que de momento no hace falta seleccionar ningún puerto — Arduino lo detecta solo durante la subida (ver el paso siguiente, es la parte más distinta de programar un Digispark respecto a cualquier otra placa).

> **ℹ️ La peculiaridad del Digispark: subir el firmware es al revés**
>
> A diferencia de casi cualquier otra placa, con el Digispark NO conectas el dispositivo antes de pulsar Upload. El flujo correcto es: (1) pulsa Upload en Arduino IDE con el Digispark todavía desconectado, (2) el IDE se queda esperando y muestra un mensaje del tipo "Plug in device now... (will timeout in 60 seconds)", y (3) solo entonces conectas el Digispark al puerto USB. El pequeño bootloader Micronucleus tiene una ventana de unos segundos para recibir el firmware nuevo antes de arrancar el programa ya grabado. Si subes con el dispositivo ya conectado desde antes, casi siempre falla.

## Versión PC — Rubber Ducky clásico

🎥 Vídeo: [HACKING ÉTICO - Digispark programación y funcionamiento Hardware Hacking](https://youtu.be/o-Nit9fmkPs)

El concepto es sencillo: escribes tu payload en un formato tipo Ducky Script (un payload.txt legible, línea a línea) y lo traduces a llamadas de la librería DigiKeyboard dentro de un sketch de Arduino. El Digispark NO interpreta el payload.txt directamente — no tiene almacenamiento para leer archivos externos en tiempo real — así que el payload.txt es la referencia/documentación de lo que quieres que teclee, y el .ino ya compilado es lo que de verdad se graba en el chip. Una vez flasheado, cada vez que conectes el Digispark a un PC (con sesión iniciada y desbloqueada), el payload se ejecuta automáticamente.

1. **Escribe tu payload.txt de referencia**
   Antes de tocar código, escribe en texto plano qué quieres que pase, paso a paso. Este es el ejemplo base documentado en la guía (abre Ejecutar, lanza el Bloc de notas, escribe un texto):

   ```text
   DELAY 3000
   GUI r
   DELAY 500
   STRING notepad
   ENTER
   DELAY 1000
   STRING Este texto lo ha escrito un Digispark disfrazado de pendrive.
   ENTER
   STRING Payload de ejemplo - sustituye esto por tu propio texto o comandos.
   ```

2. **Tradúcelo a DigiKeyboard (el .ino real)**
   Cada línea del payload.txt se traduce a una llamada de DigiKeyboard. GUI r es Win+R, STRING es texto literal, DELAY es una pausa, ENTER es la tecla Enter:

   ```cpp
   #include <DigiKeyboard.h>

   void setup() {
     DigiKeyboard.delay(3000);

     DigiKeyboard.sendKeyStroke(KEY_R, MOD_GUI_LEFT); // Win+R
     DigiKeyboard.delay(500);

     DigiKeyboard.print("notepad");
     DigiKeyboard.sendKeyStroke(KEY_ENTER);
     DigiKeyboard.delay(1000);

     DigiKeyboard.println("Este texto lo ha escrito un Digispark disfrazado de pendrive.");
     DigiKeyboard.print("Payload de ejemplo - sustituye esto por tu propio texto o comandos.");
   }

   void loop() {
     // vacio: el payload solo se ejecuta una vez, en setup()
   }
   ```

3. **Compila y sube (con el truco del orden invertido)**
   Pulsa Upload con el Digispark AÚN DESCONECTADO. Espera al mensaje "Plug in device now..." y entonces sí, conéctalo. Si todo va bien, verás "Micronucleus done. Thank you!" en el log — el firmware ya está grabado.

4. **Compruébalo**
   Desconecta el Digispark, espera un par de segundos, y vuélvelo a conectar en cualquier PC con sesión iniciada. A los 3 segundos debería abrirse el Bloc de notas solo, y aparecer el texto escrito automáticamente — sin que hayas tocado el teclado.

> **⚠️ Limitaciones de la versión PC**
>
> DigiKeyboard asume por defecto distribución de teclado US — si el sistema objetivo usa distribución ES u otra, los caracteres con ñ/acentos/símbolos pueden salir mal; evítalos en tus payloads o ajusta manualmente los códigos de tecla. Los tiempos (DELAY) son orientativos y dependen de lo rápido que arranque cada aplicación en el PC objetivo — un payload probado en tu propio equipo puede fallar a medias en un equipo más lento. Y, como con cualquier BadUSB, un antivirus o EDR activo puede detectar y bloquear el patrón de inyección de teclado.

## Versión Móvil — desbloqueo de PIN con limitaciones

🎥 Vídeo: [HACKING ÉTICO - Digispark para móvil script](https://youtu.be/oseiqtSIUW0)

Esta variante conecta el Digispark al móvil mediante un adaptador OTG y, al igual que en PC, el terminal Android lo reconoce como un teclado HID externo. El script de ejemplo teclea un PIN numérico fijo para intentar desbloquear la pantalla, y a partir de ahí encadena una serie de acciones adicionales de navegación por el sistema — el sketch completo, tal cual se usó en el vídeo, está disponible en la descarga al final de esta página.

> **⚠️ Limitaciones reales — léelas antes de intentarlo**
>
> A pesar del nombre coloquial "desbloqueo de patrón", el script teclea dígitos: solo sirve contra un bloqueo por PIN numérico, no contra el patrón de deslizado real. El PIN va fijo (hardcodeado) en el firmware — para probar un PIN distinto hay que editar el código y volver a flashear, no es configurable sobre la marcha. Las acciones posteriores al desbloqueo dependen por completo del launcher, idioma y disposición exacta de iconos del teléfono usado en la grabación — es muy probable que fallen sin ajustes en un modelo distinto. Y muchos Android recientes restringen o bloquean directamente la entrada de teclado externo en la propia pantalla de bloqueo, según fabricante y versión — el paso del PIN puede no funcionar en absoluto en modelos modernos.

> **⚠️ Sobre el contenido descargable de esta versión**
>
> El sketch de la versión móvil, tal como se usó en el vídeo, incluye pasos adicionales tras el desbloqueo (navegación por el sistema y lanzamiento de una herramienta de línea de comandos con capacidad de conexión remota). Revísalo completo antes de compilarlo, adapta cualquier dirección IP o parámetro a tu propio entorno de pruebas controlado, y no lo apuntes nunca a infraestructura que no sea tuya.

## Referencia rápida: teclas DigiKeyboard

Útil para escribir tu propio payload.txt y saber a qué función de DigiKeyboard corresponde cada línea.

| Línea Ducky Script | Equivalente DigiKeyboard | Notas |
| --- | --- | --- |
| STRING texto | DigiKeyboard.print("texto") | Escribe texto literal, sin pulsar Enter al final |
| ENTER | DigiKeyboard.sendKeyStroke(KEY_ENTER) | — |
| DELAY n | DigiKeyboard.delay(n) | Pausa en milisegundos |
| GUI r | DigiKeyboard.sendKeyStroke(KEY_R, MOD_GUI_LEFT) | Tecla Windows + otra tecla |
| CTRL ALT DEL | sendKeyStroke(KEY_DELETE, MOD_CONTROL_LEFT + MOD_ALT_LEFT) | Combina modificadores con + |
| TAB | DigiKeyboard.sendKeyStroke(KEY_TAB) | Navegación entre campos/elementos |
| ESC | DigiKeyboard.sendKeyStroke(KEY_ESC) | — |

## Solución de problemas

| Problema | Causa / Solución |
| --- | --- |
| No aparece ningún dispositivo al conectar | En Windows, instala el driver libusb de Digistump — el Digispark no usa un chip USB-serie estándar y Windows no lo reconoce solo durante la subida del firmware. |
| micronucleus: error during vector write / timeout de subida | Pulsaste Upload con el dispositivo ya conectado, o tardaste demasiado en conectarlo. El orden correcto es: Upload primero (con el Digispark desconectado), y conectarlo solo cuando el IDE muestre "Plug in device now...". |
| El payload no se ejecuta al volver a conectar | Confirma que seleccionaste la placa "Digispark (Default - 16.5mhz)" y que la subida terminó con "Micronucleus done. Thank you!" en el log. |
| Se detecta como teclado pero no escribe nada, o escribe a medias | Aumenta los DigiKeyboard.delay() entre pasos — el ATtiny85 hace USB por software (V-USB) a 16.5MHz, más lento que un teclado real, y necesita más margen del que parece intuitivo. |
| El antivirus/Windows Defender bloquea o alerta del dispositivo | Comportamiento esperado: cualquier antivirus o EDR moderno puede detectar el patrón de inyección de teclado como posible BadUSB. |
| Salen caracteres incorrectos (ñ, tildes, símbolos) | DigiKeyboard asume distribución de teclado US por defecto. Evita acentos/ñ en tus payloads, o ajusta manualmente los códigos de tecla para tu distribución. |
| En el móvil no escribe nada en la pantalla de bloqueo | Algunos Android recientes restringen la entrada de teclado externo en la propia pantalla de bloqueo según fabricante/versión — no es un fallo del Digispark, es una restricción del sistema objetivo. |

## Galería

![Digispark (ATtiny85) — la placa usada en este proyecto, conector USB-A macho soldado directamente](https://d1se0.github.io/hardwarehacking/images/rubberducky-digispark/digispark-board.jpg)

*Digispark (ATtiny85) — la placa usada en este proyecto, conector USB-A macho soldado directamente*

## Descargas

El payload.txt de referencia y su traducción a DigiKeyboard para la versión PC, más el sketch completo de la versión móvil tal como se usó en el vídeo.

- **[Payloads y sketches (.zip)](https://d1se0.github.io/hardwarehacking/downloads/rubberducky-digispark/rubberducky-digispark-payloads.zip)** — payload-ejemplo.txt + RubberDucky_PC.ino + RubberDucky_Movil.ino

---

## 📥 Descargas y recursos

- **[Payloads y sketches (.zip)](https://d1se0.github.io/hardwarehacking/downloads/rubberducky-digispark/rubberducky-digispark-payloads.zip)** — payload-ejemplo.txt + RubberDucky_PC.ino + RubberDucky_Movil.ino
- **[DigiKeyboard / Digistump AVR Boards](https://github.com/digistump/DigistumpArduino)** — Basado en el Digispark (clon ATtiny85) y la librería DigiKeyboard / Digistump AVR Boards.
- **[Guía original en GitBook](https://dise0.gitbook.io/h4cker_b00k/herramientas-tecnicas/badusb/digispark-script)** — fuente original de este proyecto.

## ⚖️ Aviso legal y uso ético

> **⚠️ Uso ético y legal**
>
> Este es un dispositivo de inyección de teclado (BadUSB): úsalo únicamente en equipos y móviles propios, o con autorización explícita y por escrito del propietario, en el contexto de una auditoría de seguridad legítima. El uso no autorizado de estas técnicas sobre equipos de terceros puede ser constitutivo de delito.

> **⚠️ Limitaciones de la versión PC**
>
> Como con cualquier BadUSB, un antivirus o EDR activo puede detectar y bloquear el patrón de inyección de teclado — esto es un comportamiento de seguridad esperado y deseable en un sistema bien protegido, no un fallo del dispositivo.

> **⚠️ Sobre la versión móvil**
>
> El sketch de la versión móvil incluye pasos que lanzan una herramienta de línea de comandos con capacidad de conexión remota. Revisa siempre el código completo antes de compilarlo y flashearlo, adapta cualquier dirección IP o parámetro a tu propio entorno de pruebas controlado, y **no lo apuntes nunca a infraestructura que no sea tuya**.

En resumen: este proyecto es material de divulgación de hacking ético y hardware hacking, pensado para aprender cómo funcionan los ataques de tipo BadUSB / Rubber Ducky y cómo defenderse de ellos. Debe usarse exclusivamente en dispositivos propios o en auditorías de seguridad autorizadas por escrito por el propietario del equipo. El autor no se hace responsable del uso indebido de esta información.
