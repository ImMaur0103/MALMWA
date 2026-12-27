# 01 · Análisis: de OpenWA (TypeScript) a MALMWA (Python)

Medido sobre el commit `c3c6e99` (OpenWA 0.42.0). Las cifras son `wc -l`, con comentarios y líneas en blanco.

## 1. Conclusión

1. **No traducir el código: reescribir un subconjunto.** El original resuelve problemas de un servicio multi-nodo y
   multi-cliente. Para pruebas locales no existe casi ninguno de esos problemas.
2. **La pieza difícil no es la API, es el protocolo de WhatsApp.** En Python hay que apoyarse en una librería. La
   candidata es `tryx`, y está sin probar contra WhatsApp real (§4).
3. **Aislar esa dependencia tras una interfaz pequeña**, con un motor falso (`FakeEngine`) como primera
   implementación. Así, todo lo demás se desarrolla y se prueba sin WhatsApp.
4. Tamaño esperado: **unas 1.500 líneas** de Python, frente a unas 167.000 en `src/`. Una generación de prueba hecha solo
   con esta documentación ocupó 1.464 líneas, sin contar tests.

## 2. Qué hay hoy

| Parte | Líneas sin tests | Líneas de tests |
| --- | ---: | ---: |
| `src/` total (674 archivos) | 167.309 | 420.319 |
| └ `src/modules/` (lógica y API) | 84.048 | 208.809 |
| └ `src/engine/` (WhatsApp) | 43.257 | 120.089 |
| └ `src/core/` (plugins, hooks, agentes) | 16.511 | 34.039 |
| └ `src/common/` | 11.234 | 32.174 |
| └ `src/database/` | 6.954 | 14.711 |
| └ `src/config/` | 4.141 | 9.426 |

Además: panel React (`dashboard/`), 5 SDK (`sdk/`), chart de Helm (`charts/`), 210 operaciones HTTP en `openapi.json`,
24 entidades de base de datos y 228 variables en `.env.example`.

### Cómo funciona

```
cliente HTTP ─► controller ─► service ─► IWhatsAppEngine ─► adaptador ─► WhatsApp
                                  │                              │
                                  ▼                              ▼ eventos
                              base de datos ◄── proyectores ◄── callbacks
                                                    └─► webhooks / WebSocket / plugins
```

- **La buena idea que se conserva:** `src/engine/interfaces/whatsapp-engine.interface.ts` separa la aplicación de la
  librería de WhatsApp. Hay dos adaptadores: `whatsapp-web.js` (maneja un Chromium) y Baileys (habla el protocolo).
- **También se conservan:** ids neutros de chat (`src/engine/identity/wa-id.ts`), estados de sesión, rutas, forma de los
  JSON y firma de webhooks.

### De dónde sale la complejidad

| Causa | Evidencia | ¿Hace falta en local? |
| --- | --- | --- |
| Varios nodos compartiendo sesiones (dueño, *lease*, reenvío entre nodos) | `session-ownership.service.ts` 1.395, `session-proxy.interceptor.ts` 1.122; la palabra «lease» aparece en 32 archivos | No |
| Dos motores y su paridad | 36.731 líneas en `engine/adapters` | No: un motor real y uno falso |
| Parches sobre librerías de terceros | 13 scripts `scripts/patch-*.js` que corren al instalar | No |
| Plugins aislados e integraciones | `core/plugins` 13.265, `modules/integration` 6.009 | No |
| Entrega de webhooks a prueba de caídas | `modules/webhook` 8.188 (outbox, reconciliador, *redrive*) | No: 3 reintentos en memoria |
| Persistencia a prueba de caídas y carreras | outbox, *park* y proyectores en `modules/session` (22.751) | No: un proceso, un hilo |
| Ritmo de envío, lotes, idempotencia | `send-pacing` 1.645, `bulk-message` 1.709 | No |
| Dos bases de datos y migraciones | SQLite y PostgreSQL, 77 archivos en las carpetas de migraciones | No: SQLite, un esquema |
| Roles, claves por sesión y por chat, cookies | `modules/auth` 4.145 | No: una clave opcional |

Esa complejidad es legítima para un servicio en producción; lo que la hace sobrar aquí es el caso de uso.

## 3. Qué cambiar

