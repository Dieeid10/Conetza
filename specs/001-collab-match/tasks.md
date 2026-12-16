# Tareas 001 — Conetza

> Tareas acotadas para ejecutar **una por vez** con el agente. **v0.3:** Fase 1 = buscador público; Fase 2 = lado creador.
> Cada tarea referencia el requisito del SRS (`RF-xx`), sus dependencias y el criterio de **terminado**.
> Regla: una tarea = un branch/PR. No empezar la siguiente si los tests de la anterior no pasan.

**Definición de "terminado"**
- Tests nuevos pasando y los existentes en verde.
- Cambios de esquema solo por migración nueva + tests pgTAP.
- `eslint`, `tsc`, `ruff` y `mypy` sin errores.
- Si cambia una decisión de `plan.md`: actualizada en §12.

---

## Fase 0 — Validación

- [x] **T-001 · Dominio, mail y redes** — conetza.ar y conetza.com.ar; Gmail interno; hola@conetza.ar con reenvío; @conetza en X, Instagram, TikTok y Twitch.
- [ ] **T-002 · Landing** — propuesta de valor, demo del buscador (capturas o video corto) y formulario de lista de espera.
- [ ] **T-003 · Discord "Buscá tu collab"** — canales por categoría.
- [ ] **T-004 · Difusión y medición (2 semanas)** — ✅ decisión registrada: ¿100 inscriptos? → Fase 1.

## Fase 1 — Buscador público

- [x] **T-010 · Repo, CI y CLAUDE.md** — estructura de `plan.md §2`; CI con lint, tipos, pgTAP, pytest y vitest.
  ✅ `supabase start`, `npm run dev` y `uv run pytest` funcionan en local.
- [ ] **T-011 · Esquema del índice** — migración con las tablas de `plan.md §3`, pgvector, índice HNSW; seed de `settings`.
  ✅ El rol anónimo no puede leer las tablas directamente (pgTAP).
- [ ] **T-012 · Cliente de Twitch** · RF-13, RF-17 — token de aplicación, paginación, rate limiter por headers, backoff ante 429.
  ✅ Tests con respuestas grabadas, incluido un 429.
- [ ] **T-013 · Ingesta de streams** · RF-13, RF-06 — corrida cada 2 min: streams en español → `live_streams` y `channels`; borra los que terminaron; guarda `is_mature`.
  ✅ Test: un stream que desaparece de la respuesta deja de figurar en vivo.
- [ ] **T-014 · Enriquecimiento** · RF-14 — usuarios en lotes de 100; seguidores con cola priorizada y máximo 1 vez cada 24 h por canal.
- [ ] **T-015 · Embeddings** · RF-15 — modelo multilingüe local, hash del texto, worker y `POST /embed`.
  ✅ Set de evaluación: 10 consultas reales con su resultado esperado entre los 3 primeros.
- [ ] **T-016 · Retención de 24 h** · RF-16, RN-01 — job horario.
  ✅ Test: canal no registrado sin ver en 25 h → borrado con su embedding; registrado → se mantiene.
- [ ] **T-017 · `search_streams`** · RF-01 a RF-07 — score con impulso inverso, filtros, exclusión de adulto y ocultos, umbral de similitud, alternativa offline.
  ✅ pgTAP: entre dos streams igual de relevantes gana el de menos viewers.
- [ ] **T-018 · UI del buscador** · RF-01 a RF-05 — inicio, resultados, filtros, tarjetas y atribución "Datos de Twitch".
- [ ] **T-019 · Nuevos streamers** · RF-09 a RF-11 — `new_streamers` con muestreo ponderado + página.
  ✅ Ningún canal supera los umbrales; el orden rota entre recargas.
- [ ] **T-020 · Páginas por categoría (SEO)** — `/categoria/[slug]` con SSR, metadatos y sitemap.
- [ ] **T-021 · Admin, lista de espera y métricas** · RF-12, RF-18 a RF-20 — corridas de ingesta, ajuste de umbrales, ocultar canales, "Reclamá tu canal", panel de métricas.
- [ ] **T-022 · Rate limit por IP** · RN-11 — 30 búsquedas por minuto.
- [ ] **T-023 · Alertas** · RNF-11 — email si fallan 3 corridas seguidas.
- [ ] **T-025 · Plan B: búsqueda por texto** · RNF-10 · dep: T-017, T-018 — `search_tsv` (spanish + unaccent) con índice GIN, `pg_trgm`, RPC `search_streams_text`, conmutación con timeout de 1,5 s y circuit breaker de 60 s en `/api/search`, aviso en la UI.
  ✅ Test: con el servicio de embeddings apagado, "carpinteria" (sin tilde y con error de tipeo "carpinteira") devuelve el stream de carpintería; la respuesta trae `mode: "text"`.
- [ ] **T-024 · Lanzamiento de la Fase 1** — pipeline en homelab o VPS, web en conetza.ar, política de privacidad y términos, revisión final del Developer Agreement de Twitch.

## Fase 2 — Red de creadores (no empezar hasta cumplir las metas de la Fase 1)

- [ ] **T-030 · Login y verificación** · RF-21 a RF-23 — Supabase Auth con Twitch y Google/YouTube; seguidores en el callback; estados verified, below_threshold y manual_review; el token no se guarda.
- [ ] **T-031 · Vincular plataformas y persistencia** · RF-24, RF-25, RF-08 — `is_registered = true`; insignia en el buscador.
- [ ] **T-032 · Perfil, onboarding y borrar cuenta** · RF-26 a RF-29.
- [ ] **T-033 · Bloqueos** · RF-39 — `is_blocked()` y `block_user()` antes de Descubrir.
- [ ] **T-034 · Descubrir** · RF-30 — `get_discover` con exclusiones y afinidad.
- [ ] **T-035 · Swipe y match atómico** · RF-32 a RF-34 — límite de 100 likes por día; nadie lee los likes recibidos.
- [ ] **T-036 · Búsqueda de collabs** · RF-31 — `search_creators` sobre perfiles registrados.
- [ ] **T-037 · Chat y rompehielos** · RF-35, RF-36 — Realtime, RLS, límite de 30 mensajes por minuto.
- [ ] **T-038 · Muro** · RF-37, RF-38 — Storage, posts, feed, límite de 10 posts por hora.
- [ ] **T-039 · Reportes y moderación** · RF-40, RF-41.
- [ ] **T-041 · Roles y portfolio** · RF-42, RF-43, RF-48 — catálogo de roles, portfolio (máx. 12), "Abierto a encargos", verificación manual de roles creativos.
- [ ] **T-042 · Búsqueda de servicios creativos** · RF-44 — filtro por rol y por "Abierto a encargos" sobre la búsqueda semántica.
- [ ] **T-043 · Comunidades** · RF-45, RF-46 — comunidades con muro propio, membresía, propuesta y aprobación; comunidades iniciales en el seed.
  ✅ pgTAP: alguien que no es miembro no puede publicar en el muro de una comunidad.
- [ ] **T-044 · Mi camino** · RF-47 — posts de hito y reacción "celebrar".
- [ ] **T-040 · E2E y lanzamiento de la Fase 2**.

## Backlog Fase 3
- Cuentas de viewer: seguir canales, favoritos, alertas de "salió en vivo"
- YouTube y Kick en el buscador, cuando sus APIs lo permitan
- Otros rubros y otras formas de verificación
- Monetización: perfil destacado, tienda de widgets, acceso para marcas
