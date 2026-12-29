# Conetza

> Producto y arquitectura de Conetza: la base común de todas las features.
> Cada feature vive en `specs/features/<ID>-<slug>/` (requirements → design → tasks). El detalle formal (RF/RN/RNF) está en el SRS.
> Regla para el agente: si una tarea contradice los requirements de su feature o este documento, mandan ellos. Si algo es ambiguo, preguntar antes de implementar.
> **Origen:** `spec.md` v0.3 y `plan.md` v0.3 (2026-12-11), repartidos entre este documento y la feature `conetza-mvp`.
> **Cambio v0.3:** el MVP pasa a ser el **buscador público con IA** (Fase 1). El lado de collabs entre creadores pasa a la Fase 2.

---

## Visión

**Conetza conecta personas con creadores de contenido:** viewers que buscan qué ver o aprender, y creadores que buscan a otros creadores para hacer collabs, amistades o compartir experiencias. Del lado creador, Conetza es una **red social de creadores**: un lugar para apoyarse mutuamente, hacerse amigos, compartir el camino y unir comunidades hoy fragmentadas, como la comunidad VTuber hispana. También es donde se encuentran artistas 2D/3D, riggers, animadores y creadores de widgets y alertas. Los dos lados tienen el mismo peso; la Fase 1 empieza por el buscador solo porque funciona sin usuarios registrados.

## Problema

- **Invisibilidad:** las plataformas de streaming ordenan los canales por cantidad de viewers. Los creadores de nicho o que recién empiezan quedan enterrados aunque su contenido sea bueno, y los viewers nunca los encuentran. Pocos viewers no significan mal contenido: significan contenido para un público más específico.
- **Comunidades fragmentadas:** la comunidad VTuber hispana está dispersa en servidores de Discord, hilos de X y grupos sin conexión entre sí. Encontrar un artista, un rigger o alguien que haga alertas depende del boca a boca.
- **Búsqueda pobre:** no se puede buscar por intención ("quiero aprender carpintería"), solo por nombre de canal o categoría.
- **Soledad del creador:** muchos creadores son introvertidos y no tienen dónde encontrar a otros creadores con interés mutuo, ya sea para hacer collabs, hacerse amigos o compartir experiencias (cómo crecer, qué equipo usar, cómo sobrellevar un mal día de stream).

## Solución en dos productos que se alimentan entre sí

| | Fase 1 — Buscador público (MVP) | Fase 2 — Red de creadores |
|---|---|---|
| Para quién | Viewers (sin cuenta) | Creadores verificados |
| Qué hace | Encuentra streams en vivo por descripción, sin sesgo por popularidad, y muestra nuevos streamers | Perfiles con roles, comunidades, muro para compartir el camino, Descubrir y match, chat con rompehielos, búsqueda de creadores y servicios creativos, agenda de collabs, guardados y notificaciones |
| De dónde salen los datos | API de Twitch (funciona con cero usuarios) | Usuarios registrados |

El buscador resuelve el arranque en frío (sirve desde el día uno) y lleva creadores hacia el lado de collabs con "Reclamá tu canal".

## Objetivos del proyecto

1. **Negocio:** validar un producto que se sostenga solo, sin deudas.
2. **Portfolio:** un pipeline de datos real (ingesta, normalización, embeddings, búsqueda semántica) más una app desplegada con usuarios.

## Usuarios y nicho

**Nicho de lanzamiento:** streams de Twitch en español, con foco en streamers que recién empiezan o hacen contenido de nicho, y en la comunidad VTuber hispana.

| Persona | Qué busca |
|---|---|
| **Viewer curioso** | Algo para ver o aprender ahora ("tutorial de dibujo digital", "alguien jugando terror que charle tranqui") |
| **Viewer que apoya a quien empieza** | Descubrir streamers que recién empiezan su camino |
| **Streamer que recién empieza o de nicho** | Que lo encuentren; conocer a otros creadores para collabs, amistad o compartir experiencia |
| **VTuber** | Una comunidad hispana unida: amigos, collabs y gente que entiende su camino |
| **Artista o creador de servicios** (2D/3D, rigger, animador, widgets y alertas, editor) | Mostrar su portfolio y que lo encuentren los creadores que necesitan su trabajo |

## Fases

