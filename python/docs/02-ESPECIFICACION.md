# 02 · Especificación

Contrato completo de la versión Python. Los nombres de rutas, JSON y eventos son los de OpenWA salvo donde se marca
**[difiere]**.

## 1. Reglas de diseño

1. Un proceso, un bucle `asyncio`, una conexión SQLite. Nada de hilos propios, colas externas ni varios nodos.
2. Solo `engines/tryx_engine.py` importa `tryx`, y lo hace **dentro de** `TryxEngine.start()`. Con `ENGINE=fake` el
   programa funciona sin tenerla instalada.
3. Fuera de los motores solo existen ids neutros (§4).
4. Todo handler HTTP es `async def`, para que toda la base de datos se use desde un único hilo.
5. No se añade nada que no esté aquí.

## 2. Archivos

```
python/
  pyproject.toml
  .gitignore            # .venv/  __pycache__/  *.egg-info/  data/
  LICENSE               # copia de /LICENSE
  malmwa/
    __init__.py         # __version__ = "0.1.0"
    __main__.py         # arranca uvicorn
    config.py           # Settings y load_settings()
    errors.py           # ApiError
    jid.py              # ids neutros <-> protocolo
    models.py           # cuerpos de petición (pydantic)
    db.py               # esquema y consultas
    webhooks.py         # firma, envío, reintentos
    manager.py          # SessionManager: ciclo de vida y eventos
    api.py              # create_app() y rutas
    engines/
      __init__.py       # create_engine()
      base.py           # interfaz, eventos y EngineError
      fake.py           # FakeEngine
      tryx_engine.py    # TryxEngine
  tests/
```

`pyproject.toml`: `setuptools` (`build-backend = "setuptools.build_meta"`), nombre `malmwa`, `requires-python = ">=3.11"`, paquetes `malmwa` y `malmwa.engines`.
Dependencias: `fastapi`, `uvicorn`, `httpx`, `segno`. Extras: `whatsapp = ["tryx==2.2.0"]`, `dev = ["pytest"]`.

## 3. Configuración

`Settings` es un `@dataclass(frozen=True)`; `load_settings()` lee `os.environ`.

| Variable | Campo | Por defecto | Notas |
| --- | --- | --- | --- |
| `ENGINE` | `engine: str` | `fake` | `fake` o `tryx`; otro valor: `ValueError` |
| `HOST` | `host: str` | `127.0.0.1` | |
| `PORT` | `port: int` | `2785` | |
| `DATA_DIR` | `data_dir: Path` | `./data` | Contiene `malmwa.db`, `api_key`, `sessions/`, `media/` |
| `API_KEY` | `api_key: str` | *(vacío)* | Vacía: `create_app` lee `data/api_key`; si no existe o está vacío, crea una con `secrets.token_urlsafe(32)`, la guarda con permisos `0600` e imprime la ruta del archivo, no la clave |
| `WEBHOOK_TIMEOUT` | `webhook_timeout: float` | `10` | Segundos **[difiere]** |
| `WEBHOOK_RETRY_DELAY` | `webhook_retry_delay: float` | `5` | Segundos **[difiere]** |
| `MEDIA_MAX_BYTES` | `media_max_bytes: int` | `16777216` | Entrada y salida |

Todos los campos de `Settings` tienen esos mismos valores por defecto, para poder escribir `Settings(data_dir=tmp_path)`.

## 4. Ids (`jid.py`)

| Forma neutra (API, base de datos, webhooks) | Forma del protocolo (motor) | Qué es |
| --- | --- | --- |
| `<teléfono>@c.us` | `<teléfono>@s.whatsapp.net` | Persona |
| `<id>@g.us` | igual | Grupo |
| `<lid>@lid` | igual | Persona de la que solo se conoce un id de privacidad. **No es un teléfono** |

```python
def to_neutral(jid: str) -> str   # minúsculas; quita ":<dispositivo>"; s.whatsapp.net -> c.us
def to_wire(jid: str) -> str      # inversa: c.us -> s.whatsapp.net
def is_group(jid: str) -> bool    # termina en "@g.us"
def digits(number: str) -> str    # corta en el primer "@" o ":" y quita todo lo que no sea dígito
```

Un `chatId` que llega por la API debe cumplir `^[^\s@]+@(c\.us|s\.whatsapp\.net|g\.us|lid)$` (sin distinguir mayúsculas) y tener
como mucho 255 caracteres; se guarda pasado por `to_neutral`. Si no cumple: 400.

Casos: `34600111222:12@s.whatsapp.net` → `34600111222@c.us` · `123@LID` → `123@lid` · `1203@g.us` → `1203@g.us`.

