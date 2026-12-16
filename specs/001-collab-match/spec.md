# Spec 001 — Conetza

> **Estado:** borrador v0.3 · **Autor:** Diego Bassi · **Actualizado:** 2026-12-11
> Define **qué** se construye y **por qué**. El **cómo** está en `plan.md`, el orden en `tasks.md` y el detalle formal (RF/RN/RNF) en el SRS.
> Regla para el agente: si una tarea contradice este spec, el spec manda. Si el spec es ambiguo, preguntar antes de implementar.
> **Cambio v0.3:** el MVP pasa a ser el **buscador público con IA** (Fase 1). El lado de collabs entre creadores pasa a la Fase 2.

---

## 1. Visión

**Conetza conecta personas con creadores de contenido:** viewers que buscan qué ver o aprender, y creadores que buscan a otros creadores para hacer collabs, amistades o compartir experiencias. Del lado creador, Conetza es una **red social de creadores**: un lugar para apoyarse mutuamente, hacerse amigos, compartir el camino y unir comunidades hoy fragmentadas, como la comunidad VTuber hispana. También es donde se encuentran artistas 2D/3D, riggers, animadores y creadores de widgets y alertas. Los dos lados tienen el mismo peso; la Fase 1 empieza por el buscador solo porque funciona sin usuarios registrados.

## 2. Problema

- **Invisibilidad:** las plataformas de streaming ordenan los canales por cantidad de viewers. Los creadores de nicho o que recién empiezan quedan enterrados aunque su contenido sea bueno, y los viewers nunca los encuentran. Pocos viewers no significan mal contenido: significan contenido para un público más específico.
- **Comunidades fragmentadas:** la comunidad VTuber hispana está dispersa en servidores de Discord, hilos de X y grupos sin conexión entre sí. Encontrar un artista, un rigger o alguien que haga alertas depende del boca a boca.
- **Búsqueda pobre:** no se puede buscar por intención ("quiero aprender carpintería"), solo por nombre de canal o categoría.
- **Soledad del creador:** muchos creadores son introvertidos y no tienen dónde encontrar a otros creadores con interés mutuo, ya sea para hacer collabs, hacerse amigos o compartir experiencias (cómo crecer, qué equipo usar, cómo sobrellevar un mal día de stream).

## 3. Solución en dos productos que se alimentan entre sí

| | Fase 1 — Buscador público (MVP) | Fase 2 — Red de creadores |
|---|---|---|
| Para quién | Viewers (sin cuenta) | Creadores verificados |
| Qué hace | Encuentra streams en vivo por descripción, sin sesgo por popularidad, y muestra nuevos streamers | Perfiles con roles, comunidades, muro para compartir el camino, Descubrir y match, chat con rompehielos, búsqueda de creadores y servicios creativos |
| De dónde salen los datos | API de Twitch (funciona con cero usuarios) | Usuarios registrados |

El buscador resuelve el arranque en frío (sirve desde el día uno) y lleva creadores hacia el lado de collabs con "Reclamá tu canal".

## 4. Objetivos del proyecto

1. **Negocio:** validar un producto que se sostenga solo, sin deudas.
2. **Portfolio:** un pipeline de datos real (ingesta, normalización, embeddings, búsqueda semántica) más una app desplegada con usuarios.

## 5. Usuarios y nicho

**Nicho de lanzamiento:** streams de Twitch en español, con foco en streamers que recién empiezan o hacen contenido de nicho, y en la comunidad VTuber hispana.

| Persona | Qué busca |
|---|---|
| **Viewer curioso** | Algo para ver o aprender ahora ("tutorial de dibujo digital", "alguien jugando terror que charle tranqui") |
| **Viewer que apoya a quien empieza** | Descubrir streamers que recién empiezan su camino |
| **Streamer que recién empieza o de nicho** | Que lo encuentren; conocer a otros creadores para collabs, amistad o compartir experiencia |
| **VTuber** | Una comunidad hispana unida: amigos, collabs y gente que entiende su camino |
| **Artista o creador de servicios** (2D/3D, rigger, animador, widgets y alertas, editor) | Mostrar su portfolio y que lo encuentren los creadores que necesitan su trabajo |

## 6. Fases

| Fase | Incluye | Umbral para avanzar |
|---|---|---|
| **0 — Validación (2 semanas)** | Landing con demo del buscador, lista de espera de creadores, Discord "Buscá tu collab", difusión en X | 100 inscriptos |
| **1 — Buscador público (MVP)** | Búsqueda semántica de streams en vivo de Twitch en español, filtros, sección Nuevos streamers, páginas por categoría (SEO), Reclamá tu canal, métricas | Metas de §9 |
| **2 — Red de creadores** | Login Twitch/YouTube con mínimo de seguidores, perfil con roles y portfolio, comunidades, muro y "Mi camino", Descubrir, match, chat, búsqueda de creadores y servicios creativos, moderación | — |
| **3 — Expansión** | Cuentas de viewer (seguir, alertas), YouTube y Kick en vivo, otros rubros, monetización | — |