| Fase | Incluye | Umbral para avanzar |
|---|---|---|
| **0 — Validación (2 semanas)** | Landing con demo del buscador y del área de creadores, lista de espera (creadores y viewers), Discord de Conetza ("Buscá tu collab"), difusión en redes | 100 inscriptos |
| **1 — Buscador público (MVP)** | Búsqueda semántica de streams en vivo de Twitch en español, filtros, sección Nuevos streamers, páginas por categoría (SEO), Reclamá tu canal, métricas | Métricas de éxito de `conetza-mvp` |
| **2 — Red de creadores** | Login Twitch/YouTube con mínimo de seguidores, perfil con roles y portfolio, comunidades, muro y "Mi camino", Descubrir, match, chat, búsqueda de creadores y servicios creativos, agenda de collabs, guardados (creadores, artistas y posts), notificaciones, moderación | — |
| **3 — Expansión** | Cuentas de viewer (seguir, alertas), YouTube y Kick en vivo, otros rubros, monetización | — |

**Backlog de la Fase 2 (no es MVP de la fase):**
- Segunda ola: **Encargos** (pedir y seguir trabajos a artistas), en la misma ola que Mi camino y Comunidades, que siguen dentro de la Fase 2.
- Después: **Eventos** (eventos de la comunidad) y **Visibilidad** (destacar el perfil; candidata a la parte paga).

## Reglas clave

- **Solo mayores de 18:** Conetza es solo para mayores de 18 (match y chat entre desconocidos), en todo el producto: lista de espera, demo y Fase 2. Si se detecta un menor, se cierra la cuenta.

- **Regla de 24 horas de Twitch:** los datos de canales no registrados (y sus embeddings) se guardan solo como caché de hasta 24 h, sin compartirlos con terceros. Los canales registrados que autorizaron se guardan de forma persistente.
- **Lenguaje:** nunca "chico", "pequeño" ni "bajo rendimiento". Se dice "de nicho" o "recién empieza su camino".
- El mínimo de seguidores aplica solo a los roles con canal (streamer, VTuber); los roles creativos se verifican con portfolio y revisión manual; el buscador y Nuevos streamers incluyen canales de cualquier tamaño.
- Contenido adulto oculto por defecto en lo público.
- Mi camino: los emblemas y metas se ganan por acciones y constancia, nunca por cantidad de seguidores o viewers.
- Límite de 30 búsquedas por minuto por IP.

## Monetización prevista (no en el MVP)

Perfil destacado para creadores registrados (la sección Visibilidad del backlog de la Fase 2), tienda de widgets para streamers, acceso para marcas que buscan creadores de nicho; comisión opcional por encargos a artistas (a evaluar).

---

# Diseño técnico común

## Arquitectura

```
                         ┌──────────────────────────────────────────┐
  Visitante ──HTTPS────▶ │ Next.js (App Router, TS, Tailwind)        │
                         │ · páginas públicas SSR (SEO)              │
                         │ · /api/search → embed + rpc               │
                         │ · rate limit por IP                       │
                         └──────┬─────────────────────┬─────────────┘
                                │ supabase-js         │ HTTP interno
                                ▼                     ▼
┌─────────────────────────────────────────┐   ┌───────────────────────────────┐
│ Supabase (Postgres + pgvector)          │   │ Servicio Python (homelab/VPS) │
│ · channels / live_streams (caché 24 h)  │◀──│ · worker de ingesta (cada 2') │
│ · ingestion_runs · settings · events    │   │ · worker de embeddings        │
│ · RPC: search_streams, new_streamers    │   │ · job de borrado 24 h         │
│ · Fase 2: Auth, RLS, Realtime, Storage  │   │ · FastAPI: POST /embed        │
└─────────────────────────────────────────┘   └──────────────┬────────────────┘
                                                             │ token de aplicación
                                                             ▼
                                                    Twitch Helix API
```

**Por qué así**
- La ingesta y los embeddings son un proceso continuo en Python: es el corazón del producto y del portfolio de datos.
- Supabase da Postgres con pgvector administrado; en la Fase 2 suma Auth, Realtime y Storage sin cambiar de base.
- El frontend no habla con Twitch: todo pasa por el índice propio.

## Estructura de los repos

Cuatro repos de GitHub (ver D15). Localmente, los de código se clonan dentro de `conetza/`:

```
conetza/                           # Dieeid10/Conetza: specs y marca
├── CLAUDE.md
├── docs/brand/                    # guía de estilo
├── specs/                         # PROJECT.md + features/<ID>-<slug>/
├── web/                           # Dieeid10/conetza-web: Next.js
│   └── src/{app,components,server/services,lib/supabase}
├── pipeline/                      # Dieeid10/conetza-search: Python (uv, ruff, mypy, pytest)
│   ├── conetza_pipeline/
│   │   ├── twitch/                # cliente Helix + rate limiter
│   │   ├── ingest/                # streams, enriquecimiento, normalización
│   │   ├── embeddings/            # modelo, armado de texto, worker
│   │   ├── retention/             # borrado 24 h
│   │   └── api.py                 # FastAPI: /embed, /health
│   └── tests/
└── supabase/                      # Dieeid10/conetza-supabase: {migrations,seed.sql,tests,config.jsonc} + CLI npm
```

## Modelo de datos — Fase 1

```
channels                              -- un canal de Twitch visto en la ingesta
  twitch_id (pk) · login · display_name · description · avatar_url
  account_created_at · follower_count · followers_fetched_at
  is_registered bool                  -- true en Fase 2 si el creador autorizó
  hidden_at                           -- ocultado por el admin (RN-12)
  embedding vector(384) · embedding_text_hash
  last_seen_at                        -- base de la regla de 24 h

live_streams                          -- estado actual; se reemplaza en cada corrida
  twitch_stream_id (pk) · channel_id (fk) · title · game_id · game_name
  tags text[] · viewer_count · started_at · language · is_mature bool
  thumbnail_url · seen_at

ingestion_runs (id, started_at, finished_at, streams, new_channels, embeddings, errors jsonb)
settings (key, value jsonb)  -- new_streamer_max_viewers=10, max_followers=500, max_account_age_days=365, min_followers_creator=50
waitlist (id, email, role, twitch_login, reason, consent_at, policy_version, created_at)  -- reason: lista_espera | reclamar_canal; detalle en 1-landing-demo
events (id, name, props jsonb, created_at)  -- anónimos (sin IP ni identificadores)
rate_limit_hits (bucket, ip_hash, hit_at)    -- límites por IP (lista de espera y eventos); se purga a los 10 minutos
```

Índices: HNSW sobre `channels.embedding` (`vector_cosine_ops`), `live_streams(channel_id)`, `live_streams(game_id)`, `channels(last_seen_at)`.

**Fase 2:** se suman `profiles`, `linked_accounts`, `categories`, `swipes`, `matches`, `messages`, `posts`, `blocks` y `reports`, con el diseño de RLS de la Fase 2 (`design.md` de `conetza-mvp`).

## Cumplimiento con Twitch

- Caché de 24 h para canales no registrados (pipeline de ingesta, en el `design.md` de `conetza-mvp`); ningún dato se vende ni se comparte con terceros.
- Atribución "Datos de Twitch" según las guías de marca; cada resultado enlaza al canal original.
- Las miniaturas se cargan desde el CDN de Twitch, no se copian.
- Antes del lanzamiento, revisar el Developer Agreement vigente y, si queda alguna duda, consultar a Twitch.

## Seguridad de la Fase 1

- La service key de Supabase y las credenciales de Twitch viven solo en el pipeline y en el servidor de Next.
- Las tablas de la Fase 1 son de solo lectura para el rol anónimo, y únicamente a través de las funciones RPC. `waitlist`, `events` y `rate_limit_hits` no tienen ningún permiso para `anon` ni `authenticated`: se escriben solo con `join_waitlist` y `log_event`, ejecutables por `service_role` desde el servidor de Next (D16).
- La IP no se guarda. Solo los límites de la lista de espera y de los eventos la usan como hash con una clave que rota cada día, y la descartan a los 10 minutos (`1-landing-demo`). La lee una sola función del servidor, desde el header de `CLIENT_IP_HEADER` (D17).
- Rate limit de 30 búsquedas por minuto por IP (tabla de contadores en Postgres o middleware), para cuidar el servicio de embeddings.
- Los eventos son anónimos: sin IP ni identificadores persistentes.

## Estilo

Rige para todas las features con web. La fuente es la guía de marca de `docs/brand/`: `tokens.json` (valores) y `README.md` (voz, componentes y accesibilidad).

- **Tokens:** los de `docs/brand/tokens.json` se cargan en el `@theme` de Tailwind 4 (en `web/src/app/globals.css`), con los mismos nombres. Nada de colores ni medidas sueltas en los componentes: todo sale de un token.
- **Tema:** el oscuro es el principal.
- **Tipografía:** Poppins (`display`) para títulos e Inter (`sans`) para el resto, cargadas con `next/font`.
- **Componentes:** siguen las especificaciones de la sección "Componentes clave" de `docs/brand/README.md`. Lo específico de cada pantalla va en el `design.md` de su feature.
- **Accesibilidad:** se respeta `prefers-reduced-motion` y el contraste AA de la guía (4.5:1 en texto; 3:1 en bordes de controles, íconos y foco).