## 5. Motor (`engines/base.py`)

```python
from collections.abc import Callable
from dataclasses import dataclass
from pathlib import Path
from typing import Literal, Protocol

MessageType = Literal["text", "image", "video", "audio", "voice", "document", "sticker"]
MediaKind = Literal["image", "video", "audio", "document", "sticker"]
AckStatus = Literal["delivered", "read"]

class EngineError(Exception):
    """Fallo del motor o de WhatsApp al ejecutar una orden. La API responde 502."""

@dataclass(frozen=True)
class QrReady:
    code: str                 # texto que codifica el QR, no una imagen

@dataclass(frozen=True)
class Ready:
    phone: str                # solo dígitos
    push_name: str

@dataclass(frozen=True)
class Disconnected:           # caída temporal: el motor sigue vivo y reconecta solo
    reason: str

@dataclass(frozen=True)
class LoggedOut:              # el teléfono desvinculó la sesión: hay que escanear otra vez
    reason: str

@dataclass(frozen=True)
class EngineFailed:           # fallo definitivo: el motor ya no sirve
    reason: str

@dataclass(frozen=True)
class MediaIn:
    mimetype: str
    data: bytes | None        # None: no se descargó (demasiado grande o fallo)
    filename: str | None = None
    size: int | None = None

@dataclass(frozen=True)
class MessageIn:              # entrante, o propio enviado desde el teléfono (from_me)
    id: str
    chat_id: str              # neutro
    sender_id: str            # neutro; en un grupo, quien escribe
    from_me: bool
    type: MessageType
    body: str                 # texto o pie; "" si no hay
    timestamp: int            # segundos Unix
    push_name: str | None = None
    media: MediaIn | None = None

@dataclass(frozen=True)
class AckIn:
    message_ids: list[str]
    status: AckStatus

EngineEvent = QrReady | Ready | Disconnected | LoggedOut | EngineFailed | MessageIn | AckIn
Emit = Callable[[EngineEvent], None]   # no bloquea y se puede llamar desde cualquier hilo

@dataclass(frozen=True)
class Quoted:
    id: str
    chat_id: str              # neutro
    sender_id: str | None     # neutro; None si lo escribió la propia cuenta
    body: str

@dataclass(frozen=True)
class MediaOut:
    kind: MediaKind
    data: bytes
    mimetype: str
    filename: str | None = None
    caption: str | None = None
    ptt: bool = False         # solo audio: nota de voz

@dataclass(frozen=True)
class GroupInfo:
    id: str
    name: str

class Engine(Protocol):
    # Todos los chat_id que recibe son neutros. Cualquier fallo sale como EngineError.
    async def start(self) -> None: ...      # vuelve enseguida; el progreso llega como eventos
    async def stop(self) -> None: ...       # conserva credenciales; idempotente; no lanza
    async def logout(self) -> None: ...     # desvincula en WhatsApp; no borra archivos ni para el motor
    async def pairing_code(self, phone: str) -> str: ...
    async def send_text(self, chat_id: str, text: str, quoted: Quoted | None = None) -> str: ...  # id del mensaje
    async def send_media(self, chat_id: str, media: MediaOut) -> str: ...
    async def react(self, chat_id: str, message_id: str, emoji: str, from_me: bool, sender_id: str | None) -> None: ...
    async def is_registered(self, phone: str) -> bool: ...
    async def groups(self) -> list[GroupInfo]: ...
```

`engines/__init__.py`: `create_engine(settings, session_id, emit) -> Engine`. Pasa a cada clase
`(credentials: Path, emit: Emit, media_max_bytes: int)`, donde `credentials` es
`data_dir/"sessions"/f"{session_id}.db"`. `create_engine` crea esa carpeta. «Borrar credenciales» significa borrar todo
`data_dir/sessions/<session_id>.db*` (incluye `-wal` y `-shm`).

## 6. `FakeEngine`

Permite probar todo el sistema sin red. Su archivo de credenciales marca «ya vinculado».

- `start()`: si `credentials` existe, emite `Ready("10000000000", "Fake")`; si no, `QrReady("FAKE-QR")`.
- `scan()`: escribe el archivo y emite `Ready("10000000000", "Fake")`.
- `pairing_code()` devuelve `"FAKE1234"`. `stop()` y `logout()` no hacen nada.
- `send_text`/`send_media`/`react` anotan la llamada en `self.sent: list[tuple]` como `("text", chat_id, text, quoted)`,
  `("media", chat_id, media)` y `("react", chat_id, message_id, emoji)`. Los dos primeros devuelven
  `"FAKE" + uuid4().hex.upper()`.
