---
icon: raspberry-pi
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

# BadUSB RaspberryPi Pico

_Un Rubber Ducky completo sobre una Raspberry Pi Pico de 4€, con panel web opcional en la Pico W._

**Chip:** RP2040 / RP2350 (Raspberry Pi Pico, Pico W, Pico 2, Pico 2 W) · **Categorías:** Hardware · BadUSB · **Repositorio base:** [dbisu/pico-ducky](https://github.com/dbisu/pico-ducky)

> 🛠️ **Crédito:** Este proyecto está basado en el firmware open source **pico-ducky**, creado originalmente por [dbisu (Dave Bailey)](https://github.com/dbisu/pico-ducky).

🎬 **Vídeo:** [BadUSB con Raspberry Pi Pico — montaje, flasheo y payloads (tutorial completo)](https://youtu.be/5pqst_ClLaI)

### Índice

* ¿Qué es un BadUSB con Raspberry Pi Pico?
* Hardware necesario
* Modelo 3D de la Raspberry Pi Pico BadUSB
* Antes de empezar: código antiguo que ya no funciona
* Paso 1 — Firmware CircuitPython
* Paso 2 — Flashear CircuitPython
* Paso 3 — Librerías de Adafruit
* Paso 4 — Código de pico-ducky
* El modo Setup
* Sintaxis Ducky Script
* Ejecutar el payload y recuperar el dispositivo
* Modo sigiloso
* Panel web (solo Pico W)
* Cambiar la distribución de teclado
* Recuperar la Pico (flash\_nuke)
* Depuración avanzada por puerto serie (opcional)
* Solución de problemas
* Galería de imágenes
* Payloads de ejemplo
* 📥 Descargas y recursos
* ⚖️ Aviso legal y uso ético

***

### ¿Qué es un BadUSB con Raspberry Pi Pico?

Un BadUSB es un dispositivo que, por fuera, parece un pendrive normal, pero que por dentro se hace pasar ante el ordenador por un teclado USB (HID). En el instante en que se conecta, "teclea" a máxima velocidad la secuencia de teclas que le hayas programado — sin que nadie toque el teclado real. La Raspberry Pi Pico (y su hermana con WiFi, la Pico W) es una de las formas más baratas y accesibles de construirte uno: son placas de 4-5€, se programan por USB sin programador externo, y con CircuitPython (un Python reducido para microcontroladores) más el firmware pico-ducky se convierten en un Rubber Ducky completo capaz de interpretar Ducky Script.

El corazón de la placa es un RP2040: doble núcleo ARM Cortex-M0+ a 133MHz y 264KB de RAM, más que de sobra para emular un teclado e interpretar scripts sobre la marcha. La Pico normal se conecta como unidad de almacenamiento USB para editar el payload directamente arrastrando archivos; la Pico W añade WiFi y puede levantar su propio panel web para escribir y lanzar payloads sin necesidad de desmontarla ni tocar jumpers.

> ⚠️ **Uso ético y legal**
>
> Este es un dispositivo de inyección de teclado (BadUSB): úsalo únicamente en equipos propios o con autorización explícita y por escrito del propietario, en el contexto de una auditoría de seguridad legítima o con fines educativos en un entorno controlado. Conectar este tipo de dispositivos a equipos de terceros sin permiso puede ser constitutivo de delito.

### Hardware necesario

| Componente                             | Notas                                                                                                                                                                                               |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Raspberry Pi Pico o Pico W             | Cualquiera de las dos sirve. La Pico W añade WiFi y el panel de control web — recomendada si quieres editar payloads sin desmontar el dispositivo. También funcionan la Pico 2 y Pico 2 W (RP2350). |
| Cable USB de datos (no solo carga)     | Micro-USB en la Pico/Pico 2, USB-C en algunos clones — comprueba el conector de tu unidad. Muchos cables baratos son solo de carga y no sirven para programar la placa.                             |
| 2-3 cables jumper macho-macho (dupont) | Imprescindibles para el modo Setup y el modo sigiloso — se explican más abajo. No hace falta soldar nada.                                                                                           |
| Ordenador con Windows/macOS/Linux      | Para copiar los archivos la primera vez. Después de flashear no vuelve a hacer falta salvo para editar el payload.                                                                                  |

### Modelo 3D de la Raspberry Pi Pico BadUSB (proyecto Blender)

Antes de comprar o de ponerte con el firmware, esta es la réplica 1:1 de una Raspberry Pi Pico modelada en 3D — la placa, el conector micro-USB y la disposición de pines reproducidos a escala. Es contenido opcional, pensado para verla desde cualquier ángulo y hacerte una idea de las proporciones reales antes de decidirte, o simplemente por curiosidad. No hace falta para nada del montaje ni del firmware en sí — aquí no hay soldadura, la Pico se usa tal cual sale de fábrica.

**🧩 Modelo 3D interactivo:** [Raspberry\_Pi\_Pico\_BadUSB\_Model.glb](https://d1se0.github.io/hardwarehacking/models/badusb-pico/Raspberry_Pi_Pico_BadUSB_Model.glb)

_Modelo 3D interactivo — arrastra para rotar, rueda del ratón o pellizco para hacer zoom._

> ℹ️ **Si no ves el visor**
>
> El visor 3D necesita un navegador con WebGL (cualquier navegador de escritorio o móvil moderno lo soporta). Si por lo que sea no carga, tienes el archivo .glb, el modelo OBJ y el proyecto Blender completo descargables al final de esta sección.

#### Descarga el modelo 3D y el proyecto Blender

Tres formatos distintos según lo que necesites: el .glb ya optimizado para web (el mismo que usa el visor de arriba), el modelo en formato OBJ con sus texturas por si quieres abrirlo en otro software 3D, y el proyecto Blender original completo con materiales y escena tal cual se modeló.

* 🧊 **Modelo 3D optimizado para web (.glb)** — El mismo archivo que usa el visor de esta página — geometría comprimida (Draco) y texturas en WebP: [descargar](https://d1se0.github.io/hardwarehacking/models/badusb-pico/Raspberry_Pi_Pico_BadUSB_Model.glb)
* 🧊 **Modelo OBJ + texturas (.zip)** — badusb-pico-obj-model.zip (99.9MB) — model.obj + model.mtl + texturas, sin optimizar, para usar en otro software 3D. Alojado en GitHub Releases (ver nota debajo): [descargar](https://github.com/D1se0/hardwarehacking/releases/download/3d-assets-v1/badusb-pico-obj-model.zip)
* 🧊 **Proyecto Blender (.zip)** — badusb-pico-blender-project.zip (164MB) — proyecto original con materiales y escena tal cual se modeló. Alojado en GitHub Releases (ver nota debajo): [descargar](https://github.com/D1se0/hardwarehacking/releases/download/3d-assets-v1/badusb-pico-blender-project.zip)

> ℹ️ **Por qué estos enlaces van a GitHub Releases y no al propio sitio**
>
> Son archivos grandes (decenas de MB hasta un par de cientos) — alojarlos junto al resto del sitio hacía que el paquete publicado en GitHub Pages superara su límite de 1GB por despliegue. GitHub Releases no tiene ese problema (hasta 2GB por archivo, y no cuenta para el tamaño del despliegue de Pages), así que es donde viven estos dos. El resto de descargas de este artículo siguen sirviéndose desde el propio sitio con normalidad.

### Antes de empezar: por qué el código antiguo que encuentras por ahí ya no funciona

> ⚠️ **No mezcles archivos de tutoriales/fechas distintas**
>
> pico-ducky lleva varias revisiones desde que se hizo popular, y muchísimos tutoriales, gists y vídeos antiguos siguen enlazando versiones viejas de boot.py, code.py y duckyinpython.py. Esas versiones antiguas no soportan la selección de payload múltiple por pines (GP4/GP5/GP10/GP11), no traen el modo de exfiltración/ocultación de unidad que usa boot.py, no entienden funciones ni bucles WHILE en el Ducky Script, y en el caso de la Pico W no incluyen webapp.py ni wsgiserver.py (el panel web). Si mezclas un boot.py nuevo con un duckyinpython.py viejo (o viceversa, cogiendo archivos de sitios distintos), el resultado típico es que el dispositivo deja de respetar el modo Setup y lanza el payload antes de que puedas tocarlo, o directamente no arranca y se queda colgado con un traceback por el puerto serie. La solución es simple: coge siempre el conjunto completo de archivos .py de una misma versión — el ZIP de código fuente al final de esta página contiene exactamente eso, tal cual el repositorio oficial de dbisu/pico-ducky. El caso más habitual de esto es directamente olvidarse de un archivo entero: pins.py. Es una incorporación relativamente reciente del repositorio (define los pines del botón físico y de la selección de payload) y muchísimos tutoriales en vídeo — incluido el nuestro, grabado antes de esta revisión — no lo mencionan como paso independiente. Sin pins.py en la raíz de CIRCUITPY, code.py no consigue importarlo y el dispositivo no arranca el intérprete correctamente.

### Paso 1 — Descarga el firmware CircuitPython

CircuitPython es el firmware base que convierte la Pico en un intérprete de Python — pico-ducky corre encima de él. Descarga el archivo .uf2 que corresponda exactamente a tu placa (no valen los de otro modelo, aunque se parezcan):

* 🔧 **CircuitPython — Raspberry Pi Pico** (circuitpython.org/board/raspberry\_pi\_pico): [descargar](https://circuitpython.org/board/raspberry_pi_pico/)
* 🔧 **CircuitPython — Raspberry Pi Pico W** (circuitpython.org/board/raspberry\_pi\_pico\_w): [descargar](https://circuitpython.org/board/raspberry_pi_pico_w/)
* 🔧 **CircuitPython — Raspberry Pi Pico 2** (circuitpython.org/board/raspberry\_pi\_pico2): [descargar](https://circuitpython.org/board/raspberry_pi_pico2/)
* 🔧 **CircuitPython — Raspberry Pi Pico 2 W** (circuitpython.org/board/raspberry\_pi\_pico2\_w): [descargar](https://circuitpython.org/board/raspberry_pi_pico2_w/)

### Paso 2 — Flashea CircuitPython en la placa

1.  **Entra en modo bootloader (BOOTSEL).** Mantén pulsado el botón BOOTSEL de la placa y, sin soltarlo, conéctala al ordenador por USB. Suelta el botón un segundo después de conectarla. La placa aparece como una unidad de almacenamiento extraíble llamada RPI-RP2.

    ![Raspberry Pi Pico — cara frontal, con el botón BOOTSEL y el conector micro-USB](https://d1se0.github.io/hardwarehacking/images/badusb-pico/board-front.jpg)

    _Raspberry Pi Pico — cara frontal, con el botón BOOTSEL y el conector micro-USB._
2. **Copia el .uf2 a la unidad RPI-RP2.** Arrastra el archivo .uf2 descargado en el Paso 1 a la raíz de RPI-RP2 (o cópialo con el gestor de archivos, sin abrir nada dentro). La placa se reinicia sola en cuanto termina la copia.
3. **Comprueba que aparece como CIRCUITPY.** Tras el reinicio (1-2 segundos), la unidad RPI-RP2 desaparece y en su lugar aparece una nueva unidad llamada CIRCUITPY. Si no aparece, desconecta, repite el modo BOOTSEL y vuelve a copiar el .uf2 — normalmente es un problema de un .uf2 descargado a medias.

### Paso 3 — Copia las librerías de Adafruit

pico-ducky depende de varias librerías de la colección oficial de Adafruit para hablar HID, gestionar temporizadores y servir el panel web en la Pico W. Descarga el bundle correspondiente a tu versión de CircuitPython (la página de "Releases" siempre enlaza la última) y copia estas carpetas/archivos concretos de su subcarpeta lib/ a la carpeta lib/ de tu unidad CIRCUITPY (créala si no existe):

* 📦 **Adafruit CircuitPython Bundle (Releases)** — Descarga el .zip "mpy" más reciente para tu versión de CircuitPython: [ver releases](https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases)

| Copiar a lib/                      | Qué es                                                                      |
| ---------------------------------- | --------------------------------------------------------------------------- |
| adafruit\_hid/ (carpeta completa)  | Emulación de teclado/ratón USB — el corazón del "Bad" del BadUSB            |
| adafruit\_debouncer.mpy            | Antirrebote del botón físico y de los pines de selección de payload         |
| adafruit\_ticks.mpy                | Utilidad de temporización usada por el debouncer                            |
| asyncio/ (carpeta completa)        | Bucle asíncrono — lo usa el panel web de la Pico W (webapp.py)              |
| adafruit\_wsgi/ (carpeta completa) | Servidor WSGI mínimo — solo necesario si vas a usar la Pico W con panel web |

### Paso 4 — Copia el código de pico-ducky (boot.py, code.py, duckyinpython.py...)

Ahora copia estos archivos a la raíz de CIRCUITPY (no dentro de lib/) desde el ZIP de código fuente al final de esta página. Son el conjunto completo y actualizado del repositorio — recuerda el aviso de más arriba: no sustituyas ninguno por una versión de otro sitio.

| Archivo (raíz de CIRCUITPY) | Qué hace                                                                                                                                                                                             |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| boot.py                     | Se ejecuta antes que nada, en cada arranque. Decide si la Pico se muestra como unidad USB o se oculta, según el jumper de modo sigiloso (GP15) y si hay un modo de exfiltración activo en el payload |
| code.py                     | Punto de entrada principal de CircuitPython — arranca duckyinpython.py y gestiona el botón físico y los pines de selección de payload                                                                |
| duckyinpython.py            | El intérprete de Ducky Script en sí — parsea tu payload.dd línea a línea (o función a función) y llama a adafruit\_hid para "teclear" cada instrucción                                               |
| pins.py                     | Define qué pines físicos controlan el botón, el modo Setup y la selección entre hasta 4 payloads distintos                                                                                           |
| webapp.py                   | Solo Pico W — el panel web (editor y lanzador de payloads) servido en 192.168.4.1                                                                                                                    |
| wsgiserver.py               | Solo Pico W — el pequeño servidor WSGI sobre el que corre webapp.py                                                                                                                                  |

> 🛡️ **Aviso 2026 — falta pins.py y es la causa nº1 de que esto no arranque**
>
> Si has seguido el vídeo y el dispositivo no reacciona, revisa esto ANTES que cualquier otra cosa: pins.py tiene que estar copiado en la raíz de CIRCUITPY, junto a boot.py, code.py y duckyinpython.py — no dentro de lib/. En el momento de grabar el vídeo esto no hacía falta explicarlo aparte, pero pico-ducky lo añadió más adelante para gestionar el botón físico y la selección de payload por pines (GP4/GP5/GP10/GP11), y code.py ahora depende de él para arrancar. Sin este archivo, el dispositivo se queda mudo o lanza un traceback por el puerto serie nada más conectarlo — no es que hayas hecho algo mal en el resto de pasos, es literalmente un archivo que falta. Está incluido igualmente en el ZIP de código fuente de Descargas, al final de esta página, así que si lo descargaste de ahí ya lo tienes; el aviso es sobre todo para quien está copiando los archivos manualmente uno a uno desde el repositorio o desde una copia antigua guardada de antes.

* ⚠️ **pins.py — archivo directo en GitHub** — dbisu/pico-ducky — cópialo a la raíz de CIRCUITPY, no dentro de lib/: [ver archivo](https://github.com/dbisu/pico-ducky/blob/main/pins.py)

> ℹ️ **Solo si usas la Pico W**
>
> Crea además un archivo secrets.py en la raíz de CIRCUITPY con el nombre y contraseña de la red WiFi que creará la propia Pico W (no es tu red doméstica — es el punto de acceso que monta el dispositivo):

```python
secrets = { 'ssid' : "BadAPName", 'password' : "badpassword" }
```

### El modo Setup — imprescindible antes de tocar nada

Con el firmware y el payload de ejemplo ya en la placa, si la conectas tal cual a un ordenador, el payload se ejecuta automáticamente al cabo de medio segundo — es justo lo que se supone que tiene que hacer un BadUSB. El problema es que eso también pasa si lo que querías era simplemente editar el payload. Para poder tocar los archivos sin que la Pico intente "teclear" nada, hay que arrancarla en modo Setup: puentea con un cable jumper el pin 1 (GP0) con el pin 3 (GND) antes de conectarla al USB. Con ese jumper puesto, la Pico se comporta como una unidad USB normal y corriente en la que puedes editar payload.dd con cualquier editor de texto.

![Modo Setup: jumper entre el pin 1 (GP0) y el pin 3 (GND). Diagrama del repositorio oficial pico-ducky.](https://d1se0.github.io/hardwarehacking/images/badusb-pico/pico-ducky-setup-mode.jpg)

_Modo Setup: jumper entre el pin 1 (GP0) y el pin 3 (GND). Diagrama del repositorio oficial pico-ducky._

![Numeración de pines de la Raspberry Pi Pico (cara trasera) — útil para localizar GP0, GND y GP15 sin margen de error](https://d1se0.github.io/hardwarehacking/images/badusb-pico/board-back-pinout.jpg)

_Numeración de pines de la Raspberry Pi Pico (cara trasera) — útil para localizar GP0, GND y GP15 sin margen de error._

> 🛡️ **Si no pones el jumper, el payload se dispara**
>
> Sin el jumper de modo Setup, en cuanto conectes la Pico a tu propio ordenador para editarla, el payload configurado se ejecutará contra tu propia sesión — no hay confirmación ni aviso previo. Puentea GP0-GND siempre antes de conectarla a un PC en el que no quieras que se dispare el payload.

### Escribe tu payload — sintaxis Ducky Script

pico-ducky interpreta Ducky Script 1.0 y parte de la 3.0 (incluye FUNCTION y bucles WHILE, algo que las versiones antiguas del intérprete no soportaban — otro motivo más para no mezclar duckyinpython.py con uno viejo). El archivo se llama payload.dd y va en la raíz de CIRCUITPY. Este es el ejemplo "Hello World" que trae el propio repositorio — ábrelo, escríbelo o pégalo con la Pico en modo Setup:

```
REM Las siguientes cinco líneas abren el Bloc de notas en Windows y escriben "Hello World!"
GUI r
STRING notepad
ENTER
DELAY 250
STRING Hello World!
```

Y este es un ejemplo algo más avanzado usando una función y un bucle WHILE, tomado también de los ejemplos oficiales del repositorio:

```
REM Ejemplo de función
FUNCTION COUNTDOWN()
	REM Las siguientes cuatro líneas abren el Bloc de notas y escriben "Hello World!"
	GUI r
	DELAY 1000
	STRING notepad
	ENTER
	DELAY 2000
	STRING Hello World!
	ENTER
END_FUNCTION
COUNTDOWN()


VAR $TIME = 3
WHILE ($TIME > 0)
	STRING .
	DELAY 500
	STRING While Loop!!
	ENTER
END_WHILE
```

| Instrucción Ducky Script            | Qué hace                                                          |
| ----------------------------------- | ----------------------------------------------------------------- |
| REM texto                           | Comentario — se ignora al ejecutar                                |
| STRING texto                        | Escribe el texto literal, sin pulsar Enter al final               |
| ENTER                               | Pulsa la tecla Enter                                              |
| DELAY n                             | Pausa de n milisegundos                                           |
| GUI r                               | Tecla Windows/Cmd + otra tecla (aquí, Ejecutar)                   |
| CTRL ALT DEL                        | Combina modificadores separándolos con espacios                   |
| TAB / ESC                           | Navegación entre campos / cancelar                                |
| FUNCTION nombre() ... END\_FUNCTION | Agrupa instrucciones reutilizables — se invoca luego con nombre() |
| VAR $NOMBRE = valor                 | Declara una variable                                              |
| WHILE (cond) ... END\_WHILE         | Bucle mientras se cumpla la condición                             |

* 🐙 **Repositorio oficial de payloads — Hak5 USB Rubber Ducky** — Cientos de payloads de referencia en Ducky Script, organizados por objetivo/SO: [ver repositorio](https://github.com/hak5/usbrubberducky-payloads/tree/62b6492b7f92cc59bbba6d7b7965b227bf53af7e/payloads)
* 📄 **Ducky Script — guía "Hello World" oficial de Hak5** — Introducción a la sintaxis si nunca has escrito un payload: [leer guía](https://docs.hak5.org/hak5-usb-rubber-ducky/ducky-script-basics/hello-world)

### Ejecutar el payload — el ataque, y cómo recuperar el dispositivo después

Aquí está la diferencia clave frente a editar la Pico en tu propio ordenador: para lanzar el payload contra un equipo objetivo, la Pico tiene que estar SIN el jumper de modo Setup. El flujo completo es este:

1. **Escribe y guarda tu payload.dd con el jumper puesto.** Con GP0-GND puenteado, conecta la Pico a tu propio ordenador, edita payload.dd con el contenido que quieras ejecutar, guarda y expulsa la unidad de forma segura.
2. **Desconecta y retira el jumper.** Desconecta la Pico del USB y quita el cable jumper de los pines GP0-GND. Sin el jumper, la placa arrancará en modo "ataque" la próxima vez que se conecte.
3. **Conéctala al equipo objetivo.** Al conectarla, el sistema la reconoce como un teclado USB genérico (y, si el modo sigiloso no está activado, también como unidad de almacenamiento). Medio segundo después, duckyinpython.py empieza a "teclear" tu payload automáticamente — no hace falta ninguna acción por tu parte ni por parte de quien esté delante del equipo.
4. **Espera a que el payload termine su ejecución.** No desconectes la Pico a mitad de ejecución — deja que el script llegue a su última línea. El tiempo depende enteramente de lo que hayas programado (los DELAY que hayas puesto y cuántas acciones encadenes).
5. **Vuelve a poner el jumper de modo Setup ANTES de reconectarla a tu equipo.** Terminado el ataque, desconecta la Pico del equipo objetivo. Antes de volver a conectarla a tu propio ordenador — por ejemplo, para revisar resultados, cambiar el payload o repetir la prueba — coloca de nuevo el jumper GP0-GND. Si te olvidas, el mismo payload se disparará también contra tu propia sesión en cuanto la conectes.
6. **Revisa/modifica el payload y repite si hace falta.** Con el jumper puesto y la Pico ya en tu ordenador como unidad de almacenamiento normal, puedes editar payload.dd, sustituirlo por otro, o si tu payload generaba algún archivo de resultado (loot) en la propia unidad, es este el momento de copiarlo antes de repetir el ciclo.

> ℹ️ **Varios payloads en la misma Pico**
>
> pico-ducky admite hasta 4 payloads distintos guardados a la vez en la unidad — payload.dd, payload2.dd, payload3.dd y payload4.dd — seleccionables puenteando a GND uno de estos pines antes de conectar la placa al objetivo: GP4 (payload.dd), GP5 (payload2.dd), GP10 (payload3.dd) o GP11 (payload4.dd). Si no puenteas ninguno, se ejecuta el payload.dd por defecto.

### Modo sigiloso — que la Pico no aparezca como unidad USB en el objetivo

Por defecto, la Pico normal se muestra siempre como unidad de almacenamiento además de teclado — cómodo para editar, pero delator si el objetivo se fija en "Mi PC" y ve aparecer un pendrive nuevo justo cuando empieza a pasar algo raro. Puedes desactivar esa unidad de almacenamiento para que el dispositivo se comporte únicamente como teclado:

![Jumper de modo sigiloso: pin 18 (GND) con pin 20 (GPIO15). Diagrama del repositorio oficial pico-ducky.](https://d1se0.github.io/hardwarehacking/images/badusb-pico/pico-ducky-usb-stealth-mode.jpg)

_Jumper de modo sigiloso: pin 18 (GND) con pin 20 (GPIO15). Diagrama del repositorio oficial pico-ducky._

1. **Entra en modo Setup y copia tu payload.** Jumper en GP0-GND, conecta a tu PC, deja listo payload.dd tal como lo quieres para el ataque.
2. **Desconecta y cambia el jumper a GND-GPIO15.** Quita el jumper de GP0-GND. Pon un jumper nuevo entre el pin 18 (GND) y el pin 20 (GPIO15).
3. **Conecta al objetivo.** Con ese jumper puesto, la Pico ya no se anuncia como unidad de almacenamiento — solo como teclado HID. Ejecuta el payload con normalidad.
4. **Para volver a editarla, retira el jumper de GPIO15 y pon el de GP0-GND.** El modo sigiloso y el modo Setup usan jumpers distintos y no se combinan — para reprogramarla, siempre necesitas volver al modo Setup (GP0-GND).

> ⚠️ **El comportamiento por defecto es distinto entre Pico y Pico W**
>
> En una Pico normal, la unidad USB está visible por defecto (hay que puentear GND-GPIO15 para ocultarla, como se explica arriba). En una Pico W, es al revés: la unidad USB está OCULTA por defecto — para que el ordenador la vea como almacenamiento (por ejemplo, para editar payload.dd sin usar el panel web) necesitas puentear ese mismo jumper GND-GPIO15. En la Pico W lo habitual es no usar el jumper en absoluto y editar los payloads desde el panel web, que se explica en la siguiente sección.

### Solo Pico W — panel web para editar y lanzar payloads sin jumpers

Si usas una Pico W (o Pico 2 W) con webapp.py y wsgiserver.py copiados, no necesitas jumpers para nada del día a día: la placa monta su propio punto de acceso WiFi (el ssid/password que pusiste en secrets.py) en la dirección 192.168.4.1, puerto 80. Conéctate a esa red desde el móvil o el portátil y entra a la web para crear, editar y lanzar payloads directamente desde el navegador.

| Ruta               | Qué hace                                                                                                   |
| ------------------ | ---------------------------------------------------------------------------------------------------------- |
| /                  | Panel principal — lista de payloads guardados en la placa                                                  |
| /new               | Crear un payload nuevo                                                                                     |
| /ducky             | Editor con resaltado básico de Ducky Script                                                                |
| /edit/\<archivo>   | Editar un payload existente                                                                                |
| /write/\<archivo>  | Guardar los cambios de un payload                                                                          |
| /run/\<archivo>    | Lanzar la ejecución de un payload concreto                                                                 |
| /api/run/\<número> | Endpoint de API — lanza el payload por número de slot (1-4), útil para automatizar desde un script externo |

### Cambiar la distribución de teclado (ES, DE, FR...)

Por defecto, pico-ducky asume teclado US — si el equipo objetivo usa una distribución distinta (por ejemplo, ES), los caracteres con ñ, tildes o símbolos como \ y | pueden salir mal o en la posición equivocada. El propio proyecto Neradoc/Circuitpython\_Keyboard\_Layouts mantiene distribuciones adicionales listas para usar.

1. **Descarga el paquete de tu idioma.** En la página de releases del proyecto de layouts, busca el .zip llamado circuitpython-keyboard-layouts-py-XXXXXXXX.zip. Si tu idioma no está en el bundle, existe un generador online que crea el paquete al vuelo.
2. **Copia solo dos archivos a lib/.** Del zip descargado, copia keyboard\_layout\_win\_LANG.py y keycode\_win\_LANG.py (sustituyendo LANG por tu idioma, p.ej. es, de, fr) directamente a la carpeta lib/ de tu Pico — NO dentro de adafruit\_hid/, y sin cambiarles el nombre.
3. **Edita duckyinpython.py para usar el nuevo layout.** Comenta las dos líneas que importan el layout US y descomenta/añade las que apuntan a tu idioma, al principio del archivo:

```python
# from adafruit_hid.keyboard_layout_us import KeyboardLayoutUS as KeyboardLayout
# from adafruit_hid.keycode import Keycode

from keyboard_layout_win_es import KeyboardLayout
from keycode_win_es import Keycode
```

* ⌨️ **Neradoc/Circuitpython\_Keyboard\_Layouts (Releases)** — Distribuciones de teclado adicionales, listas para copiar a lib/: [ver releases](https://github.com/Neradoc/Circuitpython_Keyboard_Layouts/releases/latest)
* 🌐 **Generador online de layouts** — Si tu idioma no está en el bundle anterior: [abrir generador](https://www.neradoc.me/layouts/)
* 🔨 **PicoDuckyBuilder (herramienta de terceros)** — Convierte una Pico en blanco a pico-ducky de forma guiada — de ryo-yamada: [ver repositorio](https://github.com/ryo-yamada/PicoDuckyBuilder)

### Recuperar la Pico si se queda en un estado raro

Si tras algún cambio la placa deja de arrancar, se queda colgada, o CIRCUITPY deja de aparecer, se puede resetear por completo a fábrica y empezar de cero — no hay forma de "romperla" de manera permanente con software.

1. **Descarga flash\_nuke.uf2.** Es el firmware oficial de Raspberry Pi para borrar por completo la memoria flash de la RP2040/RP2350.
2. **Entra en modo BOOTSEL y cópialo.** Mantén BOOTSEL pulsado al conectar el USB (igual que en el Paso 2) y copia flash\_nuke.uf2 a RPI-RP2. Espera a que la placa se reinicie sola.
3. **Vuelve a flashear CircuitPython desde cero.** Tras el borrado, la placa queda en blanco. Repite el Paso 2 (CircuitPython) y el Paso 3-4 (librerías + código) de esta guía.

* 🧹 **flash\_nuke.uf2** — Firmware oficial de Raspberry Pi para borrar la flash por completo: [descargar](https://datasheets.raspberrypi.com/soft/flash_nuke.uf2)

### Depuración avanzada por puerto serie (Opcional)

Si algo falla y quieres ver exactamente qué traceback de Python está lanzando boot.py o code.py, puedes conectarte al puerto serie de la placa (útil sobre todo mientras editas duckyinpython.py o cambias de layout de teclado).

| Sistema | Cómo                                                                                                                           |
| ------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Windows | Usa PuTTY conectando por serie al puerto COM que le corresponda a la placa (normalmente COM3, pero puede variar)               |
| Linux   | `sudo apt install minicom`, y después `minicom -b 115200 -o -D /dev/ttyACM0` (ajusta ttyACM0 al que le corresponda a tu placa) |

### Solución de problemas

| Problema                                                | Causa probable / solución                                                                                                                                              |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No aparece RPI-RP2 al mantener BOOTSEL                  | El cable USB es solo de carga (sin líneas de datos), o no mantuviste el botón pulsado durante todo el proceso de conexión                                              |
| El payload se ejecuta solo al conectarla a mi propio PC | Te olvidaste del jumper de modo Setup (GP0-GND) — sin él, el ataque se dispara sobre cualquier equipo, incluido el tuyo                                                |
| No aparece CIRCUITPY tras copiar el .uf2                | Descarga incompleta del .uf2, o copiaste el archivo de otra placa (p. ej. el de Pico W en una Pico normal). Vuelve a entrar en BOOTSEL y repite                        |
| Traceback en pantalla / la placa no arranca bien        | Revisa que copiaste TODOS los .py del mismo ZIP de código fuente (ver el aviso de "código antiguo" más arriba) y que las carpetas de lib/ están completas, no a medias |
| Salen caracteres incorrectos (ñ, tildes, símbolos)      | El layout por defecto es US — sigue la sección de cambio de distribución de teclado más arriba                                                                         |
| En la Pico W no encuentro la red WiFi                   | Revisa que creaste secrets.py en la raíz con el ssid/password correctos y que webapp.py + wsgiserver.py + adafruit\_wsgi están copiados                                |
| El jumper de modo sigiloso no oculta/muestra la unidad  | Recuerda que el comportamiento por defecto es opuesto entre Pico y Pico W — revisa la nota correspondiente más arriba antes de asumir que está mal puenteado           |
| El antivirus/EDR del objetivo bloquea o alerta          | Comportamiento esperado: cualquier antivirus o EDR moderno puede detectar el patrón de inyección de teclado como posible BadUSB                                        |

### Galería de imágenes

![Raspberry Pi Pico — cara frontal, con el botón BOOTSEL y el conector micro-USB](https://d1se0.github.io/hardwarehacking/images/badusb-pico/board-front.jpg)

_Raspberry Pi Pico — cara frontal, con el botón BOOTSEL y el conector micro-USB._

![Cara trasera con el pinout completo serigrafiado — imprescindible para no confundir GP0, GND y GP15](https://d1se0.github.io/hardwarehacking/images/badusb-pico/board-back-pinout.jpg)

_Cara trasera con el pinout completo serigrafiado — imprescindible para no confundir GP0, GND y GP15._

### Payloads de ejemplo

Un pequeño paquete de payloads de prueba, inofensivos y con fines educativos (cosas como abrir el Bloc de notas y escribir un texto, o demostrar la sintaxis de funciones/bucles) para que pruebes el flujo completo de principio a fin antes de escribir los tuyos propios.

* 📦 **Payloads de prueba (.zip)** — Ejemplos inofensivos y éticos para practicar el flujo completo: [descargar](https://d1se0.github.io/hardwarehacking/downloads/badusb-pico/badusb-pico-payloads-demo.zip)

El código fuente completo de pico-ducky (boot.py, code.py, duckyinpython.py, pins.py, webapp.py, wsgiserver.py, ejemplos y documentación original), tal cual el repositorio oficial, listo para copiar a tu CIRCUITPY.

### 📥 Descargas y recursos

#### Firmware CircuitPython (por versión de placa)

* [CircuitPython — Raspberry Pi Pico](https://circuitpython.org/board/raspberry_pi_pico/)
* [CircuitPython — Raspberry Pi Pico W](https://circuitpython.org/board/raspberry_pi_pico_w/)
* [CircuitPython — Raspberry Pi Pico 2](https://circuitpython.org/board/raspberry_pi_pico2/)
* [CircuitPython — Raspberry Pi Pico 2 W](https://circuitpython.org/board/raspberry_pi_pico2_w/)

#### Librerías y bundle

* [Adafruit CircuitPython Bundle (Releases)](https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases) — descarga el .zip "mpy" más reciente para tu versión de CircuitPython

#### Código y archivos críticos de pico-ducky

* [Código fuente completo de pico-ducky (.zip)](https://d1se0.github.io/hardwarehacking/downloads/badusb-pico/badusb-pico-source-code.zip) — boot.py + code.py + duckyinpython.py + pins.py + webapp.py + wsgiserver.py + ejemplos
* [pins.py — archivo directo en GitHub](https://github.com/dbisu/pico-ducky/blob/main/pins.py) — cópialo a la raíz de CIRCUITPY, no dentro de lib/
* [Repositorio oficial en GitHub — dbisu/pico-ducky](https://github.com/dbisu/pico-ducky) — código fuente, issues y releases

#### Layouts de teclado

* [Neradoc/Circuitpython\_Keyboard\_Layouts (Releases)](https://github.com/Neradoc/Circuitpython_Keyboard_Layouts/releases/latest) — distribuciones de teclado adicionales, listas para copiar a lib/
* [Generador online de layouts](https://www.neradoc.me/layouts/) — si tu idioma no está en el bundle anterior
* [PicoDuckyBuilder (herramienta de terceros)](https://github.com/ryo-yamada/PicoDuckyBuilder) — convierte una Pico en blanco a pico-ducky de forma guiada, de ryo-yamada

#### Payloads de ejemplo y repositorio de referencia

* [Payloads de prueba (.zip)](https://d1se0.github.io/hardwarehacking/downloads/badusb-pico/badusb-pico-payloads-demo.zip) — ejemplos inofensivos y éticos para practicar el flujo completo
* [Repositorio oficial de payloads — Hak5 USB Rubber Ducky](https://github.com/hak5/usbrubberducky-payloads/tree/62b6492b7f92cc59bbba6d7b7965b227bf53af7e/payloads) — cientos de payloads de referencia en Ducky Script, organizados por objetivo/SO
* [Ducky Script — guía "Hello World" oficial de Hak5](https://docs.hak5.org/hak5-usb-rubber-ducky/ducky-script-basics/hello-world) — introducción a la sintaxis si nunca has escrito un payload

#### Herramienta de recuperación

* [flash\_nuke.uf2](https://datasheets.raspberrypi.com/soft/flash_nuke.uf2) — firmware oficial de Raspberry Pi para borrar la flash por completo

#### Modelo 3D (opcional)

* [Modelo 3D optimizado para web (.glb)](https://d1se0.github.io/hardwarehacking/models/badusb-pico/Raspberry_Pi_Pico_BadUSB_Model.glb)
* [Modelo OBJ + texturas (.zip)](https://github.com/D1se0/hardwarehacking/releases/download/3d-assets-v1/badusb-pico-obj-model.zip) — alojado en GitHub Releases
* [Proyecto Blender (.zip)](https://github.com/D1se0/hardwarehacking/releases/download/3d-assets-v1/badusb-pico-blender-project.zip) — alojado en GitHub Releases

> 🛠️ **Crédito:** Firmware pico-ducky, intérprete de Ducky Script y panel web de [dbisu (Dave Bailey) — repositorio en GitHub](https://github.com/dbisu/pico-ducky).

### ⚖️ Aviso legal y uso ético

> ⚠️ Este proyecto documenta un dispositivo de **inyección de teclado (BadUSB)**: una herramienta de pentesting/auditoría de seguridad y concienciación, no un juguete para usar contra terceros.

* 🛡️ **Úsalo únicamente en equipos propios**, o con **autorización explícita y por escrito** del propietario del equipo, en el contexto de una auditoría de seguridad legítima o con fines educativos en un entorno controlado.
* 🛡️ **Nunca conectes este dispositivo a un equipo de un tercero sin su consentimiento.** Hacerlo puede ser constitutivo de delito según la legislación aplicable (acceso no autorizado a sistemas informáticos, entre otros).
* 🛡️ Antes de cualquier prueba sobre equipos de una organización, asegúrate de contar con el alcance y la autorización firmada correspondientes (p. ej. un contrato de pentesting o una autorización interna de seguridad).
* 🛡️ Ten siempre presente el jumper de modo Setup (GP0-GND): sin él, el payload se ejecuta automáticamente contra el primer equipo al que conectes la placa, incluido el tuyo propio — revisa la sección El modo Setup antes de manipular el dispositivo.
* 🛡️ Los payloads de ejemplo incluidos en este artículo son deliberadamente inofensivos y están pensados solo para practicar el flujo de trabajo completo con fines educativos.

El autor de esta documentación y el proyecto original [pico-ducky de dbisu (Dave Bailey)](https://github.com/dbisu/pico-ducky) no se hacen responsables del uso indebido de esta información ni del hardware resultante. La responsabilidad de un uso legal y ético recae enteramente en quien construye y utiliza el dispositivo.
