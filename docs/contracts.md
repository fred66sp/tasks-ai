# Contratos del producto

Formas de datos y acuerdos de interfaz que no se pueden romper: el modelo, la salida
en JSON, la API, los eventos, las referencias, el settings y la integración con el
agente. Los requisitos están en `PRD.md` y el diseño en `architecture.md`.

## 1. Modelo de datos

Claves sustitutas enteras, nunca reutilizadas. Los nombres de campo son los del
código, en inglés.

### Tarea

| Campo | Tipo | Notas |
|---|---|---|
| `id` | entero | Clave. Identidad interna, no se presenta |
| `title` | texto | Obligatorio |
| `description` | texto | Opcional |
| `status` | enumerado | `open`, `in_progress`, `done`. Bloqueada no se guarda: se deriva |
| `blocked` | booleano | Se calcula desde las dependencias y no se almacena: cierto cuando la tarea tiene algún bloqueante que no está en `done` |
| `priority` | entero | Rango de `0` a `3`, por omisión `2` |
| `assignee` | texto | Opcional; sin él, la tarea nace con `person` de los ajustes, si lo hay |
| `parent_id` | entero | Número interno de la tarea padre, opcional: es la identidad que cruza la frontera, y de él el cliente deriva la referencia visible del padre |
| `created_at` | fecha y hora | En UTC |
| `updated_at` | fecha y hora | En UTC |
| `close_reason` | enumerado | `done`, `duplicate`, `absorbed`, `stale`, `superseded` |
| `notes` | texto | Opcional |

### Etiqueta

| Campo | Tipo | Notas |
|---|---|---|
| `id` | entero | Clave. Mantiene el renombrado lejos de las tareas |
| `name` | texto | Único. Es lo que se muestra y se escribe, y se compara tal cual: `docs` y `Docs` son dos etiquetas distintas |
| `color` | texto | Uno de los colores de la paleta |
| `description` | texto | Opcional |

La paleta de colores y su color por omisión vienen de la interfaz de referencia del
proyecto (`project-task-manager`). La lista de colores aceptados vive en el núcleo
(`internal/core`) y en ningún otro sitio: este documento no la copia.

### Etiquetas de una tarea

Una fila por pareja de tarea y etiqueta. El recuento de uso de una etiqueta sale de
aquí. La fila apunta al número interno de la etiqueta, así que renombrar una etiqueta
cambia el nombre que muestran las tareas sin tocar su fila guardada, y borrar una
deja las tareas sin ella.

### Dependencia

Una fila por pareja: la tarea hija queda bloqueada por la padre. El estado bloqueado
se calcula desde estas filas y no se guarda. Bloquear la misma pareja otra vez no cambia
nada, y retirar un bloqueo que no está tampoco.

### Comentario

| Campo | Tipo | Notas |
|---|---|---|
| `id` | entero | Clave. Es la identidad del comentario y lo único que se presenta de él: un comentario no tiene referencia visible, se le nombra por su número dentro de su tarea |
| `task_id` | entero | Número interno de la tarea comentada. No cruza la frontera: la tarea se nombra por su referencia |
| `body` | texto | Obligatorio. Se guarda sin los espacios de los lados |
| `created_at` | fecha y hora | En UTC, en el momento en que se añade. No cambia al editar el cuerpo |

Un comentario se añade, se lee y se edita: al editarlo cambia solo el cuerpo, y su
identidad y su fecha se conservan. No hay borrado. Se leen del primero al último, por
fecha y, empatados, por identidad.

### Configuración de la base

Parejas de clave y valor dentro de la base, entre ellas la versión del esquema y el
prefijo con el que se compusieron las referencias de sus tareas.

### ADR

| Campo | Tipo | Notas |
|---|---|---|
| `id` | entero | Clave. Identidad interna, no se presenta |
| `number` | entero | Correlativo desde `1`, único y no reutilizado. Se compone como referencia `ADR-NNN` |
| `slug` | texto | Único e inmutable. Es el nombre del archivo exportado |
| `title` | texto | Obligatorio |
| `status` | enumerado | `proposed`, `accepted`, `rejected`, `deprecated`, `superseded` |
| `date` | fecha | Día del último cambio de estado, `AAAA-MM-DD` |
| `deciders` | texto | Obligatorio |
| `context` | texto | El contexto y el problema |
| `decision` | texto | Lo que se decide, con su alcance |
| `consequences` | texto | Lo que se vuelve más fácil y más difícil |
| `alternatives` | texto | Opcional: las alternativas y por qué se rechazaron |
| `more_info` | texto | Opcional. Es la única sección que admite añadidos tras `proposed` |
| `superseded_by` | texto | Referencia `ADR-NNN` del sustituto, presente solo en `superseded` |
| `created_at` | fecha y hora | En UTC |
| `updated_at` | fecha y hora | En UTC |

El número se asigna dentro de la transacción que crea el ADR y no se reutiliza; el
`slug` y el número no cambian nunca. No hay borrado. Un ADR pasa a `superseded` con un
sustituto que existe, que no es él mismo y que no lo sustituye ya: la cadena de
sustituciones no admite ciclos, y un rechazo no escribe nada. El cuerpo (título,
`context`, `decision`, `consequences` y `alternatives`) se congela al salir de
`proposed`: después solo se admiten cambios de estado y añadidos fechados en
`more_info`. Un cambio de decisión se publica como ADR nuevo que sustituye al anterior.

## 2. Salida en JSON

Toda operación del CLI devuelve JSON. Una tarea se presenta así:

```json
{
  "id": 18,
  "ref": "tk-18",
  "title": "Preparar el análisis",
  "description": null,
  "status": "open",
  "blocked": false,
  "priority": 2,
  "assignee": null,
  "parent_id": null,
  "tags": ["docs"],
  "created_at": "2026-10-16T14:36:00Z",
  "updated_at": "2026-10-16T14:36:00Z",
  "close_reason": null,
  "notes": null
}
```

