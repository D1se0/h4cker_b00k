---
icon: cloud-question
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

# Método QUERY de HTTP

## El método HTTP QUERY

`QUERY` es el método HTTP que permite enviar una consulta en el cuerpo de la petición manteniendo la semántica segura e idempotente de `GET`. Fue estandarizado en junio de 2026 como RFC 10008, es el primer método nuevo del protocolo desde `PATCH` (2010) y resuelve un vacío que llevaba años improvisándose con `POST` y con URLs artificiales.

Este documento explica qué hace, cómo se diferencia de `GET` y `POST`, cómo lo negocian clientes y servidores, cómo funciona la caché y qué implicaciones tiene en seguridad.

### 1. Qué es QUERY

#### 1.1. Contexto y estandarización

| Dato                     | Valor                                               |
| ------------------------ | --------------------------------------------------- |
| Especificación           | RFC 10008, _The HTTP QUERY Method_                  |
| Estado                   | Standards Track (Proposed Standard)                 |
| Publicación              | Junio de 2026                                       |
| Autores                  | Julian Reschke, James Snell, Mike Bishop            |
| Grupo de trabajo         | IETF HTTPbis                                        |
| Origen                   | Taller HTTP de 2019 (reabierto por Asbjørn Ulsberg) |
| Registro                 | IANA, registro permanente de métodos HTTP           |
| Método estándar anterior | `PATCH` (RFC 5789, 2010)                            |

El problema de fondo se planteó en 2019: la web necesitaba consultar colecciones con filtros complejos sin meterlos en la URI y sin perder las garantías que hacen útiles a las cachés y a los reintentos automáticos. Se barajaron propuestas como un `GET` con cuerpo (_GET with body_) y un método `SEARCH`, que no prosperaron; la solución final llegó con el nombre `QUERY`.

#### 1.2. Qué problema resuelve

`GET` no tiene semántica definida para el cuerpo de la petición (`"no defined semantics"` en el propio RFC 9110), así que cualquier filtro debe viajar en la URI. Eso impone tres límites:

* Longitud práctica de la URL (navegadores y proxies cortan alrededor de 2.000–8.000 caracteres).
* Codificación incómoda de estructuras complejas (SQL, GraphQL, objetos JSON).
* Exposición del contenido de la consulta en logs, historial, cabecera `Referer` y proxies.

`POST` acepta cuerpo, pero no es seguro ni idempotente: un proxy no puede reintentarlo, una caché no puede reutilizar la respuesta y un cliente no puede repetirlo sin riesgo de duplicar efectos. Por eso se acabó usando `POST /search` para operaciones que en realidad eran de solo lectura.

`QUERY` cierra ese hueco: el cuerpo lleva la consulta y el método declara explícitamente que no modifica estado, que se puede repetir y que la respuesta es cacheable.

### 2. Sintaxis

```http
QUERY <request-target>["?"<query>] HTTP/1.1
```

* `<request-target>`: ruta absoluta (`/contacts`) contra un servidor de origen, o URL absoluta (`https://example.org/contacts`) contra un proxy.
* `<query>`: componente de consulta opcional. No define la consulta: solo ayuda a identificar el recurso. La consulta real es el contenido de la petición y su `Content-Type`.

El método exige cuerpo y exige `Content-Type`:

```http
QUERY /contacts HTTP/1.1
Host: example.org
Content-Type: application/x-www-form-urlencoded
Accept: application/json

select=surname,givenName,email&limit=10&email=%2A%40example.%2A
```

| Propiedad                     | Valor                                                |
| ----------------------------- | ---------------------------------------------------- |
| Lleva cuerpo                  | Sí (esperado, con semántica definida por el recurso) |
| Respuesta con cuerpo          | Sí                                                   |
| Seguro (_safe_)               | Sí                                                   |
| Idempotente                   | Sí                                                   |
| Cacheable                     | Sí                                                   |
| Permitido en formularios HTML | No                                                   |
| Método CORS-safelisted        | No                                                   |

### 3. Semántica

#### 3.1. Seguro (_safe_)

Un `QUERY` no pide ni provoca cambios en el recurso destino; solo pide procesar el contenido enviado y devolver el resultado. Esto permite a un intermediario reintentar la petición tras un fallo de conexión sin miedo a efectos parciales, algo imposible con `POST`.

#### 3.2. Idempotente

Repetir la misma petición `QUERY` con el mismo contenido produce el mismo efecto observable. La idempotencia no implica que el resultado sea idéntico en el tiempo: si los datos subyacentes cambian, la respuesta cambia; lo que garantiza es que no se acumulan efectos por repetir la operación.

