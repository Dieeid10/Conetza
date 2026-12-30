---
feature: 1-landing-demo
status: approved
created: 2026-12-23
issue: 1
area: [web, db]
---

# 1 — Landing con demo interactiva del buscador y del área de creadores

> Feature de la Fase 0 (Validación). Reemplaza y amplía T-002 de `conetza-mvp`, que pedía "capturas o video corto".
> Contexto del producto (visión, usuarios, fases, reglas): `specs/PROJECT.md`. Los requisitos reales del buscador y de la red
> de creadores siguen en `conetza-mvp/requirements.md`; esta feature solo los **muestra** con datos ficticios.

## Contexto y problema

La Fase 0 tiene que conseguir 100 inscriptos en la lista de espera en 2 semanas, pero el buscador real (Fase 1) y la red de
creadores (Fase 2) todavía no existen. Una captura o un video no alcanzan para que un viewer o un creador entienda la
propuesta: "buscar por intención sin sesgo de popularidad" y "una red social de creadores" se entienden mejor usándolas.
Quien llega desde X, Instagram o TikTok entra casi siempre desde el celular.

## Objetivos

- Explicar la propuesta de valor de Conetza en el primer pantallazo y llevar a la lista de espera y al Discord de Conetza.
- Dejar probar el buscador y el área de creadores sin cuenta, con datos ficticios claramente marcados como tales.
- Guardar las inscripciones a la lista de espera de forma segura, con consentimiento informado y solo de mayores de 18.
- Medir de forma anónima cómo se usa la landing y de qué red llega la gente, para la decisión de T-004 (¿100 inscriptos? → Fase 1).

## No-objetivos

- Búsqueda real, datos reales de Twitch o embeddings (Fase 1).
- Login, cuentas, verificación de seguidores o cualquier dato de usuario persistente fuera de la lista de espera (Fase 2).
- Que las acciones de la demo (conectar, pasar, reaccionar, publicar, unirse) se guarden: se conservan al navegar y se pierden al recargar (AC-9.5).
- Secciones completas del área de creadores más allá de las seis de US-10 a US-15; el resto aparece como "Próximamente" (US-16). Guardados y Notificaciones quedan fuera del menú.
- Panel para administrar la lista de espera (alcanza con consultarla en la base; el panel es de T-021). Las bajas pedidas por mail se procesan a mano.
- Política de privacidad completa y términos del lanzamiento (siguen en T-024); acá va solo una versión breve de Fase 0.

## User stories

### Landing

#### US-1 — Entender Conetza y elegir qué hacer

Como visitante quiero entender en segundos qué es Conetza y qué puedo hacer para decidir si me anoto, me sumo al Discord o pruebo la demo.

**Criterios de aceptación**

- **AC-1.1** CUANDO un visitante abre la landing, el sistema DEBE mostrar en el hero, sin hacer scroll en un celular de 360 × 640 px, la propuesta de valor, un botón para anotarse en la lista de espera y, si el enlace está configurado (AC-4.3), un botón para unirse al Discord de Conetza con el subtítulo "Buscá tu collab".
- **AC-1.2** La landing DEBE incluir la demo del buscador como primera sección después del hero. El hero DEBE tener un enlace que baje al buscador y otro que abra la demo del área de creadores; MIENTRAS una de esas demos no esté publicada, DEBE mostrar "Muy pronto" en lugar de su enlace.
- **AC-1.3** El sistema DEBE usar español rioplatense con voseo y NO DEBE usar "chico", "pequeño" ni "bajo rendimiento" para referirse a un canal (RN-13).
- **AC-1.4** El pie de la landing, de las demos y de la política DEBE enlazar a la política de privacidad y aclarar que Conetza es solo para mayores de 18.
- **AC-1.5** El hero DEBE mostrar dos lados de igual peso, ver y conectar, cada uno con tres ejemplos que el visitante puede tocar: carpintería, dibujo y terror; collab, artistas y Mi camino. Los ejemplos DEBEN mostrarse como tarjetas de la app. Cada uno DEBE llevar la etiqueta "Ejemplo" y NO DEBE guardar nada ni registrar eventos.