- Si el texto enviado es exactamente `"!fail"`, `send_text` lanza `EngineError("fallo simulado")`.
- `is_registered(phone)`: `False` si acaba en `0000`; si no, `True`.
- `groups()`: `[GroupInfo("120363000000000000@g.us", "Grupo de prueba")]`.
- `inject(event)`: emite el evento recibido.

## 7. `TryxEngine`

> Las firmas están leídas de los `.pyi` de `tryx==2.2.0`. El comportamiento en ejecución **no se ha probado**: los
> puntos marcados (⚠) se confirman en la fase 3 del plan.

```python
# imports, todos dentro de start(); guardar en self lo que usen otros métodos
from tryx.backend import SqliteStore
from tryx.client import Tryx
from tryx.events import (EvConnected, EvDisconnected, EvLoggedOut, EvMessage, EvPairingQrCode,
    EvPairingQrCodesExhausted, EvReceipt, EvClientOutDated, EvStreamReplaced, EvTemporaryBan, ReceiptType)
from tryx.types import JID
from tryx.waproto.whatsapp_pb2 import ContextInfo, Message
```

**Arranque.** `self.app = Tryx(SqliteStore(str(credentials)), skip_history_sync=True)`. Registrar cada handler con
`self.app.on(EvX)(handler)`; un handler es `async def handler(client, event)`. Después
`self.task = asyncio.create_task(self._run())`, donde `_run` hace `await self.app.run()`. Si `run()` lanza, o termina
sin que se haya llamado a `stop()`, se emite `EngineFailed(...)`. Si falta el paquete, `start()` lanza
`EngineError("Falta tryx: pip install -e '.[whatsapp]'")`.

**Forma de la API** (según los `.pyi`). Son corrutinas y llevan `await`: todos los `client.send_*`, `client.download_media`,
`chat_actions.react_message`, `contact.is_on_whatsapp`, `groups.list_participating`, `advanced.pair_with_code`,
`advanced.logout` y `app.shutdown`; `app.run()` devuelve un *awaitable*. Son funciones normales, **sin** `await`:
`app.get_client`, `advanced.get_pn`, `advanced.get_push_name`, `JID.parse`, `jid.to_non_ad`. En `JID`, `user`, `server`,
`is_lid`, `is_pn`, `is_newsletter`, `is_broadcast_list` e `is_status_broadcast` son atributos, no métodos. `event.chat` y
`event.sender` son `JID`; `list_participating` devuelve una lista de objetos con `.id: JID` y `.subject: str | None`;
`pair_with_code` devuelve `str`; `event.reason` es `str`;
`event.timestamp` y `event.data.expire` son `datetime`. El formato de `str(JID)` no está documentado, así que se usa siempre
`S(jid) = f"{jid.user}@{jid.server}"`, que además descarta el dispositivo.

**Un solo final.** `LoggedOut` y `EngineFailed` son eventos terminales: después del primero, el motor no emite nada más. Sin
esta marca, el fin de `run()` que sigue a un cierre de sesión se confundiría con un fallo.

**Cliente.** Las órdenes usan `client = self.app.get_client()`, que lanza `RuntimeError` si no está en marcha. Toda
orden envuelve cualquier `Exception` en `EngineError(str(e))`.

| Evento tryx | Se emite |
| --- | --- |
| `EvPairingQrCode` (`.code`) | `QrReady(event.code)` |
| `EvConnected` | `Ready(phone, push_name)` con `client.advanced.get_pn()` (`JID \| None`, usar `.user`) y `client.advanced.get_push_name()`. Si `get_pn()` es `None`, `phone=""` ⚠ |
| `EvDisconnected` | `Disconnected("conexión perdida")`; tryx reconecta solo ⚠. No se emite si ya se llamó a `stop()` |
| `EvLoggedOut` (`.reason`) | `LoggedOut(event.reason)` |
| `EvPairingQrCodesExhausted` | `EngineFailed("El QR caducó; vuelve a iniciar la sesión")` |
| `EvClientOutDated` | `EngineFailed("Versión de tryx obsoleta")` |
| `EvStreamReplaced` | `EngineFailed("Sesión abierta en otro sitio")` |
| `EvTemporaryBan` | `EngineFailed(f"Cuenta restringida hasta {event.data.expire}")` |
| `EvReceipt` (`.message_ids`, `.receipt_type`) | `ReceiptType.Delivered` → `AckIn(ids, "delivered")`; `Read` o `Played` → `AckIn(ids, "read")`; el resto se ignora. Comparar con `==`, no con un diccionario ⚠ |
| `EvMessage` | `MessageIn` según lo siguiente, o nada |