#### 3.3. Cacheable

La respuesta a un `QUERY` es cacheable, con una particularidad decisiva: **la clave de caché debe incorporar el contenido de la petición y sus metadatos**, porque la URI ya no identifica la consulta. Una caché tiene que leer el cuerpo completo antes de poder buscar una respuesta almacenada, lo que la hace más costosa que cachear un `GET`, pero funcional.

#### 3.4. Cuerpo obligatorio y `Content-Type`

El contenido define la consulta, así que el servidor debe rechazar peticiones con `Content-Type` ausente o incoherente con el cuerpo. El RFC prohíbe explícitamente el _content sniffing_: el servidor no puede adivinar el tipo a partir del contenido para "arreglar" una cabecera errónea.

Esto tiene una consecuencia práctica importante: `QUERY` no define un lenguaje de consulta. El mismo endpoint puede aceptar un documento JSON con filtros, una sentencia SQL, una expresión JSONPath o un GraphQL; es el tipo MIME del cuerpo el que determina cómo interpretarlo.

### 4. Diferencias con GET y POST

#### 4.1. Tabla comparativa

| Característica                              | `GET`                         | `QUERY`                       | `POST`                         |
| ------------------------------------------- | ----------------------------- | ----------------------------- | ------------------------------ |
| Seguro                                      | Sí                            | Sí                            | Potencialmente no              |
| Idempotente                                 | Sí                            | Sí                            | Potencialmente no              |
| URI para la consulta                        | Sí (por definición)           | Opcional (`Location`)         | No                             |
| URI para el resultado                       | Opcional (`Content-Location`) | Opcional (`Content-Location`) | Opcional (`Content-Location`)  |
| Cacheable                                   | Sí                            | Sí                            | Solo para futuros `GET`/`HEAD` |
| Cuerpo con semántica definida               | No                            | Sí (según el recurso)         | Sí                             |
| Reintentable por un intermediario           | Sí                            | Sí                            | No de forma segura             |
| Apto para consultas grandes o estructuradas | Limitado por la URI           | Sí                            | Sí                             |
| Apto para crear o modificar                 | No                            | No                            | Sí                             |

#### 4.2. `QUERY` frente a `GET`

`GET` pide una representación del recurso identificado por la URI. `QUERY` pide que el recurso ejecute una operación de consulta dentro de su ámbito y devuelva el resultado.

| Aspecto                              | `GET`            | `QUERY`                                                    |
| ------------------------------------ | ---------------- | ---------------------------------------------------------- |
| Dónde viaja la consulta              | URI              | Cuerpo de la petición                                      |
| Límite de tamaño                     | Límite de la URI | Límite del cuerpo                                          |
| Enlaces y marcadores                 | Directos         | Solo si el servidor devuelve `Location`/`Content-Location` |
| Caché                                | Sencilla         | Posible, pero debe incluir el cuerpo en la clave           |
| Exposición en logs                   | Alta             | Menor                                                      |
| Formularios y navegación del usuario | Nativo           | No integrado                                               |

`QUERY` no sustituye a `GET`. Cuando la consulta cabe en una URL y no es sensible, `GET` sigue siendo mejor: la URL se puede compartir, marcar como favorita y cachear sin trabajo adicional.

#### 4.3. `QUERY` frente a `POST`

| Aspecto                 | `QUERY`                             | `POST`                                     |
| ----------------------- | ----------------------------------- | ------------------------------------------ |
| Efectos sobre el estado | Ninguno                             | Puede crearlos                             |
| Reintentos automáticos  | Seguros                             | Riesgo de duplicar operaciones             |
| Caché                   | Sí, con clave que incluye el cuerpo | Solo para `GET`/`HEAD` posteriores         |
| Redirecciones           | Conservan el método y el cuerpo     | `301`/`302` pueden degradar a `GET`        |
| Uso típico              | Búsquedas y filtros complejos       | Envío de formularios, creación de recursos |

La diferencia no es de forma (ambos llevan cuerpo) sino de contrato: `QUERY` declara por especificación lo que muchas APIs de búsqueda ya prometían de palabra. Gracias a eso, un CDN o un proxy puede cachear y reintentar sin acuerdos previos.

#### 4.4. Cuándo usar cada método

