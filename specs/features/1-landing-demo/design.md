---
feature: 1-landing-demo
status: approved
created: 2026-12-24
---

# 1 — Design: Landing con demo interactiva del buscador y del área de creadores

> Cómo se implementa `requirements.md`. Las reglas comunes (arquitectura, seguridad, estilo, decisiones) están en
> `specs/PROJECT.md`; las especificaciones visuales, en `docs/brand/README.md`. Toca dos áreas: `web` (`conetza-web`)
> y `db` (`conetza-supabase`).

## Resumen

- **Páginas estáticas** en Next 16 (App Router): landing (con la demo del buscador adentro), política de privacidad y demo del área de creadores, publicadas en **Vercel desde la entrega 1**.
- **Tres entregas publicables por separado** (ver "Entregas"): (1) landing, lista de espera, política y Discord, con la migración; (2) demo del buscador; (3) área de creadores.
- **Demos 100 % en el navegador:** datos ficticios en módulos TypeScript y búsqueda, filtros y estado de sesión en memoria. No consultan la base ni Twitch.
- **Escritura del lado del servidor de Next:** la lista de espera pasa por una Server Action y los eventos anónimos por un Route Handler (`POST /api/events`). Los dos leen la IP del request, la convierten en un hash con una clave que cambia cada día y llaman con la service key a dos funciones SQL (`join_waitlist`, `log_event`), cada una con su límite por IP.
- **Reglas en la base:** esas funciones validan, deduplican, aplican el límite y descartan los intentos a los 10 minutos. El rol anónimo no tiene ningún permiso sobre esas tablas ni funciones.

## Diseño visual