**`EvMessage` → `MessageIn`**

1. Ignorar si el JID de `event.chat` tiene `is_status_broadcast`, `is_broadcast_list` o `is_newsletter`.
2. `proto = event.data.raw_proto`. Desenvolver mientras tenga (`proto.HasField(nombre)`) alguno de `deviceSentMessage`,
   `ephemeralMessage`, `viewOnceMessage`, `viewOnceMessageV2`, `documentWithCaptionMessage`: `proto = getattr(proto, nombre).message`.
3. Tipo y texto, por el primer campo presente:

   | Campo | `type` | `body` |
   | --- | --- | --- |
   | `conversation` | `text` | `proto.conversation` |
   | `extendedTextMessage` | `text` | `.text` |
   | `imageMessage` / `videoMessage` / `documentMessage` | `image` / `video` / `document` | `.caption` |
   | `audioMessage` | `voice` si `.ptt`, si no `audio` | `""` |
   | `stickerMessage` | `sticker` | `""` |
   | ninguno | *ignorar el mensaje* (reacciones, ediciones, borrados, encuestas…) y anotarlo con `logging.debug` | |

4. Multimedia: `mimetype` y `fileLength` del campo; `fileName` si es documento. Si `fileLength` supera `media_max_bytes`,
   `data=None`. Si no, `await client.download_media(event, max_bytes=media_max_bytes)`; si falla, `data=None` y un aviso en el log.
5. Ids, con `src = event.data.message_info.source`. WhatsApp puede identificar a la persona por `@lid`; se prefiere el
   teléfono cuando viene:
   - `pn(jid, alt)`: devuelve `alt` si `jid.is_lid` y `alt` existe y `alt.is_pn`; si no, `jid`.
   - `sender_id = to_neutral(S(pn(src.sender, src.sender_alt)))`
   - `chat_id`, también con `to_neutral(S(…))`: en grupo, `src.chat`. En chat individual, `pn(src.chat, src.recipient_alt if src.is_from_me else src.sender_alt)` ⚠.
6. `id=event.id`, `from_me=event.is_from_me`, `timestamp=int(event.timestamp.timestamp())`, `push_name=event.push_name or None`.

**Órdenes.** `J(x) = JID.parse(to_wire(x))`. Los envíos devuelven un `SendResult`, cuyo id es `.message_id`.

| Método | Llamada |
| --- | --- |
| `send_text` | `client.send_text(J(chat), text)` |
| `send_text` con cita | `client.send_message(J(chat), Message(extendedTextMessage=Message.ExtendedTextMessage(text=text, contextInfo=ContextInfo(stanzaId=q.id, participant=P, quotedMessage=Message(conversation=q.body)))))`, con `P = to_wire(q.sender_id)`, o `S(client.advanced.get_pn())` si `sender_id` es `None` ⚠ |
| `image` | `client.send_photo(J, data, mimetype=…, caption=…)` |
| `video` | `client.send_video(J, data, mimetype=…, caption=…)` |
| `audio` | `client.send_audio(J, data, mimetype=…, ptt=…)` |
| `document` | `client.send_document(J, data, mimetype=…, file_name=filename or "documento", caption=…)` |
| `sticker` | `client.send_sticker(J, data)` (espera WebP) |
| `react` | `client.chat_actions.react_message(J(chat), message_id, emoji, from_me=…, participant_jid=…)`; `participant_jid=J(sender_id)` solo en grupos y si no es propio, si no `None` |
| `pairing_code` | `client.advanced.pair_with_code(phone)` |
| `is_registered` | `r = await client.contact.is_on_whatsapp([J(phone + "@c.us")])` → `bool(r) and r[0].is_registered` |
| `groups` | `client.groups.list_participating()` → `GroupInfo(to_neutral(S(g.id)), g.subject or "")` |
| `logout` | `client.advanced.logout()` |
| `stop` | marcar `self.stopping = True`; `await self.app.shutdown()`; esperar la tarea 10 s y si no acaba, cancelarla; registrar las excepciones sin lanzarlas |

## 8. Base de datos (`db.py`)

`sqlite3` de la biblioteca estándar, `check_same_thread=False`, `row_factory = sqlite3.Row`, y al abrir:
`PRAGMA foreign_keys=ON; PRAGMA journal_mode=WAL;`. Se confirma después de cada escritura. Sin migraciones: al cambiar
el esquema se borra `data/`.