## 7. Historias de usuario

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

**US-08 · Administración del índice**
Como administrador quiero ver el estado de la ingesta, ajustar los umbrales, ocultar canales reportados y ver las métricas.

### Fase 2 — Red de creadores

**US-09** Login con Twitch o YouTube y verificación de seguidores (mínimo 50, configurable; revisión manual si YouTube oculta el conteo).
**US-10** Vincular varias plataformas; al registrarse, los datos del canal se guardan de forma persistente.
**US-11** Onboarding (bio, 1 a 5 categorías, idiomas, zona horaria, **qué busca: Collab, Amistad o Compartir experiencia** (uno o más), 18+), editar perfil y borrar cuenta.
**US-12** Descubrir creadores afines de a uno; like/pass privados; match mutuo con notificación; deshacer match.
**US-13** Buscar creadores describiendo lo que necesito ("alguien que también haga vtubing y quiera charlar de cómo crecer") y filtrar por qué busca cada uno: collab, amistad o compartir experiencia.
**US-14** Chat 1 a 1 en tiempo real con rompehielos.
**US-15** Muro con posts (texto e imágenes), pestañas Todos y Mis matches.
**US-16** Bloquear, reportar y moderación por el administrador.
**US-17** Los creadores registrados aparecen en el buscador con una insignia y mejor posición.
**US-18 · Roles y portfolio** Como artista (2D, 3D, rigger, animador, creador de widgets y alertas, editor) quiero un perfil con mi rol, mi portfolio y el estado "Abierto a encargos", para que me encuentren los creadores que necesitan mi trabajo.
**US-19 · Buscar servicios creativos** Como creador quiero describir lo que necesito ("rigger para modelo 2D estilo anime") y encontrar artistas que estén abiertos a encargos.
**US-20 · Comunidades** Como VTuber hispana quiero unirme a comunidades temáticas (VTubers hispanos, Artistas 2D, Streamers de terror) con su propio muro, para encontrar a mi gente en un solo lugar.
**US-21 · Mi camino** Como creador quiero compartir hitos (primer stream, primer modelo terminado, 100 seguidores) y que los demás los celebren, para sentir que no recorro el camino solo.

## 8. Reglas clave (detalle en el SRS)

- **Regla de 24 horas de Twitch:** los datos de canales no registrados (y sus embeddings) se guardan solo como caché de hasta 24 h, sin compartirlos con terceros. Los canales registrados que autorizaron se guardan de forma persistente.
- **Lenguaje:** nunca "chico", "pequeño" ni "bajo rendimiento". Se dice "de nicho" o "recién empieza su camino".
- El mínimo de seguidores aplica solo a los roles con canal (streamer, VTuber); los roles creativos se verifican con portfolio y revisión manual; el buscador y Nuevos streamers incluyen canales de cualquier tamaño.
- Contenido adulto oculto por defecto en lo público.
- Límite de 30 búsquedas por minuto por IP.

## 9. Métricas de éxito (3 meses después de lanzar la Fase 1)

| Métrica | Meta |
|---|---|
| Visitantes únicos por semana | 1.000 |
| Búsquedas que terminan en clic a un canal | 30% |
| **Clics que van a canales con menos de 50 viewers** (la métrica clave: mide si de verdad damos visibilidad) | 60% |
| Creadores en "Reclamá tu canal" | 200 |
| Costo de infraestructura | ≤ USD 30/mes |

## 10. Monetización prevista (no en el MVP)

Perfil destacado para creadores registrados, tienda de widgets para streamers, acceso para marcas que buscan creadores de nicho; comisión opcional por encargos a artistas (a evaluar).

## 11. Preguntas abiertas

1. ~~Nombre~~ → **Conetza** (conetza.ar y conetza.com.ar disponibles).
2. Confirmar los criterios de nuevo streamer (10 viewers / 500 seguidores / 12 meses).
3. Confirmar 18+ y mínimo de 50 seguidores para el lado creador.
4. Confirmar la lectura de la regla de 24 h de Twitch antes del lanzamiento.
5. ¿Solo LATAM o todo el mundo hispanohablante?
6. ¿Categorías propias o las de Twitch?
7. ¿Cómo se verifica a un artista sin canal de streaming? (Propuesta: enlaces a su portfolio + revisión manual.)
8. ¿Qué comunidades iniciales se crean? (Propuesta: VTubers hispanos, Streamers de nicho, Artistas 2D, Artistas 3D y riggers, Widgets y alertas.)