#### US-2 — Anotarme en la lista de espera

Como creador o viewer mayor de 18 quiero dejar mis datos para enterarme cuando lance el MVP.

**Criterios de aceptación**

- **AC-2.1** CUANDO el visitante abre el formulario de la lista de espera, el sistema DEBE pedir email (obligatorio), rol (obligatorio, uno de: streamer, VTuber, artista 2D/3D/rigger/animador, editor, creador de widgets/alertas, viewer) y usuario de Twitch (opcional).
- **AC-2.2** El sistema DEBE mostrar una casilla, sin marcar por defecto, con el texto "Tengo 18 años o más y acepto la política de privacidad", donde "política de privacidad" abre su texto completo en una ventana sobre el formulario, sin perder lo escrito, y enlaza a esa página (AC-3.1).
- **AC-2.3** SI la casilla no está marcada, el sistema NO DEBE enviar la inscripción.
- **AC-2.4** SI el email (sin espacios al inicio ni al final) no tiene un formato válido o supera los 254 caracteres, falta el rol, o el usuario de Twitch no tiene entre 4 y 25 caracteres de letras, números o guion bajo, el sistema DEBE indicar el campo con el error y NO DEBE enviar la inscripción. Una "@" inicial en el usuario de Twitch se quita antes de validar.
- **AC-2.5** CUANDO la inscripción es válida, el sistema DEBE guardarla con su motivo (US-8), la fecha y hora del consentimiento y la fecha de vigencia de la política aceptada (AC-3.3), y mostrar un mensaje de confirmación con, si el enlace está configurado, la invitación al Discord de Conetza.
- **AC-2.6** SI ya existe una inscripción con el mismo email (comparado sin distinguir mayúsculas y sin espacios al inicio ni al final) y el mismo motivo, el sistema DEBE mostrar el mismo mensaje de confirmación sin duplicar la inscripción ni revelar que ya existía.
- **AC-2.7** Mientras la inscripción se envía, el sistema DEBE deshabilitar el botón de enviar.
- **AC-2.8** SI la inscripción no se puede guardar, el sistema DEBE avisar que hubo un problema y conservar lo que el visitante escribió para reintentar.
- **AC-2.9** El sistema NO DEBE permitir que un visitante lea, modifique o borre inscripciones, aunque acceda a los datos sin pasar por la interfaz; solo DEBE poder agregar la propia.
- **AC-2.10** El formulario DEBE incluir un campo trampa invisible para las personas y no accesible con teclado ni con lector de pantalla; SI ese campo llega completo, el sistema DEBE descartar la inscripción y mostrar la confirmación habitual.
- **AC-2.11** SI desde una misma conexión de origen se superan 5 intentos de envío en 10 minutos (válidos o no), el sistema DEBE rechazar las siguientes y pedir que se reintente más tarde.
- **AC-2.12** Para el control de AC-2.11, el sistema DEBE usar la IP solo transformada de forma irreversible con un secreto que cambia cada día, DEBE descartar ese dato a los 10 minutos y NO DEBE guardar la IP en texto plano ni asociada a una inscripción o a un evento.
- **AC-2.13** El sistema NO DEBE usar captcha ni servicios antispam externos.

#### US-3 — Leer la política de privacidad

Como visitante quiero saber qué se hace con mis datos antes de anotarme.

**Criterios de aceptación**