## Testing

| Nivel | Herramienta | Qué cubre |
|---|---|---|
| Pipeline | pytest + respuestas grabadas de Twitch | paginación, rate limiter y 429, normalización, hash de reembedding, borrado de 24 h |
| Base | pgTAP | `search_streams` (filtros, exclusión de adulto y ocultos, impulso a canales de nicho), `new_streamers`, permisos del rol anónimo |
| Embeddings | pytest | dimensión, relevancia básica con un set de prueba ("carpintería" → stream de carpintería primero) |
| Web | Vitest + Playwright | búsqueda, filtros, Nuevos streamers, Reclamá tu canal |

Nunca llamar a Twitch en CI.

## Riesgos

| Riesgo | Mitigación |
|---|---|
| Interpretación de la regla de 24 h | Diseño conservador (TTL estricto); consultar a Twitch antes de lanzar |
| Bios vacías o títulos pobres → búsqueda mala | Combinar título, categoría, tags y bio; set de evaluación con consultas reales |
| Cambios o caídas de la API de Twitch | Servir el último estado con la hora de actualización; alertas por corridas fallidas |
| Contenido inapropiado en resultados | Ocultar `is_mature`; reportes; ocultar canales desde el admin |
| El homelab se cae | Búsqueda por texto en Supabase como plan B (`design.md` de `conetza-mvp`); el buscador sigue con los últimos datos; migrar el pipeline a un VPS de USD 5 si pasa seguido |
| Abuso del buscador | Rate limit por IP |
| Dispersión (dos productos) | No empezar la Fase 2 hasta cumplir las metas de la Fase 1 |

## Costos

| Etapa | Supabase | Front | Pipeline | Total aprox. |
|---|---|---|---|---|
| Desarrollo y Fase 0 | Free | Vercel Hobby | Homelab | USD 0 + dominio |
| Fase 1 lanzada | Free mientras haya tráfico diario; Pro (USD 25) si crece | Vercel Hobby mientras no haya ingresos | Homelab o VPS USD 5 | USD 0–30/mes |

**Vercel Hobby es solo para uso personal o no comercial** (Términos de Vercel, sección 4, "Hobby Plan", revisados el 2026-12-24), y Vercel puede dar de baja un proyecto Hobby sin aviso. La landing y la demo, sin cobros ni publicidad, entran en ese uso. **Al monetizar** (perfil destacado, tienda de widgets, acceso para marcas) hay que revisar el plan: pasar a Vercel Pro (USD 20 por usuario y por mes) o mover la web al servidor propio (D17).

## Decisiones (ADR)