| Necesidad                                                         | Método recomendado                                |
| ----------------------------------------------------------------- | ------------------------------------------------- |
| Obtener un recurso por su URL, con filtros simples y no sensibles | `GET`                                             |
| Enviar una consulta grande o estructurada (SQL, GraphQL, JSON)    | `QUERY`                                           |
| Consulta con datos sensibles que no deben quedar en la URI        | `QUERY`                                           |
| Crear, modificar o procesar algo con efectos secundarios          | `POST` (o `PUT`/`PATCH`/`DELETE`)                 |
| Necesito resultado enlazable y reutilizable                       | `GET` o `QUERY` con `Location`/`Content-Location` |

### 5. Descubrimiento y negociación

#### 5.1. `OPTIONS` y `Allow`

La forma estándar de saber si un recurso admite `QUERY` es preguntar por sus opciones:

```http
OPTIONS /contacts HTTP/1.1
Host: example.org
```

```http
HTTP/1.1 200 OK
Allow: GET, QUERY, OPTIONS, HEAD
```

Si el cliente envía `QUERY` sin comprobar antes, el servidor responderá `405 Method Not Allowed` acompañado de `Allow` con los métodos que sí admite.

#### 5.2. `Accept-Query`

El encabezado de respuesta `Accept-Query` indica que el recurso soporta `QUERY` y qué formatos de consulta acepta. Es un campo estructurado (Structured Fields, tipo Lista) y su sintaxis admite tokens y cadenas, con parámetros opcionales:

```http
HTTP/1.1 200 OK
Allow: GET, QUERY, OPTIONS, HEAD
Accept-Query: "application/jsonpath", application/sql;charset="UTF-8"
```

Detalles relevantes:

* A diferencia de `Accept`, `Accept-Query` lo envía el **servidor**, no el cliente.
* Los valores se pueden escribir como token o como cadena entrecomillada, sin diferencia semántica.
* Admite comodines `*/*` y `type/*`.
* El orden de la lista no significa preferencia.
* Se aplica a todas las URI del servidor con la misma ruta, ignorando el componente de consulta.
* Si llegan valores distintos para el mismo recurso, prevalece el más reciente que siga siendo fresco.
* Es el equivalente de `Accept-Post` y `Accept-Patch`, pero combinando en un solo campo el soporte del método y los formatos.
* Un lugar natural para incluirlo es la respuesta `415 Unsupported Media Type`.

#### 5.3. Alternativa sin descubrimiento previo

Un cliente puede enviar directamente su `QUERY` con el formato que prefiera. Si el tipo no es aceptado, la respuesta `415` puede incluir `Accept` con los formatos que el recurso sí admite, o `Accept-Query`, y el cliente reintenta con uno válido.

### 6. Errores propios del método

| Código                       | Cuándo se devuelve                                                                                                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `400 Bad Request`            | Falta información de tipo, o el `Content-Type` declarado no concuerda con el contenido                                                                                    |
| `405 Method Not Allowed`     | El recurso no implementa `QUERY`; se acompaña de `Allow`                                                                                                                  |
| `406 Not Acceptable`         | El cliente pide con `Accept` un formato de respuesta que el recurso no puede producir                                                                                     |
| `415 Unsupported Media Type` | El tipo de la consulta no está soportado, incluido el caso de un tipo válido pero sin significado como consulta para ese recurso                                          |
| `422 Unprocessable Content`  | El tipo se entiende y el contenido le corresponde, pero la consulta no se puede procesar (por ejemplo, SQL sintácticamente correcto que referencia una tabla inexistente) |

La distinción entre `400` y `415` es la que más se falla al implementar: sin `Content-Type` correcto no se llega a evaluar el formato, por eso `400` va primero; un formato desconocido es `415`; y un formato conocido con una consulta imposible es `422`.

### 7. Recursos equivalentes

El RFC modela cada `QUERY` como si existiera un recurso equivalente accesible por `GET` que representa la combinación de destino y contenido. Ese recurso existe conceptualmente siempre, pero el servidor no está obligado a darle una URI.

Cuando el servidor sí le asigna URI, puede comunicar dos cosas distintas en la respuesta:

| Cabecera           | Qué identifica                                       | Efecto de un `GET` posterior                         |
| ------------------ | ---------------------------------------------------- | ---------------------------------------------------- |
| `Content-Location` | Una copia **del resultado** de esa consulta concreta | Devuelve exactamente el mismo resultado almacenado   |
| `Location`         | El **recurso equivalente**                           | Vuelve a ejecutar la consulta con los datos actuales |

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Location: /contacts/stored-results/17
Location: /contacts/stored-queries/42
Last-Modified: Sat, 25 Aug 2012 23:34:45 GMT