- **AC-3.1** El sistema DEBE ofrecer una página pública de política de privacidad, enlazada desde el formulario (AC-2.2) y desde el pie de la landing (AC-1.4).
- **AC-3.2** La política DEBE decir:
  - qué datos se piden (email, rol y usuario de Twitch opcional) y que se guarda el motivo de la inscripción;
  - que Conetza es solo para mayores de 18 y que, si se detecta un menor, se borran sus datos;
  - que se registran eventos anónimos de uso (visitas, búsquedas con el texto buscado, clics y la red de origen), sin IP ni cookies;
  - que la IP se usa solo de forma temporal para frenar abusos y que Conetza no la guarda; el proveedor de hosting (Vercel) la registra en sus registros técnicos por el tiempo que indica la política;
  - para qué se usan los datos (avisar del lanzamiento y medir el interés);
  - dónde se guardan (Supabase);
  - que no se venden ni se comparten con terceros;
  - cómo pedir la baja (escribiendo a conetza.app@gmail.com).
- **AC-3.3** La política DEBE indicar su fecha de vigencia y que es la versión de la etapa de validación, a reemplazar por la política completa del lanzamiento.

#### US-4 — Unirme al Discord de Conetza

Como visitante quiero entrar al Discord de Conetza para conocer a la comunidad ya.

**Criterios de aceptación**

- **AC-4.1** CUANDO el visitante toca el botón del Discord de Conetza, el sistema DEBE abrir la invitación en una pestaña nueva.
- **AC-4.2** El enlace de invitación DEBE poder configurarse sin cambiar el código.
- **AC-4.3** SI el enlace no está configurado, el sistema NO DEBE mostrar ningún botón ni invitación al Discord.

### Demo del buscador

#### US-5 — Buscar por intención en la demo

Como viewer quiero escribir lo que quiero ver o aprender y ver resultados de ejemplo para entender cómo va a funcionar el buscador.

**Criterios de aceptación**

- **AC-5.1** El sistema DEBE mostrar el aviso "Demo con datos de ejemplo" junto al título de la sección del buscador, visible sin más scroll al llegar desde el enlace del hero, en 360 × 640 px.
- **AC-5.2** CUANDO el visitante busca un texto, el sistema DEBE mostrar los streams ficticios que contengan alguna palabra del texto en el título, la categoría, los tags o la descripción del canal, sin distinguir mayúsculas ni tildes e ignorando las palabras vacías de una lista cerrada ("de", "que", "un"…). SI el texto queda vacío, el sistema DEBE mostrar las sugerencias de AC-5.5.
- **AC-5.3** Cada resultado en vivo DEBE mostrar miniatura, nombre del canal, título, categoría, tags, viewers, tiempo en vivo y seguidores; un resultado fuera de línea DEBE mostrar "Fuera de línea" en lugar de viewers y tiempo en vivo.
- **AC-5.4** La relevancia DEBE ser la cantidad de campos de AC-5.2 que coinciden; el sistema DEBE ordenar por relevancia y, a igual relevancia, primero el de menos viewers; los fuera de línea van después de los en vivo de igual relevancia. NUNCA DEBE ordenar por viewers de mayor a menor (RN-02).
- **AC-5.5** SI la búsqueda no tiene resultados, el sistema DEBE sugerir búsquedas de ejemplo.
- **AC-5.6** CUANDO el visitante entra a la demo sin haber buscado, el sistema DEBE ofrecer búsquedas de ejemplo, entre ellas "tutorial de dibujo digital" y "alguien jugando terror que charle tranqui"; cada búsqueda sugerida (de AC-5.5 o AC-5.6) DEBE devolver al menos 3 resultados con los filtros por defecto. Debajo de las sugerencias DEBE mostrar Nuevos streamers (US-7).
- **AC-5.7** CUANDO el visitante toca un resultado, el sistema NO DEBE llevarlo a Twitch; DEBE aclarar que en la versión real el resultado abre el canal.

#### US-6 — Filtrar resultados de la demo

Como viewer quiero filtrar por categoría y "solo en vivo" para acotar lo que veo.

**Criterios de aceptación**

