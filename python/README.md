# MALMWA (Python)

Versión reducida y en Python de este fork de [OpenWA](https://github.com/rmyndharis/OpenWA): una API HTTP local
para enviar y recibir mensajes de WhatsApp, probable en un portátil **sin teléfono, sin Docker y sin Node**.

> Estado: **diseño**. En esta carpeta todavía no hay código, solo la documentación para generarlo.

| Leer en este orden | Qué responde |
| --- | --- |
| [docs/01-ANALISIS.md](docs/01-ANALISIS.md) | Qué es el código actual, qué sobra, qué opciones hay en Python y qué se decidió |
| [docs/02-ESPECIFICACION.md](docs/02-ESPECIFICACION.md) | El contrato exacto: archivos, tipos, SQL, HTTP, webhooks, motores |
| [docs/03-PLAN.md](docs/03-PLAN.md) | Fases, pruebas y criterio de aceptación de cada una |

**Si eres una IA que va a generar el código:** 02 manda sobre 01 y 03. No hace falta leer `src/` (TypeScript). Lo que
02 no menciona está fuera de alcance: no lo añadas.