[
  {
    "surname": "Smith",
    "givenName": "John",
    "email": "smith@example.org"
  },
  {
    "surname": "Jones",
    "givenName": "Sally",
    "email": "sally.jones@example.com"
  }
]
```

Consecuencias prácticas:

* Un `GET` a `Content-Location` devuelve el resultado congelado; útil para compartir una vista concreta.
* Un `GET` a `Location` repite la consulta contra datos actuales; el resultado puede ser distinto.
* Ninguna de las dos URI es necesariamente permanente: si falla, el cliente siempre puede repetir el `QUERY` original con su cuerpo.
* El servidor debe generar esas URI sin incrustar partes sensibles de la consulta; de lo contrario reintroduce en la URL exactamente lo que `QUERY` pretendía evitar.

### 8. Redirecciones

A diferencia de `POST`, cuyo método puede degradarse a `GET` tras un `301` o `302`, `QUERY` conserva el método y el contenido en todos los casos:

| Código                   | Comportamiento con `QUERY`                                            |
| ------------------------ | --------------------------------------------------------------------- |
| `301 Moved Permanently`  | Repetir `QUERY` con el mismo cuerpo en la nueva URI                   |
| `302 Found`              | Repetir `QUERY` con el mismo cuerpo en la nueva URI                   |
| `307 Temporary Redirect` | Repetir `QUERY` con el mismo cuerpo en la nueva URI                   |
| `308 Permanent Redirect` | Repetir `QUERY` con el mismo cuerpo en la nueva URI                   |
| `303 See Other`          | Cambiar a `GET` sobre la URI de `Location`, que devuelve el resultado |

El `303` es la vía habitual para que un servidor delegue la respuesta: no incluye el resultado en la propia redirección, sino que entrega una URI accesible por `GET`, apta para cachear y compartir.

### 9. Peticiones condicionales

La representación seleccionada de un `QUERY` es la misma que la de un `GET` a su recurso equivalente, por lo que las cabeceras condicionales funcionan sin cambios:

```http
QUERY /feed HTTP/1.1
Host: www.example.re
Content-Type: application/x-www-form-urlencoded
If-None-Match: "v42"

topic=http&since=2025-01-01
```

```http
HTTP/1.1 304 Not Modified
ETag: "v42"
```

Esto permite repetir consultas costosas sin volver a transferir un resultado que no ha cambiado, usando `If-None-Match`, `If-Modified-Since` y el resto del mecanismo estándar de validadores.

### 10. Caché

Reglas que impone el RFC y que diferencian a `QUERY` de `GET`:

1. La respuesta es cacheable.
2. La clave de caché **debe** incluir el contenido de la petición y sus metadatos asociados.
3. La caché debe leer el cuerpo completo antes de intentar emparejar una respuesta.
4. Las cachés pueden normalizar diferencias semánticamente irrelevantes antes de calcular la clave (por ejemplo, descomprimir un `Content-Encoding` o normalizar según las reglas del tipo MIME).
5. Esa normalización solo es segura si coincide con cómo interpreta el contenido el propio recurso; una normalización distinta puede hacer que dos peticiones diferentes compartan clave y devolver una respuesta equivocada.
6. Los servidores cuya respuesta depende del contenido lo declaran con `Vary`.

```http
Vary: Accept-Query, Content-Encoding, Content-Type
```

7. Un cliente que necesite impedir la normalización puede enviar `Cache-Control: no-transform`, aunque la directiva es solo indicativa.
8. Si la respuesta trae `Location`, el cliente puede cambiar a `GET` para las siguientes peticiones y aprovechar la caché ordinaria de `GET`, mucho más barata.

Comparativa de coste: cachear `GET` exige indexar por URI; cachear `QUERY` exige leer el cuerpo, calcular una clave sobre él y normalizar de forma coherente con el origen. Es viable, pero no gratuito.

### 11. CORS

`QUERY` no es un método CORS-safelisted. Una petición `QUERY` cross-origin dispara un _preflight_ `OPTIONS`, igual que cualquier otro método no simple, y el servidor debe autorizarlo con las cabeceras `Access-Control-Allow-Methods` y `Access-Control-Allow-Headers` correspondientes, incluyendo `Content-Type`.

### 12. Rangos

La semántica de `Range` es la misma que en `GET`, pero aporta poco: los formatos de consulta suelen paginar por sí mismos (por ejemplo `FETCH FIRST ... ROWS ONLY` en SQL o un campo `limit` en JSON), por lo que la paginación a nivel de formato sustituye a las peticiones por rangos de bytes.

### 13. Ejemplos

#### 13.1. Consulta SQL

```http
QUERY /contacts HTTP/1.1
Host: example.org
Content-Type: application/sql
Accept: application/json