- **AC-6.1** El sistema DEBE ofrecer filtros por categoría y "solo en vivo" (activado por defecto).
- **AC-6.2** CUANDO el visitante cambia un filtro, el sistema DEBE actualizar los resultados combinándolo con el texto buscado y el otro filtro.
- **AC-6.3** CUANDO "solo en vivo" está desactivado, el sistema DEBE incluir canales ficticios fuera de línea, mostrados según AC-5.3.

#### US-7 — Ver Nuevos streamers en la demo

Como viewer que quiere apoyar a quien empieza quiero ver una sección de streamers que recién empiezan su camino.

**Criterios de aceptación**

- **AC-7.1** La demo del buscador DEBE incluir una sección "Nuevos streamers" solo con canales ficticios en vivo que cumplan los umbrales vigentes de Nuevos streamers de `conetza-mvp` (US-05).
- **AC-7.2** CUANDO se carga la sección, el sistema DEBE mostrar los canales en orden aleatorio simple (en la demo no hace falta el ponderado de `conetza-mvp`) y NUNCA ordenados por viewers.
- **AC-7.3** La sección DEBE poder filtrarse por categoría y combinarse con la búsqueda (AC-5.2).
- **AC-7.4** SI el filtro o la búsqueda dejan la sección sin canales, el sistema DEBE avisarlo y ofrecer quitar el filtro.

#### US-8 — Reclamar mi canal desde la demo

Como streamer que se reconoce en la propuesta quiero dejar mis datos para reclamar mi canal cuando abra la versión real.

**Criterios de aceptación**

- **AC-8.1** La demo del buscador DEBE ofrecer un botón "Reclamá tu canal".
- **AC-8.2** CUANDO el visitante toca "Reclamá tu canal", el sistema DEBE abrir el mismo formulario de US-2 con el motivo "reclamar canal" y la aclaración de que reclamar el canal se habilita con la versión real.
- **AC-8.3** CUANDO el visitante abre el formulario desde cualquier otro lugar, el motivo DEBE ser "lista de espera".
- **AC-8.4** El motivo NO DEBE ser visible ni editable en el formulario; lo fija el botón desde el que se abrió (AC-8.2 / AC-8.3).
- **AC-8.5** SI el motivo es "reclamar canal", el usuario de Twitch DEBE ser obligatorio; con el motivo "lista de espera" sigue siendo opcional (AC-2.1).
- **AC-8.6** SI llega un reclamo de canal con un email ya anotado con el motivo "lista de espera" (o al revés), el sistema DEBE guardarlo como inscripción nueva: un mismo email tiene como máximo una inscripción por motivo (AC-2.6).

### Demo del área de creadores

#### US-9 — Entrar al área de creadores como creador de prueba

Como creador quiero recorrer el área de creadores sin registrarme para ver si Conetza me sirve.

**Criterios de aceptación**

- **AC-9.1** CUANDO el visitante entra al área de creadores, el sistema DEBE mostrarla con la sesión de un creador de prueba ficticio, sin login.
- **AC-9.2** El sistema DEBE mostrar el aviso "Demo con datos de ejemplo" sin hacer scroll, en 360 × 640 px, en todas las pantallas del área de creadores, junto con un acceso a la lista de espera.
- **AC-9.3** El menú DEBE mostrar como secciones navegables Inicio, Perfil, Buscar collab, Buscar artistas, Mi camino y Comunidad; y como "Próximamente" las de US-16.
- **AC-9.4** CUANDO el visitante realiza una acción (conectar, pasar, reaccionar, publicar, unirse a la comunidad), el sistema DEBE dar una respuesta visual y aclarar que en la demo se pierde al recargar.
- **AC-9.5** Mientras el visitante navega entre secciones sin recargar, el sistema DEBE conservar las acciones que hizo; CUANDO recarga la página, el sistema DEBE volver a los datos de ejemplo iniciales.
- **AC-9.6** CUANDO se abre una dirección de un perfil o una sección que no existe, el sistema DEBE mostrar una pantalla "No encontrado" con un acceso de vuelta a la demo.