```sql
CREATE TABLE IF NOT EXISTS sessions (
  id TEXT PRIMARY KEY,              -- uuid4
  name TEXT NOT NULL UNIQUE,
  status TEXT NOT NULL DEFAULT 'created',
  phone TEXT, push_name TEXT, last_error TEXT,
  connected_at TEXT, created_at TEXT NOT NULL, updated_at TEXT NOT NULL
);
CREATE TABLE IF NOT EXISTS messages (
  id TEXT PRIMARY KEY,              -- uuid4
  session_id TEXT NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
  wa_message_id TEXT NOT NULL,
  chat_id TEXT NOT NULL,
  author TEXT,                      -- quien escribe, solo en mensajes entrantes de grupo
  chat_name TEXT,                   -- push_name del remitente
  body TEXT NOT NULL DEFAULT '',
  type TEXT NOT NULL,
  direction TEXT NOT NULL,          -- incoming | outgoing
  status TEXT NOT NULL,             -- sent | delivered | read
  timestamp INTEGER NOT NULL,       -- segundos Unix
  media_path TEXT, media_mimetype TEXT, media_filename TEXT, media_size INTEGER,
  created_at TEXT NOT NULL,
  UNIQUE (session_id, wa_message_id)
);
CREATE INDEX IF NOT EXISTS ix_messages_chat ON messages (session_id, chat_id, timestamp);
CREATE TABLE IF NOT EXISTS webhooks (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
  url TEXT NOT NULL,
  events TEXT NOT NULL,             -- lista JSON
  secret TEXT, retry_count INTEGER NOT NULL DEFAULT 3,
  active INTEGER NOT NULL DEFAULT 1,
  last_triggered_at TEXT, created_at TEXT NOT NULL, updated_at TEXT NOT NULL
);
```

- Fechas `TEXT`: ISO 8601 en UTC, `datetime.now(UTC).isoformat()`.
- Un entrante se guarda con `status='delivered'`; un saliente, con `'sent'`. El orden es `sent < delivered < read` y
  **nunca retrocede**. Los acuses solo tocan filas `outgoing`.
- La multimedia recibida se guarda en `data/media/<session_id>/<messages.id>`, sin extensión. `media_path` guarda la ruta
  relativa a `data_dir`. Nunca se usa el nombre de archivo que mandó el remitente para formar una ruta. La multimedia
  enviada no se guarda.
- Fila de un envío multimedia: `type` = `kind`, salvo `voice` si es audio con `ptt`; `body` = pie o `""`; se rellenan
  `media_mimetype`, `media_filename` y `media_size`, y `media_path` queda a `NULL`.

## 9. `SessionManager`

En memoria, por sesión iniciada: `Runtime(engine, queue, consumer, send_lock, qr=None, teardown=None, logged_out=False)`. Además, un `asyncio.Lock` por
`session_id` para las operaciones de ciclo de vida.

### Estados

| Estado | Significado |
| --- | --- |
| `created` | Nunca iniciada |
| `initializing` | `start()` llamado, sin noticias aún |
| `qr_ready` | Hay un QR para escanear |
| `ready` | Conectada: única en la que se puede enviar |
| `disconnected` | Parada, desvinculada, o caída temporal con motor vivo |
| `failed` | Fallo definitivo; motivo en `lastError` |

`set_status()` actualiza la fila y emite `session.status` **solo si el estado cambia**. Al arrancar el programa, toda
sesión que no esté en `created` o `failed` pasa a `disconnected` sin emitir nada. No hay autoarranque.

### Eventos del motor

`emit(event)` hace `loop.call_soon_threadsafe(queue.put_nowait, event)`. Una tarea consumidora por `Runtime` los procesa
en orden; una excepción se registra y no mata al consumidor; siempre se llama a `queue.task_done()`.

| Evento | Efecto |
| --- | --- |
| `QrReady` | `runtime.qr = code`; estado `qr_ready`; emite `session.qr`; si `ENGINE=tryx`, imprime el QR con `segno.make(code).terminal(compact=True)` |
| `Ready` | `qr=None`; guarda `phone`, `push_name`, `connected_at`; borra `last_error`; estado `ready`; emite `session.authenticated` |
| `Disconnected` | Estado `disconnected`; emite `session.disconnected`; el `Runtime` sigue vivo |
| `LoggedOut` | `runtime.logged_out = True`; borra `phone`; estado `disconnected`; emite `session.disconnected`; programa `_teardown(borrar_credenciales=True)` |
| `EngineFailed` | Guarda `last_error`; estado `failed`; programa `_teardown(borrar_credenciales=False)` |
| `MessageIn` | Con `send_lock` tomado: `INSERT OR IGNORE`. Si la fila ya existía, fin. Si es nueva: guarda la multimedia y emite `message.sent` (si `from_me`) o `message.received` |
| `AckIn` | Con `send_lock` tomado: avanza cada fila; por cada una **que cambió**, emite `message.ack` |