SELECT surname, email FROM contacts LIMIT 10
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

[
  {"surname": "Smith", "email": "smith@example.org"},
  {"surname": "Jones", "email": "sally.jones@example.com"}
]
```

#### 13.2. Consulta sobre una colección con filtros

```http
QUERY /contacts HTTP/1.1
Host: example.org
Content-Type: application/x-www-form-urlencoded
Accept: application/json

select=surname,givenName,email&limit=10&email=%2A%40example.%2A
```

#### 13.3. Consulta GraphQL

```http
QUERY /api/graphql HTTP/1.1
Host: api.example.re
Content-Type: application/graphql

{
  users(role: "admin") {
    id
    name
    email
  }
}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Location: /api/graphql/results/a7f3

{"data":{"users":[{"id":"1","name":"Ada","email":"ada@example.re"}]}}
```

#### 13.4. Filtro estructurado en JSON

```http
QUERY /api/v1/pedidos HTTP/1.1
Host: api.ejemplo.com
Content-Type: application/json
Accept: application/json
Accept-Query: application/json

{
  "filtro": {
    "estado": ["pendiente", "enviado"],
    "importe_min": 100,
    "creado_desde": "2026-01-01"
  },
  "orden": [{"campo": "creado", "dir": "desc"}],
  "limite": 50
}
```

#### 13.5. Redirección a un resultado cacheable

```http
QUERY /search HTTP/1.1
Host: www.example.re
Content-Type: application/x-www-form-urlencoded

q=distributed+systems&category=books&year=2025&sort=relevance&lang=en&format=hardcover
```

```http
HTTP/1.1 303 See Other
Location: /search/results/b8e2
```

#### 13.6. Con `curl`

```bash
curl -i -X QUERY https://api.ejemplo.com/api/v1/pedidos \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  --data @filtro.json
```

#### 13.7. Con `fetch` en JavaScript

```js
const res = await fetch("https://api.ejemplo.com/api/v1/pedidos", {
  method: "QUERY",
  headers: {
    "Content-Type": "application/json",
    Accept: "application/json",
  },
  body: JSON.stringify({
    filtro: { estado: ["pendiente", "enviado"], importe_min: 100 },
    limite: 50,
  }),
});