#### US-10 — Inicio

Como creador quiero ver un muro con publicaciones de otros creadores para sentir que hay una comunidad.

**Criterios de aceptación**

- **AC-10.1** CUANDO el creador de prueba abre Inicio, el sistema DEBE mostrar un muro de publicaciones de ejemplo con autor, rol, texto, imagen opcional y reacciones.
- **AC-10.2** El muro DEBE incluir publicaciones de hitos de Mi camino con la reacción "celebrar".
- **AC-10.3** Inicio DEBE ofrecer un campo para publicar; CUANDO el creador de prueba publica, el post DEBE aparecer arriba del muro con el aviso de AC-9.4.

#### US-11 — Perfil y portfolio

Como creador quiero ver cómo se ve un perfil para imaginar el mío.

**Criterios de aceptación**

- **AC-11.1** CUANDO el creador de prueba abre un perfil (el propio o el de otro creador de ejemplo), el sistema DEBE mostrar nombre, roles, bio, categorías, horario de stream, qué busca (Collab, Amistad o Compartir experiencia), formatos de collab, intereses, plataformas, emblemas de Mi camino y portfolio.
- **AC-11.2** El portfolio DEBE mostrar como máximo 12 trabajos y, en los roles creativos (artista 2D/3D/rigger/animador, editor, creador de widgets/alertas), si está "Abierto a encargos".
- **AC-11.3** Las plataformas de un perfil de ejemplo NO DEBEN enlazar a perfiles reales.

#### US-12 — Buscar collab

Como creador quiero buscar a otros creadores y conectar para encontrar collabs, amistades o gente con quien compartir el camino.

**Criterios de aceptación**

- **AC-12.1** Buscar collab DEBE ofrecer una búsqueda por texto sobre los perfiles de creadores de ejemplo, con la regla de coincidencia de AC-5.2 aplicada a nombre, roles, bio, categorías e intereses.
- **AC-12.2** El sistema DEBE ofrecer filtros combinables con el texto por:
  - categoría;
  - horario de stream: mañana, tarde, noche o madrugada;
  - qué busca: Collab, Amistad o Compartir experiencia;
  - formato: jugar juntos, charla/podcast, evento/maratón o crear contenido juntos.
- **AC-12.2b** El sistema DEBE mostrar los horarios en la zona horaria del visitante, con la aclaración "Horarios en tu zona horaria".
- **AC-12.3** El sistema DEBE ofrecer dos vistas sobre los mismos resultados: lista y modo swipe.
- **AC-12.4** En modo swipe, el sistema DEBE mostrar de a un perfil con nombre, roles, categorías, horario, qué busca, formatos e intereses, y dejar elegir "Conectar" o "Pasar" deslizando o con botones. El swipe NO DEBE mostrar el perfil del creador de prueba ni los perfiles con los que ya eligió Conectar o Pasar en la sesión.
- **AC-12.5** CUANDO el creador de prueba elige Conectar con un perfil marcado en los datos de ejemplo como interés mutuo, el sistema DEBE mostrar la pantalla "¡Se conectaron!" con los dos perfiles, lo que tienen en común y un solo botón, "Mandar mensaje", que lleva a la explicación de Mensajes (US-16) con la aclaración de que los mensajes llegan con la versión real.
- **AC-12.5b** CUANDO elige Conectar con un perfil sin interés mutuo, el sistema DEBE mostrar "Listo, te avisamos si se conectan".
- **AC-12.5c** Entre uno de cada 2 y uno de cada 3 perfiles de ejemplo DEBE estar marcado como interés mutuo.
- **AC-12.6** SI los filtros o la búsqueda no devuelven perfiles, el sistema DEBE avisarlo y ofrecer quitar los filtros; CUANDO se terminan los perfiles del modo swipe, DEBE avisarlo e invitar a anotarse en la lista de espera.
- **AC-12.7** CUANDO el creador de prueba toca un perfil de la lista, el sistema DEBE abrirlo (US-11).