`_teardown(session_id, runtime, borrar_credenciales)` se lanza con `asyncio.create_task` (el consumidor no puede esperarse a
sí mismo) y se guarda en `runtime.teardown`. Toma el lock de la sesión; si el `Runtime` registrado ya no es ese, no hace
nada. Si lo es: `engine.stop()`, cancela el consumidor, retira el `Runtime` y borra las credenciales si procede. **No cambia
el estado ni emite eventos**: el consumidor ya dejó `failed` o `disconnected`.

### Operaciones (todas bajo el lock de la sesión)

- **start**: 400 si ya hay `Runtime`. Estado `initializing`, borra `last_error`, crea cola, consumidor y motor, llama a
  `engine.start()`. Si lanza: `engine.stop()`, cancela el consumidor, retira el `Runtime`, estado `failed` con `last_error`, y 502.
- **stop**: `engine.stop()`, `await asyncio.sleep(0)`, `await queue.join()`, cancela el consumidor, retira el `Runtime`, estado
  `disconnected`. Si `runtime.logged_out`, borra también las credenciales: el `_teardown` pendiente ya no encontrará el `Runtime`. Sin
  `Runtime` no hace nada, y una sesión `created` sigue `created`.
- **logout**: 400 sin `Runtime`. `engine.logout()`, después lo mismo que `stop`, borra credenciales y `phone`. Si
  `engine.logout()` falla, se completa igualmente la limpieza local y se responde 502 avisando de que hay que quitar el
  dispositivo desde el teléfono.
- **delete**: si está `ready`, intenta `engine.logout()` y solo registra el fallo. Después para como `stop` y, **con el
  `send_lock` de ese `Runtime` tomado**, borra credenciales, `data/media/<id>/` y la fila. Así un envío en curso termina antes
  de que desaparezca la sesión.
- **Al cerrar el programa**: para todas las sesiones y cancela los webhooks pendientes.

### Envío

Se comprueba el estado (§10), se toma `send_lock` y, **ya dentro, se repite la comprobación** (404, 400 o 409); si el `Runtime`
registrado ya es otro, 409, porque la sesión pudo pararse durante la espera. Dentro: llama al motor, inserta la fila (`INSERT OR IGNORE`, `timestamp=int(time.time())`) y después emite
`message.sent`. El lock evita que un acuse o el eco del propio mensaje se procese antes de existir la fila; por eso cada
envío produce **exactamente un** `message.sent`. Si el motor falla no se guarda nada.

`await manager.drain(session_id)`: `await asyncio.sleep(0)` (porque `emit` usa `call_soon_threadsafe`), `queue.join()` y, si
`runtime.teardown` existe, también la espera. Guarda la referencia al `Runtime` al empezar; sin `Runtime` vuelve enseguida.

### Interfaces entre módulos

```python
class SessionManager:      # manager.py; usa Database, Webhooks y Settings
    async def create(self, name) / start(self, sid) / stop(self, sid) / logout(self, sid) / delete(self, sid)
    async def pairing_code(self, sid, phone) -> str
    async def send_text(self, sid, chat_id, text, quoted_id=None) -> dict      # Sent
    async def send_media(self, sid, chat_id, media: MediaOut) -> dict          # Sent
    async def react(self, sid, chat_id, message_id, emoji) -> None
    def ready_engine(self, sid) -> Engine                                      # aplica 404/400/409
    def runtime(self, sid) -> Runtime | None                                   # para engineLoaded, qr y /fake
    async def drain(self, sid) -> None
    async def close(self) -> None
class Webhooks:            # webhooks.py; Webhooks(db, settings, transport=None)
    def dispatch(self, session_id, event, data, key=None) -> None
    async def drain(self) -> None
    async def close(self) -> None
```

Los métodos de `Database` y los nombres privados quedan a criterio de quien implementa. Las funciones que convierten filas en
JSON de respuesta van en `api.py`; las que construyen `data` de webhook, en `manager.py`. `manager.py` lanza `ApiError`.

## 10. HTTP (`api.py`)

`create_app(settings: Settings, webhook_transport: httpx.AsyncBaseTransport | None = None) -> FastAPI`. Abre recursos en
`lifespan` y deja `app.state.manager`, `app.state.webhooks` y `app.state.api_key`.

