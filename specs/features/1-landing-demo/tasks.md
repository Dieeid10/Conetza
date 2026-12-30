---
feature: 1-landing-demo
status: approved
created: 2026-12-24
---

# 1 — Tasks: Landing con demo interactiva del buscador y del área de creadores

> Tareas en el orden de las **tres entregas** del design. Cada entrega se publica sola en Vercel al terminar su verificación.
> Una tarea = un área = un PR en el repo de esa área (tabla "Áreas" de `PROJECT.md`): `db` → `conetza-supabase`,
> `web` → `conetza-web`, `ops` → sin código (issue en `Conetza`). Branch: `1-t#-slug`. PR: `[1] T#: título` con `Closes #N`.
> Cada tarea incluye sus tests. "Depende" puede cruzar repos: la tarea de `db` tiene que estar mergeada antes.

<!-- Con GitHub, /tasks agrega el sub-issue al final de cada línea: **T1** — título (#42),
     o (owner/repo#42) si el issue vive en otro repo (multi-repo). -->

---

# Entrega 1 — Landing y lista de espera

## Fase 1 — Base de datos

- [x] **T1** — Migración: tablas `waitlist`, `events` y `rate_limit_hits` con RLS y sin permisos para `anon`/`authenticated` (Dieeid10/conetza-supabase#1)
  - Área: db
  - Archivos: `migrations/<ts>_landing_waitlist_events.sql`, `tests/010_waitlist.test.sql` (permisos de tablas)
  - Hecho cuando: `npx supabase db reset` aplica la migración; pgTAP prueba que `anon` y `authenticated` no pueden leer, insertar, modificar ni borrar en las tres tablas; que los `check` y el `unique (email_normalized, reason)` existen; y que ninguna tabla tiene una columna de IP.
  - Cubre: AC-2.9, AC-8.5, AC-8.6, NFR-5

- [x] **T2** — Función `join_waitlist` con validación, deduplicación, campo trampa y límite por IP (Dieeid10/conetza-supabase#2)
  - Área: db
  - Archivos: migración nueva `<ts>_join_waitlist.sql`, `tests/010_waitlist.test.sql`
  - Hecho cuando: pgTAP prueba los 7 pasos del design (deduplica sin distinguir mayúsculas y por motivo; motivos distintos se guardan aparte; exige usuario de Twitch en `reclamar_canal`; `''` → `null`; quita la "@"; devuelve `invalid` con los campos; con `p_honeypot` no guarda; el 6.º intento en 10 minutos da `rate_limited`; `p_policy_version` futura lanza excepción); `revoke execute … from public, anon, authenticated` y `has_function_privilege` solo `true` para `service_role`; `set search_path = ''`.
  - Depende: T1
  - Cubre: AC-2.4, AC-2.5, AC-2.6, AC-2.9, AC-2.10, AC-2.11, AC-3.3, AC-8.5, AC-8.6, NFR-5

- [x] **T3** — Purga de `rate_limit_hits` y jobs de `pg_cron` (Dieeid10/conetza-supabase#3)
  - Área: db
  - Archivos: migración nueva `<ts>_rate_limit_purge.sql`, `tests/030_purge.test.sql`
  - Hecho cuando: `purge_rate_limit_hits()` borra los registros de más de 10 minutos y `join_waitlist` la llama al inicio; hay un job cada minuto para la purga y uno semanal que borra `cron.job_run_details` de más de 7 días; la función no la puede ejecutar `public`/`anon`/`authenticated` (pgTAP).
  - Depende: T2
  - Cubre: AC-2.12

- [x] **T4** — Función `log_event` con lista cerrada, reemplazo de emails y límite por IP (Dieeid10/conetza-supabase#4)
  - Área: db
  - Archivos: migración nueva `<ts>_log_event.sql`, `tests/020_events.test.sql`
  - Hecho cuando: pgTAP prueba que acepta `visit`, `search` y `click` con sus claves; rechaza nombres, claves de más y largos mayores al máximo; reemplaza lo que tenga forma de email por `[email]`; pasado el límite (120 en 10 minutos por `ip_hash`) no guarda y no falla; solo la ejecuta `service_role`.
  - Depende: T3
  - Cubre: AC-17.3, AC-17.5, AC-17.7, NFR-5

## Fase 2 — Base de la web

- [x] **T5** — Tokens de marca en Tailwind 4 y test de valores sueltos (Dieeid10/conetza-web#1)
  - Área: web
  - Archivos: `scripts/sync-tokens.mjs`, `src/styles/tokens.css`, `src/app/globals.css`, `src/__tests__/no-loose-values.test.ts`
  - Hecho cuando: el script regenera `tokens.css` desde `../docs/brand/tokens.json` con la traducción del design (valores `dark`, defaults de Tailwind reseteados, bloque aparte con borde 1 px, foco 2 px y ancho 420 px); `globals.css` lo importa y usa `bg`/`ink`/`font-sans` y el anillo `focus`; el test falla si hay hex, `rgb(` o `px` en `src/app` o `src/components` fuera de `tokens.css`.
  - Cubre: NFR-6

- [x] **T6** — Lectura y hash de la IP, cliente de Supabase de servidor y variables de entorno (Dieeid10/conetza-web#2)
  - Área: web
  - Archivos: `src/server/client-ip.ts`, `src/server/ip-hash.ts`, `src/lib/supabase/server.ts`, `.env.example`, `package.json` (`@supabase/supabase-js`, `server-only`), tests unitarios
  - Hecho cuando: `getClientIp` usa `x-forwarded-for` por defecto, respeta `CLIENT_IP_HEADER`, toma la primera IP, normaliza IPv6 a /64 y devuelve `'local'` sin header; `hashIp` es estable en el día, cambia al día siguiente y nunca devuelve la IP; los tres módulos importan `server-only`; `.env.example` documenta las variables nuevas.
  - Cubre: AC-2.12, NFR-4, NFR-5

- [x] **T7** — Test de CI: secretos fuera del bundle del cliente (Dieeid10/conetza-web#3)
  - Área: web
  - Archivos: `scripts/check-client-bundle.mjs`, `.github/workflows/ci.yml`
  - Hecho cuando: el job de CI hace `next build` con valores de prueba conocidos en `SUPABASE_SERVICE_ROLE_KEY` e `IP_HASH_SECRET` y el script falla si esos valores o sus nombres aparecen en `.next/static/` (verificado a mano rompiéndolo una vez: importar la clave desde un componente de cliente hace fallar el job).
  - Depende: T6
  - Cubre: NFR-5

- [x] **T8** — Validación compartida de la lista de espera y versión de la política (Dieeid10/conetza-web#4)
  - Área: web
  - Archivos: `src/lib/validation/waitlist.ts`, `src/lib/policy.ts`, tests unitarios
  - Hecho cuando: las reglas son las del paso 5 y 6 de `join_waitlist` (misma expresión regular de email, 254 caracteres, usuario de Twitch de 4 a 25 caracteres de letras, números o guion bajo, "@" inicial quitada, `''` → `null`, obligatorio con `reclamar_canal`, casilla obligatoria) y devuelve los `WaitlistField` que fallan; `PRIVACY_POLICY_VERSION` exportada.
  - Cubre: AC-2.3, AC-2.4, AC-3.3, AC-8.5

## Fase 3 — Lista de espera y eventos

- [x] **T9** — Server Action `submitWaitlist` (Dieeid10/conetza-web#5)
  - Área: web
  - Archivos: `src/server/actions/waitlist.ts`, test unitario con el cliente de Supabase simulado
  - Hecho cuando: recibe el motivo ligado (no desde el formulario), agrega `PRIVACY_POLICY_VERSION` y el hash de la IP, convierte la casilla en `p_consent`, llama a `join_waitlist` y devuelve `ok`, `invalid` (con los campos y lo escrito), `rate_limited` o `error` (con lo escrito) según el design; nunca expone el error de la base.
  - Depende: T2, T6, T8
  - Cubre: AC-2.5, AC-2.6, AC-2.8, AC-2.11, AC-3.3, AC-8.3, AC-8.4

- [x] **T10** — Diálogo y formulario de la lista de espera (Dieeid10/conetza-web#6)
  - Área: web
  - Archivos: `src/components/waitlist/{WaitlistProvider,WaitlistDialog,WaitlistForm}.tsx`, tests de componente
  - Hecho cuando: `<dialog>` nativo con `openWaitlist(reason)`; campos email, rol (las 6 opciones de AC-2.1) y usuario de Twitch; casilla sin marcar con el texto y el enlace exactos; no envía sin la casilla ni con errores, que se marcan por campo; botón deshabilitado mientras envía; conserva lo escrito ante error; campo trampa `website` oculto, fuera del teclado y del lector de pantalla; con `reclamar_canal` muestra la aclaración; confirmación con invitación al Discord si hay URL; mensaje de "reintentá más tarde"; sin captcha; operable con teclado.
  - Depende: T5, T9
  - Cubre: AC-2.1, AC-2.2, AC-2.3, AC-2.4, AC-2.5, AC-2.7, AC-2.8, AC-2.10, AC-2.11, AC-2.13, AC-8.2, AC-8.4, NFR-3

- [x] **T11** — Eventos: `sanitize`, `track` y Route Handler `/api/events` (Dieeid10/conetza-web#7)
  - Área: web
  - Archivos: `src/lib/analytics/{sanitize,track}.ts`, `src/app/api/events/route.ts`, tests unitarios
  - Hecho cuando: `sanitize` arma el origen (solo `utm_source` de la lista cerrada o `ref:<host>` si el host del referrer es distinto del propio), recorta a 100 caracteres y reemplaza emails; `track` usa `sendBeacon` (o `fetch` con `keepalive`), manda el origen solo en la primera visita de la carga y nunca lanza error; el Route Handler valida, calcula el hash con `getClientIp`, llama a `log_event` y responde siempre `204`.
  - Depende: T4, T6
  - Cubre: AC-17.2, AC-17.3, AC-17.5, AC-17.6, NFR-4

- [x] **T12** — Registro de visitas y clics (Dieeid10/conetza-web#8)
  - Área: web
  - Archivos: `src/components/analytics/PageViewTracker.tsx`, `src/app/layout.tsx`, `WaitlistProvider` (clic con motivo)
  - Hecho cuando: hay un evento `visit` al cargar cada página y al cambiar de ruta; tocar un botón de lista de espera registra `click` con su motivo y el del Discord registra `click` `discord` (tests de componente con `track` simulado).
  - Depende: T10, T11
  - Cubre: AC-17.1, AC-17.4

## Fase 4 — Páginas

- [x] **T13** — Landing: hero, botón del Discord, pie y metadata (Dieeid10/conetza-web#9)
  - Área: web
  - Archivos: `src/app/page.tsx`, `src/app/layout.tsx`, `src/components/landing/{Hero,SiteFooter,DiscordButton}.tsx`, `public/og.png`, `src/__tests__/copy.test.ts`
  - Hecho cuando: el hero sigue la propuesta F del design, con sus dos lados y el primer ejemplo de cada uno, fijo y con la etiqueta "Ejemplo", y "Muy pronto" en ambos; muestra "Anotate en la lista de espera" (primario) y, si hay `DISCORD_INVITE_URL`, el botón del Discord con "Buscá tu collab" que abre en pestaña nueva; sin la variable no aparece nada del Discord (test); el pie enlaza la política y aclara 18+; título, descripción y Open Graph en español; `copy.test.ts` falla con "chico", "pequeño", "bajo rendimiento", "like", "match" o "Datos de Twitch" como palabras completas en texto de JSX.
  - Depende: T5, T10
  - Cubre: AC-1.1, AC-1.3, AC-1.4, AC-4.1, AC-4.2, AC-4.3, NFR-9

- [x] **T13b** — Landing: ejemplos interactivos del hero (Dieeid10/conetza-web#22)
  - Área: web
  - Archivos: `src/components/landing/HeroExamples.tsx`, `src/components/landing/Hero.tsx`, `public/landing/*`, tests de componente
  - Hecho cuando: cada lado del hero deja elegir entre sus tres ejemplos (carpintería, dibujo y terror; collab, artistas y Mi camino), mostrados como las tarjetas de la propuesta G del design y todos con la etiqueta "Ejemplo"; sin foto se ve una ilustración propia, nunca "Falta foto", y las fotos usadas tienen su crédito en el pie; "Conectar" muestra "¡Se conectaron!", "Pasar" (solo en escritorio) muestra otro perfil y "Celebrar" se marca y desmarca; todo funciona con teclado; ningún ejemplo guarda datos ni registra eventos (test); en 360 × 640 los botones de la lista de espera y del Discord siguen visibles sin scroll con cualquier ejemplo elegido.
  - Depende: T13
  - Cubre: AC-1.5, NFR-3, NFR-7

- [x] **T14** — Página `/privacidad` (Dieeid10/conetza-web#10)
  - Área: web
  - Archivos: `src/app/privacidad/page.tsx`
  - Hecho cuando: contiene cada punto de AC-3.2 (incluidos los registros técnicos de Vercel con su retención), la fecha de vigencia desde `PRIVACY_POLICY_VERSION` y la aclaración de versión de la etapa de validación; tiene el pie, metadata y vista previa en español; el formulario la enlaza.
  - Depende: T8, T13
  - Cubre: AC-3.1, AC-3.2, AC-3.3, AC-1.4, NFR-9

- [ ] **T15** — Playwright y E2E de la entrega 1 (Dieeid10/conetza-web#11)
  - Área: web
  - Archivos: `playwright.config.ts`, `e2e/landing.spec.ts`, `package.json`, `vitest.config.mts`, `.github/workflows/ci.yml`
  - Hecho cuando: en el CI de `conetza-web`, contra una base descartable con las migraciones de `main` de `conetza-supabase`, en 360 × 640 el hero muestra la propuesta y los botones sin scroll; en 320 px no hay scroll horizontal en la landing ni en la política; una inscripción válida muestra la confirmación y una repetida muestra la misma confirmación sin duplicar; las pruebas se niegan a correr contra una base que no sea local.
  - Depende: T13, T13b, T14, T3
  - Cubre: AC-1.1, AC-2.6, NFR-1

## Fase 5 — Publicación y verificación de la entrega 1

- [ ] **T16** — Vercel y Supabase de producción (#2)
  - Área: ops
  - Archivos: — (configuración en Vercel y Supabase)
  - Hecho cuando: proyecto de Vercel conectado a `conetza-web` con `conetza.ar`; variables de producción cargadas (`NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `IP_HASH_SECRET`, `DISCORD_INVITE_URL`; `CLIENT_IP_HEADER` sin definir); migraciones de T1 a T4 aplicadas en Supabase de producción; retención de los runtime logs de Vercel verificada y coincidente con la política; una inscripción real queda guardada y aparece un evento `visit`.
  - Depende: T15
  - Cubre: AC-4.2, NFR-4

- [ ] **T17** — Verificación de la entrega 1 (Dieeid10/conetza-web#12)
  - Área: web
  - Archivos: —
  - Hecho cuando: suite completa de `web` (lint, typecheck, Vitest, E2E) y pgTAP de `conetza-supabase` en verde en `main`; Lighthouse móvil sobre producción con LCP ≤ 2,5 s; contraste de las pantallas nuevas revisado; revisión con `code-reviewer` y hallazgos resueltos.
  - Depende: T16
  - Cubre: NFR-2, NFR-3

---

# Entrega 2 — Demo del buscador

## Fase 6 — Datos y lógica del buscador

- [ ] **T18** — Tipos y datos ficticios del buscador
  - Área: web
  - Archivos: `src/demo/types.ts`, `src/demo/config.ts`, `src/demo/data/{streams,categories,suggestions}.ts`, `src/demo/__tests__/data-streams.test.ts`
  - Hecho cuando: streams en vivo y fuera de línea en español con nombres inventados, al menos uno marcado como adulto y varios que cumplen los umbrales de Nuevos streamers (10 viewers, 500 seguidores, 365 días en `config.ts`); palabras vacías y sugerencias (incluidas "tutorial de dibujo digital" y "alguien jugando terror que charle tranqui"); cada stream admite foto con texto alternativo y crédito, y un test falla si hay una foto sin crédito; `copy.test.ts` amplía la búsqueda de palabras prohibidas a los textos de los datos.
  - Depende: T13
  - Cubre: AC-1.3, NFR-7, NFR-8

- [ ] **T19** — Búsqueda y filtros del buscador
  - Área: web
  - Archivos: `src/demo/lib/{normalize,match,search-streams}.ts`, tests unitarios
  - Hecho cuando: coincide por palabra en título, categoría, tags o descripción sin distinguir mayúsculas ni tildes e ignorando palabras vacías; relevancia = campos que coinciden; a igual relevancia primero el de menos viewers y los fuera de línea después; nunca por viewers de mayor a menor; filtros de categoría y "solo en vivo" (activo por defecto) combinables con el texto; el stream adulto nunca aparece; cada sugerencia devuelve 3 o más resultados con los filtros por defecto (test de invariante).
  - Depende: T18
  - Cubre: AC-5.2, AC-5.4, AC-5.6, AC-6.1, AC-6.2, AC-6.3, NFR-7

- [ ] **T20** — Nuevos streamers: filtro por umbrales y orden aleatorio
  - Área: web
  - Archivos: `src/demo/lib/{new-streamers,shuffle}.ts`, tests unitarios
  - Hecho cuando: solo canales en vivo que cumplen los umbrales, nunca el adulto; orden aleatorio simple (nunca por viewers); combinable con categoría y búsqueda.
  - Depende: T19
  - Cubre: AC-7.1, AC-7.2, AC-7.3

- [ ] **T21** — Imágenes de streams y canales
  - Área: web
  - Archivos: `public/demo/streams/*`, `src/demo/data/streams.ts`, `src/components/landing/SiteFooter.tsx` (créditos)
  - Hecho cuando: cada stream ficticio tiene una miniatura distinta: foto con licencia verificada, crédito en el pie y sin caras reconocibles, o ilustración propia con la paleta si todavía no hay foto; ninguna imagen sale de Twitch ni es una foto hecha con IA; todas con texto alternativo en los datos.
  - Depende: T18
  - Cubre: NFR-7, NFR-3

## Fase 7 — Pantallas del buscador

- [ ] **T22** — Componentes del buscador
  - Área: web
  - Archivos: `src/components/demo/{DemoBanner,SearchBar,FilterChips,StreamCard,EmptyState,Toast}.tsx`, tests de componente
  - Hecho cuando: `StreamCard` según la guía, con chip NUEVO dentro de la tarjeta, "Fuera de línea" sin viewers ni tiempo en vivo, chat, meta o alerta de ejemplo sobre la miniatura en vivo, avatar con la inicial, y sin "Datos de Twitch"; tocarla no lleva a Twitch y muestra la aclaración; `SearchBar` registra `search` solo al enviar o tocar una sugerencia; `EmptyState` con sugerencias o "quitar filtros"; `DemoBanner` con "Demo con datos de ejemplo".
  - Depende: T5, T11, T19
  - Cubre: AC-5.1, AC-5.3, AC-5.5, AC-5.7, AC-6.1, AC-17.3, NFR-8

- [ ] **T23** — Sección del buscador en la landing
  - Área: web
  - Archivos: `src/components/demo/SearchDemo.tsx`, `src/app/page.tsx`
  - Hecho cuando: `#buscador` es la primera sección después del hero, con el aviso de demo junto al título; ofrece sugerencias sin haber buscado, resultados con filtros y "Reclamá tu canal" (secundario) que abre el formulario con `reclamar_canal` y registra el clic.
  - Depende: T10, T13, T20, T22
  - Cubre: AC-1.2, AC-5.1, AC-5.2, AC-5.5, AC-5.6, AC-6.2, AC-8.1, AC-8.2, AC-17.4

- [ ] **T24** — Nuevos streamers como estado inicial del buscador
  - Área: web
  - Archivos: `src/components/demo/SearchDemo.tsx`
  - Hecho cuando: sin búsqueda, la sección muestra Nuevos streamers debajo de las sugerencias, en orden aleatorio calculado en el navegador después de montar (sin diferencia de hidratación), con filtro por categoría y combinable con la búsqueda; sin canales, avisa y ofrece quitar el filtro.
  - Depende: T23
  - Cubre: AC-5.6, AC-7.1, AC-7.2, AC-7.3, AC-7.4

- [ ] **T25** — Enlace al buscador en el hero
  - Área: web
  - Archivos: `src/components/landing/Hero.tsx`
  - Hecho cuando: el lado de ver muestra "Probar el buscador", que baja a `#buscador`, en lugar de "Muy pronto"; el otro lado sigue con "Muy pronto".
  - Depende: T23
  - Cubre: AC-1.2

## Fase 8 — Verificación de la entrega 2

- [ ] **T26** — E2E de la entrega 2
  - Área: web
  - Archivos: `e2e/search-demo.spec.ts`
  - Hecho cuando: en 360 × 640 tocar "Probar el buscador" deja el aviso de demo a la vista; búsqueda, filtros y estado vacío funcionan; "Reclamá tu canal" abre el formulario con la aclaración y el usuario de Twitch obligatorio; en 320 px no hay scroll horizontal.
  - Depende: T24, T25
  - Cubre: AC-5.1, AC-8.2, AC-8.5, NFR-1

- [ ] **T27** — Verificación y publicación de la entrega 2
  - Área: web
  - Archivos: —
  - Hecho cuando: suite completa en verde; nombres ficticios revisados a mano en Twitch (ninguno existe); revisión con `code-reviewer` y hallazgos resueltos; merge a `main` publicado en Vercel.
  - Depende: T26
  - Cubre: NFR-7

---

# Entrega 3 — Área de creadores

## Fase 9 — Datos, lógica y estado

- [ ] **T28** — Datos ficticios de creadores, muro, comunidad y Mi camino
  - Área: web
  - Archivos: `src/demo/data/{creators,posts,community,goals}.ts`, `src/demo/__tests__/data-creators.test.ts`
  - Hecho cuando: creador de prueba (`yo`) y perfiles de ejemplo con todos los campos de AC-11.1; plataformas sin enlaces; portfolio de 12 trabajos o menos y "Abierto a encargos" solo en roles creativos; entre 1/3 y 1/2 con interés mutuo; metas, emblemas e hitos que describen acciones o constancia, sin "seguidores" ni "viewers"; comunidad "VTubers hispanos"; invariantes con test y `copy.test.ts` cubriendo estos datos.
  - Depende: T18
  - Cubre: AC-11.2, AC-11.3, AC-12.5c, AC-14.2, AC-15.1, NFR-7

- [ ] **T29** — Búsqueda de creadores y artistas, y franjas horarias
  - Área: web
  - Archivos: `src/demo/lib/{search-creators,search-artists,local-slot}.ts`, tests unitarios
  - Hecho cuando: `searchCreators` aplica la regla de AC-5.2 a nombre, roles, bio, categorías e intereses y filtra por categoría, franja, qué busca y formato; `localSlot` ubica los horarios en mañana, tarde, noche o madrugada en la zona horaria del visitante (tests con zonas distintas); `searchArtists` busca en nombre, roles, bio y títulos del portfolio, filtra por rol creativo y "Abierto a encargos" y sin texto devuelve todos los creativos.
  - Depende: T28
  - Cubre: AC-12.1, AC-12.2, AC-12.2b, AC-13.0, AC-13.1, AC-13.2

- [ ] **T30** — Estado de la sesión de demo
  - Área: web
  - Archivos: `src/demo/state/CreatorDemoProvider.tsx`, tests
  - Hecho cuando: guarda en memoria conexiones, pasados, reacciones, posts nuevos y comunidad unida; se conserva entre secciones sin recargar y vuelve a los datos iniciales al recargar (sin `localStorage`); cada acción dispara el `Toast` con la aclaración de que se pierde al recargar.
  - Depende: T22, T28
  - Cubre: AC-9.4, AC-9.5

- [ ] **T31** — Ilustraciones de creadores y portfolios
  - Área: web
  - Archivos: `public/demo/creators/*.svg`, `public/demo/portfolio/*.svg`
  - Hecho cuando: cada persona ficticia tiene un avatar ilustrado propio y cada trabajo de portfolio una ilustración propia, con la paleta; ninguna es una foto ni sale de Twitch; todas con texto alternativo en los datos.
  - Depende: T28
  - Cubre: NFR-7, NFR-3

## Fase 10 — Pantallas del área de creadores

- [ ] **T32** — Layout del área, menú, "Próximamente" y "No encontrado"
  - Área: web
  - Archivos: `src/app/demo/layout.tsx`, `src/app/demo/creadores/layout.tsx`, `src/app/demo/creadores/proximamente/[seccion]/page.tsx`, `src/app/demo/creadores/not-found.tsx`, `src/app/demo/creadores/[...rest]/page.tsx`, `src/components/demo/ComingSoon.tsx`
  - Hecho cuando: `robots` noindex y pie en todo `/demo`; el área abre con la sesión del creador de prueba, sin login; aviso de demo con acceso a la lista de espera en todas sus pantallas; menú con las seis secciones y las siete "Próximamente" con su línea; cada "Próximamente" muestra su explicación y la lista de espera; secciones, perfiles o direcciones inexistentes muestran el "No encontrado" de la demo con vuelta.
  - Depende: T23, T30
  - Cubre: AC-1.4, AC-9.1, AC-9.2, AC-9.3, AC-9.6, AC-16.1, AC-16.2, NFR-9

- [ ] **T33** — Inicio: muro y publicar
  - Área: web
  - Archivos: `src/app/demo/creadores/page.tsx`, `src/components/demo/{PostCard,MilestonePost}.tsx`
  - Hecho cuando: muro con autor, rol, texto, imagen opcional y reacciones; hitos de Mi camino con "Celebrar"; publicar agrega el post arriba con el aviso de la demo.
  - Depende: T32
  - Cubre: AC-10.1, AC-10.2, AC-10.3, AC-9.4

- [ ] **T34** — Perfil y portfolio
  - Área: web
  - Archivos: `src/app/demo/creadores/perfil/[slug]/page.tsx`, `src/components/demo/{CreatorProfileCard,PortfolioGrid}.tsx`
  - Hecho cuando: el perfil (propio o ajeno) muestra todos los campos de AC-11.1 con chips de tipo de conexión arriba y lo que tiene en común en `amber-text`; portfolio en grilla de 3 con "Abierto a encargos" en roles creativos; plataformas sin enlaces; un slug inexistente llama a `notFound()`.
  - Depende: T31, T32
  - Cubre: AC-11.1, AC-11.2, AC-11.3, AC-9.6

- [ ] **T35** — Buscar collab: lista y filtros
  - Área: web
  - Archivos: `src/app/demo/creadores/collab/page.tsx`
  - Hecho cuando: búsqueda por texto y filtros combinables; leyenda "Horarios en tu zona horaria" con los horarios calculados después de montar; vista de lista que abre el perfil; sin resultados, aviso y quitar filtros; registra `search` (sección `collab`).
  - Depende: T29, T34
  - Cubre: AC-12.1, AC-12.2, AC-12.2b, AC-12.3, AC-12.6, AC-12.7, AC-17.3

- [ ] **T36** — Modo swipe y momento "¡Se conectaron!"
  - Área: web
  - Archivos: `src/components/demo/{SwipeDeck,ConnectedMoment}.tsx`, `collab/page.tsx`, tests de componente
  - Hecho cuando: de a un perfil con los campos de AC-12.4; Conectar (primario) y Pasar (secundario) por gesto, botones y teclado; nunca muestra al creador de prueba ni repite perfiles; con interés mutuo abre "¡Se conectaron!" con los dos perfiles, lo que tienen en común y un solo botón, "Mandar mensaje", que lleva a la explicación de Mensajes; sin interés mutuo, "Listo, te avisamos si se conectan"; con `prefers-reduced-motion` no hay animación; al terminar el mazo, aviso e invitación a la lista de espera.
  - Depende: T35
  - Cubre: AC-12.3, AC-12.4, AC-12.5, AC-12.5b, AC-12.6, AC-9.4, NFR-3

- [ ] **T37** — Buscar artistas
  - Área: web
  - Archivos: `src/app/demo/creadores/artistas/page.tsx`
  - Hecho cuando: sin buscar muestra todos los perfiles creativos; búsqueda con muestra de portfolio; filtros por rol creativo y "Abierto a encargos"; sin resultados, aviso y quitar filtros; tocar abre el perfil; registra `search` (sección `artistas`).
  - Depende: T29, T34
  - Cubre: AC-13.0, AC-13.1, AC-13.2, AC-13.3, AC-13.4, AC-17.3

- [ ] **T38** — Mi camino
  - Área: web
  - Archivos: `src/app/demo/creadores/mi-camino/page.tsx`
  - Hecho cuando: metas con su avance, emblemas obtenidos y por obtener con la acción que otorga cada uno, e hitos publicados por el creador de prueba.
  - Depende: T32
  - Cubre: AC-14.1, AC-14.2

- [ ] **T39** — Comunidad de ejemplo
  - Área: web
  - Archivos: `src/app/demo/creadores/comunidad/page.tsx`, `src/components/demo/CommunityCard.tsx`
  - Hecho cuando: "VTubers hispanos" con descripción, miembros y muro propio; "Unirme" y publicar en el muro con la respuesta de la demo y conservados al navegar.
  - Depende: T33
  - Cubre: AC-15.1, AC-15.2, AC-9.4, AC-9.5

- [ ] **T40** — Enlace al área de creadores en el hero
  - Área: web
  - Archivos: `src/components/landing/Hero.tsx`
  - Hecho cuando: el lado de conectar muestra "Probar la demo de creadores", que abre `/demo/creadores`, en lugar de "Muy pronto".
  - Depende: T32
  - Cubre: AC-1.2

## Fase 11 — Verificación de la entrega 3

- [ ] **T41** — E2E de la entrega 3
  - Área: web
  - Archivos: `e2e/creators-demo.spec.ts`
  - Hecho cuando: en 360 × 640 el aviso de demo se ve sin scroll en el área; swipe con teclado hasta "¡Se conectaron!"; acciones que se conservan al navegar y se pierden al recargar; `/demo/creadores/no-existe`, `/demo/creadores/perfil/no-existe` y `/demo/creadores/proximamente/no-existe` muestran el "No encontrado" de la demo; las páginas de demo tienen `noindex`; en 320 px no hay scroll horizontal.
  - Depende: T36, T37, T38, T39, T40
  - Cubre: AC-9.2, AC-9.5, AC-9.6, AC-12.5, NFR-1, NFR-3, NFR-9

- [ ] **T42** — Verificación y publicación de la entrega 3
  - Área: web
  - Archivos: —
  - Hecho cuando: suite completa en verde; nombres ficticios revisados a mano en Twitch; contraste revisado; revisión con `code-reviewer` y hallazgos resueltos; merge a `main` publicado en Vercel; todos los AC de la feature cumplidos.
  - Depende: T41
  - Cubre: NFR-3, NFR-7

## Cobertura de AC

| AC | Tareas |
|----|--------|
| AC-1.1 | T13, T15 |
| AC-1.2 | T23, T25, T40 |
| AC-1.3 | T13, T18 |
| AC-1.4 | T13, T14, T32 |
| AC-1.5 | T13b |
| AC-2.1 | T10 |
| AC-2.2 | T10 |
| AC-2.3 | T8, T10 |
| AC-2.4 | T2, T8, T10 |
| AC-2.5 | T2, T9, T10 |
| AC-2.6 | T2, T9, T15 |
| AC-2.7 | T10 |
| AC-2.8 | T9, T10 |
| AC-2.9 | T1, T2 |
| AC-2.10 | T2, T10 |
| AC-2.11 | T2, T9, T10 |
| AC-2.12 | T3, T6 |
| AC-2.13 | T10 |
| AC-3.1 | T14 |
| AC-3.2 | T14 |
| AC-3.3 | T2, T8, T9, T14 |
| AC-4.1 | T13 |
| AC-4.2 | T13, T16 |
| AC-4.3 | T13 |
| AC-5.1 | T22, T23, T26 |
| AC-5.2 | T19, T23 |
| AC-5.3 | T22 |
| AC-5.4 | T19 |
| AC-5.5 | T22, T23 |
| AC-5.6 | T19, T23, T24 |
| AC-5.7 | T22 |
| AC-6.1 | T19, T22 |
| AC-6.2 | T19, T23 |
| AC-6.3 | T19 |
| AC-7.1 | T20, T24 |
| AC-7.2 | T20, T24 |
| AC-7.3 | T20, T24 |
| AC-7.4 | T24 |
| AC-8.1 | T23 |
| AC-8.2 | T10, T23, T26 |
| AC-8.3 | T9 |
| AC-8.4 | T9, T10 |
| AC-8.5 | T1, T2, T8, T26 |
| AC-8.6 | T1, T2 |
| AC-9.1 | T32 |
| AC-9.2 | T32, T41 |
| AC-9.3 | T32 |
| AC-9.4 | T30, T33, T36, T39 |
| AC-9.5 | T30, T39, T41 |
| AC-9.6 | T32, T34, T41 |
| AC-10.1 | T33 |
| AC-10.2 | T33 |
| AC-10.3 | T33 |
| AC-11.1 | T34 |
| AC-11.2 | T28, T34 |
| AC-11.3 | T28, T34 |
| AC-12.1 | T29, T35 |
| AC-12.2 | T29, T35 |
| AC-12.2b | T29, T35 |
| AC-12.3 | T35, T36 |
| AC-12.4 | T36 |
| AC-12.5 | T36, T41 |
| AC-12.5b | T36 |
| AC-12.5c | T28 |
| AC-12.6 | T35, T36 |
| AC-12.7 | T35 |
| AC-13.0 | T29, T37 |
| AC-13.1 | T29, T37 |
| AC-13.2 | T29, T37 |
| AC-13.3 | T37 |
| AC-13.4 | T37 |
| AC-14.1 | T38 |
| AC-14.2 | T28, T38 |
| AC-15.1 | T28, T39 |
| AC-15.2 | T39 |
| AC-16.1 | T32 |
| AC-16.2 | T32 |
| AC-17.1 | T12 |
| AC-17.2 | T11 |
| AC-17.3 | T4, T11, T22, T35, T37 |
| AC-17.4 | T12, T23 |
| AC-17.5 | T4, T11 |
| AC-17.6 | T11 |
| AC-17.7 | T4 |
| NFR-1 | T15, T26, T41 |
| NFR-2 | T17 |
| NFR-3 | T10, T13b, T17, T21, T31, T36, T41, T42 |
| NFR-4 | T6, T11, T16 |
| NFR-5 | T1, T2, T4, T6, T7 |
| NFR-6 | T5 |
| NFR-7 | T13b, T18, T19, T21, T27, T28, T31, T42 |
| NFR-8 | T18, T22 |
| NFR-9 | T13, T14, T32, T41 |