| Función | Decisión |
| --- | --- |
| Crear, arrancar, parar, desvincular y borrar sesiones; QR y código de emparejamiento | **Conservar** |
| Enviar texto, imagen, vídeo, audio/nota de voz, documento, sticker; responder; reaccionar | **Conservar** |
| Recibir mensajes y acuses (enviado, entregado, leído) | **Conservar** |
| Historial guardado de mensajes, lista de grupos, comprobar un número | **Conservar** |
| Webhooks con firma HMAC | **Conservar, simplificado** |
| Motor falso con mensajes entrantes simulados | **Añadir** (no existe en el original) |
| Editar/borrar mensajes, administrar grupos, encuestas, ubicación, contactos, etiquetas, canales, estados, catálogo, llamadas | **Aplazar**: `tryx` declara API para casi todo; se añade cuando haga falta |
| Panel, plugins, integraciones, MCP, búsqueda, métricas, auditoría, S3, Redis, PostgreSQL, Docker, multi-nodo, lotes, plantillas, automatizaciones | **Eliminar** |

Las rutas y los JSON conservados mantienen los nombres de OpenWA. Ventaja concreta: el SDK Python de
`sdk/python` sirve como cliente para esas rutas mientras se manden solo los campos de 02 §10; los demás campos de OpenWA
(`url`, `mentions`, `linkPreview`, `config`…) se rechazan con 400 en vez de ignorarse en silencio.

## 4. La librería de WhatsApp en Python

Comprobado el 2026-12-27 en PyPI:

| Opción | Estado comprobado | Veredicto |
| --- | --- | --- |
| `neonwize` | **404 en PyPI**: ya no se puede instalar, aunque muchos tutoriales la recomiendan | Descartada |
| **`tryx` 2.2.0** | MIT, publicada el 2026-12-25, *wheels* para Linux, macOS y Windows, `asyncio`, núcleo Rust; se declara **alpha** | **Elegida** |
| `pywa` 4.7.0 | Activa. Usa la API **oficial** de Meta: exige cuenta de empresa y webhook público | No sirve para uso local con un número propio; es la opción correcta para producción |
| `yowsup` 3.3.0 | Sin versión desde 2021, GPL-3+ | Descartada |
| `openwa` (PyPI) 1.3.16 | De 2021; es otro proyecto con el mismo nombre | Descartada. **No instalarla por error** |
| `whatsfly` 0.0.231 | Sin versión desde abril de 2024 | Descartada |
| Puente a Baileys en Node | Baileys está activo y es el motor de este repositorio | **Plan B**: mantiene Node en el proyecto |

### Qué se ha verificado de `tryx` y qué no

- **Verificado (leyendo los `.pyi` de la *wheel* 2.2.0):** existen todas las clases y firmas que cita 02 §7.
- **No verificado:** no se ha instalado, importado ni conectado a WhatsApp. Que una firma exista no prueba que funcione.
  Por eso el plan pone esa comprobación en una fase propia, con criterio de abandono.

Riesgos: es alpha y pasó de 0.2 a 2.2 en nueve meses (fijar `tryx==2.2.0`); es un binario de unos 60 MB
publicado por un único autor; y tendrá acceso completo a la cuenta vinculada.

## 5. Riesgos que no elimina ningún diseño

- **Bloqueo de la cuenta.** `tryx` y OpenWA usan clientes no oficiales. WhatsApp puede restringir el número. Usar
  siempre uno de pruebas, nunca el personal, y no hacer envíos masivos.
- **WhatsApp cambia el protocolo sin avisar.** Una versión fijada puede dejar de conectar de un día para otro.
- **Credenciales en disco.** `data/` contiene la sesión: quien la copie, controla la cuenta. No se sube a git.
- **Lo que se pierde frente a OpenWA:** si el proceso muere, se pierden los webhooks pendientes de reintento. Aceptable
  en pruebas, no en producción.

## 6. Alternativa que conviene conocer

Si el objetivo fuera solo **controlar WhatsApp desde Python**, sin editar el servidor, basta con ejecutar OpenWA tal cual
y usar `sdk/python`: cero líneas nuevas. La reescritura compensa porque se quiere poder leer y modificar el código.

## 7. Licencia

OpenWA es MIT. El proyecto Python debe conservar el aviso de copyright de `/LICENSE`.