- **Autenticación:** cabecera `X-API-Key`, con `APIKeyHeader(auto_error=False)` como dependencia para que `/docs` ofrezca *Authorize*, en todo salvo `GET /api/health`, `/docs` y `/openapi.json`; comparar con
  `secrets.compare_digest` sobre bytes. Si falla: 401.
- **Errores:** siempre `{"statusCode": 404, "message": "…", "error": "Not Found"}`, con `error` = `HTTPStatus(code).phrase`. Un
  `ApiError(status, message)` y manejadores para él, `starlette.exceptions.HTTPException` (cubre también los 404 y 405 del router), `RequestValidationError` (→ **400**, no 422) y
  `EngineError` (→ 502).
- **Cuerpos:** modelos con `extra="forbid"`.
- **Comprobaciones de una orden al motor:** sesión inexistente 404 → sin `Runtime` 400 → estado distinto de `ready` 409. Van antes que
  cualquier otra comprobación, salvo la validación del cuerpo.
- **Documentación:** `FastAPI(redoc_url=None)`.

| Método y ruta (`S` = `/api/sessions/{sessionId}`) | Cuerpo | Respuesta |
| --- | --- | --- |
| `GET /api/health` | | 200 `{status:"ok", timestamp}` |
| `POST /api/sessions` | `{name}` (`^[A-Za-z0-9-]{3,50}$`) | 201 Session; 409 si el nombre existe |
| `GET /api/sessions` | | 200 `[Session]` |
| `GET S` · `DELETE S` | | 200 Session · 204 |
| `POST S/start` · `S/stop` · `S/logout` | | 200 Session |
| `GET S/qr` | | 200 `{qrCode, status}`; `qrCode` = `segno.make(code).png_data_uri(scale=6)`. 400 si no está en `qr_ready` |
| `POST S/pairing-code` | `{phoneNumber}` (`^[0-9]{6,15}$`) | 201 `{pairingCode, status}`. 400 sin `Runtime` o ya `ready`; 409 si no está en `qr_ready` |
| `POST S/messages/send-text` | `{chatId, text, quotedMessageId?}` (`text` 1–4096) | 201 Sent |
| `POST S/messages/reply` | `{chatId, quotedMessageId, text}` | 201 Sent |
| `POST S/messages/send-image` · `-video` · `-document` | `{chatId, base64, mimetype, filename?, caption?}` | 201 Sent |
| `POST S/messages/send-sticker` | `{chatId, base64, mimetype}` | 201 Sent |
| `POST S/messages/send-audio` | `{chatId, base64, mimetype, ptt?: bool=false}` | 201 Sent |
| `POST S/messages/react` | `{chatId, messageId, emoji}` (`""` la quita; máx. 32) | 200 `{success:true}` |
| `GET S/messages?chatId=&limit=50&offset=0` (`limit` 1–100) | | 200 `{messages:[Message], total}`, por `timestamp` y `rowid` descendentes |
| `GET S/messages/{chatId}/{messageId}/media` | | 200 bytes. 404 si no hay archivo |
| `GET S/groups` | | 200 `[{id, name}]` |
| `GET S/contacts/check/{number}` | | 200 `{number, exists, whatsappId}`; `number` es lo recibido y `whatsappId` = `<dígitos>@c.us` o `null`. 400 si quedan menos de 6 o más de 15 dígitos |
| `POST S/webhooks` | `{url, events?, secret?, retryCount?}` | 201 Webhook |
| `GET S/webhooks` · `DELETE S/webhooks/{id}` | | 200 `[Webhook]` · 204 |

- **Sent**: `{messageId, timestamp}`; `messageId` es el id de WhatsApp.
- **Session**: `{id, name, status, phone, pushName, connectedAt, lastError, createdAt, updatedAt, engineLoaded}`; `engineLoaded` =
  hay `Runtime`.
- **Message**: `{id, sessionId, waMessageId, chatId, chatName, author, from, to, body, type, direction, status, timestamp, mediaMimetype, createdAt}`.
  `from`/`to`: en un entrante, `chatId` y `<phone>@c.us`; en un saliente, al revés. Si no hay `phone`, `""`.
- **Webhook**: `{id, sessionId, url, events, active, retryCount, lastTriggeredAt, createdAt, updatedAt}`. Nunca devuelve `secret`.
- **Cita y reacción:** el mensaje se busca en `messages` por sesión, chat y `wa_message_id`; si no está, 404. `sender_id` es
  `None` si es saliente; si no, `author` o, en un chat individual, `chat_id`. No se guarda la reacción.
