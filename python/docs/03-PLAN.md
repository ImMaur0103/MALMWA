# 03 · Plan

Cada fase termina cuando se cumple su criterio, no antes. Las fases 1 y 2 no necesitan teléfono ni `tryx`.

| Fase | Se construye | Hecho cuando |
| --- | --- | --- |
| **1. Núcleo** | `pyproject.toml`, `config`, `errors`, `jid`, `db`, `engines/base`, `engines/fake`, `webhooks`, `manager` | Pasan las pruebas 1–9 |
| **2. API** | `models`, `api`, `__main__`, rutas de simulación | Pasan todas las pruebas y el recorrido manual |
| **3. WhatsApp real** | `engines/tryx_engine.py` | Lista de la fase 3, con un **número de pruebas** |
| **4. Limpieza** | Nada nuevo: borrar el TypeScript | El usuario lo aprueba tras usar la fase 3 |

## Pruebas (fases 1 y 2)

`pytest`, sin plugins. Cada prueba es una función normal que llama a `asyncio.run(caso())`. Dentro:

```python
app = create_app(Settings(data_dir=tmp_path, api_key="k", webhook_retry_delay=0), webhook_transport=httpx.MockTransport(receptor))
async with app.router.lifespan_context(app):
    async with httpx.AsyncClient(transport=httpx.ASGITransport(app=app), base_url="http://t", headers={"X-API-Key": "k"}) as c:
        ...
```

Nada de `sleep` para sincronizar: `manager.drain()` y `webhooks.drain()`. En la fase 1, donde aún no hay API, se usan
`SessionManager` y `Webhooks` directamente.

1. `jid`: los casos de 02 §4, y que `to_wire(to_neutral(x))` conserva teléfono, grupo y lid.
2. Ciclo de vida: `created → initializing → qr_ready → ready → disconnected`; al reiniciar, `ready` sin QR.
3. Un entrante repetido con el mismo id deja una fila y un solo webhook.
4. Un envío deja una fila y un `message.sent`, aunque llegue después su eco (`MessageIn` con `from_me`).
5. Acuses: `read` y luego `delivered` se queda en `read` y emite un solo `message.ack`.
6. `LoggedOut` borra credenciales, retira el `Runtime` y no se bloquea; después se puede iniciar y pide QR, también si se llama a `stop`
   justo después de `LoggedOut`.
7. `EngineError` al enviar no guarda fila.
8. Webhook: firma correcta sobre los bytes recibidos; falla dos veces y acierta a la tercera con igual `deliveryId`; se
   detiene tras `1 + retryCount` intentos.
9. Borrar una sesión elimina mensajes, webhooks, credenciales y multimedia.
10. HTTP: 401 sin clave; 400 por cuerpo inválido o campo desconocido; 404, 400 y 409 en el orden de 02 §10; 413; 502 con `"!fail"`.
11. Responder y reaccionar: 404 si el mensaje no existe; con uno existente, `engine.sent` contiene la cita correcta.
12. Con `ENGINE=tryx` las rutas `/fake/` no existen (404). Construir la app no importa `tryx`.
13. Contrato: cada ruta no simulada existe en `/openapi.json` de la raíz del repositorio con el mismo método, y las claves de Session,
    Message, Webhook y Sent son un subconjunto de `SessionResponseDto`, `MessageListItemDto`, `WebhookResponseDto` y `MessageResponseDto`.
    Se comparan las rutas sustituyendo cada `{…}` por `{}`.

## Recorrido manual (fase 2)

Desde `python/`, instalar:

```bash
python3 -m venv .venv && .venv/bin/pip install -e '.[dev]'
```

Arrancar con el motor falso:

```bash
API_KEY=dev .venv/bin/python -m malmwa
```

Abrir `http://127.0.0.1:2785/docs` o usar `curl`: crear sesión, iniciar, `fake/scan`, `send-text`, `fake/incoming` y leer
`GET …/messages`. Deben verse dos mensajes, uno `outgoing` y otro `incoming`.

## Fase 3: comprobar `tryx`

Antes de escribir `TryxEngine`, un guion de unas 40 líneas (que no se guarda en el repositorio) registra los eventos de
02 §7, los imprime y responde `pong` a `ping`. Se comprueba, en este orden:

- [ ] Instala, importa, muestra QR y vincula.
- [ ] Los handlers corren en el bucle de `asyncio` (si no, `call_soon_threadsafe` ya lo cubre) y `run()` vuelve tras `shutdown()`.
- [ ] Al reiniciar reconecta sin QR, y tras cortar la red se recupera solo.
- [ ] Envía y recibe texto e imagen, en chat individual y en grupo.
- [ ] Llegan acuses de entregado y leído.
- [ ] ¿Llega un `EvMessage` con los envíos propios? (02 §9 funciona en ambos casos.)
- [ ] Un remitente `@lid` se convierte en teléfono; anotar qué trae `sender_alt` y `recipient_alt`.
- [ ] La cita se ve bien en el teléfono, sobre un mensaje ajeno y sobre uno propio.
- [ ] Desvincular desde el teléfono produce `EvLoggedOut`.

Cada diferencia con 02 §7 se corrige **en el documento** antes que en el código.

**Criterio de abandono:** si no vincula, no reconecta o pierde mensajes de forma repetida, se deja `tryx` y se escribe
`BaileysEngine` (plan B): un proceso Node pequeño con Baileys que habla JSON por líneas en stdin/stdout e implementa la
misma interfaz `Engine`. No cambia ningún otro archivo salvo `create_engine`.

## Fase 4: limpieza

Se borra todo lo que no es `python/`, `LICENSE` ni `.git*`, y `python/` pasa a la raíz. Es destructivo e impide traer
cambios de OpenWA con facilidad, así que se hace en un commit propio y solo con aprobación del usuario. La prueba 13
necesita `openapi.json`: moverlo antes a `tests/openwa-openapi.json`. Los flujos de `.github/` son del proyecto original y se borran también.
