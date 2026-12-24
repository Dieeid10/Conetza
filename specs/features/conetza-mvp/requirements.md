---
feature: ID-conetza-mvp
status: approved
created: 2026-12-11
issue:
area: [ops, web, search, db]
---

# Conetza MVP — Requirements

> Qué se construye y por qué en el MVP de Conetza (Fase 0 a 2). El contexto del producto (visión, problema, usuarios, fases, reglas) está en `specs/PROJECT.md`. El cómo, en `design.md`; el orden, en `tasks.md`.
> Origen: `spec.md` v0.3 (2026-12-11). Los criterios de aceptación formales (RF/RN/RNF) están en el SRS.

## Historias de usuario

### Fase 1 — Buscador público

**US-01 · Buscar por intención**
Como viewer quiero escribir lo que quiero ver o aprender y recibir streams en vivo relevantes, sin crear una cuenta.
- "Quiero aprender a hacer una mesa de madera" → streams de carpintería o manualidades, si hay alguno en vivo.
- Si no hay nada en vivo, sugerencias relacionadas o canales offline relevantes.

**US-02 · Resultados sin sesgo de popularidad**
Como viewer quiero que los resultados no estén dominados por los canales grandes.
- Orden: relevancia + impulso a canales de nicho y que recién empiezan. Nunca por viewers de mayor a menor.

**US-03 · Filtrar**
Como viewer quiero filtrar por "en vivo ahora" (activado por defecto), categoría, rango de viewers y rango de seguidores.

**US-04 · Ver el detalle y entrar al canal**
- Miniatura, canal, título, categoría, tags, viewers, tiempo en vivo y seguidores. Clic → canal en Twitch.
- El contenido adulto se oculta por defecto.

**US-05 · Nuevos streamers**
Como viewer que quiere apoyar a los que empiezan, quiero una sección con streams en vivo de canales que recién empiezan su camino.
- Criterios configurables: 10 viewers o menos, 500 seguidores o menos, cuenta de 12 meses o menos.
- Orden aleatorio ponderado para que todos reciban exposición. Filtrable por categoría y combinable con búsqueda.

**US-06 · Páginas por categoría**
Como viewer que llega desde Google quiero páginas como "streams de carpintería en español en vivo".

**US-07 · Reclamá tu canal**
Como streamer que se encontró en Conetza quiero dejar mi email para enterarme cuando abra el lado creador.
- Usa la misma lista que la lista de espera de la Fase 0 (`1-landing-demo`), con el motivo "reclamar canal".

**US-08 · Administración del índice**
Como administrador quiero ver el estado de la ingesta, ajustar los umbrales, ocultar canales reportados y ver las métricas.

### Fase 2 — Red de creadores

**US-09** Login con Twitch o YouTube y verificación de seguidores (mínimo 50, configurable; revisión manual si YouTube oculta el conteo).
**US-10** Vincular varias plataformas; al registrarse, los datos del canal se guardan de forma persistente.
**US-11** Onboarding (bio, 1 a 5 categorías, idiomas, zona horaria, horario de stream (mañana, tarde, noche o madrugada, guardado con la zona horaria real), **qué busca: Collab, Amistad o Compartir experiencia** (uno o más), formatos de collab (jugar juntos, charla/podcast, evento/maratón, crear contenido juntos), 18+), editar perfil y borrar cuenta.
**US-12** Descubrir creadores afines de a uno; like/pass privados; match mutuo con notificación; deshacer match.
**US-13** Buscar creadores describiendo lo que necesito ("alguien que también haga vtubing y quiera charlar de cómo crecer") y filtrar por qué busca cada uno: collab, amistad o compartir experiencia.
**US-14** Chat 1 a 1 en tiempo real con rompehielos.
**US-15** Muro con posts (texto e imágenes), pestañas Todos y Mis matches.
**US-16** Bloquear, reportar y moderación por el administrador.
**US-17** Los creadores registrados aparecen en el buscador con una insignia y mejor posición.
**US-18 · Roles y portfolio** Como artista (2D, 3D, rigger, animador, creador de widgets y alertas, editor) quiero un perfil con mi rol, mi portfolio y el estado "Abierto a encargos", para que me encuentren los creadores que necesitan mi trabajo.
**US-19 · Buscar servicios creativos** Como creador quiero describir lo que necesito ("rigger para modelo 2D estilo anime") y encontrar artistas que estén abiertos a encargos.
**US-20 · Comunidades** Como VTuber hispana quiero unirme a comunidades temáticas (VTubers hispanos, Artistas 2D, Streamers de terror) con su propio muro, para encontrar a mi gente en un solo lugar.
**US-21 · Mi camino** Como creador quiero compartir hitos (primer stream, primer modelo terminado, primera collab) y que los demás los celebren, y ver mis metas y emblemas, para sentir que no recorro el camino solo.
- Los emblemas y metas se ganan por acciones y constancia (por ejemplo: primera collab, 10 streams, ayudar a otro creador), nunca por cantidad de seguidores o viewers.

## Métricas de éxito (3 meses después de lanzar la Fase 1)

| Métrica | Meta |
|---|---|
| Visitantes únicos por semana | 1.000 |
| Búsquedas que terminan en clic a un canal | 30% |
| **Clics que van a canales con menos de 50 viewers** (la métrica clave: mide si de verdad damos visibilidad) | 60% |
| Creadores en "Reclamá tu canal" | 200 |
| Costo de infraestructura | ≤ USD 30/mes |

## Preguntas abiertas

1. ~~Nombre~~ → **Conetza** (conetza.ar y conetza.com.ar disponibles).
2. Confirmar los criterios de nuevo streamer (10 viewers / 500 seguidores / 12 meses).
3. ~~18+~~ → confirmado para todo el producto (regla clave de `PROJECT.md`). Falta confirmar el mínimo de 50 seguidores para el lado creador.
4. Confirmar la lectura de la regla de 24 h de Twitch antes del lanzamiento.
5. ¿Solo LATAM o todo el mundo hispanohablante?
6. ¿Categorías propias o las de Twitch?
7. ¿Cómo se verifica a un artista sin canal de streaming? (Propuesta: enlaces a su portfolio + revisión manual.)
8. ¿Qué comunidades iniciales se crean? (Propuesta: VTubers hispanos, Streamers de nicho, Artistas 2D, Artistas 3D y riggers, Widgets y alertas.)