| # | Decisión | Descartado | Motivo |
|---|---|---|---|
| D1 | Fase 1 = buscador público | Empezar por el match | Funciona sin usuarios; resuelve el arranque en frío |
| D2 | Solo Twitch en español en la Fase 1 | YouTube y Kick | La cuota de búsqueda de YouTube no alcanza; Kick no expone seguidores en su API oficial |
| D3 | Caché de 24 h para no registrados | Guardar todo | Developer Agreement de Twitch (Schedule 1) |
| D4 | Ranking con impulso inverso al tamaño | Orden por viewers | Es la propuesta de valor: dar visibilidad a quien hace contenido de nicho o recién empieza |
| D5 | Embeddings locales multilingües | API paga | Costo cero por consulta; portfolio de ML |
| D6 | Postgres + pgvector (Supabase) | Base vectorial o NoSQL aparte | Datos relacionales + similitud en la misma base |
| D7 | Pipeline en Python, web en Next.js | Todo en un solo lenguaje | Python para datos y ML; Next para SEO y UI |
| D8 | Contenido adulto oculto por defecto | Mostrar todo | Secciones públicas sin login |
| D9 | Mínimo de seguidores solo en el lado creador | Aplicarlo también al buscador | El buscador existe justamente para quien recién empieza |
| D10 | Modelo preentrenado, sin entrenamiento propio | Entrenar o hacer fine-tuning | No hay datos etiquetados; el modelo multilingüe ya entiende español. Fine-tuning solo si los clics muestran que hace falta |
| D11 | pgvector en Supabase | ChromaDB | Un solo lugar para vectores, filtros SQL y borrado de 24 h; sin sincronizar dos bases |
| D12 | Plan B por texto completo en Postgres | Sitio caído si cae el homelab | El buscador sigue útil aunque el servicio de embeddings no responda |
| D13 | CLI de Supabase como devDependency npm (`npx supabase`); desde D15, en el repo `conetza-supabase` | Instalación global | Misma versión fijada en local y en CI; la config queda en `supabase/config.jsonc`, el formato que genera la CLI 3.x (antes `config.toml`) |
| D14 | Python fijado con `requires-python = "==3.12.*"` en `pipeline/pyproject.toml` | `.python-version` | Un solo lugar versionado para la versión de Python; uv la respeta al crear el entorno |
| D15 | Un repo por solución (`conetza-web`, `conetza-search`, `conetza-supabase`) + `Conetza` para specs y marca; localmente, los de código se clonan dentro de `conetza/` | Monorepo | Cada solución con su propio CI, historial y despliegue; las specs quedan en un solo lugar para las implementaciones futuras. `conetza-supabase` se clona en una carpeta `supabase/` porque la CLI busca `supabase/config.jsonc` subiendo desde el directorio actual (en CI: `actions/checkout` con `path: supabase`) |
| D16 | Lista de espera por Server Action y eventos por Route Handler de Next, con la service key | Funciones SQL llamadas desde el navegador con la anon key | La IP para los límites sale del hosting y nadie puede llamar a las funciones salteándolos; las reglas siguen en la base (`1-landing-demo`) |
| D17 | Web en Vercel desde la Fase 0 (entrega 1 de `1-landing-demo`), solo para la demo; puede pasar al servidor propio más adelante | Elegir el hosting en T-024 | La landing se publica antes del lanzamiento de la Fase 1 y el límite por IP necesita un header de IP confiable desde el principio. El header es configurable (`CLIENT_IP_HEADER`): `x-forwarded-for` en Vercel, `cf-connecting-ip` en el homelab con Cloudflare Tunnel |
| D18 | pnpm en `conetza-web`, con la versión fijada en `packageManager`; `conetza-supabase` sigue con npm | npm en los dos repos | Menos disco (paquetes compartidos entre proyectos) y más estricto: no deja usar paquetes sin declarar. `supabase` tiene una sola dependencia y no gana nada con el cambio |

## Variables de entorno

```
# web
NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY   # la anon key queda para la Fase 1; el servidor reusa la URL
EMBEDDINGS_SERVICE_URL, EMBEDDINGS_SERVICE_TOKEN
SUPABASE_SERVICE_ROLE_KEY, IP_HASH_SECRET                  # solo servidor (1-landing-demo)
DISCORD_INVITE_URL, CLIENT_IP_HEADER                       # solo servidor; opcionales (CLIENT_IP_HEADER: x-forwarded-for por defecto)
# pipeline
SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY
TWITCH_CLIENT_ID, TWITCH_CLIENT_SECRET
EMBEDDINGS_SERVICE_TOKEN, ALERT_EMAIL
```
Se documentan en `.env.example`; nunca se commitea `.env`.

## Áreas

Partes del proyecto que una feature puede tocar. Cada feature lista las suyas en `area:` y, con GitHub, lleva un label `area:<x>` por cada una. Cada tarea pertenece a **una sola** área.

| Área | Carpeta | Repo | Qué incluye |
|------|---------|------|-------------|
| `web` | `web/` | `Dieeid10/conetza-web` | Next.js: páginas públicas, `/api/search`, admin, UI de la Fase 2 |
| `search` | `pipeline/` | `Dieeid10/conetza-search` | Python: ingesta de Twitch, embeddings, retención 24 h, `POST /embed`, alertas |
| `db` | `supabase/` | `Dieeid10/conetza-supabase` | Migraciones, RLS, funciones RPC, seed y tests pgTAP |
| `ops` | — | — (issues en `Dieeid10/Conetza`) | Lo que no es código: dominio, redes, Discord, difusión, lanzamientos |

Los repos de código se clonan en su carpeta dentro de este repo, que las ignora en su `.gitignore` (ver D15).

## Seguimiento

Estado en GitHub: issue padre de cada feature en `Dieeid10/Conetza` y sub-issues de las tareas en el repo de su área.
<!-- Tablero: link al GitHub Project cuando se cree. -->
