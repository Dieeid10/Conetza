# Conetza

Conetza conecta personas con creadores de contenido. Tiene **dos lados con el mismo peso**:

- **Descubrir:** viewers que buscan qué ver o aprender encuentran a creadores que las plataformas no les muestran.
- **Conectar:** una red social de creadores para apoyarse mutuamente. Acá se hacen collabs, amistades y se comparte el camino (cómo crecer, qué equipo usar, cómo sobrellevar un mal día de stream). También es donde se encuentran artistas 2D/3D, riggers, animadores y creadores de widgets y alertas.

Los dos lados existen por lo mismo: **que ningún creador quede solo ni invisible.** Queremos unir comunidades que hoy están fragmentadas, empezando por la comunidad VTuber hispana. La marca se siente cálida, cercana y del lado de quien empieza; nunca fría, corporativa ni obsesionada con números grandes.

**Tagline:** Descubrí creadores. Conectá con creadores.
- Para viewers: *Descubrí a los creadores que nadie te muestra.*
- Para creadores: *Encontrá a tu gente: collabs, amistades y experiencia compartida.*

---

## 1. Voz y contenido

**Cómo hablamos:** español rioplatense con voseo, cercano y claro. Como un amigo que te recomienda un canal o te presenta a alguien, no como una plataforma que te vende algo.

| Contexto | Hacemos | Evitamos |
| --- | --- | --- |
| Buscador | "Descubrí streams de carpintería en vivo" | "Explore our curated live content" |
| Canal con pocos viewers | "Recién empieza su camino" / "Contenido de nicho" | "Canal chico", "pequeño" o "bajo rendimiento" |
| Sin resultados | "No encontramos nada en vivo ahora. Probá con…" | "0 resultados." |
| Match | "¡Se conectaron! A los dos les gusta el terror y streamean de noche." | "It's a match!" |
| Chat vacío | "¿No sabés cómo arrancar? Probá con: ¿Hace cuánto streameás?" | Una pantalla en blanco |
| Perfil | "Busca: collab, amistad, compartir experiencia" | "Objetivos de networking" |
| Invitación | "Reclamá tu canal" / "Sumate a la comunidad" | "Registrate para desbloquear funciones" |
| Comunidad | "VTubers hispanos · 1.240 miembros · Sumate" | "Grupo" o "foro" |
| Artista | "Abierto a encargos" | "Disponible para contratar" |
| Hito | "¡Primer stream! Celebremos a Luna" | "Luna alcanzó una métrica" |

- **Pocos viewers no es mal contenido.** Es contenido para un público más específico o un camino que recién empieza. Nunca decimos "chico", "pequeño" ni "bajo rendimiento"; decimos "de nicho" o "recién empieza su camino".
- **Celebramos el camino.** Cada hito cuenta: el primer stream, el primer modelo terminado, la primera collab. Los emblemas se ganan por acciones y constancia, nunca por cantidad de seguidores o viewers.
- **Conectar no es networking.** Hablamos de personas, amistad y experiencia compartida, no de "contactos" ni de "oportunidades".
- **Quitamos presión.** Los likes son privados y nadie se entera de un pass. El texto nunca apura ("¡Respondé ya!") ni culpa ("Te dejaron en visto").
- **Frases cortas.** Un botón tiene 1 a 3 palabras y un verbo en imperativo con voseo: "Buscar", "Conectar", "Ver canal", "Mandar mensaje".
- **Sin jerga de marketing.** Nada de "revolucionario", "el mejor", "potenciá tu marca".
- **Números con formato local:** 1.234 viewers, 2,5 mil seguidores.
- **Emojis:** no en la interfaz. En redes sociales, con moderación.

## 2. Logo

La "C" de Conetza es un arco cuyos extremos son dos personas (nodos coral y ámbar) unidas por un nodo central turquesa: **conectar**. Representa a los dos lados: un viewer con un creador, o dos creadores entre sí.

| Archivo | Uso |
| --- | --- |
| `docs/brand/conetza-mark.svg` | Símbolo en vector: web, favicon, documentos |
| `conetza-avatar.png`: archivo aparte (no está en el repo) | Foto de perfil en redes (1024 × 1024, sobre fondo `bg`) |
| `conetza-banner.png`: archivo aparte (no está en el repo) | Encabezado de X (1500 × 500) |