- `id` es la identidad interna y `ref` la referencia visible compuesta.
- Las etiquetas viajan por su nombre, ordenadas por él: las lleva cada tarea, y también
  las tareas de las listas del detalle.
- `tags` responde el catálogo ordenado por nombre, cada etiqueta con su identidad
  interna, su nombre, su color, su descripción y el número de tareas que la usan.
- `tag create` crea una etiqueta y responde con la guardada: el color que falta es el
  de por omisión de la paleta, un color desconocido es entrada inválida (código `2`) y
  un nombre que ya existe lo rechaza la regla que lo impone —código `1`—.
- `tag edit` cambia solo lo que se pide, como `update` cambia una tarea, y responde con
  la etiqueta tal como queda. Un cambio sin ningún campo es entrada inválida, un nombre
  que no existe se rechaza con el código `1` igual que una referencia que no resuelve,
  y renombrar sobre un nombre que ya lleva otra etiqueta se rechaza con el código `1`
  sin tocar ni el catálogo ni las tareas.
- `tag delete` borra la etiqueta con sus asignaciones y responde con la etiqueta
  borrada; si había tareas que la usaban, avisa de sus referencias por la salida de
  errores. Una etiqueta sin uso se borra sin aviso, y un nombre que no existe se
  rechaza con el código `1`.
- `update --tags "uno,dos"` pone la lista entera de etiquetas de la tarea, separadas
  por comas: una lista vacía la deja sin ninguna, y un nombre que no está en el
  catálogo es entrada inválida que no toca la tarea.
- `create --parent <ref>` nace sin etiquetas, igual que la que se crea sin padre: las
  pone quien crea la tarea y el producto no añade ninguna por su cuenta.
- `update --status` cambia el estado: `in_progress` pone la tarea en curso y solo
  cabe desde `open`, y `open` la devuelve a pendiente —desde `done` es reabrir, y le
  quita el motivo de cierre—. `done` no se pone por el cambio: cerrar va por `close`,
  con su motivo, y pedirlo se rechaza como entrada inválida (código `2`) sin tocar la
  tarea.
- `update --parent <ref>` cambia el padre de la tarea: la referencia del nuevo padre
  lo asigna a quien no tiene o lo mueve al que se dé, y un valor vacío lo quita y
  deja la tarea en su nivel. Una referencia que no resuelve —ni la del padre ni, en
  su caso, la de la tarea— se rechaza con el código `1`, y el cambio que formaría un
  ciclo —tomar como padre a la propia tarea o a una de sus descendientes— se rechaza
  como entrada inválida con el código `2`; en los dos casos no se escribe nada. El cambio
  de padre no toca las etiquetas: las deja como estaban, y solo cambian si el mismo
  cambio las nombra con `--tags`. El padre puede estar cerrado: una tarea cerrada admite
  subtareas nuevas igual que conserva las que ya tenía, y colgar de ella no la reabre.
- `list` responde todas las tareas del proyecto con la forma de arriba —las cerradas
  también—, cada una con su referencia visible, su estado y su `blocked`, que es
  verdadero mientras alguna de sus bloqueantes siga sin cerrar.
- El detalle de una tarea añade sus bloqueantes, sus dependientes, sus hijas y sus
  comentarios, cada uno con su identidad, su cuerpo y su fecha:
  `"comments": [{ "id": 4, "body": "...", "created_at": "2026-10-16T15:02:00Z" }]`.
- Cerrar una tarea exige un motivo, deja su estado en `done`, guarda el motivo y
  refresca `updated_at`; reabrir la devuelve a `open` y le quita el motivo. Cerrar con
  `done` exige que la tarea esté en curso: una tarea pendiente se rechaza con el código
  `1` y el mensaje dice el atajo. `duplicate`, `absorbed`, `stale` y `superseded` cierran
  una tarea pendiente. Cerrar una tarea ya cerrada y reabrir una no cerrada se rechazan.
  Cerrar una tarea con subtareas abiertas (estado distinto de `done`) se rechaza sin
  escribir nada, y cerrar una subtarea no cierra a su padre.
- `block` deja la primera tarea bloqueada por la segunda y `unblock` retira ese
  bloqueo; las dos responden con la primera tarea tal como queda. Una referencia que
  no resuelve se rechaza con el código `1`, igual que `show`, y bloquearse una tarea
  por sí misma es entrada inválida: código `2`. Los ciclos se permiten. Una operación
  rechazada no escribe nada.
- `comment <referencia> --body` añade un comentario a la tarea y responde con la tarea
  tal como queda. El cuerpo es obligatorio: vacío o reducido a espacios es entrada
  inválida (código `2`) y no escribe nada.
- `comment list <referencia>` responde los comentarios de la tarea, del primero al
  último, cada uno con su `id`, su `body` y su `created_at`. Una referencia que no
  resuelve se rechaza con el código `1`.
- `comment edit <referencia> <id> --body` cambia el cuerpo del comentario de esa tarea
  con ese número y responde con la tarea tal como queda: la identidad y la fecha del
  comentario no cambian. El `id` se entiende dentro de la tarea: un número que no es de
  ningún comentario de esa tarea se rechaza con el código `1` sin tocar nada, y un cuerpo
  vacío es entrada inválida (código `2`). La herramienta no ofrece borrar un comentario:
  lo que estaba mal se corrige editando su cuerpo.
