---
icon: windows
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

# Bypass Login Windows

### Índice

* Introducción
* Desarrollo de la práctica
  * 1\. OBJETIVO DE LA PRÁCTICA
  * 2\. PREPARACIÓN DEL ENTORNO
  * 3\. ACCESO AL ENTORNO DE RECUPERACIÓN DE WINDOWS
  * 4\. APERTURA DEL EDITOR DEL REGISTRO
  * 5\. LOCALIZACIÓN DEL HIVE SYSTEM
  * 6\. CARGA DEL SUBÁRBOL SYSTEM
  * 7\. ANÁLISIS DE LOS PARÁMETROS DE ARRANQUE
  * 8.1. CmdLine
  * 8.2. SetupType
  * 8.3. Análisis de seguridad
  * 8\. DESCARGA DEL SUBÁRBOL
  * 9\. COMPROBACIÓN DEL ARRANQUE DE WINDOWS
  * 10\. ANÁLISIS DE SEGURIDAD Y MITIGACIONES
* Conclusiones

### Introducción

Esta práctica gira en torno al registro de Windows 11 visto desde fuera del propio sistema, concretamente desde el Entorno de Recuperación (WinRE). Analizamos cómo llegar al Editor del Registro (regedit.exe) sin iniciar sesión, cómo cargar subárboles del registro y qué guarda realmente el hive SYSTEM, poniendo el foco en los parámetros CmdLine y SetupType, que están detrás de ciertos procesos de configuración y arranque de Windows. La idea es entender cómo se puede tocar la configuración de una instalación de Windows sin arrancarla, identificar los archivos donde vive el registro y valorar qué consecuencias tiene modificarlos en el comportamiento del sistema. Todo el trabajo se hizo sobre una máquina virtual con Windows 11 en VMware Workstation, usando únicamente herramientas del propio sistema (WinRE, el Símbolo del sistema y el Editor del Registro) y en un entorno local aislado con fines formativos. Cerramos el recorrido revisando los riesgos de manipular el registro offline y las protecciones que lo impiden: BitLocker, Secure Boot y TPM.

### Desarrollo de la práctica

#### 1. OBJETIVO DE LA PRÁCTICA

El objetivo de esta práctica es estudiar cómo podemos acceder al registro de Windows 11 desde un entorno externo al sistema operativo, cargar un subárbol del registro, analizar sus parámetros y comprender cómo determinadas modificaciones pueden afectar al proceso de arranque.

Durante la práctica trabajaremos específicamente con el hive SYSTEM, prestando especial atención a los parámetros CmdLine y SetupType.

También analizaremos los riesgos de seguridad que supone permitir modificaciones offline del registro y la importancia de proteger el arranque del sistema.

#### 2. PREPARACIÓN DEL ENTORNO

Antes de comenzar, debemos disponer de una máquina virtual con Windows 11 instalado.

Paso 1. Iniciamos VMware Workstation o VirtualBox y seleccionamos la máquina virtual correspondiente a Windows 11.

Paso 2. Creamos una instantánea (snapshot) para poder recuperar el estado original del sistema en caso de que alguna modificación provoque errores.

Paso 3. Comprobamos que podemos iniciar Windows correctamente y que disponemos de una cuenta de laboratorio.

#### 3. ACCESO AL ENTORNO DE RECUPERACIÓN DE WINDOWS

Windows Recovery Environment (WinRE) es un entorno independiente que permite realizar tareas de diagnóstico, reparación y recuperación del sistema operativo.

Paso 1. Accedemos a las opciones de recuperación de Windows (Manteniendo Shift le pulsaremos reinciiar Windows).

Paso 2. Entramos en el apartado de solución de problemas.

Paso 3. Accedemos a las opciones avanzadas.

Desde este menú podemos encontrar diferentes herramientas, entre ellas el Símbolo del sistema.

#### 4. APERTURA DEL EDITOR DEL REGISTRO

Desde el entorno de recuperación podemos utilizar el Editor del Registro para analizar las estructuras de configuración de Windows.

Paso 1. Iniciamos el Editor del Registro mediante:

regedit.exe

Paso 2. Esperamos a que se abra la interfaz gráfica del Editor del Registro.

En este punto podremos observar las diferentes ramas principales del registro.

Entre ellas encontramos:

* HKEY\_CLASSES\_ROOT.
* HKEY\_CURRENT\_USER.
* HKEY\_LOCAL\_MACHINE.
* HKEY\_USERS.
* HKEY\_CURRENT\_CONFIG.

Le daremos a “Cargar subárbol” para poder cargar el “SYSTEM”

#### 5. LOCALIZACIÓN DEL HIVE SYSTEM

El hive SYSTEM contiene información fundamental para el funcionamiento de Windows.

Su ubicación habitual es:

```
C:\Windows\System32\config\SYSTEM
```

Sin embargo, al trabajar desde el entorno de recuperación, debemos utilizar la letra de unidad que hayamos identificado anteriormente.

Por ejemplo:

```
G:\Windows\System32\config\SYSTEM
```

Este archivo contiene información relacionada con:

* Servicios del sistema.
* Controladores.
* Configuración del hardware.
* Parámetros de inicio.
* Configuración del sistema operativo.

#### 6. CARGA DEL SUBÁRBOL SYSTEM

El Editor del Registro permite cargar archivos de registro almacenados en disco mediante la función Cargar subárbol.

Esta funcionalidad permite trabajar con el registro de una instalación de Windows que no se encuentra iniciada.

Paso 1. En el Editor del Registro, seleccionamos la rama HKEY\_LOCAL\_MACHINE.