#### US-13 — Buscar artistas

Como creador quiero encontrar artistas 2D/3D, riggers, animadores, editores y creadores de widgets o alertas para encargarles trabajo.

**Criterios de aceptación**

- **AC-13.0** CUANDO el creador de prueba abre Buscar artistas sin haber buscado, el sistema DEBE mostrar todos los perfiles de ejemplo de roles creativos.
- **AC-13.1** CUANDO el creador de prueba busca un texto, el sistema DEBE mostrar perfiles de ejemplo de roles creativos que coincidan según la regla de AC-5.2 (aplicada a nombre, roles, bio y títulos del portfolio), con una muestra de su portfolio.
- **AC-13.2** El sistema DEBE dejar filtrar por rol creativo y por "Abierto a encargos".
- **AC-13.3** SI la búsqueda o los filtros no devuelven perfiles, el sistema DEBE avisarlo y ofrecer quitar los filtros.
- **AC-13.4** CUANDO el creador de prueba toca un resultado, el sistema DEBE abrir su perfil (US-11).

#### US-14 — Mi camino

Como creador quiero ver mis metas y emblemas para sentir mi progreso sin compararme por números.

**Criterios de aceptación**

- **AC-14.1** El sistema DEBE mostrar las metas del creador de prueba con su avance, los emblemas obtenidos y por obtener con la acción que otorga cada uno, y los hitos que publicó.
- **AC-14.2** Cada meta, emblema e hito de ejemplo (en Mi camino, en el perfil y en el muro) DEBE describir una acción o constancia (por ejemplo: primera collab, 10 streams, ayudar a otro creador) y NINGUNO DEBE mencionar cantidad de seguidores o viewers.

#### US-15 — Comunidad de ejemplo

Como VTuber hispana quiero ver cómo funciona una comunidad para saber si encuentro a mi gente.

**Criterios de aceptación**

- **AC-15.1** El sistema DEBE mostrar una comunidad de ejemplo (VTubers hispanos) con descripción, miembros y su propio muro.
- **AC-15.2** La comunidad DEBE ofrecer un botón "Unirme" y un campo para publicar en su muro, ambos con el comportamiento de AC-9.4 y AC-9.5.

#### US-16 — Secciones "Próximamente"

Como creador quiero saber qué más va a tener Conetza aunque todavía no se pueda probar.

**Criterios de aceptación**

- **AC-16.1** El menú DEBE mostrar estas secciones marcadas como "Próximamente", cada una con una línea que explique qué va a hacer:
  - **Conexiones:** mirá todos los creadores con los que te conectaste.
  - **Mensajes:** chateá con tus conexiones, con rompehielos para arrancar la charla.
  - **Agenda de collabs:** organizá las fechas y horarios de tus collabs en un solo lugar.
  - **Eventos:** enterate de los eventos de la comunidad y sumate.
  - **Encargos:** pedile trabajos a artistas y seguí cada encargo de punta a punta.
  - **Visibilidad:** destacá tu perfil para que más creadores te encuentren.
  - **Configuración:** elegí tu privacidad, tus notificaciones y tus plataformas vinculadas.
- **AC-16.2** CUANDO el visitante toca una sección "Próximamente", el sistema DEBE mostrar su explicación y un acceso a la lista de espera, sin pantalla de error.

### Medición

#### US-17 — Medir el uso de la landing de forma anónima

Como responsable de Conetza quiero saber cuántas visitas, búsquedas y clics hay, y de qué red llegan, para decidir si se avanza a la Fase 1.

**Criterios de aceptación**

