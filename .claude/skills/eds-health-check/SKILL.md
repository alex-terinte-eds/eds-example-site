---
name: eds-health-check
description: Revisión completa del estado de un proyecto AEM Edge Delivery Services (estructura de la casa, código, web publicada, rendimiento, SEO, accesibilidad y seguridad) con un único informe priorizado. Úsala cuando pidan revisar, auditar o hacer un health check de un proyecto EDS, o al heredar un proyecto. Solo lectura.
---

# Health check de un proyecto EDS

Revisión **de solo lectura**: no modifiques archivos, no hagas commits ni publiques nada. Si algo se puede
arreglar, dilo en el informe con el archivo y la línea; el equipo decide.

Usa las skills oficiales de `adobe/skills` cuando estén disponibles y, si no, aplica tú sus criterios.
Al final, entrega **un solo informe** en español con el formato de abajo.

## 0. Contexto
- `git remote get-url origin` → `<owner>/<repo>`. URLs: `https://main--<repo>--<owner>.aem.live/` (publicada)
  y `.aem.page` (vista previa). Lee `AGENTS.md`, `package.json` y `ls blocks/`.

## 1. Estructura (homogeneidad con la plantilla de la casa)
- `AGENTS.md` con la "Capa de la casa", `CLAUDE.md`, `.claude/settings.json` con los plugins de `adobe-skills`,
  `.claude/skills/` de la casa, plantilla de PR, `.github/dependabot.yml`, `drafts/` en `.gitignore`.
- Sin restos de la plantilla de Adobe (`cleanup-on-create.yaml`, `sync-block-collection.*`, `.renovaterc.json`).
- `package.json` con nombre propio; sin dependencias de runtime ni paso de build.
- `scripts/aem.js` sin modificar respecto a la versión de Adobe (si puedes compararlo).
- Nada de contenido, imágenes de contenido ni secretos en el repositorio. Lo que no deba servirse, en `.hlxignore`.

## 2. Código
- `npm ci` (si no hay `node_modules`) y `npm run lint`: errores con archivo y línea.
- Revisa `blocks/`, `scripts/` y `styles/` con los criterios de **`code-review`** (rendimiento y carga en tres fases,
  CSS con ámbito al bloque, sin librerías pesadas, decoración defensiva, seguridad) y de **`eds-house-review`**
  (breakpoints de la casa, accesibilidad AA, modelo de contenido documentado, textos en el idioma del proyecto).
- Proyectos DA: reglas de **`aem-layout-view`** (mover, no copiar, el contenido del autor; sin `>`, `+`, `~`,
  `:first-child` sobre texto del autor; sin estado a nivel de módulo).
- Martech y analítica solo en `consented.js`, nunca en la fase eager.
- Bloques que dupliquen uno de la librería corporativa (accordion, carousel, tabs).

## 3. Web publicada
- Portada, `/nav`, `/footer`, `robots.txt`, `sitemap.xml` y que una URL inexistente dé 404.
- Enlaces del menú y del pie: que funcionen.
- Si está el plugin `aem-eds-content-ops`, usa **`content-audit`** (y, si hace falta, `sitemap-audit`,
  `link-rot-scanner`, `structured-data`, `heading-optimizer`) sobre la web publicada. Si no, revisa títulos,
  descripciones, un solo `h1` por página, `alt` en imágenes y `lang` en `<html>`.

## 4. Rendimiento y accesibilidad
- PageSpeed Insights (móvil) de la portada publicada:
  `https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=<url>&strategy=mobile&category=performance&category=accessibility&category=seo&category=best-practices`.
  En EDS el objetivo es **100**; por debajo de 90 es un problema. Explica las 2-3 causas principales que da el informe.
- Si está disponible, **`cwv-optimizer`** / **`performance-budget`** y **`accessibility-fix`** (en modo
  diagnóstico, sin aplicar cambios).

## 5. Seguridad y acceso
- `head.html` mantiene la CSP de Adobe (`script-src 'nonce-aem' 'strict-dynamic'`…).
- Sin tokens, claves ni URLs privadas en el código.
- Usuarios, roles y permisos de DA no se pueden ver desde el código: recuerda que se revisan en el instalador
  ("Revisar webs existentes") o con la skill `eds-kickstart`.

## Informe (formato obligatorio)

```
# Health check: <owner>/<repo> — <fecha>

| Área | Estado | Resumen |
|---|---|---|
| Estructura | 🟢/🟡/🔴 | … |
| Código | … | … |
| Web publicada | … | … |
| Rendimiento y accesibilidad | … | PageSpeed: R xx · A xx · SEO xx · BP xx |
| Seguridad | … | … |

## Qué arreglar primero
1. <problema> — <archivo:línea o URL> — <cómo arreglarlo, en una frase>
… (máximo 7, de más a menos importante)

## Detalle
<una sección por área con los hallazgos; lo que está bien, en una línea>
```

🟢 sin problemas · 🟡 mejoras recomendables · 🔴 algo roto o un riesgo. Sé concreto y no rellenes:
si un área está bien, dilo en una línea.
