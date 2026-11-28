# Decisiones confirmadas

Registro de decisiones vigentes del proyecto. **Ningún agente cambia una decisión sin aprobación del propietario.** Para reemplazarla, se agrega una nueva entrada con `Reemplaza: D-xxx` y la anterior se marca *Reemplazada*. El detalle técnico de cada funcionalidad está en `README.md`; aquí solo se fija **qué se decidió**, desde cuándo y dónde consta.

Estados: **Vigente** · **Reemplazada** · **Pendiente de decisión**.

## Gobierno y forma de trabajo

| ID | Decisión | Desde | Fuente | Estado |
|---|---|---|---|---|
| D-001 | El repositorio `medinacaj/Travel-OS` es la fuente oficial de código, decisiones y continuidad. No usar ni modificar `medinacaj/dr.claudio` (otro proyecto). | 2026-10-04 | Instrucciones del propietario | Vigente |
| D-002 | Cada cambio va en una rama nueva y termina en un PR que revisa el propietario. No se empuja directo a la rama predeterminada salvo pedido explícito. No se fusiona automáticamente. | 2026-10-04 | Instrucciones del propietario; `docs/agent-workflow.md` | Vigente |
| D-003 | Responder en español de Chile, de forma directa y breve. Si un cambio pedido rompe algo, empeora la accesibilidad o el SEO, o contradice algo anterior, avisar y preguntar antes. Con varias opciones razonables, mostrarlas con una recomendación. | 2026-10-04 | Instrucciones del propietario | Vigente |
| D-004 | Nunca inventar precios, ofertas, datos de viaje ni cifras. Sin dato real, decirlo. | 2026-10-04 | Instrucciones del propietario | Vigente |
| D-005 | No marcar nada como terminado sin verificarlo; si algo falla, mostrar el error. Si la documentación y el código no coinciden, avisar e indicar cuál es correcto según el código. | 2026-10-04 | Instrucciones del propietario | Vigente |
| D-006 | Antes de cada entrega: `npm test` y las pruebas de `quality.yml` en verde ("TODO OK"); toda funcionalidad nueva trae sus comprobaciones; revisar 1440 px y 390 px, claro y oscuro, sin scroll horizontal ni errores de consola; verificar SEO del build de producción. | 2026-10-04 | Instrucciones del propietario | Vigente |
| D-007 | Versionado semver en `package.json` (corrección = parche, funcionalidad = menor) con entrada fechada en `CHANGELOG.md`. Si cambia algo que describe el README, se actualiza en el mismo cambio. Si cambia la interfaz, se regenera la vista previa con `npm run preview`. | 2026-10-04 | Instrucciones del propietario | Vigente |
| D-008 | Revisión jurídico-tecnológica contextual (siete capas) según `docs/ASESOR_LEGAL_TECNOLOGICO.md`; no afirmar cumplimiento sin evidencia. | 2026-10-18 | PR #2 | Vigente |
| D-009 | Colaboración multi-IA (Claude, ChatGPT/Codex) por Issues, PR y SHA, con contexto incremental, según `docs/agent-workflow.md`. | 2026-10-19 | PR #4 | Vigente |
| D-010 | Memoria operativa permanente: cada agente recupera el contexto, continúa sin duplicar, respeta estas decisiones y actualiza `docs/MEMORIA_OPERATIVA.md` al terminar (pruebas, bloqueos, cambios pendientes y siguiente acción). El estado vivo se resume solo ahí; el detalle sigue en Issues y PR. | 2026-11-28 | Pedido del propietario; `AGENTS.md` | Vigente |

## Producto y diseño