- **AC-17.1** CUANDO se carga cualquier página (landing, demos, política) o se cambia de sección dentro de la demo, el sistema DEBE registrar un evento de visita con la página y la fecha.
- **AC-17.2** CUANDO la visita llega con un código de origen en el enlace de la lista cerrada (x, ig, tiktok, twitch, discord) o desde otro sitio, el evento de visita DEBE registrar ese código o solo el dominio del sitio de referencia, nunca la dirección completa. Cualquier otro código DEBE descartarse, y la navegación dentro del propio sitio NO DEBE registrarse como origen.
- **AC-17.3** CUANDO el visitante envía una búsqueda o toca una sugerida (no con cada tecla) en la demo del buscador, en Buscar collab o en Buscar artistas, el sistema DEBE registrar un evento de búsqueda con la sección y el texto buscado, recortado a 100 caracteres. SI el texto contiene algo con forma de email, el sistema DEBE reemplazarlo antes de registrarlo.
- **AC-17.4** CUANDO el visitante toca un botón de lista de espera (con su motivo) o del Discord de Conetza, el sistema DEBE registrar un evento de clic.
- **AC-17.5** Ningún evento DEBE incluir IP, email ni identificadores persistentes del visitante.
- **AC-17.6** SI el registro de un evento falla, el sistema NO DEBE afectar lo que el visitante está haciendo.
- **AC-17.7** El sistema NO DEBE permitir que un visitante lea o modifique eventos, aunque acceda a los datos sin pasar por la interfaz; solo DEBE poder agregarlos, y el sistema DEBE rechazar tipos de evento o campos que no estén definidos en US-17 o que superen su largo máximo.

## Requisitos no funcionales

- **NFR-1 · Mobile first:** todas las pantallas se diseñan primero para celular y DEBEN funcionar sin scroll horizontal desde 320 px de ancho; en escritorio se adaptan.
- **NFR-2 · Rendimiento:** la landing DEBE tener un LCP de 2,5 s o menos en Lighthouse móvil (4G simulado).
- **NFR-3 · Accesibilidad:** contraste WCAG 2.1 AA, todo operable con teclado, el swipe con alternativa por botones y textos alternativos en las imágenes.
- **NFR-4 · Privacidad:** sin cookies de terceros, rastreadores externos ni servicios externos de antispam; Conetza nunca guarda la IP (salvo el uso temporal de AC-2.12); los registros técnicos del hosting se informan en la política (AC-3.2).
- **NFR-5 · Seguridad:** las reglas de quién puede leer o escribir inscripciones y eventos se cumplen aunque se acceda a los datos sin pasar por la interfaz; ninguna clave privada llega al navegador.
- **NFR-6 · Marca:** colores, tipografía y componentes salen de la guía de estilo de `docs/brand/`, con tema oscuro por defecto.
- **NFR-7 · Datos de ejemplo:**
  - se pueden cambiar sin tocar la lógica de las pantallas;
  - todo en español;
  - nombres de canales y personas inventados, revisados a mano en Twitch antes de publicar para que no coincidan con ninguno real;
  - miniaturas: fotos reales con licencia libre o permiso, con su crédito y sin caras reconocibles, o ilustraciones propias;
  - avatares: ilustrados o con la inicial, nunca la cara de una persona real;
  - portfolios: obras de artistas con su permiso y su crédito, o ilustraciones propias;
  - ninguna imagen tomada de Twitch, ni fotos u obras de portfolio hechas con IA;
  - incluyen al menos un stream marcado como contenido adulto, que NO DEBE aparecer en ninguna parte de la demo.
- **NFR-8 · Twitch:** la demo NO DEBE mostrar la atribución "Datos de Twitch" ni dar a entender que los datos vienen de Twitch.
- **NFR-9 · SEO:** la landing y la política tienen título, descripción y vista previa al compartir en redes, en español; las páginas bajo `/demo` NO DEBEN indexarse en buscadores (el buscador de ejemplo es parte de la landing y sí se indexa).

## Preguntas abiertas

_Ninguna bloqueante._
