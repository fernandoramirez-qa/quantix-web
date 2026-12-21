# 2026-12-21 — Política de privacidad de QPulso (quantix-web#6)

## Qué pidió Jose

Publicar la política de privacidad de QPulso, que Meta exige para enviar la revisión de `Instagram Public Content Access` de la app QPulso (2131424974412721, qpulso#66). «Ábrelo por favor y lo deja publicado de una vez» (2026-12-21 11:02).

**Clasificación:** NUNCA EXISTIÓ. La única política publicada (`/privacidad`) es la de viewQ y no menciona QPulso ni los datos de Meta.

## Qué se cambió

| Archivo | Cambio |
|---|---|
| `src/components/pages/PrivacidadQpulso.astro` | El contenido de la política, ES y EN: cuentas de usuario, información de cada cliente, datos de Instagram (Business Discovery y búsqueda de hashtags), dónde se guardan y encargados, conservación, eliminación (`#eliminacion`), derechos de la Ley 1581 |
| `src/pages/privacidad/qpulso.astro` · `src/pages/es/privacidad/qpulso.astro` | Las dos rutas, con el layout común |
| `src/i18n/es.json` · `src/i18n/en.json` | `seo.privacyQpulso.title` y `.desc` |

La política solo afirma lo que está en `docs/support/ARCHITECTURE.md` de qpulso: Instagram desde `@quantixanalitic`, cada publicación medida 35 días, sin comentarios ni autores; hashtags sin texto ni usuario; Azure Central US; Qpasa con Anthropic y la voz con Azure OpenAI; aislamiento, auditoría y acceso de soporte (qpulso#111, #112).

**Compromiso nuevo que asume Quantix:** borrar los datos pedidos en un máximo de 15 días hábiles y confirmarlo por correo (sección 6).

**Rutas en pantalla:**
- https://www.quantixanalitic.com/privacidad/qpulso (inglés): la URL de la política para Meta.
- https://www.quantixanalitic.com/privacidad/qpulso#eliminacion: la URL de eliminación de datos para Meta.
- https://www.quantixanalitic.com/es/privacidad/qpulso (español).

No se enlaza desde el menú ni desde el pie, igual que `/privacidad/calendario`.

## SHA del merge a main

`34f2041` (PR #7), 2026-12-21. Desplegado y comprobado en https://www.quantixanalitic.com/privacidad/qpulso el mismo día. La URL quedó registrada en la app QPulso de Meta para el App Review de qpulso#66.