Paso 2. Accedemos al menú Archivo.

Paso 3. Seleccionamos la opción Cargar subárbol.

Paso 4. Localizamos el archivo SYSTEM de la instalación de Windows.

Paso 5. Asignamos un nombre temporal al subárbol para identificarlo durante el análisis.

Por ejemplo:

`prueba`

El nombre utilizado es temporal y sirve para distinguir el hive cargado de las ramas pertenecientes al entorno de recuperación.

#### 7. ANÁLISIS DE LOS PARÁMETROS DE ARRANQUE

Una vez cargado el hive, podemos analizar diferentes configuraciones relacionadas con el inicio de Windows.

En particular, estudiaremos dos parámetros:

#### 8.1. CmdLine

Este parámetro está relacionado con la línea de comandos utilizada en determinados escenarios de inicio y configuración de Windows.

El ejecutable:

cmd.exe

Corresponde al intérprete de comandos de Windows.

#### 8.2. SetupType

Este parámetro almacena información relacionada con determinados modos especiales de configuración e inicio del sistema.

Su interpretación depende del contexto de arranque y de la configuración del sistema.

#### 8.3. Análisis de seguridad

La alteración conjunta de estos parámetros puede afectar al comportamiento del inicio de Windows y permitir la ejecución de procesos en contextos privilegiados.

Por este motivo, cualquier modificación debe realizarse únicamente en un laboratorio autorizado y debe analizarse desde el punto de vista de la seguridad del arranque.

Inspección de los parámetros relacionados con el inicio del sistema

#### 8. DESCARGA DEL SUBÁRBOL

Una vez finalizado el análisis del hive SYSTEM, debemos descargar el subárbol para cerrar correctamente la operación.

Paso 1. Seleccionamos la rama temporal que se ha creado durante la carga del hive.

Paso 2. Accedemos al menú Archivo.

Paso 3. Seleccionamos Descargar subárbol.

Paso 4. Confirmamos la operación.

Esta acción permite finalizar el acceso al subárbol cargado y cerrar la estructura del registro offline.

Es importante realizar correctamente esta operación antes de abandonar el Editor del Registro.

#### 9. COMPROBACIÓN DEL ARRANQUE DE WINDOWS

Una vez finalizado el análisis del registro, debemos comprobar que el sistema continúa iniciándose correctamente.

Paso 1. Cerramos el Editor del Registro.

Paso 2. Salimos del entorno de recuperación.

Paso 3. Seleccionamos la opción Continuar para iniciar Windows 11.

Paso 4. Comprobamos que el sistema operativo arranca correctamente y que se mantiene el comportamiento esperado.

#### 10. ANÁLISIS DE SEGURIDAD Y MITIGACIONES

La posibilidad de modificar archivos del registro desde un entorno externo supone un riesgo cuando un dispositivo no dispone de las protecciones adecuadas.

Entre las principales medidas de protección encontramos:

`BitLocker`

Permite cifrar la unidad del sistema y proteger la información almacenada frente a accesos offline no autorizados.

```
Secure Boot
```

Permite verificar los componentes utilizados durante el proceso de arranque mediante mecanismos de confianza UEFI.

`TPM`

Proporciona funcionalidades de almacenamiento y protección de claves criptográficas.

Protección física

Es importante impedir que personas no autorizadas puedan acceder físicamente al dispositivo o iniciar otros entornos operativos.

### Conclusiones

La práctica nos ha servido para ver por dentro cómo funciona el registro de Windows 11 y hasta dónde se puede llegar desde WinRE sin arrancar el sistema. Aprendimos a localizar los archivos que guardan los distintos hives, a cargar y descargar subárboles con el Editor del Registro y a leer parámetros del arranque como CmdLine y SetupType, que al principio suenan a chino y acaban teniendo bastante sentido cuando ves el sistema arrancando delante de ti. La dificultad más pesada fue, sin duda, identificar en qué partición estaba la instalación de Windows, porque las letras de unidad cambian al entrar en el entorno de recuperación y lo que en un arranque normal es C:, ahí puede ser G:. Perdimos un buen rato probando letras hasta dar con la buena. También nos llevamos el aviso de que cargar y descargar el subárbol hay que hacerlo con cuidado y en orden: si lo dejas a medias, puedes acabar con un hive tocado y el arranque dando problemas. Desde el punto de vista de la ciberseguridad, lo que más claro nos quedó es lo que implica tener acceso físico a un equipo. Con el disco en la mano y sin cifrar, cualquiera puede montar el registro offline, cambiar lo que le interese y devolverlo sin que el usuario note nada; de hecho, es justo el modelo que usan muchas técnicas de persistencia. Ahí es donde cobran todo el sentido BitLocker, Secure Boot y TPM: no evitan que te toquen el equipo, pero sí que ese acceso se traduzca en una modificación silenciosa del arranque. Como líneas de trabajo nos gustaría seguir por el análisis forense del registro, que da muchísimo juego: estudiar otros hives como SAM y SOFTWARE, ver qué rastro dejan los cambios y cómo se pueden correlacionar con eventos del sistema, e investigar los mecanismos de autenticación de Windows para entender qué se puede y qué no se puede alterar offline. También nos parece interesante repetir las pruebas con distintas configuraciones de máquina virtual para comparar cómo cambia el resultado. En resumen, la práctica ha cumplido su objetivo: ahora sabemos cómo se administra el registro de Windows desde fuera, qué archivos hay detrás y por qué proteger el arranque no es un detalle menor sino una de las primeras líneas de defensa de cualquier equipo.