**Reglas del logo**
- El símbolo va siempre sobre `bg` oscuro (#0E0B22) o sobre `surface` claro con suficiente contraste. Nunca sobre fotos.
- Área libre alrededor: como mínimo, el diámetro del nodo central.
- Tamaño mínimo: 24 px de alto en pantalla.
- No cambiar sus colores, no rotarlo, no agregarle sombras ni contornos.
- Logotipo: la palabra **conetza** en minúscula, en Poppins Bold, en `ink`, a la derecha del símbolo.

## 3. Color

El tema **oscuro es el principal**: es el que se usa en redes, en la landing y por defecto en la web. El claro existe para quien lo prefiera.

Cada color de marca tiene un significado fijo en los dos lados del producto:

| Color | Significa | En Descubrir | En Conectar |
| --- | --- | --- | --- |
| `coral` | Acción y presencia | Botón principal, EN VIVO | Botón Conectar, enviar mensaje |
| `teal` | Conexión | Insignia Nuevo streamer | Match, chat activo, rompehielos, tipo de conexión |
| `amber` | Comunidad | Insignia de creador registrado, destacados | Intereses en común, insignia de miembro |

| Rol | Tokens | Cómo usarlo |
| --- | --- | --- |
| Fondos | `bg`, `surface`, `surface-raised` | Tres niveles de profundidad: página, tarjeta, hover o menú. Sin sombras: la profundidad se da con el nivel de color. |
| Texto | `ink`, `ink-muted` | `ink` para lo importante; `ink-muted` para metadatos (viewers, tiempo en vivo, zona horaria). |
| Texto de acento | `coral-text`, `amber-text`, `teal-text` | Para texto de color. En claro son versiones más oscuras, porque los colores de marca no llegan a 4.5:1 sobre blanco. |
| Sobre color | `on-coral` | Texto e íconos sobre cualquier relleno de marca. Nunca blanco sobre coral (no llega a 3:1). |
| Estados | `live`, `danger`, `focus` | `live` es un alias de `coral`. `danger` siempre va con texto o ícono, no solo con color. |
| Bordes | `border`, `border-strong` | `border` para divisores; `border-strong` para controles (inputs, botones secundarios). |

**Proporción:** 80% fondos y texto, 15% superficies, 5% color de marca. Reservá el coral para la acción principal de cada pantalla.

**Evitar:** degradados violeta-azul, cualquier violeta parecido al de Twitch (Conetza no es Twitch), corazones o rojo "de app de citas" en el lado Conectar (no es una app de citas), y más de dos colores de marca en un mismo componente.

## 4. Tipografía

- **Poppins** (`display`): títulos y logotipo. Geométrica y amigable; se usa en 600 y 700.
- **Inter** (`sans`): todo el resto de la interfaz, chat incluido. Muy legible en tamaños reducidos y con números tabulares para viewers y seguidores.
- Las dos son de Google Fonts: se cargan con `display=swap`, sin archivos propios.

| Estilo | Uso |
| --- | --- |
| `display` 48/52 | Título de la landing ("Descubrí creadores. Conectá con creadores.") |
| `h1` 36/44 | Título de página ("Nuevos streamers", "Descubrir creadores") |
| `h2` 28/36 | Secciones, "¡Se conectaron!" |
| `h3` 20/28 | Nombre del creador en su tarjeta de perfil |
| `body` 16/24 | Texto general, bio, mensajes del chat |
| `small` 14/20 | Metadatos: categoría, viewers, zona horaria, hora del mensaje |
| `label` 12/16, 600, mayúsculas | Etiquetas EN VIVO, NUEVO, chips de tipo de conexión |

## 5. Forma y espacio

- **Redondeado y amable:** `radius-lg` (20 px) en tarjetas, barra de búsqueda y burbujas de chat; `radius-md` (12 px) en botones y miniaturas; `radius-full` en avatares y puntos de estado. Nada con esquinas rectas.
- **Grilla de 4 px:** usar solo los pasos `space-1` a `space-10`.
- **Grilla de resultados:** 1 columna en móvil (gap `space-4`), 2 en tablet y 3 o 4 en escritorio (gap `space-6`). Descubrir creadores muestra una tarjeta de perfil a la vez, centrada, de 420 px de ancho como máximo.
- **Sin sombras:** la profundidad se marca con `surface` y `surface-raised`.

## 6. Componentes clave (para construir en la web)

### Lado Descubrir (viewers)
- **Barra de búsqueda:** grande, `surface`, `radius-lg`, borde `border-strong`, placeholder en `ink-muted` con un ejemplo real ("quiero aprender a dibujar en digital…"). Es el centro de la home.
- **Tarjeta de stream:** miniatura 16:9 con `radius-md`; arriba a la izquierda, etiqueta EN VIVO (`live` + `on-coral`, `label`); abajo, avatar `radius-full`, nombre del canal en `ink`, título del stream (máximo 2 líneas) y metadatos en `ink-muted` (`small`). Si es nuevo streamer, chip NUEVO en `teal` + `on-coral`.
- **Chips de filtro:** `surface-raised` inactivos; activos con relleno `teal` y texto `on-coral`.

### Lado Conectar (creadores)
- **Tarjeta de perfil de creador:** `surface`, `radius-lg`, padding `space-4`. Avatar grande `radius-full`; nombre en `h3`; plataformas con su número de seguidores en `ink-muted`; chips de categorías; bio de hasta 3 líneas; últimos 2 posts del muro. Una línea en `amber-text` con lo que tienen en común ("Los dos: terror · streamean de noche · Argentina").
- **Chips de tipo de conexión:** qué busca el creador: **Collab**, **Amistad** y **Compartir experiencia**. Relleno `surface-raised` y texto `teal-text`, `label`. Son tan importantes como las categorías: se muestran arriba en el perfil.
- **Botones Conectar / Pasar:** Conectar es el primario (`coral` + `on-coral`); Pasar es el secundario (borde `border-strong`, texto `ink`). Nunca corazones ni cruces rojas.
- **Momento de match:** pantalla completa sobre `bg`, los dos avatares unidos por una línea `teal` con un nodo al medio (el logo, hecho momento), "¡Se conectaron!" en `h2` y lo que tienen en común. Un solo botón: "Mandar mensaje".
- **Chat:** burbujas con `radius-lg`; propias en `surface-raised`, del otro en `surface`, las dos con texto `ink` (no usar color de marca de fondo en mensajes largos). Hora en `ink-muted` (`small`).
- **Rompehielos:** en un chat vacío, 2 o 3 chips con borde `teal` y texto `ink`. Al tocarlos, la frase se carga en el campo de texto para editarla.
- **Muro:** posts en tarjetas `surface` con avatar, nombre y texto `body`; imágenes con `radius-md`.
- **Post "Mi camino":** como un post, con una franja superior en `surface-raised`, el hito en `h3` con `amber-text` ("Primer stream") y un botón "Celebrar" con borde `teal`. Es el lugar más cálido de la app: se celebra, no se compara.
- **Chips de rol:** Streamer, VTuber, Artista 2D, Artista 3D, Rigger, Animador, Widgets y alertas, Editor, Músico. Relleno `surface-raised`, texto `ink`, `label`. "Abierto a encargos" va como chip `amber` + `on-coral`.
- **Portfolio:** grilla de 3 columnas de imágenes cuadradas con `radius-md` y gap `space-2`; al tocar, se abre en grande con su descripción.
- **Tarjeta de comunidad:** `surface`, `radius-lg`; nombre en `h3`, descripción en dos líneas, avatares superpuestos de algunos miembros y la cantidad de miembros en `ink-muted`; botón "Sumarme" (secundario).

### Comunes
- **Botón primario:** relleno `coral`, texto `on-coral`, `radius-md`, padding `space-3` × `space-4`. Uno solo por pantalla.
- **Botón secundario:** sin relleno, borde `border-strong`, texto `ink`.
- **Foco:** anillo `focus` de 2 px con 2 px de separación, en todo lo interactivo.

## 7. Iconografía e imágenes

- **Íconos:** de línea, con trazo de 2 px y puntas redondeadas (estilo Lucide), en `ink` o `ink-muted`. A 20 px en la interfaz y 16 px en metadatos. Para "conectar", usar dos nodos unidos, no un corazón.
- **Imágenes:** las protagonistas son las miniaturas y avatares reales de los creadores (desde el CDN de Twitch o subidos por ellos). No usar fotos de stock ni ilustraciones genéricas.
  - **Excepción:** los datos de ejemplo de la demo pueden usar fotos con licencia libre, con su crédito y sin caras reconocibles, porque todavía no hay creadores reales.
- **Atribución:** "Datos de Twitch" visible en cada página que muestra datos de Twitch.

## 8. Accesibilidad y bienestar

- Todo texto llega a 4.5:1 sobre su fondo en los dos temas; bordes de controles, íconos y foco llegan a 3:1. Ya está verificado en los tokens.
- Nunca transmitir información solo con color: EN VIVO lleva texto, los errores llevan ícono y texto.
- Respetar `prefers-reduced-motion`: el momento de match tiene una versión sin animación.
- Bloquear y reportar siempre están a un toque en el perfil y en el chat, con `danger` y texto claro.
