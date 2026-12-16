# Plan técnico 001 — Conetza

> Define **cómo** se implementa `spec.md`. Cada decisión tiene su porqué para que el agente no la "mejore" sin consultar. Si cambiás una decisión, registrala en §12.
> **v0.3 (2026-12-11):** la Fase 1 es el buscador público. Se suma el pipeline de ingesta de Twitch y la regla de caché de 24 h. La Fase 2 (lado creador) mantiene el diseño Supabase + Next.js.

---

## 1. Arquitectura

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

## 2. Estructura de los repos

Cuatro repos de GitHub (ver D15). Localmente, los de código se clonan dentro de `conetza/`:

```
conetza/                           # Dieeid10/Conetza: specs y marca
├── CLAUDE.md
├── docs/brand/                    # guía de estilo
├── specs/001-collab-match/        # spec · plan · tasks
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

## 3. Modelo de datos — Fase 1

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
waitlist (id, email, twitch_login, created_at)
events (id, name, props jsonb, created_at)  -- anónimos (sin IP ni identificadores)
```

Índices: HNSW sobre `channels.embedding` (`vector_cosine_ops`), `live_streams(channel_id)`, `live_streams(game_id)`, `channels(last_seen_at)`.

**Fase 2:** se suman `profiles`, `linked_accounts`, `categories`, `swipes`, `matches`, `messages`, `posts`, `blocks` y `reports`, con el diseño de RLS de §9.

## 4. Pipeline de ingesta

**Corrida cada 2 minutos:**
```
1. GET /helix/streams?language=es&first=100   (paginado hasta el final)
   → upsert live_streams de esta corrida; borrar los que ya no están (terminaron)
   → upsert channels.last_seen_at
2. Canales nuevos o sin datos en el caché:
   GET /helix/users?id=…  (lotes de 100) → description, avatar, created_at
3. Seguidores: GET /helix/channels/followers?broadcaster_id=… (solo `total`, token de aplicación)
   → 1 llamada por canal, como máximo 1 vez cada 24 h por canal
   → cola priorizada: primero los canales que recién empiezan (los de Nuevos streamers)
4. Marcar para reembedding los canales cuyo texto cambió (hash de título+categoría+tags+bio)
5. Registrar la corrida en ingestion_runs
```

**Presupuesto de API:** el token de aplicación tiene un balde de 800 puntos por minuto (1 punto por llamada por defecto). Con unos pocos miles de streams en español: ~50 páginas de streams + ~50 lotes de usuarios por corrida, y los seguidores repartidos en el tiempo. Un rate limiter (token bucket) lee los headers `Ratelimit-Remaining` y `Ratelimit-Reset`, y ante un 429 espera con backoff exponencial.

**Worker de embeddings:** toma los canales marcados, arma el texto `"{título} | {categoría} | {tags} | {bio}"`, genera el vector con `paraphrase-multilingual-MiniLM-L12-v2` (384 dimensiones, CPU) y lo guarda.

**Retención (RN-01):** un job horario borra los canales con `is_registered = false` y `last_seen_at` de hace más de 24 h, junto con sus streams y embeddings. Un canal que sigue transmitiendo se refresca en cada corrida, así que su caché nunca pasa de 24 h. Los canales registrados (Fase 2) no se borran.

## 5. Búsqueda

**Consulta:** `/api/search` (Next, server) → rate limit por IP → `POST /embed` del pipeline → `rpc('search_streams', {embedding, filtros})`.

**Score (RN-02):**
```
score = similitud_coseno(consulta, canal)
      + 0.15 × (1 − min(viewers, 500) / 500)     ← impulso inverso al tamaño
      + 0.05 × is_registered                      ← impulso por creador registrado (Fase 2)
filtros: en vivo (default), game_id, rango de viewers, rango de seguidores
excluir: is_mature (salvo que se active), hidden_at no nulo
umbral mínimo de similitud para no devolver ruido
```
Los pesos van en `settings` para ajustarlos con datos reales.

**Sin resultados en vivo:** búsqueda sobre canales offline del caché (vistos en las últimas 24 h) + sugerencias de categorías cercanas.

**Nuevos streamers:** `rpc('new_streamers', {categoria?, embedding?})` filtra por los umbrales de `settings` y ordena con `random() ^ (1 / peso)` (muestreo ponderado) para rotar la exposición.

**SEO:** páginas `/categoria/[slug]` renderizadas en el servidor y revalidadas cada 2 minutos.

### 5.1 Plan B: búsqueda por texto cuando el servicio de embeddings no responde

El índice vive en Supabase, pero el vector de la **consulta** se genera en el homelab. Si el homelab se cae, la búsqueda semántica no puede funcionar; para que el sitio no quede roto:

- **Índices de texto en Supabase:** columna generada `search_tsv tsvector` sobre título + categoría + tags + bio (configuración `spanish`, con `unaccent`) con índice GIN, más `pg_trgm` para tolerar errores de tipeo.
- **RPC `search_streams_text(query, filtros)`:** mismos filtros, exclusiones e impulso a canales de nicho que `search_streams`, pero con `ts_rank` + similitud trigram en lugar de similitud coseno.
- **Conmutación en `/api/search`:** si `POST /embed` no responde en 1,5 s o devuelve error → usa `search_streams_text` y responde con `mode: "text"`. Un circuit breaker evita reintentar el servicio caído en cada búsqueda durante 60 s.
- **UI:** con `mode: "text"`, un aviso discreto: "Búsqueda inteligente no disponible por un momento; mostrando resultados por palabras clave".
- **Ingesta caída:** el buscador sigue sirviendo el último estado y muestra la hora de la última actualización (RNF-10).
- Nuevos streamers y páginas por categoría no dependen de embeddings, así que siguen funcionando igual.