- `init` instala el producto y devuelve en JSON lo que dejó: `dir`, `db`, `instructions`, `prefix`, `pointer` —el texto que hay que añadir fuera para apuntar a las instrucciones y al contrato de etiquetas—, `binary` —el binario copiado en `.tasks-ai/bin/tasks-ai`—, `contract` —el contrato de las etiquetas en `.tasks-ai/CONTRATO_ETIQUETAS.md`— y `version` —la versión que quedó instalada, la misma que se escribe en `.tasks-ai/VERSION`—. La instalación deja además el catálogo con el vocabulario del contrato —los ocho tipos y `ODD`, `epic` y `task`—, cada etiqueta con su descripción y su color, y **no pisa lo que el proyecto ya tenga**: una etiqueta que existe conserva nombre, color, descripción y asignaciones. No es repetible sobre una instalación completa: la rechaza. A una instalación anterior, a la que le falta el binario, el contrato o el marcador de versión, le añade lo que falta sin tocar lo que tiene, y una intenta anterior dejó a medias se completa sin borrar nada.
  Breaking de la v0.2.0: el JSON pierde los campos `extension` y `opencode`, las carpetas
  de las extensiones de Pi y OpenCode ya no existen y `.tasks-ai/VERSION` es nuevo. Un
  consumidor que lea esos campos deja de encontrarlos; el resto de la forma no cambia.
- Los errores del CLI son un objeto con `error` y salida distinta de cero: `2` cuando
  el uso de la línea de comandos no es el correcto o la entrada no es válida —lo que la
  API responde con `400`—, y `1` en cualquier otro caso. El texto de `error`, como la
  ayuda de los comandos, va en inglés (`ADR-011`).

Un ADR se presenta así:

```json
{
  "number": 16,
  "ref": "ADR-016",
  "slug": "los-adr-viven-en-la-base-y-se-exportan-a-texto",
  "title": "Los ADR viven en la base y se exportan a texto",
  "status": "accepted",
  "date": "2026-10-26",
  "deciders": "Alfredo González Portero",
  "context": "…",
  "decision": "…",
  "consequences": "…",
  "alternatives": "…",
  "more_info": null,
  "superseded_by": null,
  "created_at": "2026-10-26T10:00:00Z",
  "updated_at": "2026-10-26T10:00:00Z"
}
```

- `adr list` responde los ADR por número, cada uno con `number`, `ref`, `slug`, `title`,
  `status`, `date` y `context`: el contexto viaja porque la interfaz pliega cada ADR a
  tres líneas de él, y el resto del cuerpo se lee con `adr show`.
- `adr show <número>` responde el ADR completo, con la forma de arriba. El número se
  escribe suelto o como referencia `ADR-016`, y una que no existe se rechaza con el
  código `1`.
- `adr create --title … --deciders …` crea un ADR en `proposed` con la fecha del día y
  responde con él. El `slug` sale del título —minúsculas, guiones y sin acentos— y no
  cambia después. `--status`, `--context`, `--decision`, `--consequences` y
  `--alternatives` acompañan a la creación; lo que falte se escribe con `adr edit`
  mientras el ADR siga en `proposed`.
- `adr edit <número>` cambia solo lo que nombra, como `update` cambia una tarea. `--note`
  añade una entrada fechada a «Más información»; es la única forma de escribir en el
  cuerpo de un ADR que ya no está en `proposed`, y pedir cualquier otro campo del cuerpo
  se rechaza como entrada inválida (código `2`) sin escribir nada. `--status` cambia el
  estado y actualiza `date`; un estado desconocido es entrada inválida, y
  `--status superseded` exige `--superseded-by` con un ADR que exista —si no existe, la
  salida es `1`—, que no sea él mismo y que no forme un ciclo. Un `--superseded-by` sin
  `--status superseded` es entrada inválida: el sustituto solo existe en ese estado, y
  nombrarlo con otro no puede salir como si hubiera cambiado. Un cambio sin ningún
  campo es entrada inválida.
- `adr import --dir <directorio>` lee los archivos markdown de ese directorio y guarda
  los ADR que aún no están en la base, conservando número, título, estado, fecha,
  decisores, secciones y la relación de sustitución. Es idempotente por número:
  repetirlo no duplica ni reescribe. Los archivos que no son ADR —el índice— se
  ignoran.
- `adr export --dir <directorio>` genera un archivo `NNN-slug.md` por ADR y el índice
  del directorio desde la base, y no toca nada más. `--check` no escribe: informa de la
  deriva entre la base y el directorio y sale con `1` cuando la hay.
- El cuerpo de un ADR no pasa por el validador de texto del apartado 8: una decisión cita
  Git y el estado del trabajo porque de eso trata, y el registro no guarda hashes.

## 3. API HTTP

| Método y ruta | Para qué |
|---|---|
| `GET /api/tasks` | Lista de tareas |
| `GET /api/tasks/:ref` | Detalle con bloqueantes, dependientes, hijas y comentarios |
| `POST /api/tasks` | Crear tarea o subtarea, con las etiquetas que se le den |
| `PATCH /api/tasks/:ref` | Cambiar título, descripción, notas, responsable, etiquetas, prioridad, estado (`open` o `in_progress`) o padre (referencia visible del nuevo padre, o vacío para quitarlo; los rechazos son los del CLI), y devolver la tarea a `open`; cerrarla tiene su propia ruta, con su motivo. El estado va solo en el cambio: pedirlo junto a cualquier otro campo se rechaza como entrada inválida |
| `POST /api/tasks/:ref/close` | Cerrar con motivo |
| `POST /api/tasks/:ref/blockers` | Añadir un bloqueo |
| `DELETE /api/tasks/:ref/blockers/:blockerRef` | Retirar un bloqueo |
| `POST /api/tasks/:ref/comments` | Añadir un comentario |
| `GET /api/tasks/:ref/comments` | Los comentarios de la tarea, del primero al último, con su identidad |
| `PATCH /api/tasks/:ref/comments/:id` | Cambiar el cuerpo de un comentario, conservando su identidad y su fecha |
| `GET /api/comments` | Todos los comentarios del proyecto, cada uno con la referencia visible de la tarea que lo lleva (`ref`, `id`, `body`, `created_at`), agrupados por tarea y del primero al último. Es el índice que el buscador de la interfaz recorre |
| `GET /api/tags` | Catálogo de etiquetas con su uso |
| `POST /api/tags` | Crear etiqueta |
| `PATCH /api/tags/:name` | Renombrar, recolorear o describir |
| `DELETE /api/tags/:name` | Borrar etiqueta |
| `GET /api/adrs` | Los ADR del proyecto, por número, con su contexto y sin el resto del cuerpo; `?q=` filtra por todos los campos |
| `GET /api/adrs/:number` | Un ADR completo |
| `POST /api/adrs` | Crear un ADR |
| `PATCH /api/adrs/:number` | Cambiar lo que nombre: el cuerpo mientras el ADR siga en `proposed`, un añadido a `more_info`, el estado y su sustituto; los rechazos son los del CLI |
| `GET /api/events` | Canal de cambios |
| `GET /api/status` | Estado del producto: versión, esquema y prefijo en uso |