if (res.status === 415) {
  console.warn("Formato no soportado:", res.headers.get("accept-query"));
} else if (res.ok) {
  const datos = await res.json();
  console.log(datos);
}
```

Dos detalles de `fetch` que provocan errores reales:

* El nombre debe ir en mayúsculas (`method: "QUERY"`). `fetch` solo normaliza los seis métodos clásicos; `method: "query"` llega al servidor en minúsculas y no coincide con la comprobación exacta de `QUERY`.
* Como no es un método safelisted, en cross-origin habrá preflight `OPTIONS` previo.

### 14. Seguridad

#### 14.1. Ventaja principal: menos exposición

Las URI se registran y se procesan en muchos más puntos que el cuerpo de una petición: proxies, balanceadores, logs de acceso, historial del navegador, cabecera `Referer`, sistemas de analítica. Mover la consulta al cuerpo reduce esa huella, y el RFC presenta precisamente el argumento de los logs como propiedad de seguridad central del método.

Casos donde esto importa: búsquedas por identificadores internos, consultas con datos personales, filtros que revelan estructura de negocio o términos de una investigación.

#### 14.2. Riesgos a vigilar

| Riesgo                                    | Descripción                                                                                      | Mitigación                                                                     |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| URIs de resultado con datos sensibles     | Si el servidor genera `Location`/`Content-Location` incluyendo la consulta, se pierde la ventaja | Generar identificadores opacos, no derivados del contenido literal             |
| Envenenamiento de caché por normalización | Una caché que normaliza distinto al origen puede servir la respuesta de otra consulta            | Declarar `Vary` correctamente; no normalizar en el origen de forma divergente  |
| Inyección en el lenguaje de consulta      | El cuerpo llega a un motor SQL/GraphQL/JSONPath                                                  | Validación estricta, consultas parametrizadas, listas blancas de campos        |
| Confusión de métodos en el servidor       | Middleware que asume "cuerpo = `POST`" y aplica validaciones de escritura o salta autenticación  | Tratar `QUERY` como método de lectura en el enrutado y en el control de acceso |
| Reintentos amplificados                   | Clientes y CDN reintentan sin límite porque el método es idempotente                             | Limitar concurrencia y aplicar cuotas por cliente                              |
| Divulgación por respuestas de error       | `422` con detalle del esquema o de las tablas existentes                                         | Mensajes genéricos en producción y trazas solo en logs internos                |

#### 14.3. Qué no resuelve `QUERY`

`QUERY` no autentica, no autoriza y no cifra nada distinto de lo que ya hace TLS. Sigue siendo obligatorio validar permisos sobre los datos consultados: que el método sea seguro no significa que el resultado sea público. Tampoco sustituye a la limitación de tasa ni protege frente a consultas costosas; de hecho, al facilitar consultas más complejas, puede aumentar el riesgo de agotamiento de recursos.

### 15. Errores y trampas comunes

| Error                                                  | Por qué ocurre                                                          | Corrección                                                          |
| ------------------------------------------------------ | ----------------------------------------------------------------------- | ------------------------------------------------------------------- |
| El servidor responde `400` siempre                     | Se envía cuerpo sin `Content-Type`                                      | Incluir siempre el tipo exacto de la consulta                       |
| El servidor responde `415` con un tipo válido          | El recurso no acepta ese lenguaje de consulta                           | Consultar `Accept-Query` o `Allow` antes, o leer `Accept` del `415` |
| `fetch` recibe `405`                                   | El nombre del método se envió en minúsculas                             | Usar `method: "QUERY"`                                              |
| Las respuestas no se cachean                           | La caché no incorpora el cuerpo a la clave o la respuesta no lo declara | Añadir `Vary` y cabeceras de caché coherentes                       |
| Dos consultas distintas devuelven lo mismo desde caché | Normalización incorrecta del contenido                                  | Revisar la normalización y las directivas `no-transform`            |
| El resultado enlazado caduca                           | `Location`/`Content-Location` son temporales                            | Volver al `QUERY` original con su cuerpo                            |
| Falla el preflight CORS                                | Faltan `Content-Type` o `QUERY` en `Access-Control-Allow-*`             | Autorizar método y cabeceras en el servidor                         |

### 16. Buenas prácticas

* Aceptar solo los tipos de consulta estrictamente necesarios y anunciarlos con `Accept-Query`.
* Rechazar `Content-Type` ausente o incoherente; no intentar adivinar el tipo.
* Devolver errores distintos y correctos: `400`, `415`, `422` y `406` no son intercambiables.
* Ofrecer `Location` o `Content-Location` cuando el resultado sea reutilizable, con URI opacas.
* Declarar `Vary` cuando la respuesta dependa del contenido o de cabeceras de negociación.
* Mantener la consulta en el cuerpo también en logs internos solo cuando sea necesario; enmascarar datos personales.
* No usar `QUERY` para operaciones con efectos: si algo escribe, es `POST`, `PUT`, `PATCH` o `DELETE`.
* Documentar el contrato del endpoint: tipos aceptados, forma del cuerpo, códigos de error y política de caché.

### 17. Estado de adopción

* El método tiene registro permanente en IANA desde junio de 2026 y es un estándar de la IETF.
* Los navegadores no lo integran en formularios ni en la navegación del usuario, pero `fetch()` puede enviarlo: el Fetch Standard solo prohíbe `CONNECT`, `TRACE` y `TRACK`.
* El soporte en servidores, frameworks y CDN es progresivo y depende de cada implementación; conviene comprobar el comportamiento real (caché, preflight, redirecciones) antes de depender de él en producción.
* `Accept-Query` se estandarizó junto al método y tiene registro propio en IANA.

### 18. Referencias

* RFC 10008 — The HTTP QUERY Method: [https://www.rfc-editor.org/rfc/rfc10008](https://www.rfc-editor.org/rfc/rfc10008)
* RFC 9110 — HTTP Semantics: [https://www.rfc-editor.org/rfc/rfc9110](https://www.rfc-editor.org/rfc/rfc9110)
* RFC 9111 — HTTP Caching: [https://www.rfc-editor.org/rfc/rfc9111](https://www.rfc-editor.org/rfc/rfc9111)
* `Accept-Query` (IANA / MDN): [https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Accept-Query](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Accept-Query)
* Método `QUERY` (MDN): [https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/QUERY](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/QUERY)
* Fetch Standard — métodos y normalización: [https://fetch.spec.whatwg.org/](https://fetch.spec.whatwg.org/)