## 6. Cumplimiento con Twitch

- Caché de 24 h para canales no registrados (§4); ningún dato se vende ni se comparte con terceros.
- Atribución "Datos de Twitch" según las guías de marca; cada resultado enlaza al canal original.
- Las miniaturas se cargan desde el CDN de Twitch, no se copian.
- Antes del lanzamiento, revisar el Developer Agreement vigente y, si queda alguna duda, consultar a Twitch.

## 7. Seguridad de la Fase 1

- La service key de Supabase y las credenciales de Twitch viven solo en el pipeline y en el servidor de Next.
- Las tablas de la Fase 1 son de solo lectura para el rol anónimo, y únicamente a través de las funciones RPC.
- Rate limit de 30 búsquedas por minuto por IP (tabla de contadores en Postgres o middleware), para cuidar el servicio de embeddings.
- Los eventos son anónimos: sin IP ni identificadores persistentes.

## 8. Testing

| Nivel | Herramienta | Qué cubre |
|---|---|---|
| Pipeline | pytest + respuestas grabadas de Twitch | paginación, rate limiter y 429, normalización, hash de reembedding, borrado de 24 h |
| Base | pgTAP | `search_streams` (filtros, exclusión de adulto y ocultos, impulso a canales de nicho), `new_streamers`, permisos del rol anónimo |
| Embeddings | pytest | dimensión, relevancia básica con un set de prueba ("carpintería" → stream de carpintería primero) |
| Web | Vitest + Playwright | búsqueda, filtros, Nuevos streamers, Reclamá tu canal |

Nunca llamar a Twitch en CI.

## 9. Fase 2 — Lado creador (resumen)

Se mantiene el diseño anterior:
- **Auth:** Supabase con Twitch y Google/YouTube; callback en Next que lee los seguidores con el `provider_token`, evalúa la verificación (mínimo en `settings`) y descarta el token.
- **Persistencia:** al registrarse, `channels.is_registered = true` y el canal deja de estar sujeto al borrado de 24 h.
- **RLS:** los likes solo los ve quien los dio; mensajes solo entre miembros de un match activo; bloqueos bidireccionales. Lógica crítica en funciones `SECURITY DEFINER`: `swipe`, `get_discover`, `search_creators`, `block_user`, `end_match`, `delete_my_account`.
- **Tiempo real:** Supabase Realtime para chat y matches. **Storage:** bucket de imágenes por usuario.
- **Qué busca cada creador:** catálogo `connection_types` (collab, amistad, compartir_experiencia) con tabla `user_connection_types`; Descubrir suma afinidad cuando coinciden y la búsqueda permite filtrar por ellos.
- **Búsqueda de creadores:** reutiliza el modelo de embeddings sobre perfiles registrados (bio + roles + descripciones del portfolio).
- **Roles creativos:** catálogo `roles` (streamer, vtuber, artista_2d, artista_3d, rigger, animador, widgets_alertas, editor, musico) + `user_roles`; `profiles.open_for_commissions`; `portfolio_items (id, user_id, storage_path | url, description, position)`, máximo 12. Roles con canal: verificación por seguidores; roles creativos: estado `manual_review` hasta que el admin aprueba.
- **Comunidades:** `communities (id, slug, name, description, status pending|active)`, `community_members (community_id, user_id, joined_at)`; `posts.community_id` opcional. RLS: solo los miembros publican en el muro de una comunidad; cualquier creador verificado puede leerlo.
- **Mi camino:** `posts.kind` (post | milestone) + `milestone_type`; tabla `post_reactions (post_id, user_id, kind)` con una reacción "celebrar".

## 10. Riesgos

| Riesgo | Mitigación |
|---|---|
| Interpretación de la regla de 24 h | Diseño conservador (TTL estricto); consultar a Twitch antes de lanzar |
| Bios vacías o títulos pobres → búsqueda mala | Combinar título, categoría, tags y bio; set de evaluación con consultas reales |
| Cambios o caídas de la API de Twitch | Servir el último estado con la hora de actualización; alertas por corridas fallidas |
| Contenido inapropiado en resultados | Ocultar `is_mature`; reportes; ocultar canales desde el admin |
| El homelab se cae | Búsqueda por texto en Supabase como plan B (§5.1); el buscador sigue con los últimos datos; migrar el pipeline a un VPS de USD 5 si pasa seguido |
| Abuso del buscador | Rate limit por IP |
| Dispersión (dos productos) | No empezar la Fase 2 hasta cumplir las metas de la Fase 1 |

## 11. Costos

| Etapa | Supabase | Front | Pipeline | Total aprox. |
|---|---|---|---|---|
| Desarrollo y Fase 0 | Free | Plan gratuito | Homelab | USD 0 + dominio |
| Fase 1 lanzada | Free mientras haya tráfico diario; Pro (USD 25) si crece | Plan gratuito (revisar términos si hay ingresos) | Homelab o VPS USD 5 | USD 0–30/mes |

## 12. Decisiones (ADR)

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

## 13. Variables de entorno

```
# web
NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY
EMBEDDINGS_SERVICE_URL, EMBEDDINGS_SERVICE_TOKEN
# pipeline
SUPABASE_URL, SUPABASE_SERVICE_ROLE_KEY
TWITCH_CLIENT_ID, TWITCH_CLIENT_SECRET
EMBEDDINGS_SERVICE_TOKEN, ALERT_EMAIL
```
Se documentan en `.env.example`; nunca se commitea `.env`.