Códigos de estado:

| Código | Cuándo |
|---|---|
| `200` | Operación resuelta |
| `201` | Recurso creado |
| `400` | Entrada inválida: prioridad fuera de rango, motivo de cierre desconocido, campos que faltan, cuerpo mayor que el tope |
| `403` | La petición no se dirige a este servidor, o una escritura declara un origen que no es el suyo |
| `404` | La referencia o el número no corresponde a ninguna tarea, etiqueta o ADR |
| `409` | La regla lo impide: cerrar una tarea con subtareas abiertas, o cerrarla como `done` sin estar en curso |
| `500` | Fallo interno |

El servidor contesta solo a las peticiones dirigidas a su propio nombre —la dirección de
`http.host` o cualquier nombre de loopback— y rechaza con `403` una escritura cuyo
encabezado `Origin` no sea el del propio servidor; una lectura desde otro nombre también
es `403`. Un cuerpo mayor de cuatro mebibytes se corta y se responde `400` (`ADR-017`).

Crear y editar un comentario responden con `200` y la tarea tal como queda, igual que el
CLI; `GET /api/tasks/:ref/comments` responde la lista con la forma de la sección 1. El
`id` de la ruta es el número del comentario dentro de la tarea de la ruta: un número que
no pertenece a esa tarea es `404`, y un cuerpo vacío es `400`.

Crear un ADR responde `201` y leerlo o editarlo, `200`; un número que no existe es `404`.
Un cuerpo congelado, un estado desconocido y una sustitución sin sustituto son entrada
inválida (`400`), como en el CLI, y un sustituto que no existe es `404`.

`GET /api/adrs?q=…` devuelve solo los ADR que contienen ese texto en alguno de sus
campos —número, referencia, `slug`, título, estado, fecha, decisores, contexto, decisión,
consecuencias, alternativas, más información o sustituto—, sin distinguir mayúsculas ni
acentos. Sin `q`, o con `q` vacío, devuelve todos. La búsqueda es del servidor porque la
lista no trae el cuerpo entero.

El cuerpo de un error es `{"error": "..."}` con el código que corresponde, nunca un
error dentro de una respuesta correcta. Cada petición de escritura contiene un único
valor JSON; cualquier contenido posterior, aunque empiece por otro JSON válido, es
entrada inválida y no modifica el proyecto. El mensaje va en inglés y es el mismo que
el CLI escribe en su JSON de error: lo compone el núcleo, no cada superficie (`ADR-011`).

## 4. Eventos

Cada cambio deja un aviso escrito en la misma transacción que el cambio, sea la
superficie que lo pidió. `GET /api/events` mantiene un canal abierto
(`text/event-stream; charset=utf-8`, sin caché) y emite un evento por aviso, en el
orden en que ocurrieron. Cada evento viaja con el nombre `workspace.changed`, el
mensaje que la interfaz escucha:

```
id: 3
event: workspace.changed
data: {"resource":"tasks","changes":[{"id":"tk-3","action":"creada","title":"Preparar el análisis"}]}
```

- `id` es el número del aviso y `data` es el aviso en JSON: el recurso que cambió
  con el nombre en plural que la interfaz compara (`tasks`, `tags` o `adrs`). El aviso no
  dice quién pidió el cambio: el estado y el aviso son los mismos venga de donde
  venga, y la ventana que hizo el cambio no repite el suyo, lo evita con su propio
  estado local.
- Cuando el cambio toca una tarea, `changes` nombra a esa tarea como la imprime el
  aviso de la interfaz: su referencia visible (`id`), lo que le pasó (`creada`,
  `cerrada` o `actualizada`) y el título que tiene al emitir el aviso. La acción se
  guarda junto con el cambio, así que varios cambios de la misma tarea dentro de un
  sondeo conservan su propia descripción y un comentario también se anuncia como
  `actualizada`: lo es tanto cuando se añade como cuando se edita su cuerpo. Leer los
  comentarios no deja ningún aviso. El aviso de una etiqueta no lleva `changes`; los avisos
  antiguos escritos antes de guardar la acción se publican como `actualizada`.
- El aviso de un ADR lleva la misma forma: `changes` nombra su referencia (`ADR-016`),
  su acción y su título. La interfaz recarga sus decisiones con él y no lo presenta como
  un cambio de tarea.
- Quien lee continúa donde se quedó: en la primera lectura pide `?after=<id>` en la
  consulta, y al reconectar retoma del aviso que trae la cabecera `Last-Event-ID`.
  Sin ninguna de las dos, el canal empieza por el cambio siguiente: quien acaba de
  abrir la pantalla ya tiene delante el estado del proyecto, así que abrir o recargar
  no suelta los avisos de lo que pasó antes, y el canal cuenta solo lo que pasa
  mientras mira.
