---
feature: ID-conetza-mvp
status: approved
created: 2026-12-11
---

# Conetza MVP — Design

> Cómo se implementa `requirements.md`. Arquitectura, modelo de datos, seguridad, testing y decisiones (ADR) están en `specs/PROJECT.md`: cada decisión tiene su porqué para que el agente no la "mejore" sin consultar. Si cambiás una decisión, registrala en la sección "Decisiones (ADR)" de `PROJECT.md`.
> Origen: `plan.md` v0.3 (2026-12-11).

## Pipeline de ingesta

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

## Búsqueda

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

### Plan B: búsqueda por texto cuando el servicio de embeddings no responde

El índice vive en Supabase, pero el vector de la **consulta** se genera en el homelab. Si el homelab se cae, la búsqueda semántica no puede funcionar; para que el sitio no quede roto:

- **Índices de texto en Supabase:** columna generada `search_tsv tsvector` sobre título + categoría + tags + bio (configuración `spanish`, con `unaccent`) con índice GIN, más `pg_trgm` para tolerar errores de tipeo.
- **RPC `search_streams_text(query, filtros)`:** mismos filtros, exclusiones e impulso a canales de nicho que `search_streams`, pero con `ts_rank` + similitud trigram en lugar de similitud coseno.
- **Conmutación en `/api/search`:** si `POST /embed` no responde en 1,5 s o devuelve error → usa `search_streams_text` y responde con `mode: "text"`. Un circuit breaker evita reintentar el servicio caído en cada búsqueda durante 60 s.
- **UI:** con `mode: "text"`, un aviso discreto: "Búsqueda inteligente no disponible por un momento; mostrando resultados por palabras clave".
- **Ingesta caída:** el buscador sigue sirviendo el último estado y muestra la hora de la última actualización (RNF-10).
- Nuevos streamers y páginas por categoría no dependen de embeddings, así que siguen funcionando igual.

## Fase 2 — Lado creador

Se mantiene el diseño anterior:
- **Auth:** Supabase con Twitch y Google/YouTube; callback en Next que lee los seguidores con el `provider_token`, evalúa la verificación (mínimo en `settings`) y descarta el token.
- **Persistencia:** al registrarse, `channels.is_registered = true` y el canal deja de estar sujeto al borrado de 24 h.
- **RLS:** los likes solo los ve quien los dio; mensajes solo entre miembros de un match activo; bloqueos bidireccionales. Lógica crítica en funciones `SECURITY DEFINER`: `swipe`, `get_discover`, `search_creators`, `block_user`, `end_match`, `delete_my_account`.
- **Tiempo real:** Supabase Realtime para chat y matches. **Storage:** bucket de imágenes por usuario.
- **Qué busca cada creador:** catálogo `connection_types` (collab, amistad, compartir_experiencia) con tabla `user_connection_types`; Descubrir suma afinidad cuando coinciden y la búsqueda permite filtrar por ellos.
- **Búsqueda de creadores:** reutiliza el modelo de embeddings sobre perfiles registrados (bio + roles + descripciones del portfolio).
- **Roles creativos:** catálogo `roles` (streamer, vtuber, artista_2d, artista_3d, rigger, animador, widgets_alertas, editor, musico) + `user_roles`; `profiles.open_for_commissions`; `portfolio_items (id, user_id, storage_path | url, description, position)`, máximo 12. Roles con canal: verificación por seguidores; roles creativos: estado `manual_review` hasta que el admin aprueba.
- **Comunidades:** `communities (id, slug, name, description, status pending|active)`, `community_members (community_id, user_id, joined_at)`; `posts.community_id` opcional. RLS: solo los miembros publican en el muro de una comunidad; cualquier creador verificado puede leerlo.
- **Mi camino:** `posts.kind` (post | milestone) + `milestone_type`; tabla `post_reactions (post_id, user_id, kind)` con una reacción "celebrar". Metas y emblemas: se otorgan por acciones y constancia, nunca por seguidores o viewers; su modelo de datos se diseña al arrancar la Fase 2.