Propuesta **G**, elegida el 2026-12-30 en lugar de la F: [prototipo](https://claude.ai/artifact/EWmWXjvLJsRCaRURkAz4er#artboard-Tarjetas) (privado). Mantiene la estructura de la F y muestra los ejemplos como tarjetas de la app. Donde el prototipo y los requirements difieren (webcam, texto del botón del Discord), mandan los requirements. Las medidas y colores salen de `docs/brand/README.md`.

1. **Hero partido en dos lados de igual peso**, unidos por el nodo del logo: "Hoy tengo ganas de ver…" y "Conectá con creadores.". Cada lado tiene tres opciones, una tarjeta de la app con la etiqueta "Ejemplo" (de stream en ver; de perfil, portfolio o Mi camino en conectar) y el enlace a su demo ("Probar el buscador", "Probar la demo de creadores") o "Muy pronto". En celular los lados se apilan, la tarjeta pasa a una versión compacta, y no van las líneas descriptivas ni "Pasar".
2. **Lista de espera** (primario, el único de la página) **y Discord** (secundario), visibles sin scroll en 360 × 640.
3. **Buscador** (`#buscador`): aviso de demo, campo, sugerencias, filtros y resultados; sin búsqueda, Nuevos streamers.
4. **Pie.**

## Decisiones de este design

| Decisión | Elegido | Motivo |
|---|---|---|
| Escritura de lista de espera y eventos | **Del lado del servidor de Next** (decisión del usuario): Server Action para la lista de espera, Route Handler para los eventos; funciones SQL ejecutables solo por `service_role` | La IP la da el hosting; nadie puede llamar a las funciones salteando el límite por IP. Requiere D16 en `PROJECT.md` |
| Eventos por Route Handler y no por Server Action | `POST /api/events` llamado con `navigator.sendBeacon` | Next ejecuta las Server Actions de a una por cliente: un evento lento demoraría la inscripción (AC-17.6). `sendBeacon` además envía aunque se cierre la pestaña. Sigue siendo del lado del servidor, como se eligió |
| Hosting | **Vercel desde la entrega 1, solo para la demo** | La landing se publica en la Fase 0, antes de T-024. Vercel reescribe `x-forwarded-for` con la IP real del cliente, así que el límite por IP es confiable desde el principio. Más adelante la web puede pasar al servidor propio (homelab); por eso la lectura de la IP es configurable (`CLIENT_IP_HEADER`). Requiere D17 en `PROJECT.md` |
| Enlace del Discord (AC-4.2) | Variable de entorno `DISCORD_INVITE_URL` | Sin código ni consultas extra. La leen componentes de servidor al compilar las páginas estáticas: cambiarla requiere volver a desplegar en Vercel, no tocar código |
| Datos de ejemplo | Módulos TS tipados en `web/src/demo/data/` | NFR-7: se cambian sin tocar la lógica; tests de invariantes sobre los datos |
| Estado de la demo (AC-9.5) | Contexto de React en el layout del área de creadores, sin `localStorage` | Se conserva al navegar y se pierde al recargar, por construcción |
| Tokens de marca | `web/src/styles/tokens.css` generado desde `docs/brand/tokens.json` con un script (traducción de nombres en "Estilo de la demo") | `web` es otro repo y no puede importar el JSON de `Conetza` |
| Tema | Solo oscuro en esta feature | Es el principal (`PROJECT.md` → Estilo); el claro no está en los requirements |

## Entregas

La feature se publica en tres entregas. Cada una se despliega en producción en Vercel y queda usable por sí misma; la feature está completa (todos los AC) al terminar la 3.

| | Entrega 1 — Landing y lista de espera | Entrega 2 — Demo del buscador | Entrega 3 — Área de creadores |
|---|---|---|---|
| **Qué se publica** | Landing, formulario de lista de espera, política de privacidad, botón del Discord, eventos de visita y clic | Buscador y Nuevos streamers en la landing (`/#buscador`), "Reclamá tu canal" | `/demo/creadores/…` con las seis secciones y "Próximamente" |
| **Historias** | US-1, US-2, US-3, US-4, US-17 (visitas y clics) | US-5, US-6, US-7, US-8, US-17 (búsquedas del buscador) | US-9 a US-16, US-17 (búsquedas de collab y artistas) |
| **AC** | AC-1.1, AC-1.3 a AC-1.5 · AC-2.1 a AC-2.13 · AC-3.1 a AC-3.3 · AC-4.1 a AC-4.3 · AC-17.1, AC-17.2, AC-17.4 a AC-17.7 | AC-1.2 (buscador en la landing y su enlace) · AC-5.1 a AC-5.7 · AC-6.1 a AC-6.3 · AC-7.1 a AC-7.4 · AC-8.1 a AC-8.6 · AC-17.3 (buscador) | AC-1.2 (enlace al área de creadores) · AC-9.1 a AC-16.2 · AC-17.3 (collab y artistas) |
| **NFR** | NFR-1 a NFR-6, NFR-9 (landing y política) | NFR-7, NFR-8 | NFR-3 (swipe con botones), NFR-7, NFR-9 (noindex de `/demo`) |
| **Área `db`** | Migración completa: `waitlist`, `events`, `rate_limit_hits`, funciones, permisos y jobs | — | — |
| **Área `web`** | Tokens y estilo base, landing, diálogo de lista de espera, `/privacidad`, `/api/events`, test del bundle | `demo/data` y `demo/lib` del buscador, `StreamCard`, filtros | Datos de creadores, `CreatorDemoProvider`, perfiles, swipe, momento de conexión, muro, comunidad |
| **Para publicar** | Tests de la entrega en verde, variables cargadas en Vercel, Lighthouse móvil ≤ 2,5 s | Tests en verde, revisión manual de nombres en Twitch | Tests en verde, revisión manual de nombres en Twitch |

- **AC-1.2 se completa por partes:** en la entrega 1 los dos lados del hero muestran "Muy pronto"; la 2 suma el buscador debajo del hero y su enlace, y la 3 el enlace al área de creadores.
- **La migración va entera en la entrega 1** porque las entregas 2 y 3 solo agregan eventos de búsqueda, que ya admite `log_event`.

## Componentes y archivos afectados

### `web/` → `Dieeid10/conetza-web`

| Archivo / módulo | Cambio | Descripción |
|---|---|---|
| `src/styles/tokens.css` | nuevo | Tokens de `tokens.json` en `@theme` con los mismos nombres. Antes resetea los valores por defecto de Tailwind (`--color-*: initial`, `--spacing-*: initial`, `--radius-*: initial`, `--text-*: initial`) para que solo existan los de la guía |
| `scripts/sync-tokens.mjs` | nuevo | Lee `../docs/brand/tokens.json` (layout local) y regenera `tokens.css`. Se corre a mano cuando cambia la guía; el resultado se commitea |
| `src/app/globals.css` | modificado | Importa `tokens.css`; quita los 3 tokens sueltos actuales; base de `body` con `bg`/`ink`/`sans`; foco con el anillo `focus` |
| `src/app/layout.tsx` | modificado | Metadata por defecto (título, descripción, Open Graph en español); `WaitlistProvider` y `PageViewTracker` globales |
| `src/app/page.tsx` | modificado | Landing: hero, buscador (entrega 2), pie |
| `src/app/privacidad/page.tsx` | nuevo | Política de privacidad de Fase 0 (AC-3.x) |
| `src/app/demo/layout.tsx` | nuevo | `robots: { index: false, follow: false }` (NFR-9) y `DemoBanner` |
| `src/app/demo/creadores/layout.tsx` | nuevo | `CreatorDemoProvider`, menú y "Próximamente" |
| `src/app/demo/creadores/page.tsx` | nuevo | Inicio (muro) |
| `src/app/demo/creadores/perfil/[slug]/page.tsx` | nuevo | Perfil (`yo` = creador de prueba); `notFound()` si el slug no existe |
| `src/app/demo/creadores/{collab,artistas,mi-camino,comunidad}/page.tsx` | nuevo | Secciones de US-12 a US-15 |
| `src/app/demo/creadores/proximamente/[seccion]/page.tsx` | nuevo | Explicación de cada sección de US-16 |
| `src/app/demo/creadores/not-found.tsx` | nuevo | "No encontrado" con vuelta a la demo (AC-9.6) |
| `src/app/demo/creadores/[...rest]/page.tsx` | nuevo | Llama a `notFound()` para cualquier dirección que no exista dentro del área, así se muestra el `not-found.tsx` de la demo y no el 404 general |
| `src/app/api/events/route.ts` | nuevo | `POST`: valida el cuerpo con `sanitize`, calcula el hash de la IP, llama a `log_event` y responde siempre `204` |
| `src/lib/policy.ts` | nuevo | `PRIVACY_POLICY_VERSION` (fecha de vigencia): la usan la página `/privacidad` y la Server Action; el formulario no la envía |
| `scripts/check-client-bundle.mjs` | nuevo | Después de `next build`, busca en `.next/static/` el valor de `SUPABASE_SERVICE_ROLE_KEY` y de `IP_HASH_SECRET` (y sus nombres); falla si aparecen |
| `src/components/landing/*` | nuevo | `Hero`, `HeroExamples` (cliente: opciones y tarjetas de los dos lados), `SiteFooter`, `DiscordButton` |
| `src/components/waitlist/*` | nuevo | `WaitlistProvider` (`openWaitlist(reason)`), `WaitlistDialog` (`<dialog>` nativo), `WaitlistForm` |
| `src/components/demo/*` | nuevo | `DemoBanner`, `SearchDemo` (sección `#buscador` de la landing), `SearchBar`, `FilterChips`, `StreamCard`, `CreatorProfileCard`, `SwipeDeck`, `ConnectedMoment`, `Toast`, `PostCard`, `MilestonePost`, `PortfolioGrid`, `CommunityCard`, `ComingSoon`, `EmptyState` |
| `src/components/analytics/PageViewTracker.tsx` | nuevo | Evento de visita al cargar y al cambiar de ruta (`usePathname`) |
| `src/demo/types.ts` | nuevo | `Stream`, `Channel`, `Category`, `Creator`, `Post`, `Goal`, `Badge`, `Community` |
| `src/demo/data/*.ts` | nuevo | Datos ficticios: streams, categorías, creadores, posts, comunidad, metas y emblemas, sugerencias |
| `src/demo/config.ts` | nuevo | Umbrales de Nuevos streamers (10 viewers, 500 seguidores, 365 días: los de `settings` de `conetza-mvp`), lista de palabras vacías, franjas horarias |
| `src/demo/lib/*.ts` | nuevo | Funciones puras: `normalize`, `matchFields`, `searchStreams`, `newStreamers`, `searchCreators`, `searchArtists`, `shuffle`, `localSlot` |
| `src/demo/state/CreatorDemoProvider.tsx` | nuevo | Estado de la sesión: conexiones, pasados, reacciones, posts nuevos, comunidad unida |
| `src/lib/validation/waitlist.ts` | nuevo | Validación compartida por el formulario (feedback inmediato) y la Server Action (las mismas reglas que la base) |
| `src/lib/analytics/sanitize.ts` | nuevo | Origen (`utm_source` de la lista cerrada o dominio del referrer), recorte a 100 caracteres y reemplazo de emails |
| `src/server/actions/waitlist.ts` | nuevo | `'use server'` · `submitWaitlist(reason, prevState, formData)` |
| `src/lib/analytics/track.ts` | nuevo | `track(event)` del lado del navegador: `navigator.sendBeacon('/api/events', …)` o `fetch` con `keepalive`; nunca lanza error |
| `src/server/client-ip.ts` | nuevo | `import 'server-only'` · `getClientIp(headers)`: **única** función que lee la IP del request, desde el header que indica `CLIENT_IP_HEADER` (por defecto `x-forwarded-for`), y la normaliza |
| `src/server/ip-hash.ts` | nuevo | `import 'server-only'` · `hashIp(ip)`: HMAC-SHA256 con la clave del día |
| `src/lib/supabase/server.ts` | nuevo | `import 'server-only'` · cliente de `@supabase/supabase-js` con la service key |
| `public/demo/*`, `public/og.png` | nuevo | Fotos de ejemplo con su crédito, ilustraciones propias (SVG) e imagen para compartir |
| `.env.example` | modificado | `NEXT_PUBLIC_SUPABASE_URL` (ya existe; el servidor la reusa), y solo de servidor: `SUPABASE_SERVICE_ROLE_KEY`, `IP_HASH_SECRET`, `DISCORD_INVITE_URL`, `CLIENT_IP_HEADER` |
| `.github/workflows/ci.yml` | modificado | Suma `next build` con valores de prueba conocidos en las variables secretas y corre `check-client-bundle.mjs` |
| `package.json` | modificado | `@supabase/supabase-js`, `server-only`; dev: `@playwright/test` |
| `playwright.config.ts`, `e2e/*` | nuevo | Pruebas de punta a punta (ver Testing) |
| Proyecto en Vercel | nuevo (configuración) | Conectado a `conetza-web`, dominio `conetza.ar`, variables de entorno de producción. Se configura en la entrega 1 |

### `supabase/` → `Dieeid10/conetza-supabase`

| Archivo / módulo | Cambio | Descripción |
|---|---|---|
| `migrations/<ts>_landing_waitlist_events.sql` | nuevo | Tablas, funciones, permisos y job de limpieza (ver Modelo de datos) |
| `tests/010_waitlist.test.sql` | nuevo | pgTAP de `join_waitlist` y de permisos |
| `tests/020_events.test.sql` | nuevo | pgTAP de `log_event` y de permisos |

## Modelo de datos

Migración nueva en `conetza-supabase`. Crea `waitlist` y `events` tal como figuran en `PROJECT.md` → Modelo de datos, más una tabla interna para el límite por IP.

```sql
create extension if not exists pg_cron;

create table public.waitlist (
  id               bigint generated always as identity primary key,
  email            text not null check (char_length(email) <= 254),
  email_normalized text generated always as (lower(btrim(email))) stored,
  role             text not null check (role in ('streamer','vtuber','artist','editor','widgets','viewer')),
  twitch_login     text check (twitch_login ~ '^[A-Za-z0-9_]{4,25}$'),
  reason           text not null check (reason in ('lista_espera','reclamar_canal')),
  consent_at       timestamptz not null,
  policy_version   date not null,          -- fecha de vigencia de la política aceptada (AC-3.3)
  created_at       timestamptz not null default now(),
  unique (email_normalized, reason),       -- AC-2.6 y AC-8.6
  check (reason <> 'reclamar_canal' or twitch_login is not null)   -- AC-8.5
);

create table public.events (
  id         bigint generated always as identity primary key,
  name       text not null check (name in ('visit','search','click')),
  props      jsonb not null default '{}',
  created_at timestamptz not null default now()
);

create table public.rate_limit_hits (       -- límites por IP (AC-2.11/2.12 y eventos); sin relación con waitlist ni events
  bucket  text not null check (bucket in ('waitlist','events')),
  ip_hash text not null,
  hit_at  timestamptz not null default now()
);
create index on public.rate_limit_hits (bucket, ip_hash, hit_at);
```

- **Roles del formulario:** el valor `artist` agrupa "artista 2D/3D/rigger/animador", como en AC-2.1.
- **Seguridad de las tablas:** RLS activado en las tres y sin políticas; `revoke all on table … from anon, authenticated`.
- **Seguridad de las funciones:** viven en `public` porque el servidor las llama por la API de Supabase con la service key. Postgres le da `EXECUTE` a `PUBLIC` sobre toda función nueva, así que la migración hace `revoke execute on function … from public, anon, authenticated` para `join_waitlist`, `log_event` y `purge_rate_limit_hits`, y `grant execute` solo a `service_role` en las dos primeras. Todas con `set search_path = ''` y nombres calificados.
- **Límites:** `waitlist`: más de 5 intentos en 10 minutos por `ip_hash` → rechazo (AC-2.11). `events`: más de 120 eventos en 10 minutos por `ip_hash` → se descartan en silencio (protege las métricas de T-004 y el espacio del plan gratis; el número se ajusta con datos reales).
- **Limpieza (AC-2.12):** `purge_rate_limit_hits()` borra los registros de más de 10 minutos. Corre con `pg_cron` cada minuto y además al inicio de cada llamada. Otro job semanal borra las filas de `cron.job_run_details` de más de 7 días, para que el historial de `pg_cron` no crezca sin límite.
- **Sin IP:** ninguna columna guarda la IP. `rate_limit_hits` solo guarda el hash y la hora, sin relación con inscripciones ni eventos.
- **Retención de `events`:** sin borrado en esta feature, porque son la base de la decisión de T-004; el límite por IP acota su crecimiento. La retención se define en T-021.
- **Relación con `conetza-mvp`:** T-011 de `conetza-mvp` no tiene que volver a crear `waitlist` ni `events`; si necesita cambiarlas, lo hace con `alter`.

## Contratos

### Funciones SQL (solo `service_role`)

```sql
join_waitlist(
  p_email text, p_role text, p_twitch_login text, p_reason text,
  p_consent boolean, p_policy_version date, p_ip_hash text, p_honeypot boolean
) returns jsonb   -- {"status": "ok"} | {"status": "invalid", "fields": ["email", ...]} | {"status": "rate_limited"}
```

Orden dentro de la función:
1. Purgar los registros viejos.
2. Registrar el intento en `rate_limit_hits` (bucket `waitlist`): cuenta tanto si es válido como si no (AC-2.11).
3. Si hay más de 5 intentos en 10 minutos con ese `p_ip_hash` → `rate_limited`.
4. Si `p_honeypot` → `ok` sin guardar nada (AC-2.10).
5. Normalizar: `btrim` del email (se guarda así); `btrim` del usuario de Twitch, quitar la "@" inicial y convertir `''` en `null`.
6. Validar y devolver `invalid` con la lista de campos que fallan:
   - `email`: coincide con `^[^\s@]+@[^\s@]+\.[^\s@]+$` y tiene 254 caracteres o menos;
   - `role`: uno de los seis valores;
   - `twitch_login`: `null` o `^[A-Za-z0-9_]{4,25}$`; obligatorio si el motivo es `reclamar_canal` (AC-8.5);
   - `consent`: `true`;
   - `p_reason` fuera de la lista o `p_policy_version` posterior a hoy → excepción (no lo puede causar el formulario).
7. `insert … on conflict (email_normalized, reason) do nothing`, con `consent_at = now()` → `ok` (AC-2.6: no revela si la inscripción ya existía).

Las reglas del paso 5 y 6 son exactamente las mismas en `lib/validation/waitlist.ts` (misma expresión regular), que solo sirven para avisar antes de enviar.

```sql
log_event(p_name text, p_props jsonb) returns void
```

Registra el hit en `rate_limit_hits` (bucket `events`) y, si se pasó el límite, termina sin guardar. Valida que el nombre y las claves de `p_props` estén en esta lista cerrada; si llega algo de más o con un largo mayor al máximo, lanza un error (AC-17.7). Firma real: `log_event(p_name text, p_props jsonb, p_ip_hash text)`.

| `name` | `props` |
|---|---|
| `visit` | `page` (ruta, ≤ 100) · `source` opcional: código de la lista cerrada (`x`, `ig`, `tiktok`, `twitch`, `discord`) o `ref:<dominio>` (≤ 100). Solo va en la **primera** visita de cada carga de página; los cambios de sección dentro de la demo no repiten el origen |
| `search` | `section` (`buscador` \| `collab` \| `artistas`) · `query` (≤ 100; la función reemplaza lo que tenga forma de email por `[email]`) |
| `click` | `target` (`waitlist` \| `discord`) · `reason` (`lista_espera` \| `reclamar_canal`; solo si `target = waitlist`) |

### Server Actions

```ts
type WaitlistReason = 'lista_espera' | 'reclamar_canal'
type WaitlistState =
  | { status: 'idle' }
  | { status: 'ok' }
  | { status: 'invalid'; fields: WaitlistField[]; values: WaitlistValues }
  | { status: 'rate_limited'; values: WaitlistValues }
  | { status: 'error'; values: WaitlistValues }          // AC-2.8: conserva lo escrito

// El motivo llega como argumento ligado (.bind), no como campo del formulario (AC-8.4).
submitWaitlist(reason: WaitlistReason, prev: WaitlistState, form: FormData): Promise<WaitlistState>

type WaitlistField = 'email' | 'role' | 'twitch_login' | 'consent'
// consent = form.get('consent') === 'on' · policy_version = PRIVACY_POLICY_VERSION (lo agrega el servidor)
```

### Route Handler de eventos

```ts
type DemoEvent =
  | { name: 'visit'; page: string; source?: string }
  | { name: 'search'; section: 'buscador' | 'collab' | 'artistas'; query: string }
  | { name: 'click'; target: 'waitlist'; reason: WaitlistReason } | { name: 'click'; target: 'discord' }

// POST /api/events  · body: DemoEvent (JSON) · respuesta: siempre 204, aunque falle (AC-17.6)
// En el navegador: track(event) → navigator.sendBeacon; nunca se espera ni lanza error.
```

- **Origen de la visita (AC-17.2):** `track` calcula `source` solo en la primera visita de la carga. Usa `utm_source` si está en la lista cerrada; si no, el host de `document.referrer` cuando es distinto de `location.host` (`ref:<host>`); si no, nada.

- **Formulario:** usa `useActionState`. El botón queda deshabilitado mientras `pending` (AC-2.7) y los campos se rellenan con `values` cuando hay error.
- **Campo trampa:** `name="website"`, oculto visualmente, `aria-hidden`, `tabIndex={-1}` y `autoComplete="off"`.
- **IP:** `getClientIp()` es la única función que lee la IP; la Server Action y `/api/events` la usan, nunca leen headers por su cuenta.
  - **Header configurable:** lee el header que indica `CLIENT_IP_HEADER`, por defecto `x-forwarded-for`, y toma su primera IP. En Vercel es la IP real del cliente (Vercel reescribe el header).
  - **Si la web pasa al homelab detrás de Cloudflare Tunnel:** hay que configurar `CLIENT_IP_HEADER=cf-connecting-ip`, porque ahí `x-forwarded-for` lo arma el túnel y no es confiable. Vercel es solo para la demo; más adelante la web puede pasar al servidor propio sin tocar código.
  - **IPv6** se normaliza a su prefijo /64 antes del hash, porque cada conexión controla un /64 entero.
  - **Sin header** (local, E2E): se usa `'local'`; todos comparten el mismo límite, lo que sirve para probarlo.
  - `hashIp(ip)` calcula `HMAC-SHA256(HMAC-SHA256(IP_HASH_SECRET, fecha UTC), ip)`: la clave cambia cada día y no se puede revertir sin el secreto. Al cambiar de día se reinicia la ventana de 10 minutos; es aceptable.

### Componentes principales (props)

```ts
StreamCard({ stream: Stream; isNew: boolean; onSelect(): void })
CreatorProfileCard({ creator: Creator; inCommon: string[]; variant: 'full' | 'swipe' | 'list' })
SwipeDeck({ creators: Creator[]; onConnect(c: Creator): void; onPass(c: Creator): void })
ConnectedMoment({ me: Creator; other: Creator; inCommon: string[]; onMessage(): void })
DiscordButton({ url?: string })          // sin url → no renderiza nada (AC-4.3); texto con el subtítulo "Buscá tu collab" (AC-1.1)
WaitlistDialog({ reason: WaitlistReason; discordUrl?: string })  // con 'reclamar_canal' muestra la aclaración de AC-8.2
DemoBanner({ withWaitlist?: boolean })    // "Demo con datos de ejemplo"
```

- **Discord:** `app/layout.tsx` (servidor) lee `process.env.DISCORD_INVITE_URL` y la pasa como prop a `Hero` y a `WaitlistProvider`, que la entrega al diálogo de confirmación.

### Variables de entorno de `web`

- `NEXT_PUBLIC_SUPABASE_URL` (ya existe; es pública y el servidor la reusa).
- Solo de servidor: `SUPABASE_SERVICE_ROLE_KEY`, `IP_HASH_SECRET`, `DISCORD_INVITE_URL` (opcional), `CLIENT_IP_HEADER` (opcional; por defecto `x-forwarded-for`), `TRACK_EVENTS` (opcional).
- **`TRACK_EVENTS`:** vacía, `/api/events` guarda eventos solo en la web publicada, porque el entorno local usa la misma base y ensuciaría las métricas de T-004. `true` los activa en local y `false` los apaga siempre (E2E).

## Estilo de la demo

Rigen las reglas comunes de `PROJECT.md` → **Estilo** (tokens en el `@theme`, Poppins/Inter con `next/font`, tema oscuro, `prefers-reduced-motion`, AA). Esta sección solo agrega lo propio de la demo. Las medidas y los colores son los de `docs/brand/README.md` → "Componentes clave".

**Traducción de los tokens a Tailwind 4** (`scripts/sync-tokens.mjs`):

| Token de `tokens.json` | Variable en `@theme` | Clase |
|---|---|---|
| color `surface-raised` (valor `dark`) | `--color-surface-raised` | `bg-surface-raised` |
| `space-4` | `--spacing-4` | `p-4`, `gap-4` (solo existen 1, 2, 3, 4, 6 y 10) |
| `radius-lg` | `--radius-lg` | `rounded-lg` |
| estilo `h2` (28/36, 600) | `--text-h2`, `--text-h2--line-height`, `--text-h2--font-weight` | `text-h2` |
| familias `display`, `sans` | `--font-display`, `--font-sans` | `font-display`, `font-sans` |

- El prefijo de familia del token (`space-`, `radius-`) lo reemplaza el namespace de Tailwind; el resto del nombre queda igual.
- **Valores de la guía que no están en `tokens.json`:** borde de 1 px, anillo de foco de 2 px con 2 px de separación y ancho máximo de 420 px de la tarjeta de perfil. Van en un bloque aparte de `tokens.css`, con `README.md` como fuente. Conviene sumarlos a `tokens.json` en `Conetza`.
- Los puntos de corte quedan los de Tailwind (1 columna en móvil, 2 en tablet y 3 o 4 en escritorio, como pide la guía).
- **Botón primario único por pantalla:** en el hero, "Anotate en la lista de espera" (Discord es secundario); en la demo del buscador, "Buscar" ("Reclamá tu canal" es secundario); en el swipe, Conectar.

- **Tarjeta de stream (`StreamCard`):** según la guía. Miniatura 16:9 con `radius-md`, etiqueta EN VIVO (`live` + `on-coral`, `label`), avatar, canal, título en 2 líneas y metadatos en `ink-muted`.
  - **Chip NUEVO:** va dentro de la misma tarjeta (`teal` + `on-coral`), cuando el canal cumple los umbrales de Nuevos streamers. No es un componente aparte.
  - **Fuera de línea:** muestra "Fuera de línea" en lugar de viewers y tiempo en vivo, sin etiqueta EN VIVO.
  - **Sobre la miniatura:** en vivo puede llevar un detalle de ejemplo: dos mensajes de chat, una meta con su avance o una alerta. Sin recuadro de webcam.
  - **Sin atribución:** no muestra "Datos de Twitch" (NFR-8).
- **Tarjeta de perfil (`CreatorProfileCard`):** según la guía. `surface`, `radius-lg`, chips de tipo de conexión arriba, roles, categorías y una línea en `amber-text` con lo que tiene en común con el creador de prueba. La variante `swipe` muestra los campos de AC-12.4; la `full`, los de AC-11.1 con portfolio y emblemas.
- **Momento de conexión (`ConnectedMoment`):** pantalla completa sobre `bg`, los dos avatares unidos por una línea `teal` con el logo como nodo, "¡Se conectaron!" en `h2`, lo que tienen en común y un solo botón, "Mandar mensaje".
  - **Animación:** entrada corta de la línea y los avatares. Con `prefers-reduced-motion: reduce` aparece todo junto, sin animación.
  - **Foco:** se mueve al botón al abrirse.
- **Respuestas a acciones (`Toast`):** "Listo, te avisamos si se conectan" y la aclaración de que la demo se pierde al recargar (AC-9.4), en una región `aria-live="polite"`.
- **Swipe:** gesto de arrastre más botones Conectar (primario) y Pasar (secundario), operables con teclado. Nunca corazones ni cruces rojas. El mazo excluye al creador de prueba (AC-12.4).
- **Comunidad:** el botón dice "Unirme" (AC-15.2), aunque la guía use "Sumarme": mandan los requirements.
- **Imágenes (NFR-7):**
  - **Miniaturas:** foto real 16:9 con licencia libre o permiso, sin caras reconocibles. El archivo, el texto alternativo y el crédito van en los datos; los créditos se muestran en el pie.
  - **Sin foto todavía:** se muestra una ilustración propia con la paleta. Sumar la foto es cambiar un dato, sin tocar componentes. Nunca se publica un hueco ni "Falta foto".
  - **Avatares:** en el hero y en los canales del buscador, la inicial sobre un color de la paleta; en el área de creadores, ilustrados y propios.
  - **Portfolio:** obras de artistas con su permiso y su crédito. Mientras falten, ilustraciones propias, sin presentarlas como obra de un artista real.

## Flujo

```mermaid
sequenceDiagram
  participant U as Visitante
  participant B as Navegador (WaitlistForm)
  participant N as Next (Server Action)
  participant D as Supabase (join_waitlist)
  U->>B: completa y envía
  B->>B: validación inmediata (mismas reglas)
  B->>N: submitWaitlist(reason, form)
  N->>N: ip = getClientIp() (header de CLIENT_IP_HEADER) · ip_hash = HMAC(clave del día, ip)
  N->>D: rpc join_waitlist(..., ip_hash, honeypot) con service key
  D->>D: purga · registra intento · límite · honeypot · valida · insert on conflict do nothing
  D-->>N: {status}
  N-->>B: WaitlistState
  B-->>U: confirmación (+ Discord si está configurado) · error por campo · "reintentá más tarde"
```

Eventos: `PageViewTracker`, `SearchBar` y los botones llaman a `track(...)`, que usa `navigator.sendBeacon('/api/events')`. El Route Handler calcula el hash de la IP, llama a `log_event` y responde `204` pase lo que pase.

## Manejo de errores

- **Validación en el navegador:** marca el campo con su mensaje y no envía (AC-2.3, AC-2.4).
- **La base devuelve `invalid`** (por ejemplo, si alguien salteó la validación del navegador) → mismos mensajes por campo.
- **`rate_limited`** → "Hiciste muchos intentos seguidos. Probá de nuevo en unos minutos." (AC-2.11).
- **Error de red o de la base**, o faltan variables de entorno → "Hubo un problema al anotarte. Probá de nuevo." conservando lo escrito (AC-2.8). Se registra en el log del servidor sin datos personales.
- **Falla el registro de un evento** (red, base o límite) → nada visible; `/api/events` responde `204` igual (AC-17.6).
- **Perfil, sección "Próximamente" o dirección inexistente dentro del área de creadores** → `perfil/[slug]` y `proximamente/[seccion]` validan contra los datos y llaman a `notFound()`; `[...rest]` atrapa el resto; se muestra `not-found.tsx` (AC-9.6).
- **Sin resultados** en búsqueda, filtros o Nuevos streamers → `EmptyState` con quitar filtros o búsquedas sugeridas (AC-5.5, AC-7.4, AC-12.6, AC-13.3).

## Estrategia de testing

- **Unit (Vitest, `web`):**
  - `getClientIp`: usa `x-forwarded-for` por defecto, respeta `CLIENT_IP_HEADER` (por ejemplo `cf-connecting-ip`), toma la primera IP, normaliza IPv6 a /64 y devuelve `'local'` sin header.
  - `normalize` y `matchFields`: tildes, mayúsculas y palabras vacías.
  - `searchStreams`: orden por relevancia, a igual relevancia primero el de menos viewers, fuera de línea después, nunca por viewers de mayor a menor, y el filtro "solo en vivo".
  - `newStreamers`: umbrales, solo en vivo, exclusión del contenido adulto.
  - `searchCreators` y `localSlot`: franjas en la zona horaria del visitante.
  - `searchArtists`, la validación de la lista de espera (254 caracteres, usuario de Twitch, "@" inicial), `sanitize` (origen, recorte, emails) y `hashIp` (estable en el día, distinto al día siguiente, nunca devuelve la IP).
- **Invariantes de los datos (Vitest):**
  - Cada búsqueda sugerida devuelve 3 o más resultados (AC-5.6).
  - Entre 1/3 y 1/2 de los perfiles tienen interés mutuo (AC-12.5c).
  - Hay un stream adulto y no aparece en ninguna función (NFR-7).
  - Metas, emblemas e hitos sin "seguidores" ni "viewers" (AC-14.2); portfolio de 12 trabajos o menos (AC-11.2).
  - Ningún texto visible con "chico", "pequeño", "bajo rendimiento", "like", "match" ni "Datos de Twitch" (RN-13, NFR-8, guía de marca). Se buscan palabras completas solo en los textos de los datos y en el texto de JSX, no en identificadores (`matchFields` no cuenta).
- **Estilo (Vitest):** un test recorre `src/components` y `src/app` y falla si encuentra colores hex, `rgb(` o valores en `px`. `tokens.css` es la única excepción.
- **Bundle del cliente (CI, además de `server-only`):** el job de `web` hace `next build` con valores de prueba conocidos en `SUPABASE_SERVICE_ROLE_KEY` e `IP_HASH_SECRET`, y `scripts/check-client-bundle.mjs` falla si esos valores o sus nombres aparecen en `.next/static/`.
- **Componentes (Vitest + Testing Library):**
  - `WaitlistForm`: casilla sin marcar por defecto, botón deshabilitado mientras envía, errores por campo, conserva lo escrito y campo trampa fuera del árbol accesible.
  - `DiscordButton`: no se renderiza sin URL.
  - `SwipeDeck`: funciona con teclado, no repite perfiles y nunca muestra al creador de prueba.
  - `ConnectedMoment`: un solo botón y versión sin animación.
  - `DemoBanner`: presente.
- **Base (pgTAP, `supabase`):**
  - `anon` y `authenticated` no pueden leer, insertar, modificar ni borrar las tres tablas; `has_function_privilege` da `false` para `anon`, `authenticated` y `public` en las tres funciones, y `true` para `service_role` en `join_waitlist` y `log_event`.
  - `join_waitlist`: deduplica sin distinguir mayúsculas y por motivo, guarda motivos distintos como inscripciones separadas, exige el usuario de Twitch en `reclamar_canal`, rechaza campos inválidos, no guarda nada con el campo trampa, rechaza el 6.º intento en 10 minutos y la purga borra los intentos viejos.
  - `log_event`: rechaza nombres, claves y largos fuera de la lista, reemplaza los emails y descarta en silencio pasado el límite por IP.
  - Ninguna tabla tiene una columna de IP.
- **E2E (Playwright, `web`, contra una base descartable):** corre en el CI de `conetza-web`, que levanta Supabase con las migraciones de `main` de `conetza-supabase`. Se niega a correr si la URL de la base no es local, para no escribir nunca en la real.
  - En 360 × 640, el hero muestra la propuesta y los botones sin scroll (AC-1.1), y el aviso de demo aparece sin scroll (AC-5.1, AC-9.2).
  - Inscripción completa y duplicada.
  - Nada se desborda a lo ancho en 320 px (NFR-1).
  - Swipe con teclado hasta "¡Se conectaron!".
  - Al recargar, la demo vuelve a los datos iniciales (AC-9.5).
  - Las páginas bajo `/demo` tienen `noindex` (NFR-9).
  - `/demo/creadores/no-existe`, `/demo/creadores/perfil/no-existe` y `/demo/creadores/proximamente/no-existe` muestran el "No encontrado" de la demo (AC-9.6).
- **Manual antes de publicar:**
  - Lighthouse móvil con LCP ≤ 2,5 s (NFR-2).
  - Revisar a mano en Twitch que los nombres ficticios no existan (NFR-7).
  - Contraste de las pantallas nuevas.

## Alternativas descartadas

- **Funciones SQL llamadas desde el navegador con la anon key:** dejaban la landing sin servidor y sin service key en `web`, pero dependían de que Supabase pase la IP real en los headers. Se eligió escribir del lado del servidor de Next (decisión del usuario, 2026-12-24).
- **Eventos también por Server Action:** las Server Actions de un cliente se ejecutan de a una, así que un evento lento demoraría la inscripción; se usa un Route Handler con `sendBeacon`.
- **Elegir el hosting en T-024:** la landing se publica en la Fase 0, antes; el límite por IP necesita un hosting confiable desde la entrega 1.
- **Clave `discord_invite_url` en `settings`:** se cambia sin redesplegar, pero suma una consulta y un permiso de lectura para `anon`.
- **Datos de ejemplo en la base:** suma consultas y permisos, y la demo no necesita persistencia.
- **`localStorage` para el estado de la demo:** contradice AC-9.5 (al recargar se vuelve a los datos iniciales).
- **Captcha, antispam externo o analítica de terceros:** prohibidos por AC-2.13 y NFR-4.
- **Página propia para el formulario:** se usa un `<dialog>`, así el motivo lo fija el botón sin pasar por la URL (AC-8.4) y no se pierde el lugar en la demo.
- **Copiar `tokens.json` dentro de `web`:** dos fuentes de verdad. El script regenera un CSS a partir de la guía.

## Riesgos

- **IP falsificada en el header:** resuelto desde la entrega 1 al publicar en Vercel, que reescribe `x-forwarded-for` con la IP real. Si la web pasa al homelab con Cloudflare Tunnel, se cambia `CLIENT_IP_HEADER` a `cf-connecting-ip`; cualquier otro hosting exige revisar qué header es confiable antes de publicar.
- **Vercel Hobby es solo para uso personal o no comercial** (Términos de Vercel, sección 4) y Vercel puede dar de baja un proyecto Hobby sin aviso → la demo de la Fase 0, sin cobros ni publicidad, entra en ese uso. **Al monetizar**, hay que revisar el plan: pasar a Pro o mover la web al servidor propio.
- **Vercel guarda la IP en sus registros de requests**, lo que contradice la frase de la política "la IP no se guarda" (AC-3.2) y NFR-4 → cambio de requirements propuesto en "Cambios a requirements.md": la política aclara que el proveedor de hosting registra la IP en sus registros técnicos por el tiempo que fija su plan. Antes de publicar la entrega 1 se verifica ese tiempo en la configuración de Vercel y se escribe en la política.
- **Doble opt-in:** la lista de espera guarda emails sin confirmar que sean de quien se anotó; un email ajeno o mal escrito recibiría el aviso del lanzamiento, y enviar en masa a direcciones no confirmadas daña la reputación del remitente → **antes del primer envío masivo**, cada inscripto recibe un mail de confirmación y solo se escribe a quienes confirmen. No es parte de esta feature (no envía mails); queda como condición previa del primer envío.
- **La service key vive en el servidor de `web`** → `import 'server-only'` en los módulos que la usan, sin prefijo `NEXT_PUBLIC_`, y las funciones de la base validan igual.
- **Diferencias de hidratación** por el orden aleatorio (AC-7.2) y la zona horaria (AC-12.2b) → se calculan en el navegador después de montar el componente y se muestra un estado neutro mientras tanto.
- **Conseguir las fotos y los permisos** lleva tiempo → no bloquea el desarrollo: mientras falten se usan ilustraciones SVG simples con la paleta, reemplazables desde los datos. Ninguna foto se publica sin verificar su licencia y su crédito.
- **`pg_cron` en local:** está en la imagen de Supabase; si no estuviera, la purga al inicio de cada llamada cubre el caso y el test de purga llama a la función directamente.
- **Crecimiento de tablas:** `cron.job_run_details` se limpia con un job semanal; `events` queda acotado por el límite por IP y su retención se define en T-021.
- **Next 16 cambia APIs** (`AGENTS.md` de `web`) → consultar `node_modules/next/dist/docs/` antes de usar Server Actions, `headers()` y metadata.
- **Choque con T-011 de `conetza-mvp`** → anotado en Modelo de datos: T-011 no recrea estas tablas.

## Cambios a PROJECT.md (aplicados el 2026-12-24)

1. **Seguridad de la Fase 1:** el párrafo "Las tablas de la Fase 1 son de solo lectura para el rol anónimo, y únicamente a través de las funciones RPC. Excepción: `waitlist` y `events` aceptan solo agregar filas" pasa a: "Las tablas de la Fase 1 son de solo lectura para el rol anónimo, y únicamente a través de las funciones RPC. `waitlist`, `events` y `rate_limit_hits` no tienen ningún permiso para `anon` ni `authenticated`: se escriben solo con `join_waitlist` y `log_event`, ejecutables por `service_role` desde el servidor de Next (D16)". La línea de la IP suma que el hash también limita los eventos.
2. **Modelo de datos:** sumar `rate_limit_hits (bucket, ip_hash, hit_at)` -- límites por IP; se purga a los 10 minutos.
3. **Decisiones (ADR):**

   | D16 | Lista de espera por Server Action y eventos por Route Handler de Next, con la service key | Funciones SQL llamadas desde el navegador con la anon key | La IP para los límites sale del hosting y nadie puede llamar a las funciones salteándolos; las reglas siguen en la base |
   | D17 | Web en Vercel desde la Fase 0 (entrega 1 de `1-landing-demo`), solo para la demo; puede pasar al servidor propio más adelante | Elegir el hosting en T-024 | La landing se publica antes del lanzamiento de la Fase 1 y el límite por IP necesita un header de IP confiable desde el principio. El header es configurable (`CLIENT_IP_HEADER`): `x-forwarded-for` en Vercel, `cf-connecting-ip` en el homelab con Cloudflare Tunnel |

4. **Variables de entorno (`web`):** sumar, solo de servidor, `SUPABASE_SERVICE_ROLE_KEY`, `IP_HASH_SECRET`, `DISCORD_INVITE_URL` y `CLIENT_IP_HEADER`. El servidor reusa `NEXT_PUBLIC_SUPABASE_URL`; `NEXT_PUBLIC_SUPABASE_ANON_KEY` queda para la Fase 1.
5. **Costos:** en "Desarrollo y Fase 0" y "Fase 1 lanzada", el front pasa a "Vercel Hobby", con la nota de que Hobby es solo para uso personal o no comercial y que al monetizar hay que revisar el plan.

## Cambios a requirements.md (aprobados el 2026-12-24)

1. **AC-3.2**, viñeta de la IP: "que la IP se usa solo de forma temporal para frenar abusos y no se guarda" pasa a "que la IP se usa solo de forma temporal para frenar abusos y que Conetza no la guarda; el proveedor de hosting (Vercel) la registra en sus registros técnicos por el tiempo que indica la política".
2. **NFR-4:** "la IP nunca se guarda (salvo el uso temporal de AC-2.12)" pasa a "Conetza nunca guarda la IP (salvo el uso temporal de AC-2.12); los registros técnicos del hosting se informan en la política (AC-3.2)".

## Trazabilidad

| AC | Dónde se resuelve |
|----|-------------------|
| AC-1.1 | `Hero` y `DiscordButton` (con "Buscá tu collab") en `app/page.tsx` · E2E 360 × 640 · entrega 1 |
| AC-1.2 | `SearchDemo` en `app/page.tsx` y su enlace en `Hero` (entrega 2); enlace al área de creadores (entrega 3); antes, "Muy pronto" |
| AC-1.3 | Textos de la UI y de los datos · test de palabras prohibidas |
| AC-1.4 | `SiteFooter` en la landing, `app/demo/layout.tsx` y `app/privacidad` |
| AC-1.5 | `HeroExamples` · tests de componente · entrega 1 |
| AC-2.1, AC-2.2, AC-2.3 | `WaitlistForm` |
| AC-2.4 | `lib/validation/waitlist.ts` + validación en `join_waitlist` |
| AC-2.5 | `join_waitlist` (`consent_at`, `policy_version`, `reason`) + confirmación con `DiscordButton` |
| AC-2.6 | `unique (email_normalized, reason)` + `on conflict do nothing` |
| AC-2.7, AC-2.8 | `useActionState` (`pending`, `values`) en `WaitlistForm` |
| AC-2.9 | RLS sin políticas + `revoke` a `anon`/`authenticated` + funciones solo `service_role` · pgTAP |
| AC-2.10 | Campo `website` + `p_honeypot` en `join_waitlist` |
| AC-2.11 | `rate_limit_hits` (bucket `waitlist`) + conteo en `join_waitlist` |
| AC-2.12 | `server/client-ip.ts` (header configurable, IPv6 a /64) + `server/ip-hash.ts` (HMAC con clave diaria) + `purge_rate_limit_hits` con `pg_cron` |
| AC-2.13 | Sin dependencias de captcha ni antispam |
| AC-3.1, AC-3.2 | `app/privacidad/page.tsx` (con el cambio propuesto a AC-3.2 sobre los registros del hosting) |
| AC-3.3 | `lib/policy.ts` (`PRIVACY_POLICY_VERSION`), usada por la página y agregada por la Server Action; la base rechaza fechas futuras |
| AC-4.1, AC-4.2, AC-4.3 | `DiscordButton` (`target="_blank"`, `rel="noopener"`) + `DISCORD_INVITE_URL` |
| AC-5.1 | `DemoBanner` en `SearchDemo` · E2E 360 × 640 |
| AC-5.2, AC-5.4 | `demo/lib` (`normalize`, `matchFields`, `searchStreams`) + `config.ts` (palabras vacías) |
| AC-5.3 | `StreamCard` |
| AC-5.5, AC-5.6 | `data/suggestions.ts` + `EmptyState` · invariante de 3 o más resultados |
| AC-5.7 | `onSelect` de `StreamCard` → `Toast` con la aclaración |
| AC-6.1, AC-6.2, AC-6.3 | `FilterChips` + parámetros de `searchStreams` |
| AC-7.1, AC-7.2, AC-7.3, AC-7.4 | `SearchDemo` (estado sin búsqueda) + `newStreamers` + `shuffle` + `EmptyState` |
| AC-8.1, AC-8.2, AC-8.3, AC-8.4 | Botón "Reclamá tu canal" → `openWaitlist('reclamar_canal')`; `WaitlistDialog` muestra la aclaración; el motivo va ligado a la Server Action |
| AC-8.5 | Validación compartida + `check` de la tabla |
| AC-8.6 | `unique (email_normalized, reason)` |
| AC-9.1, AC-9.3 | `app/demo/creadores/layout.tsx` (creador de prueba, menú) |
| AC-9.2 | `DemoBanner withWaitlist` |
| AC-9.4, AC-9.5 | `CreatorDemoProvider` + `Toast` |
| AC-9.6 | Validación en `perfil/[slug]` y `proximamente/[seccion]` + `[...rest]` con `notFound()` + `not-found.tsx` · E2E |
| AC-10.1, AC-10.2, AC-10.3 | `app/demo/creadores/page.tsx` + `PostCard`, `MilestonePost` |
| AC-11.1, AC-11.2, AC-11.3 | `CreatorProfileCard variant="full"` + `PortfolioGrid` (plataformas sin enlaces) |
| AC-12.1, AC-12.2 | `searchCreators` + `FilterChips` en `collab/page.tsx` |
| AC-12.2b | `localSlot` (Intl, zona del visitante) + leyenda "Horarios en tu zona horaria" |
| AC-12.3, AC-12.4, AC-12.7 | Vista lista y `SwipeDeck` sobre los mismos resultados |
| AC-12.5, AC-12.5b | `ConnectedMoment` / `Toast` según `mutualInterest` del perfil |
| AC-12.5c | Datos de ejemplo · invariante 1/3–1/2 |
| AC-12.6 | `EmptyState` + fin del mazo con invitación a la lista de espera |
| AC-13.0 a AC-13.4 | `artistas/page.tsx` + `searchArtists` + `PortfolioGrid` |
| AC-14.1, AC-14.2 | `mi-camino/page.tsx` + `data/goals.ts` · invariante sin seguidores ni viewers |
| AC-15.1, AC-15.2 | `comunidad/page.tsx` + `CommunityCard` + `CreatorDemoProvider` |
| AC-16.1, AC-16.2 | Menú + `proximamente/[seccion]` con `ComingSoon` y acceso a la lista de espera |
| AC-17.1, AC-17.2 | `PageViewTracker` + `track` (origen solo en la primera visita, sin el propio dominio) + `/api/events` + `log_event` |
| AC-17.3 | `SearchBar` (al enviar o tocar una sugerencia) + recorte y reemplazo en `sanitize` y en `log_event` |
| AC-17.4 | Botones de lista de espera y Discord → `track` click |
| AC-17.5 | `DemoEvent` sin IP, email ni identificadores; `log_event` rechaza claves de más |
| AC-17.6 | `sendBeacon` sin espera + `/api/events` responde siempre `204` |
| AC-17.7 | Permisos + validación y límite por IP de `log_event` · pgTAP |
| NFR-1 | Diseño mobile first · E2E en 320 px |
| NFR-2 | Páginas estáticas, sin JS de terceros, `next/font` · Lighthouse manual |
| NFR-3 | Tokens AA, foco visible, `SwipeDeck` con botones, `alt` en las imágenes |
| NFR-4 | Sin cookies, rastreadores ni servicios externos; IP solo como hash temporal; registros de Vercel informados en la política (cambio propuesto) |
| NFR-5 | Funciones solo `service_role` (con `revoke` a `public`), `server-only`, RLS · pgTAP · test del bundle del cliente en CI |
| NFR-6 | `tokens.css` + "Estilo de la demo" · test de colores y medidas sueltas |
| NFR-7 | `demo/data/*` separado de `demo/lib/*` · invariantes · revisión manual en Twitch |
| NFR-8 | `StreamCard` sin atribución · test de textos |
| NFR-9 | Metadata y `og.png` en la landing y la política; `robots` noindex en `app/demo/layout.tsx` |