- El aviso se lee de la base, no de la memoria del servidor: un cambio pedido por el
  CLI llega al canal igual que uno pedido por la API, y eso es lo que hace que dos
  sesiones se vean. La interfaz recarga lo suyo y avisa de cualquier cambio de
  tarea; la ventana que lo pidió no se lo repite, porque lo evita con su propio
  estado local.
- El listado de tareas de la sección 3 entrega `parent_id` como el número interno del
  padre, igual que el modelo de la sección 1. La interfaz transforma ese número en la
  referencia visible al construir su árbol; la API y el CLI conservan la identidad
  numérica y no dependen del prefijo para enlazar tareas.
- Un canal pedido por alguien que no admite un canal abierto se rechaza con el código
  de entrada inválida de la sección 3, con el cuerpo de error de la API.

## 5. Referencias

- Formato: el prefijo del proyecto, un guion y el número interno. Por ejemplo `tk-18`.
- Se resuelven dentro del proyecto; el prefijo sale del settings.
- Aceptan un espacio alrededor y se comparan sin distinguir mayúsculas.
- Un cambio de prefijo no toca la base: cambia lo que se escribe.
- La referencia de un ADR es `ADR-NNN`, con tres dígitos, y no depende del prefijo del
  proyecto: el número lo es del registro entero y se escribe suelto o con la referencia.

## 6. Settings

Archivo `settings.json` dentro de la carpeta del producto, con valores anidados:

| Clave | Tipo | Por omisión |
|---|---|---|
| `prefix` | texto | `tk` |
| `person` | texto | vacío |
| `db` | ruta | `tasks.db`, dentro de la carpeta del producto |
| `http.host` | texto | `127.0.0.1` |
| `http.port` | entero | `8890` |
| `log.level` | enumerado: `debug`, `info`, `warn`, `error` | `info` |

- `person` nombra al responsable del proyecto: `init` lo escribe sugerido desde
  `git config user.name` al instalar —vacío si no hay Git o no devuelve nombre— y `create`
  lo usa como `assignee` cuando la creación no trae uno. Cambiarlo no toca las tareas ya
  creadas.

- El prefijo empieza por letra o número y sigue con letras, números, guiones o guiones bajos, hasta treinta y dos caracteres.

- El producto escribe el archivo al instalar y no reescribe lo que el usuario haya
  puesto. Cada sustitución prepara el JSON en la misma carpeta y lo renombra al final:
  si la escritura falla, el archivo anterior sigue intacto. Un archivo nuevo queda con
  permisos privados (`0600`); uno existente conserva sus permisos.
- Una clave desconocida también invalida el archivo y dice qué nombre no reconoce;
  no se aplica silenciosamente el valor por omisión.
- Un valor inválido detiene el arranque con un mensaje claro.
- Si el prefijo del archivo no coincide con el que la base tiene registrado, el
  producto avisa de que las referencias escritas con el prefijo anterior dejan de
  resolver, y continúa con el nuevo.

## 7. Integración con el agente

La superficie del agente es `tasks-ai aif`, el perfil CLI de AIF 0.2 servido por el propio
binario (`ADR-021`): una petición y una respuesta, sin diálogo ni estado. No hay
extensiones del agente: el binario no lleva, no copia ni sirve ninguna, y el producto no
depende de ningún host. Es una superficie del mismo núcleo, como el CLI y la API: cada
operación ejecuta la regla del producto y devuelve su JSON; ninguna toca la base por su
cuenta ni recompone un mensaje del producto.

### Herramientas

| Herramienta | Comando | Parámetros | Devuelve |
|---|---|---|---|
| `tasks_board` | `list` | ninguno | el tablero derivado: contadores, en curso, listas para empezar y árbol |
| `tasks_show` | `show` | `ref` | la tarea con sus hijas, sus bloqueantes, sus dependientes y sus comentarios |
| `tasks_create` | `create` | `title` obligatorio; `description`, `notes`, `assignee`, `priority`, `tags` y `parent` opcionales | la tarea creada |
| `tasks_update` | `update` | `ref`, más los campos que cambian entre `title`, `description`, `notes`, `assignee`, `priority`, `status`, `tags` y `parent` | la tarea tal como queda |
| `tasks_close` | `close` | `ref` y `reason` | la tarea cerrada |
| `tasks_reopen` | `reopen` | `ref` | la tarea reabierta |
| `tasks_block` | `block` | `ref` y `blocker` | la tarea bloqueada |
| `tasks_unblock` | `unblock` | `ref` y `blocker` | la tarea sin ese bloqueo |
| `tasks_comment` | `comment` | `ref` y `body` | la tarea con el comentario añadido |
| `tasks_comment_list` | `comment list` | `ref` | los comentarios de la tarea, del primero al último, con su identidad y su fecha |
| `tasks_comment_edit` | `comment edit` | `ref`, `id` del comentario dentro de la tarea y `body` nuevo | la tarea con el cuerpo cambiado, conservando identidad y fecha |

- `tasks_board` no tiene comando propio: sale de `list`, que devuelve todas las tareas
  con todos sus campos. La derivación es esta: contadores por estado; en curso, las que
  están en `in_progress`; listas para empezar, las `open` que no están bloqueadas; árbol,
  por `parent_id`.
- `tasks_create` acepta las etiquetas con las que la tarea nace, igual que `create --tags`: una
  que falte en el catálogo se rechaza como cualquier nombre desconocido y no deja la tarea
  escrita. Una tarea creada sin etiquetas se queda sin tipo hasta que se le ponga con
  `tasks_update`.
- `tasks_create` sin `assignee` nace con el responsable del proyecto (`person` en los
  ajustes); un `assignee` explícito manda.