- **mimetype:** `^[\w.+-]+/[\w.+-]+(;[ -~]*)?$` con `re.ASCII`, máximo 255. Uno recibido que no cumpla se guarda como
  `application/octet-stream`.
- **base64:** se admite prefijo `data:…;base64,`. Decodificar con `validate=True`: inválido o vacío 400; mayor que
  `media_max_bytes` 413. **[difiere]** No se admite `url`.
- **Descarga de multimedia:** `Content-Type` guardado, `Content-Disposition: attachment` y `X-Content-Type-Options: nosniff`, porque el
  contenido lo elige un tercero.

### Rutas de simulación

Solo se registran con `ENGINE=fake`; llevan autenticación. Exigen `Runtime` (400) y terminan con `manager.drain()`, así
que al recibir la respuesta el efecto ya es visible. Todas responden 200 `{success:true}`.

| Ruta | Cuerpo | Efecto |
| --- | --- | --- |
| `POST S/fake/scan` | | `engine.scan()` |
| `POST S/fake/incoming` | `{chatId, text, senderId?, pushName?, messageId?}` | `MessageIn` de texto; `senderId` por defecto es `chatId`; en un grupo es obligatorio (400); `messageId` por defecto es `"FAKE" + uuid4().hex.upper()` |
| `POST S/fake/ack` | `{messageId, status}` (`delivered` o `read`) | `AckIn` |
| `POST S/fake/disconnect` | `{loggedOut?: bool=false}` | `Disconnected("simulado")` o `LoggedOut("simulado")` |

## 11. Webhooks (`webhooks.py`)

Eventos: `message.received`, `message.sent`, `message.ack`, `session.status`, `session.qr`, `session.authenticated`,
`session.disconnected` y `*` (todos). En el alta: `url` empieza por `http://` o `https://` y mide hasta 2048; `events` no
vacío, por defecto `["message.received"]`; `secret` de 16 a 255 caracteres; `retryCount` de 0 a 5, por defecto 3.

```json
{"event": "message.received", "timestamp": "<ISO 8601>", "sessionId": "…",
 "idempotencyKey": "…", "deliveryId": "<uuid4>", "data": {}}
```

| Evento | `data` (todos incluyen `sessionId`) |
| --- | --- |
| `message.received`, `message.sent` | `id, chatId, from, to, body, type, timestamp, fromMe, isGroup`; más `author` (grupo entrante), `contact: {pushName}` si se conoce, y `media: {mimetype, filename, sizeBytes, omitted: true}` si hay. El archivo se pide por la ruta de multimedia |
| `message.ack` | `id, messageId` (el mismo id de WhatsApp en ambos), `chatId, status, ack` (`sent` 1, `delivered` 2, `read` 3) |
| `session.status` | `status` |
| `session.qr` | `qr` (texto, no imagen) |
| `session.authenticated` | `phone, pushName` |
| `session.disconnected` | `reason` |

- `data.id` es el id de WhatsApp.
- `idempotencyKey`: `msg_<sessionId>_<id>`, `ack_<sessionId>_<id>_<status>`; en el resto, `<evento>_<uuid4>`. Es la misma en
  todos los reintentos y para todos los webhooks de ese evento; `deliveryId` es distinto por webhook y se mantiene en sus reintentos.
- El cuerpo se serializa **una sola vez** a bytes; se firman y se envían esos mismos bytes.
- Cabeceras: `Content-Type: application/json`, `User-Agent: MALMWA-Webhook/0.1`, `X-OpenWA-Event`, `X-OpenWA-Idempotency-Key`,
  `X-OpenWA-Delivery-Id`, `X-OpenWA-Retry-Count` (0 en el primer intento) y, si hay secreto,
  `X-OpenWA-Signature: sha256=<hex HMAC-SHA256(secret, cuerpo)>`.
- Un intento inicial más `retryCount` reintentos, esperando `webhook_retry_delay * 2**n` (n = 0, 1, …). Es éxito cualquier 2xx; no se
  siguen redirecciones. Al agotar, se registra un error sin el cuerpo. `last_triggered_at` se actualiza al tener éxito.
- `dispatch()` no bloquea: crea una tarea por webhook y guarda la referencia. `await webhooks.drain()` espera a las pendientes; cada tarea se
  quita del conjunto con `add_done_callback`, y el bucle de `drain` debe ceder el control (`asyncio.sleep(0)`) en cada vuelta. El
  orden de llegada entre eventos no está garantizado.
- **[difiere]** No hay protección SSRF: el destino habitual es `localhost` y quien da de alta los webhooks es el dueño. Por eso no
  debe exponerse este servicio a terceros.
