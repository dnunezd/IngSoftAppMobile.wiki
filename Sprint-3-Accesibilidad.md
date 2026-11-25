# Adopción de accesibilidad · Vinilos (Sprint 3)

Esta página registra cómo se revisó y mejoró la accesibilidad de las ocho pantallas de la app: qué se encontró con el Accessibility Scanner de Google, qué se cambió y cómo se comprobó. Las revisiones se hicieron en un emulador Pixel API 35 (`Medium_Phone_API_35`) con el backend local, y la de TalkBack también en un Samsung SM-S938B.

## Contenido

- [PR de correcciones de pantallas](#pr-de-correcciones-de-pantallas)
- [Qué cambios realizamos para mejorar la accesibilidad](#qué-cambios-realizamos-para-mejorar-la-accesibilidad)
- [Reporte por HU](#reporte-por-hu)
- [Revisión con fuente ampliada, modo oscuro y TalkBack](#revisión-con-fuente-ampliada-modo-oscuro-y-talkback)
- [Linter](#linter)
- [Pruebas](#pruebas)
- [Revisión del PR](#revisión-del-pr)
- [Segunda revisión: cobertura total (HU08, HU09 y HU15)](#segunda-revisión-cobertura-total-hu08-hu09-y-hu15)
- [Internacionalización: inglés](#internacionalización-inglés)

## PR de correcciones de pantallas

| Campo | Detalle |
|---|---|
| Pull Request | [#113 · Corregir hallazgos del Accessibility Scanner, fuente ampliada y TalkBack](https://github.com/dnunezd/IngSoftAppMobile/pull/113) |
| Rama | `feature/accesibilidad-scanner` hacia `develop` |
| Cambio de OpenSpec | `corregir-accesibilidad-scanner` (propuesta, diseño, spec `accesibilidad` y tareas) |
| Pantallas | Ingreso, Coleccionistas, Inicio, Catálogo, Detalle de álbum, Artistas, Detalle de artista y Crear álbum |

## Qué cambios realizamos para mejorar la accesibilidad

**Contraste de texto (4,5:1; 3:1 en texto grande)**

- El naranja de marca `#FF4D26` daba 3,3:1 con texto blanco. El tema usa ahora `NaranjaContraste` `#D13A12` (4,9:1 con blanco y 4,6:1 sobre el fondo) en botones, chips y textos naranja. El naranja original queda solo en elementos que no son texto.
- Se oscurecieron `ChipTexto` (`#C2411E` a `#A32F10`), `TitularGris` y `TextoTenue` (`#8A8A93` y `#71717A` a `#63636B`) y los colores de los avatares de Coleccionistas.
- Los botones quedan algo más oscuros que en el Figma; es la única desviación visual.

**Lectores de pantalla (TalkBack)**

- Los iconos decorativos (flecha de "Entrar", iconos del encabezado de Coleccionistas) se ocultan al lector.
- Los dos botones "Entrar" tenían la misma descripción. Ahora cada uno es un solo elemento: "Entrar como Visitante" y "Entrar como Coleccionista".
- El encabezado del listado de artistas se anuncia "Artistas, lista": empieza con el texto visible y se distingue del título de la barra, que el Scanner marcaba como descripción duplicada.
- Los campos de "Crear álbum" solo anunciaban su texto de ejemplo. Ahora anuncian su etiqueta y que son obligatorios ("Nombre del álbum, obligatorio", "Portada (URL), obligatorio", "Descripción, obligatorio"), y la etiqueta visible con su asterisco se oculta al lector para que no se lea dos veces. La fecha y las listas son un solo elemento, con rol y acción, que anuncia la etiqueta, que es obligatorio y el valor actual ("Género, obligatorio, Rock"); antes TalkBack se detenía en el texto de adentro y solo decía "Rock".
- Los títulos de pantalla y de sección se marcan como encabezados, y un titular partido en varios textos ("Nuevo" y "álbum") se anuncia como uno solo.
- El promedio del detalle de álbum se leía como cinco estrellas negras y repetía el número. Ahora es un solo elemento: "5,0 de 5 estrellas".
- En el detalle de álbum, la portada se anuncia como "Portada del álbum, " seguido del nombre del álbum.
- Los textos de ambientación se ocultan al lector sin cambiar su aspecto: "Make Endless Beats, Sound Amazing", "Beats & Sound", "AUDIO WAVE" con "94 BPM", "AUDIO FEED", "CURATED VINYLS" y "Explore Sounds".

**Fuente del sistema al 200 %**

- Las barras superiores, los campos y los botones tenían altura fija y recortaban el texto. Ahora tienen una altura mínima y crecen con su contenido.
- El titular de Ingreso, la cabecera de Coleccionistas y la fila nombre/etiqueta/botón de cada perfil pasan a un flujo que se acomoda en varias líneas. Con la fuente normal el diseño es el mismo.

| Antes (fuente al 200 %) | Después (fuente al 200 %) |
|---|---|
| ![Ingreso antes](images/accesibilidad-fuente200-ingreso-antes.webp) | ![Ingreso después](images/accesibilidad-fuente200-ingreso-despues.webp) |
| ![Coleccionistas antes](images/accesibilidad-fuente200-coleccionistas-antes.webp) | ![Coleccionistas después](images/accesibilidad-fuente200-coleccionistas-despues.webp) |

**Contraste en Ingreso con la fuente normal**

| Antes | Después |
|---|---|
| ![Ingreso antes](images/accesibilidad-ingreso-antes.webp) | ![Ingreso después](images/accesibilidad-ingreso-despues.webp) |

## Reporte por HU

El Scanner se ejecutó pantalla por pantalla, desplazando la pantalla cuando era más larga que la ventana. Cuando una pantalla necesitó dos pasadas, la columna de sugerencias muestra cada una (`5 + 7`).

| HU | Pantalla | Sugerencias reportadas | Comentarios |
|---|---|---|---|
| [HU00](HU00) | Ingreso | Antes: 5 + 7 (contraste y descripciones). Después: 0 | Titular, sticker, chip "Acceso Libre" y botones "Entrar" sin contraste; flecha del botón y dos botones con la misma descripción. |
| [HU00](HU00) | Coleccionistas | Antes: 10 (contraste y descripciones). Después: 0 | Chips, "eres?" e iniciales de los avatares sin contraste; dos iconos decorativos del encabezado sin descripción. |
| [HU00](HU00) | Inicio | Antes: 2 + 2 (contraste). Después: 0 | "VINILO CLUB" y los botones "Ver álbumes" y "Ver artistas". |
| [HU01](HU01) | Catálogo | Antes: 4 (contraste y texto de la portada). Después: 2, "Unexposed Text" | Los chips quedaron corregidos. Las 2 restantes vienen de texto impreso dentro de la portada de "Buscando América" ("Rubén Blades y Seis del Solar", "AMERICA"), que sirve el backend. La portada ya tiene su descripción; no hay nada que corregir en la app. |
| [HU02](HU02) | Detalle de álbum | Antes: 4 + 5 + 7 (contraste). Después: 0 | Género, encabezados de sección, número de pista, calificación y estrellas. |
| [HU03](HU03) | Artistas | Antes: 3 (contraste y descripciones). Después: 0 | Chips naranja y encabezado "Artistas" del listado. |
| [HU04](HU04) y [HU10](HU10) | Detalle de artista | Antes: 0. Después: 0 | Sin hallazgos. El botón de favorito de HU10 vive en esta pantalla. |
| [HU07](HU07) | Crear álbum | Antes: 2 + 1 (contraste). Después: 0 | Chip "álbum" y botón "Crear álbum". |

## Revisión con fuente ampliada, modo oscuro y TalkBack

El Scanner no cubre estos tres casos, así que se revisaron las ocho pantallas aparte.

| Revisión | HU / pantalla | Hallazgo | Corrección |
|---|---|---|---|
| Fuente al 200 % | HU00 Ingreso | El titular se solapaba con "Sound", el subtítulo quedaba bajo la franja "AUDIO WAVE" y el chip "Acceso Libre" se partía letra por letra | Flujo vertical del titular y de la fila de perfil |
| Fuente al 200 % | HU00 Coleccionistas | "¿Quién eres?" quedaba bajo la franja "AUDIO FEED" | La franja va debajo del texto |
| Fuente al 200 % | HU01 Catálogo y HU07 Crear álbum | La barra superior recortaba el título y la etiqueta del rol | Altura mínima |
| Fuente al 200 % | HU03 Artistas y HU07 Crear álbum | Los textos de ejemplo de los campos ("Buscar artista por nombre…", "Selecciona un género") quedaban cortados | Los campos crecen con su contenido |
| Fuente al 200 % | HU00 Inicio, HU02 Detalle de álbum y HU04 Detalle de artista | Sin hallazgos | — |
| Modo oscuro | Las 8 pantallas | Sin hallazgos: la app mantiene su tema claro de marca y se lee igual | — |
| TalkBack | HU00 Ingreso | Cada botón "Entrar" tenía dos elementos; los textos de ambientación se leían como contenido | Botón de un solo elemento; textos de ambientación ocultos al lector |
| TalkBack | HU07 Crear álbum | Los campos no anunciaban su etiqueta; Género y Disquera solo decían el valor ("Rock") y la fecha se leía dos veces | Etiqueta y "obligatorio" en cada campo, con la etiqueta visible oculta al lector; fecha y listas como un solo elemento con rol y acción |
| TalkBack | Todas las pantallas | Casi no había encabezados marcados; el del listado de artistas se anunciaba "Lista de artistas" | `heading()` en los títulos de pantalla y de sección; el del listado empieza con su texto visible ("Artistas, lista") |
| TalkBack | HU02 Detalle de álbum | El promedio se leía como símbolos de estrella y repetía el número; la portada no decía el álbum | "5,0 de 5 estrellas" y "Portada del álbum, " con el nombre |

Las tarjetas del catálogo se anuncian con "Ver detalle de …", la portada, el año, el título, el artista y el género; es largo pero completo, y no se cambió.

## Linter

`lintDebug` terminó con 0 errores y 2 avisos de dependencias (`GradleDependency`). No hubo ningún hallazgo relacionado con accesibilidad en el análisis del linter de Android, antes ni después de los cambios. Lint casi no revisa Compose, por eso las pantallas se revisaron además con el Scanner y con las pruebas de la sección siguiente.

## Pruebas

| Prueba | Qué cubre | Resultado |
|---|---|---|
| `ContrasteDePaletaTest` (unitaria) | La razón de contraste de cada par texto/fondo de la paleta | Pasa |
| `AccesibilidadPantallasTest` (instrumentada) | Las 8 pantallas con la fuente normal y al 200 % con las comprobaciones de accesibilidad de Compose; el botón "Entrar" como un solo elemento; las etiquetas de los campos de "Crear álbum" y que fecha y listas sean un nodo accionable; los encabezados de cada pantalla | 22 de 22 en API 35 |
| Unitarias del proyecto | Todas | 409, 0 fallos |
| Instrumentadas del proyecto | Todas | Pasan en API 35, 0 fallos |

Dos precisiones sobre estas pruebas:

- Las comprobaciones de Compose no miden contraste sobre imágenes ni degradados; para eso se usó el Scanner a mano.
- La suite instrumentada completa se corrió en dos tandas, porque el emulador se cayó a mitad de la primera ("System has crashed"). Las clases que no alcanzaron a correr se repitieron con el emulador reiniciado.

## Revisión del PR

El PR [#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113) fue revisado por Jeffrey Díaz, que corrió las pruebas en tres dispositivos, cada uno con su propio backend local, y recorrió la app con TalkBack en un Motorola Edge 30 (Android 14, TalkBack 17), con el texto que anunció TalkBack sacado de su log de voz.

| Dispositivo | Resultado informado en la revisión |
|---|---|
| Pixel 8 (API 34) | Instrumentadas completas 244 de 244 |
| Nexus 5X (API 23) | 242 de 242 (las 2 de `PortadaAlbumTest` exigen API 26); `AccesibilidadPantallasTest` 20 de 20 |
| Motorola Edge 30 (Android 14) | 243 de 244; falla `ExampleInstrumentedTest.useAppContext`, por instalarla con otro `applicationId`, sin relación con el PR |

La prueba de accesibilidad no se ejecutó en API 23 en nuestro equipo por la lentitud del emulador; la revisión la corrió ahí y pasó.

**Hallazgos de TalkBack y su corrección** (commit `923ecee`):

| Hallazgo | Corrección |
|---|---|
| Género y Disquera solo anunciaban el valor ("Rock"): TalkBack se detenía en el texto de adentro, no en el ancla del menú | El ancla es un solo elemento con rol de lista, la descripción "Género, Rock" y la acción de abrir |
| Casi no había encabezados marcados (la tarea 3.2 estaba dada por hecha con un solo `heading()`); el del listado de artistas decía "Lista de artistas" | `heading()` en los títulos de pantalla y de sección de las 8 pantallas; el del listado dice "Artistas, lista" |
| La fecha se leía dos veces ("Fecha de lanzamiento, DD/MM/AAAA. DD/MM/AAAA. Botón") | Un solo elemento con rol de botón y acción |
| El promedio repetía el número ("5,0. 5,0 de 5 estrellas") | Un solo elemento: "5,0 de 5 estrellas" |
| La spec decía que la prueba instrumentada fallaría por contraste insuficiente, y esa prueba no mide contraste | El requisito dice que el contraste se verifica con `ContrasteDePaletaTest` y con el Scanner a mano; la prueba instrumentada cubre etiquetas, destinos táctiles, elementos duplicados y encabezados |

`AccesibilidadPantallasTest` pasó a 22 pruebas: ahora comprueba que cada pantalla marque sus encabezados y que fecha y listas sean un nodo accionable sin el texto interno como segundo elemento, que era lo que dejaba pasar el fallo de "Rock". `ContenidoAlbumTest` se ajustó porque buscaba el promedio y las estrellas por texto.

**Sugerencia menor de la revisión, también aplicada** (commit `0f8857d`): la etiqueta visible de cada campo ("Nombre del álbum \*") se leía aparte y luego el campo la repetía. Ahora cada campo anuncia su etiqueta y que es obligatorio, y la etiqueta visible se oculta al lector. Así el asterisco deja de ser la única señal de que el campo es obligatorio.

## Segunda revisión: cobertura total (HU08, HU09 y HU15)

Con HU08, HU09 y HU15 ya en `develop`, el 24 de noviembre de 2026 se repitió el ejercicio sobre toda la app, en el emulador API 35 con el backend local:
- 26 escaneos del Accessibility Scanner, incluidos los estados con datos: formulario lleno, diálogo de descarte, comentario publicado y álbum elegido.
- La fuente al 200 %, el modo oscuro y el árbol de accesibilidad para TalkBack.

Las correcciones están en el PR [#120](https://github.com/dnunezd/IngSoftAppMobile/pull/120), cambio de OpenSpec `completar-accesibilidad-hu08-hu09-hu15`.

| HU | Pantalla | Sugerencias reportadas | Comentarios |
|---|---|---|---|
| [HU00](HU00) | Ingreso, Coleccionistas, Inicio | 0 | Sin hallazgos nuevos. |
| [HU01](HU01) | Catálogo | 2, "Unexposed Text" | Las mismas de la portada de "Buscando América", que trae texto impreso desde el backend. |
| [HU02](HU02) | Detalle de álbum | Antes: 1 (promedio) + 2 (pistas) + 1 (comentarios). Después: 0 | El promedio "5,0 ★★★★★" no exponía su número, por la corrección anterior. Pistas y comentarios repetidos en los datos ("Prueba" × 2, "1:11" × 3, dos comentarios de 4 estrellas) quedaban como descripciones duplicadas. Ahora cada pista y cada comentario es un solo elemento. |
| [HU03](HU03), [HU04](HU04), [HU10](HU10) | Artistas, Detalle de artista (favorito y "Agregar álbum") | 0 | Sin hallazgos. |
| [HU07](HU07) | Crear álbum | 0 | Sin hallazgos. |
| [HU09](HU09) | Comentar álbum | Antes: 1 (vacío) + 1 (descartar) + 6 (publicado). Después: 0 | Tenían poco contraste "Publicar comentario" deshabilitado, "Descartar y salir" sobre el fondo lila por defecto del diálogo, y el chip y las iniciales del comentario publicado. Las estrellas del resumen eran botones de 32 dp aunque solo muestran la nota; ahora son de solo lectura. |
| [HU08](HU08) | Agregar canción | Antes: 1. Después: 0 | Poco contraste de "Guardar" deshabilitado. |
| [HU15](HU15) | Ventana para asociar un álbum | Antes: 6. Después: 2, "Unexposed Text" | Se corrigieron el contraste de "Asociar" deshabilitado y el asa de arrastre de 32 dp, que ahora mide 48 dp. Quedan el fondo oscurecido de la hoja de Material y las portadas con texto impreso del backend. |

Al repetir el Scanner después de las correcciones, algunas capturas incluyen el propio menú flotante del Scanner ("Record", "Snapshot", "Turn off", "Collapse"). El Scanner marca esas etiquetas como "Unexposed Text" sobre la pantalla. No son de la app, y no se cuentan en la tabla.

**Fuente al 200 %**
- El número de pista se partía en dos líneas.
- El contador "0 / 400" de Comentar quedaba apilado en vertical.
- En la ventana de asociar, la etiqueta "Ya asociado" truncaba los títulos; ahora va debajo del año.

Con la fuente normal el diseño no cambia.

**Modo oscuro:** sin hallazgos. La app mantiene su tema claro.

**TalkBack:**
- "¿Qué te pareció este vinilo?", "¡Comentario publicado exitosamente!" y "Datos de la canción" pasan a ser encabezados. "Asociar álbum a …" ya lo era desde el PR #114.
- Las portadas de Comentar y Agregar canción dicen "Portada del álbum, " seguido del nombre.
- El promedio se anuncia "Promedio de calificaciones, 5,0, de 5 estrellas".

**Tema:** los diálogos, menús y hojas usan ahora los colores de superficie de la paleta en vez del lila por defecto de Material 3. Los botones principales deshabilitados usan un par de la paleta con 5,1:1.

**Linter:** 0 errores. Los avisos son de versiones de dependencias. Se corrigió el único aviso de texto: "Guardando..." pasó a "Guardando…".

**Pruebas:** 

| Prueba | Resultado |
|---|---|
| Unitarias, con `ContrasteDePaletaTest` y los pares nuevos | Sin fallos |
| `AccesibilidadPantallasTest` | 46 casos (antes 22): Comentar (formulario, descarte y publicado), Agregar canción y la ventana de asociar, con la fuente normal y al 200 %, más comprobaciones de encabezados, pistas y comentarios combinados, promedio y estrellas de solo lectura |
| Suite instrumentada completa en API 35 | 329 de 329, sin fallos |

La suite se corrió por lotes porque el emulador se congelaba en corridas largas. Los lotes que cayeron con el emulador se repitieron con el emulador reiniciado, y ninguna prueba falló por el código.

## Internacionalización: inglés

Desde el PR [#120](https://github.com/dnunezd/IngSoftAppMobile/pull/120) (cambio de OpenSpec `internacionalizar-ingles`), la app está en español y en inglés. El español sigue siendo el idioma por defecto.

**Cómo se elige el idioma**
- La app sigue el idioma del dispositivo: español o inglés. Con cualquier otro idioma se muestra en español.
- En Android 13 o superior también se puede elegir por aplicación, desde Ajustes → Apps → Vinilos → Idioma, gracias a `localeConfig`.

**Qué se tradujo**
- Los 233 textos y los 5 plurales de `values/strings.xml`, en `values-en/strings.xml`.
- Las descripciones para TalkBack: "Enter as Visitor", "Album cover, …", "Album name, required", "4 out of 5 stars".

**Formatos que siguen el idioma de la app**

| Elemento | Español | Inglés |
|---|---|---|
| Fecha larga (detalle de álbum y de artista) | 1 de agosto de 1984 | August 1, 1984 |
| Promedio | 4,5 | 4.5 |
| Selector de fecha | Fecha seleccionada, semana desde el lunes | Selected date, semana desde el domingo |

El idioma se toma de los recursos que Android eligió, no del dispositivo. Así no se mezclan fechas en un idioma con textos en otro. Antes, el selector mostraba "Selected date" aunque la app estuviera en español; ese error quedó corregido, también dentro de la ventana del selector (ver "Revisión del PR #120").

Las fechas del detalle de artista se guardan en ISO, también sin conexión, y la pantalla las muestra en el idioma de la app.

**Qué no se traduce, a propósito**
- Los datos del backend: nombres, descripciones, géneros, disqueras y comentarios.
- Los valores que se envían al crear un álbum.
- Los textos de ambientación que el diseño ya tiene en inglés ("Beats & Sound", "AUDIO WAVE", "VINILO CATALOG").

**Pruebas**
- `ParidadDeTraduccionesTest` (unitaria) exige que el inglés tenga las mismas claves y los mismos marcadores que el español. Falla si se agrega un texto sin traducir.
- `PantallasEnInglesTest` (instrumentada) muestra en inglés Ingreso, Inicio, Detalle de álbum, Crear álbum y Comentar. Comprueba textos, fechas y promedios en inglés y repite las comprobaciones de accesibilidad de Compose.
- `VinilosTestRunner` fija la app en español durante las pruebas instrumentadas en Android 13 o superior, para que las que buscan textos en español pasen en un emulador en inglés.
- Pruebas unitarias de fecha y promedio en ambos idiomas.

**Resultados**

| Verificación | Resultado |
|---|---|
| Unitarias, incluye `ParidadDeTraduccionesTest` | Sin fallos |
| `lintDebug` | 0 errores; avisos solo de versiones de Gradle y dependencias |
| Instrumentadas en API 35, emulador en inglés | 314 de 314 (la app queda en español por `VinilosTestRunner`) |
| `PantallasEnInglesTest` | 5 de 5 |
| Revisión manual en el emulador | Ingreso, Coleccionistas, Inicio, Detalle de álbum ("August 1, 1984", "4.3"), Crear álbum y su selector de fecha, y Detalle de artista en inglés; también con la fuente al 200 % |
| Ajustes del sistema | "Idioma de la app" ofrece español e inglés |

**Revisión del PR #120**

jeffrey-uandes validó el PR en tres dispositivos y encontró cinco oportunidades. Así se atendieron:

| Hallazgo | Corrección | Prueba |
|---|---|---|
| La fecha del artista quedaba guardada en español y salía así sin conexión tras cambiar a inglés | El repositorio y Room guardan la fecha en ISO, y `PantallaDetalleArtista` la formatea en el idioma de la app. Room pasa a la versión 3 para borrar lo guardado en español | Detalle de artista guardado en español y en inglés, y prueba unitaria del formato |
| El botón principal mientras se envía quedaba en 3,08:1 | Naranja pleno con texto blanco (4,86:1); el indicador de Asociar en blanco; Crear álbum usa el mismo helper | `ContrasteDePaletaTest` |
| Con el teléfono en un tercer idioma, los textos de Material del selector de fecha salían en ese idioma | `Dialog` abre otra composición con el contexto del dispositivo; su contenido también se envuelve en el idioma de la app | `SelectorFechaEnOtroIdiomaTest` (app en francés), que falla sin la corrección |
| `FN08_ESC03` del PR #116 busca "Guardando..." | Se corrige en el PR que se integre segundo: la búsqueda pasa a "Guardando…" | — |
| El comando de `am instrument` del README fallaba | README y `docs/pruebas` usan `VinilosTestRunner`; por debajo de API 33 el dispositivo debe estar en español | — |

**Pendiente**
- Otros idiomas.
- Probar en inglés en API 23: allí no hay idioma por aplicación, y las instrumentadas siguen el idioma del dispositivo.
- Repetir el Accessibility Scanner y TalkBack en inglés. En inglés se revisaron las capturas, la fuente al 200 % y las comprobaciones de accesibilidad de Compose.
- Algunos textos de componentes de Material ("Close sheet" y "Drag handle" en la hoja inferior de asociar) siguen el idioma del dispositivo.