- `tasks_unblock` acompaña a `tasks_block` porque el CLI tiene las dos y una herramienta
  sin su contraria deja el vocabulario a medias.
- `init`, `serve`, `tags` y `tag` no son herramientas: instalar, servir y mantener el
  catálogo no son operaciones del ciclo de trabajo del agente. Las etiquetas de una tarea
  se leen dentro de la tarea, por su nombre.

### El momento de uso

El momento va en la descripción de cada herramienta y forma parte del contrato, porque es
lo único que el modelo lee cuando elige la llamada: `tasks_update` dice que `status` se
usa al empezar el trabajo (`in_progress`) y al dejarlo (`open`); `tasks_comment`, que el
avance, la decisión o el bloqueo se escriben en el momento en que surgen; `tasks_close`,
que `done` se cierra tras presentar el resultado a la persona, con su revisión o su
pedido expreso, y solo con la tarea en curso. El tablero no habla de Git: su estado solo
vive en Git.

### Parámetros y validación

- Las referencias se escriben tal cual las escribe el producto (`tk-18`): el adaptador no
  compone ninguna ni acepta el número interno suelto.
- La validación es la del núcleo, la misma que impone el CLI: una prioridad de `0` a `3`,
  un motivo de cierre de los cinco conocidos, un cuerpo de comentario no vacío. El rechazo
  del producto es el que vale.
- Un campo que no se nombra no cambia; `tasks_update` no manda lo que no se le ha dado.

### Lo que llega al modelo

El contexto es el recurso escaso: el adaptador de `aif` (`internal/aif`) proyecta el
tablero para que el agente decida, no para que lo lea entero.

- De cada tarea viajan la referencia, el título, el estado, si está bloqueada, la
  prioridad, el padre y las etiquetas. **Nunca** descripciones, notas ni comentarios: eso
  solo sale en `tasks_show`, que es la puerta al detalle y se pide a propósito.
- El árbol del tablero se recorta a 40 tareas y lo que queda fuera se cuenta en una
  línea, para que el agente sepa que hay más y lo pida.
- Las listas de en curso y de lo que se puede empezar se recortan a 8, con su recuento.
- El detalle de una tarea trae su descripción y todos sus comentarios, tal como los
  guarda el producto: sin recorte ni total, porque no hay nada que contar fuera.
- Los comentarios que salen —en `tasks_comment_list` y en el detalle— llevan su cuerpo
  entero, con sus líneas: lo que se lee se puede volver a escribir en
  `tasks_comment_edit` sin perder nada.

Los límites viven en el adaptador de `aif`, no en el núcleo: la CLI convencional sigue
devolviendo todo, y quien lea su JSON recibe la tarea completa.

Con el resumen viaja el ciclo del tablero, porque el modelo decide con él delante:
empezar el trabajo pone la tarea en curso y dejarla la devuelve a pendiente; el avance,
la decisión o el bloqueo se comentan cuando surgen; cerrar con `done` es lo último y
espera la revisión o el pedido expreso de la persona.

### Errores

 Estas dos clasificaciones corresponden a superficies distintas y no se mezclan: la
 siguiente es la del CLI convencional y la API HTTP (`ErrInvalid`/`ErrNotFound`,
 `ErrConflict` y los fallos de la maquinaria), y la clasificación de `aif` —`invalid`
 para la referencia y el valor que el consumidor repara, `denied` para `ErrConflict` y
 `failed` para el resto— está descrita en «El subcomando aif», más abajo.

- La salida `2` es el mal uso. Una bandera que no encaja o una entrada que el núcleo
  rechaza como inválida. La salida `1` es el fallo: el proyecto no está instalado, la
  referencia no resuelve, una regla lo impide.
- Las dos llegan en la respuesta de `aif` con el mensaje del producto tal cual, y con su
  `{"error": "..."}` delante cuando lo trae. El adaptador no traduce ni reinterpreta: si el
  texto cambia en el producto, cambia en la herramienta.
- Un rechazo no deja nada escrito, y la herramienta no vuelve a leer el estado para
  arreglarlo por su cuenta.

### Fuera del contrato

- Un comando o una herramienta `ready`: lo que se puede empezar se deriva en
  `tasks_board`.
- Un importador: traer el tablero anterior fue una pasada de retirada, no una capacidad
  del producto.
- Un servidor MCP: la forma elegida es el perfil CLI de AIF servido por `aif`
  (`ADR-021`), y su condición de revisión está en esa decisión.

### El subcomando aif

`tasks-ai aif` sirve el mismo vocabulario por el perfil CLI de AIF 0.2
(`CL-01`–`CL-06`): una petición y una respuesta, sin diálogo ni estado.

- Entrada: un único objeto JSON por `stdin`, con `aif` (`0.2`), `operation` e
  `input`. Sin `operation`, la respuesta es el descubrimiento: cada operación con
  su identificador y su descripción de una línea.
- Salida: exactamente un objeto JSON en `stdout`, con su salto de línea; los
  diagnósticos van en prosa por `stderr`. La continuación reenvía la petición
  completa corregida: el ejecutor no guarda estado entre invocaciones.
- Códigos de salida, que solo dependen del `result`: `0` para `executed` y el
  descubrimiento, `2` para `input_needed` e `invalid`, `3` para
  `unknown_operation`, `unsupported_version` y `malformed_request`, `4` para
  `denied` y `1` para `failed`.
- Las operaciones son las once de la tabla de herramientas, con los mismos
  nombres; leer el tablero (`tasks_board`), una tarea (`tasks_show`) y sus
  comentarios (`tasks_comment_list`) también es una operación.
