# Memoria operativa

Estado vivo del proyecto para retomar el trabajo desde cualquier chat nuevo. **Leer antes de empezar y actualizar al terminar cada tarea** (reglas en `AGENTS.md`). Las decisiones confirmadas están en `docs/DECISIONES.md`; la descripción técnica, en `README.md`. El detalle de cada tarea vive en su Issue o PR: aquí va solo el resumen y el enlace.

**Si este archivo y GitHub no coinciden, gana lo verificable en GitHub y en el código.** Corregir este archivo en el mismo PR y avisar.

## Cómo retomar (lista corta)
1. Leer `AGENTS.md`, este archivo y `docs/DECISIONES.md`.
2. En GitHub: rama predeterminada y su SHA, Issues y PR abiertos, ramas sin fusionar y último CI (`Quality` y `Publicar en GitHub Pages`).
3. Comparar con *Estado actual*; si algo cambió, actualizar primero esta sección.
4. Seguir la *Siguiente acción*, o la tarea que pida el propietario, sin duplicar trabajo abierto.
5. Al terminar: actualizar *Estado actual*, *Cambios pendientes* y agregar una entrada arriba en la *Bitácora*.

## Estado actual
*Última actualización: 2026-11-28.*

| Tema | Estado |
|---|---|
| Versión | 3.9.2 (`package.json`). |
| Rama predeterminada | `main`, SHA `0076d987bc0efacafaa1b67dde064eb3f471ca10` (PR #9). La rama **no está protegida** (Issue #8). |
| CI en `main` | `Quality` y `Publicar en GitHub Pages` en verde para ese SHA (corridas 43688398233 y 43688398294, 2026-11-15). |
| Sitio publicado | `https://medinacaj.github.io/Travel-OS/` en modo local (sin Supabase). Pages activo desde 2026-10-10. Ningún agente lo ha revisado en el navegador: desde los contenedores de Claude el dominio está bloqueado por la red. |
| Supabase | No configurado (sin `SUPABASE_URL` ni `SUPABASE_ANON_KEY`). RLS verificado solo con pruebas estáticas; falta una prueba en una instancia autorizada (`docs/SECURITY_DEPLOYMENT.md`). |
| Search Console | Pendiente del propietario (agregar la propiedad, enviar el sitemap y pedir la indexación). |
| Issues abiertos | #8 Auditoría multidisciplinaria web v3.0 (P1/P2 pendientes). |
| PR abiertos | #10 (continuidad en el README): este cambio lo incluye y lo reemplaza. |

## Pruebas: cómo correrlas y última línea base
Comandos (los mismos de `.github/workflows/quality.yml`):
```bash
node tests/security_schema.mjs
node --test tests/security_schema_regressions.mjs
node --test tests/trip-input-validation.test.mjs
npm test   # build + tests/e2e.py + tests/e2e_cloud.py
```
Entorno: `npm i --prefix /tmp/leafletpkg leaflet@1.9.4` y Playwright para Python **en la versión que calce con el Chromium instalado**. No usar `playwright install` en los contenedores que ya traen navegador. Revisar la revisión en `/opt/pw-browsers/chromium-<rev>`: 1194 → `playwright==1.56.0` y 1243 → `playwright==1.63.0`. En CI se instala Chromium con `playwright install --with-deps`.

Última línea base (2026-11-28, contenedor de Claude, Chromium 1243 + Playwright 1.63.0, SHA `0076d98` + cambios solo de documentación):
- contrato RLS estático: OK;
- regresiones RLS: 7/7;
- validación de entradas: 2/2;
- `e2e.py`: 187 comprobaciones, **TODO OK**;
- `e2e_cloud.py`: 68 comprobaciones, **TODO OK**.

## Bloqueos
- **Supabase real:** no hay un proyecto autorizado y verificado para Travel-OS. Lo crea y configura el propietario; los pasos están en el README, sección "Base de datos central".
- **Verificación del sitio publicado:** los agentes en la nube no alcanzan `medinacaj.github.io`. La revisa el propietario o un agente con acceso de red a ese dominio.
- **Protección de rama:** requiere permisos de administrador del repositorio (P-03 en `docs/DECISIONES.md`).

## Cambios pendientes
Trabajo abierto que no se debe perder. Anotar rama, PR o archivo y su estado.
- PR #10 `docs/readme-continuidad-20261121`: incluido en el PR de la memoria operativa. Cerrarlo cuando ese PR se fusione.
- Ramas remotas ya fusionadas, que se pueden borrar si el propietario lo aprueba: `p1/cloud-security-and-ci-20261018`, `governance/legal-tech-review-20261018`, `p1/e2e-browser-ci-20261018`, `chore/multi-ai-handoff-2026-10`, `fix/supabase-rls-contract-20261113`, `ci/pages-security-gate-20261113`, `codex/fix-trip-input-validation-20261114`.
- Diferencias documentales detectadas el 2026-10-04 y aún sin corregir en el README:
  - la instalación de pruebas dice `pip install playwright && python -m playwright install chromium` (ver arriba cómo es en contenedores);
  - los ejemplos usan `travel-os` en minúsculas en vez de `Travel-OS`;
  - dice "6 secciones públicas", lo que no calza con `schema.sql` (D-202).
- El `CHANGELOG.md` no tiene entradas para los PR #1 a #9 (de seguridad, CI y validación). Completarlo a partir de esos PR, sin inventar fechas.
- Los workflows usan acciones `@v4`/`@v5` sobre Node 20, que GitHub ya no soporta (aviso en los logs de Pages); hoy no bloquea. Actualizarlas en un PR aparte.
- `package.json` sigue llamándose `ruta-ba-travel-os`, igual que los archivos `ruta-ba-*.html`. Es cosmético; no renombrar sin decisión del propietario.

## Siguiente acción concreta
1. Propietario: revisar y fusionar el PR de la memoria operativa, cerrar el PR #10 y confirmar en el navegador que el sitio publicado carga.
2. Agente: abrir un PR pequeño con las tres correcciones del README y las entradas faltantes del CHANGELOG (ver *Cambios pendientes*).
3. Después, según la prioridad del propietario: Supabase (D-201/D-203), Search Console, protección de rama (P-03) o los P1 del Issue #8.

## Bitácora
Entradas nuevas **arriba**, cada una de 5 líneas como máximo: fecha · agente · rama/PR/SHA · qué se hizo · pruebas · bloqueos · siguiente acción. No pegar logs ni transcripciones; enlazar el Issue, PR o corrida de CI.

- **2026-11-28 · Claude · `claude/new-session-1t17st` (incluye PR #10).** Se crea la memoria operativa permanente: reglas en `AGENTS.md`, este archivo, `docs/DECISIONES.md`, la sección del README y el punto 4 de `docs/agent-workflow.md`. Versión 3.9.2. Pruebas: línea base completa en verde (ver arriba). Sin cambios en la app. Siguiente acción: la de arriba.
- **2026-11-15 · PR #9 fusionado (`0076d98`).** Validación de coordenadas y fechas; CI y Pages en verde.
- **2026-11-14 · PR #6 y #7 fusionados.** `is_admin()` con `search_path` vacío, pruebas de regresión RLS y Pages bloqueado si fallan. Issue #5 cerrado.
- **2026-10-18/19 · PR #1–#4 fusionados.** QA de despliegue y auditoría estática de RLS, revisión jurídico-tecnológica, E2E y móvil en CI, protocolo multi-IA.
- **2026-10-10 · Claude.** Pages activado por el propietario; la corrida #3 de "Publicar en GitHub Pages" publicó en `https://medinacaj.github.io/Travel-OS/`. Las corridas #1 y #2 fallaron porque Pages no estaba activado.
- **2026-10-04 · Claude.** Línea base v3.9.1: 187 + 68 comprobaciones en verde; se detectaron las diferencias documentales listadas en *Cambios pendientes*.
