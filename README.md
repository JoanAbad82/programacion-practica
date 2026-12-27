# Programación Práctica

[![CI](https://github.com/JoanAbad82/programacion-practica/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/JoanAbad82/programacion-practica/actions/workflows/ci.yml)


Plataforma de aprendizaje local para aprender a leer, entender y modificar
código con Python y PowerShell. La aplicación se publica como sitio estático y funciona
sin backend.

## Objetivo

Construir una base práctica de programación con estudio guiado, práctica
objetiva y recuperación activa, midiendo el dominio **por concepto** y no por
mera exposición.

## Inventario y publicación

| Bloque | Unidades | Conceptos | Preguntas | Tarjetas |
| --- | ---: | ---: | ---: | ---: |
| [B1 · Fundamentos y Comandos Básicos](content/block-1/manifest.json) | 12 | 56 | 200 | 80 |
| [B2 · Automatización práctica con archivos y datos](content/block-2/manifest.json) | 12 | 72 | 240 | 96 |
| **Total** | **24** | **128** | **440** | **176** |

Los manifiestos enlazados definen las cantidades por bloque. La portada
(`app/page.tsx`) suma ambos y `app/estudiar/page.tsx` muestra el desglose.
`PROJECT_STATUS.json` describe el estado general del proyecto.

**Autoría de B2.** Su README y los informes de preparación describen etapas
anteriores. El validador `scripts/validate-block2-content.mjs` exige conservar
en el manifiesto la marca `NOT_PUBLISHED` y la rama de creación. Estos campos
describen el origen del bloque. El esquema `schemas/block-manifest.schema.json`
es específico de B1.

**Publicación observada el 27/12/2026.** [Estudiar](https://programacion-practica.pages.dev/estudiar)
mostraba ambos bloques disponibles y sus dos índices eran accesibles. Para
conocer el estado de otro despliegue, comprueba sus rutas y el desglose.
Esta observación no certifica cada ejercicio ni identifica el commit servido.

## Funciones

- **Estudiar**: unidades de ambos bloques organizadas por concepto.
- **Tests**: preguntas con 4 modos (bloque, unidad, repaso de
  errores y adaptativo) y sesiones de 10, 20 o 30 preguntas.
- **Tarjetas**: flashcards con repetición adaptativa y tres valoraciones
  (no la sabía / dudé / la sabía).
- **Progreso**: dominio unificado por concepto a partir de estudio, tests y
  tarjetas.
- **Ajustes**: tema claro, oscuro o sistema y borrado controlado de los datos
  locales.
- **Sesiones reproducibles**: cada sesión guarda identificador y semilla; los
  parámetros viajan en la URL, por lo que una sesión puede reanudarse o
  compartirse como enlace.

## Stack

- Next.js 16 (App Router) con **Static HTML Export** (`output: "export"`).
- React 19 + TypeScript.
- Tailwind CSS 4.
- Playwright para los escenarios end-to-end.
- Node.js >= 22.13.

Sin base de datos, sin API externa obligatoria, sin SSR en producción y sin
IA/LLM en tiempo de ejecución.

## Uso local

```bash
npm install
npm run dev          # servidor de desarrollo en http://localhost:3000
npm run build        # genera el sitio estático en out/
```

Para revisar el artefacto real de producción, sirve `out/` con el servidor
estático incluido:

```bash
npm run build
npm start            # http://127.0.0.1:4310 (equivale a node scripts/serve-static-export.mjs)
```

`next start` no se usa: no es compatible con `output: "export"`, que es
precisamente el objetivo de despliegue.

## QA

```bash
npm run check                 # validadores + lint + typecheck + tests + build + export
npm run audit:content         # auditoría de contenido -> qa/RC1_CONTENT_AUDIT.json
npm run build                 # next build (Static HTML Export -> out/)
npm run test:e2e              # Playwright contra out/ servido estáticamente
npm run test:e2e:install      # instala Chromium para Playwright
npm run qa:http               # smoke HTTP de 16 rutas sobre out/
npm audit --omit=dev          # dependencias de producción
node scripts/qa-source-inventory.mjs --verify   # comparación con el inventario histórico RC1
```

Los archivos de `release/RC1_*` y los informes de QA de cada versión
documentan esa candidata. Un desfase de `--verify` frente a RC1 indica
diferencias de fuentes. Para validar la revisión actual usa `npm run check`
y conserva los informes históricos sin regenerarlos.

GitHub Actions ejecuta `npm run check` sobre Node.js 24.13.0 en cada pull request y push a `main`, de modo que los validadores, lint, typecheck, tests, build y QA del export estático quedan visibles como evidencia pública.

## Publicación en Cloudflare Pages

Este repositorio se publica como **Next.js (Static HTML Export)**. No usa
Pages Functions, Workers, SSR ni backend.

| Ajuste | Valor |
| --- | --- |
| Framework preset | Next.js (Static HTML Export) |
| Build command | `npx next build` |
| Build output directory | `out` |
| Variables de entorno | ninguna |
| Root directory | raíz del repositorio |

`next build` genera `out/` con `/`, `/estudiar`, `/estudiar/b1`,
`/estudiar/b2`, las rutas de unidad de cada bloque, `/tests`, `/tarjetas`, `/progreso`, `/ajustes` y un
`404.html` propio. Las sesiones y los resultados de tests y tarjetas se
reconstruyen desde los parámetros de la URL en el navegador, por lo que
conservan su comportamiento en un sitio completamente estático.

## Progreso local

El progreso vive **solo en el navegador** (`localStorage`) y permanece en tres
espacios versionados e independientes:

- `pp-study-progress-v1` — estado de estudio por unidad.
- `pp-quiz-history-v1` — sesiones, respuestas y estadísticas de tests.
- `pp-flashcard-history-v1` — sesiones, valoraciones y cola de repaso.

La preferencia visual `pp-theme` es independiente y no se borra al reiniciar
el progreso educativo. No hay cuentas, sincronización entre dispositivos ni
envío de datos a servicios externos; borrar los datos del navegador elimina el
progreso local.

## Estructura

```text
app/          rutas (App Router) del sitio
components/   UI de estudio, tests, tarjetas, progreso y ajustes
content/      contenido canónico de B1 y B2 (unidades, conceptos, preguntas, tarjetas)
lib/          motores, almacenamiento local, carga de contenido y helpers
scripts/      validadores, auditorías, inventario y servidor estático de QA
e2e/          escenarios Playwright
schemas/      JSON Schemas del contenido y del progreso
docs/         informes de QA y publicación
```

## Estado machine-readable

`PROJECT_STATUS.json` resume estado, arquitectura, fuentes canónicas, validación y límites de interacción para agentes y sistemas de recuperación.

## Contexto para agentes

`AGENTS.md` define las fuentes canónicas, límites de arquitectura y la definición de terminado para agentes de código. Los JSON Schemas, manifests de contenido y `release/` actúan como superficies machine-readable de verificación.

## Seguridad y contribución

- [SECURITY.md](SECURITY.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)

## Licencia

Licenciado bajo [Apache License 2.0](LICENSE).