- `tasks_board` es la proyección de «Lo que llega al modelo»: contadores por
  estado, en curso, listas para empezar y árbol. De cada tarea viajan solo la
  referencia, el título, el estado, el bloqueo, la prioridad, el padre y las
  etiquetas; nunca descripciones, notas ni comentarios. Las listas se recortan a
  8 y el árbol a 40, y lo que queda fuera se cuenta para que el agente sepa que
  está y lo pida con `tasks_show`. El adaptador de Go (`internal/aif`) implementa
  esta misma norma.
- `tasks_show` y `tasks_comment_list` devuelven el detalle y los comentarios tal
  como los devuelve el producto. La proyección del tablero es la única que
  deriva, y deriva de los mismos datos, no de una segunda lectura.
- Los errores se clasifican por significado, nunca interpretando el texto del
  mensaje: una referencia que aporta el consumidor y no resuelve, o un valor que
  rompe una regla de entrada, es `invalid` con el campo que hay que reparar y sin
  efecto alguno; una regla del producto que se niega (`ErrConflict`) es `denied`;
  y `failed` queda para los fallos reales —la base, el proyecto—. La respuesta
  reparable no deja nada escrito.
- Los cambios hechos por esta superficie se guardan con origen `cli`, el mismo
  que la línea de comandos: el origen dice qué superficie cambió el tablero, y
  un agente no es otra superficie del producto.

## 8. El texto de las tareas

El título, la descripción, las notas y el cuerpo de un comentario no escriben el estado:
ni el de Git ni el de la propia tarea. Lo marcan la tarea —con sus bloqueos— y Git. El
núcleo lo comprueba antes de escribir, con las listas cerradas de este apartado,
tanto al crear y cambiar la tarea como al añadir y editar un comentario: lo que cae en
ellas es entrada inválida, la escritura no ocurre y la base queda igual.

Lo entrecomillado no exime. La regla se cita nombrando lo que se rechaza —un hash de
commit, el nombre de una rama, una referencia de Git—, y los ejemplos concretos,
los que enseñan qué se rechaza, viven en este documento, que el validador no mira.

### Lo que se rechaza

Las listas se leen sobre el texto tal como se escribe, sin distinguir mayúsculas. Los
ejemplos que se rechazan muestran la forma de cada lista: el hash es un ejemplo que no
resuelve a ningún commit y el nombre de rama es el que el repositorio usó; los que se
aceptan son textos que el tablero ya lleva y la comprobación deja pasar.

**`R1`: un hash de commit.** De siete a cuarenta caracteres hexadecimales, con al menos
una letra, junto a la palabra `commit` o `commits` en la misma cláusula y antes del hash.
La huella de otro registro —la de una fricción, por ejemplo— no nombra un commit: el hash
suelto se acepta.

```text
\b(?=[0-9a-fA-F]*[a-fA-F])[0-9a-fA-F]{7,40}\b
```

```text
\bcommits?\b
```

- Se rechaza: `el commit a1b2c3d lo hizo`.
- Se acepta: `hashes de commit, nombres de rama, referencias a commits pendientes`.
- Se acepta: `la huella 51d09fb3a752 del registro`.

**`R2`: el nombre de una rama.** Uno de los prefijos de rama del flujo de Git seguido
de su nombre. Incluye `docs`, la convención de ramas de este repositorio.

```text
\b(?:feat|feature|fix|hotfix|release|refactor|chore|docs)/[a-z0-9][a-z0-9._-]*
```

- Se rechaza: `feat/rich-task-text`.
- Se acepta: `Decidir la proteccion de rama del repositorio`.

La forma `docs/<slug>` se limita al slug suelto —sin punto y sin continuar como
ruta—, porque en este repositorio `docs/<algo>` es también la ruta de un documento:
`docs/unify-design-system` es una rama; `docs/contracts.md` y `docs/decisions/` son
documentos y no casan.

La forma no distingue el directorio del nombre de una rama: `docs/decisions` o
`docs/tasks-ai-brand` escritos sin barra final y sin fichero casan como rama, porque el
flujo del repositorio escribe sus ramas exactamente así. Para citar el directorio se
escribe la ruta con barra final —`docs/decisions/`— o con su fichero.

**`R3`: una referencia a un remoto.**

```text
\borigin/[a-z0-9][a-z0-9._-]*
```

- Se rechaza: `origin/HEAD`.
- Se acepta: `sin referencias de Git`.

**`R4`: una declaración de estado con su marcador.** El marcador va al principio del
texto o detrás de un signo de puntuación, seguido de dos puntos.

```text
(?:^|[.:;!?\n]\s*)(?:estado|hecho|hecha|terminad[oa]|cerrad[oa]|abiert[oa]|reabiert[oa]|en curso|pendiente|bloquead[oa]|a la espera|siguiente paso|próximo paso|status|done|pending|in progress|next step)\s*:
```

- Se rechaza: `Hecho: el criterio comprobado contra el binario real`.
- Se acepta: `El modelo tiene tres estados (abierta, en curso y cerrada)`.

**`R5`: una declaración del estado de la entrega.**

```text
\b(?:sin commitear|sin subir|sin fusionar|pendientes? de commit|pendientes? de push)\b
```

- Se rechaza: `sin commitear`.
- Se acepta: `no se entrega mientras se verifica`.

La lista cubre el plural donde la frase lo admite. Se quedan fuera, y es a
propósito, las formas que no distinguen el estado de la entrega de un texto
legítimo: la que nombra la sección del CHANGELOG (`sin publicar`, con corchetes y
en mayúscula en el documento que la lleva), la que describe el registro de la base
(`sin integrar`, hablando del WAL) y la que aparece citada al contar una limpieza
(`sin push`). El tablero usa las tres así, y añadirlas rechazaría esos textos.