| ID | Decisión | Desde | Fuente | Estado |
|---|---|---|---|---|
| D-101 | Varios viajes; cada viaje tiene 8 pestañas: Itinerario, Mapa, Lugares, Reservas, Documentos, Presupuesto, Pendientes y Compartir. No existen la pestaña "Resumen" ni la pantalla "Hoy" (`resumen` → Inicio, `dinero` → `presupuesto`). | 2026-10-02 | CHANGELOG 2.1.0–2.3.0 | Vigente |
| D-102 | El itinerario se muestra en **tabla** (no tarjetas), por día y agrupado en Mañana / Tarde / Noche. | 2026-10-01 | CHANGELOG 2.0.0 | Vigente |
| D-103 | Mapa Leaflet con capas Calles (por defecto), Terreno y Satélite; sin capa oscura. Exportación a Google My Maps por KML (no hay API); las notas privadas no se exportan. | 2026-10-02 | CHANGELOG 2.2.1, 3.3.0 | Vigente |
| D-104 | Inicio es un panel sin itinerario ni mapa y muestra **solo datos reales** (sin variaciones porcentuales, ingresos ni mensajes inventados). | 2026-10-02 | CHANGELOG 3.0.0, 3.1.0 | Vigente |
| D-105 | Tema por defecto "UI" claro; la app abre siempre en claro (no sigue el modo del sistema) y el oscuro se elige con luna/sol y se recuerda por dispositivo. | 2026-10-02 | CHANGELOG 3.9.0 | Vigente |
| D-106 | Contraste AA (≥ 4,5:1) para texto blanco sobre color: usar `#2563eb` / `#7c3aed`, no `#3b9ef5`. Mantener foco visible, etiquetas en formularios y navegación con teclado. | 2026-10-02 | CHANGELOG 3.2.0 | Vigente |
| D-107 | SPA estática (HTML + CSS + JS con módulos ES), sin framework ni dependencias npm en tiempo de ejecución; Leaflet 1.9.4 desde cdnjs; íconos Lucide (ISC) incrustados. | 2026-10-01 | README (Arquitectura) | Vigente |

## Datos, seguridad y publicación

| ID | Decisión | Desde | Fuente | Estado |
|---|---|---|---|---|
| D-201 | Sin variables de Supabase la app funciona en modo local. Con Supabase: modelo "público + admin"; solo usuarios de `admins` escriben, la seguridad la impone RLS en la base. Nunca usar la clave `service_role` (el build la rechaza). | 2026-10-01 | README; `supabase/schema.sql` | Vigente |
| D-202 | Siempre públicas: `deals`, `dealNews`, `dealDiscarded`, `publicTrips`. `meta`/`trips`/`imageUrls` de un viaje, públicas solo si está publicado. Todo lo demás (incluidos `dealSettings` y `tripIndex`) es privado. | 2026-10-01 | `supabase/schema.sql` | Vigente |
| D-203 | La publicación en GitHub Pages queda bloqueada si fallan las pruebas de contrato RLS. Las pruebas estáticas no reemplazan una prueba real en una instancia autorizada. | 2026-11-14 | PR #6, PR #7; `docs/SECURITY_DEPLOYMENT.md` | Vigente |
| D-204 | Publicación en GitHub Pages por GitHub Actions en cada push a `main`; URL canónica `https://medinacaj.github.io/Travel-OS/` (con mayúsculas). Vercel queda como alternativa no usada. | 2026-10-10 | Corrida Pages #3 | Vigente |
| D-205 | SEO obligatorio en cada entrega: HTTPS, `sitemap.xml` con URL absoluta, `robots.txt` con `Sitemap:`, `noindex` solo en vistas previas y en `404.html`, canonical, title y description únicos, Open Graph/Twitter con `assets/img/og-image.png`, JSON-LD, 404 real, móvil sin scroll horizontal a 390 px. Search Console no se simula: lo hace el propietario. | 2026-10-04 | Instrucciones del propietario | Vigente |
| D-206 | Las coordenadas vacías no se convierten en 0,0 y las fechas imposibles se rechazan. | 2026-11-15 | PR #9 | Vigente |

## Pendientes de decisión (preguntar antes de implementar)

| ID | Tema | Estado |
|---|---|---|
| P-01 | Qué temas opcionales se quitan de Ajustes (Claro, Noche, Arena, Factory, Seline, Steep). | Pendiente de decisión |
| P-02 | Ideas propuestas sin aprobar: PWA instalable y uso sin conexión; tarjeta "Siguiente actividad" en Inicio; foto de portada por viaje; envío diario automático del informe de ofertas por correo; alojar las fuentes en el propio sitio; exportar el itinerario a PDF. | Pendiente de decisión |
| P-03 | Activar la protección de la rama `main` (revisión de PR y checks obligatorios). Issue #8. | Pendiente de decisión |