**`R6`: una referencia de Git nombrada por un verbo de Git.** `main`, `master` o `HEAD`
como palabra suelta, junto a un verbo de Git —merge, push, commit, checkout, rebase,
subir, integrar o fusionar, en español o en inglés, con sus conjugaciones— en la misma
cláusula y en cualquier orden. La referencia sola no casa. La cláusula la cortan el punto,
los dos puntos, el punto y coma, el cierre y el salto de línea; la coma no la corta. La
lista busca las dos piezas por separado y exige que caigan en la misma cláusula.

```text
\b(?:main|master|HEAD)\b
```

```text
\b(?:merge[a-z]*|push[a-z]*|commit[a-z]*|checkout|rebas[a-z]*|fusion[a-z]*|integr(?:ar|o|as|a|amos|áis|an|é|aste|ó|asteis|aron|e|es|emos|éis|en|ara|aras|áramos|arais|aran|ase|ases|ásemos|aseis|asen|are|ares|áremos|areis|aren|ad|á|ando|ado|ada|ados|adas|ación)|sub(?:ir|o|es|e|imos|ís|en|ía|ías|íamos|íais|ían|í|iste|ió|isteis|ieron|a|as|amos|áis|an|iera|ieras|iéramos|ierais|ieran|iese|ieses|iésemos|ieseis|iesen|iere|ieres|iéremos|iereis|ieren|id|iendo|ido|ida|idos|idas))(?:$|[^0-9A-Za-z])
```

Las terminaciones de `subir` e `integrar` van escritas una a una: abrir la raíz casaría
`subasta`, `subterráneo` o `integridad`, que son prosa legítima. La palabra se cierra con
`(?:$|[^0-9A-Za-z])` y no con `\b`, que en Go no reconoce las letras acentuadas y dejaría
pasar `subió` e `integré`.

Una referencia pegada a una extensión de fichero es el nombre de un fichero, no una rama:
`main.go` y `HEAD.h` —y `head.h`, porque la lista no distingue mayúsculas— no casan. La
expresión no mira hacia delante, así que el descarte se hace después de encontrar la
coincidencia.

- Se rechaza: `mergeado a main`.
- Se rechaza: `subimos los cambios a main`.
- Se rechaza: `subió a main`.
- Se rechaza: `integra la contribución en main`.
- Se rechaza: `integré a main`.
- Se acepta: `main`.
- Se acepta: `subir la versión de main.go a 0.3`.
- Se acepta: `La subasta de main se aplazó`.

**`R7`: un sustantivo de Git con su identificador.** Un sustantivo de Git —`commit`,
`commits`, `merge`, `push`, `checkout`, `hash`, `rama` o `branch`— seguido, a lo sumo
tras tres palabras de enlace (`de`, `del`, `en`, `con`, `a`, `al`, `la`, `el`, `los`,
`las`, `the`), de un identificador designado: `main`, `master` o `HEAD`, la forma de una
rama o una referencia a `origin/…`. Esta lista no enumera el hash: su expresión no tiene
una rama que lo case, y el hash que nombra un commit lo alcanza `R1`, que corre en primer
lugar.

```text
\b(?:commit|commits|merge|push|checkout|hash|rama|branch)\b[\s:]*(?:(?:de|del|en|con|a|al|la|el|los|las|the)\s+){0,3}(?:main|master|HEAD|origin/[a-z0-9][a-z0-9._-]*|(?:feat|feature|fix|hotfix|release|refactor|chore|docs)/[a-z0-9][a-z0-9._-]*)\b
```

- Se rechaza: `la rama main`.
- Se acepta: `revisar la vista de ramas`.

La referencia propia que el sustantivo designa comparte la guarda de ficheros de
`R6`: `el merge de main.go` nombra un fichero, no un merge, y la lista no casa.

La lista pide el identificador a continuación, y por eso deja fuera las palabras
sueltas que la prosa usa sin designar nada: `revisar la vista de ramas`, `el botón de
merge`, `los hashes de commit y nombres de rama se rechazan` y `guardar en la rama de
trabajo`. El plural genérico no trae identificador y la rama sin nombre no afirma nada
de Git.

Un texto que cae en varias listas se nombra por todas: el rechazo lista los fragmentos
que casaron, una cláusula por lista y en el orden de este apartado, y escribe una sola
vez el remedio de cada una. Entrecomillar no exime: un texto que cita `feat/x` se
rechaza igual.

Una palabra suelta dentro de una frase no cae en `R4`, y es a propósito: la misma prosa
describe lo que el producto hace —«cerrar una tarea con subtareas abiertas se rechaza»— y
el validador no distingue una especificación de un estado. Lo que las listas no alcanzan
está en `docs/known-risks.md`.

### El mensaje del rechazo

Nombra el campo, los fragmentos que casaron y lo que hay que escribir en su lugar, para
que quien lo escribió lo corrija y lo vuelva a intentar. El campo se nombra como lo
nombra el producto: `title`, `description`, `notes` o `comment`.

| Regla | Mensaje |
|---|---|
| `R1` | `the description names a commit: "a1b2c3d"; a commit reaches its task through the commit message, with Refs: tk-N` |
| `R2` | `the notes name a branch: "feat/rich-task-text"; the board does not store Git` |
| `R3` | `the comment names a remote reference: "origin/HEAD"; the board does not store Git` |
| `R4` | `the title declares the state of the task: "Hecho:"; state what was done, found or decided instead` |
| `R5` | `the notes declare the state of the delivery: "sin commitear"; the board does not store Git` |
| `R6` | `the notes declare the state of Git: "mergeado a main"; the board does not store Git` |
| `R7` | `the notes name a Git reference: "rama main"; the board does not store Git` |

El rechazo llega como entrada inválida, no como un fallo: el CLI sale con `2` y la API
responde `400`, con este mismo objeto `{"error": "..."}` y este mismo texto. El agente
recibe ese mensaje como error de la operación, sin reescribirlo. El rechazo
no escribe nada: la tarea queda con los campos que tenía, y una creación
rechazada no crea la tarea.
