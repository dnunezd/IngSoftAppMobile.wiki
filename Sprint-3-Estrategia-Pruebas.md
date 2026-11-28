## Estrategia de pruebas del Sprint 3

La estrategia completa de los tres sprints está en el documento [Estrategia de pruebas de los Sprints 1, 2 y 3 (Word)](https://uniandes-my.sharepoint.com/:w:/g/personal/ma_morap1_uniandes_edu_co/IQAiG90_uju1RJnlNqklWpknATpIJX1v4HtSE6_3_biDTrE?e=7iR6ej). Esta sección resume lo que agrega el Sprint 3: sus objetivos, las técnicas de cada nivel, cómo se hacen las **pruebas de reconocimiento** (aleatorias y de exploración sistemática) y el **análisis de desempeño**, y el estado de cada objetivo al cierre.

| Sección | Contenido |
|---|---|
| [Objetivos](#objetivos) | OBJ01 a OBJ09 y su estado al cierre |
| [Técnicas, niveles y tipos de prueba](#técnicas-niveles-y-tipos-de-prueba) | Qué técnica se usa en cada nivel y qué objetivo cubre |
| [Trazabilidad por historia de usuario](#trazabilidad-por-historia-de-usuario) | Qué pruebas cubren cada HU |
| [Distribución del esfuerzo](#distribución-del-esfuerzo) | Diagrama de Gantt del sprint |
| [Pruebas E2E de todas las historias](#pruebas-e2e-de-todas-las-historias-de-usuario) | Inventario de los 53 escenarios, de HU00 a HU15 |
| [Pruebas E2E del sprint](#pruebas-e2e-del-sprint) | Escenarios de HU08, HU09 y HU15 |
| [Regresión entre versiones](#regresión-entre-versiones) | v1.1.0 → v2.2.0 → develop |
| [Pruebas de reconocimiento](#pruebas-de-reconocimiento-aleatorias-y-de-exploración-sistemática) | Plan, herramientas, resultados y limitaciones de Monkey (aleatorias) y DroidBot (exploración sistemática) |
| [Revisión de accesibilidad](#revisión-de-accesibilidad) | Accessibility Scanner, TalkBack y fuente ampliada |
| [Análisis de desempeño](#análisis-de-desempeño) | Plan del perfilamiento, indicadores, criterios y resultados |

### Objetivos

| Objetivo | Qué mide | Estado al cierre (27/11) |
|---|---|---|
| OBJ01 · Cobertura de criterios con pruebas unitarias y de integración | Cada criterio de aceptación con al menos una prueba automatizada, con TDD | ✅ HU08 ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)), HU09 ([#112](https://github.com/dnunezd/IngSoftAppMobile/pull/112)) y HU15 ([#114](https://github.com/dnunezd/IngSoftAppMobile/pull/114)) integradas con sus pruebas; lint y pruebas unitarias en la CI de cada PR |
| OBJ02 · Interfaz y navegación con Compose Test | Todos los estados visibles y rutas de navegación de las historias del sprint | ✅ En verde en la suite instrumentada de las tres historias |
| OBJ03 · E2E contra el backend real | Al menos 2 escenarios por historia, con evidencia en PDF | ✅ 13 escenarios: 7 de FN08, 3 de FN09 y 3 de FN15 ([#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)), con su PDF en `docs/pruebas/sprint-3/HUxx/e2e/` |
| OBJ04 · Compatibilidad en versiones de Android | Suite instrumentada y verificación manual en al menos dos entornos, incluida la API 23 | ✅ Suite completa en el Nexus 5X (API 23), el Pixel 8 (API 34) y el Motorola Edge 30 (Android 14), en los PR [#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116) y [#120](https://github.com/dnunezd/IngSoftAppMobile/pull/120) |
| OBJ05 · Reporte de resultados y defectos | Resultados en el repositorio y defectos como issues | ✅ Resultados por historia en `docs/pruebas/sprint-3/`; los hallazgos del perfilamiento siguen como issues ([#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108) a [#111](https://github.com/dnunezd/IngSoftAppMobile/issues/111)) |
| OBJ06 · Regresión funcional de las iteraciones 1 a 3 | E2E de HU00 a HU15 en verde al cierre | ✅ Última corrida el 25/11 sobre develop (`827d420`), que ya incluye las 9 HU: sin regresiones ([página](Sprint-3-Regresion), [#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)) |
| OBJ07 · Pruebas de reconocimiento | Aleatorias con Monkey y exploración sistemática con DroidBot, sin cierres ni ANR sin issue | ✅ Dos corridas en el Motorola Edge 30 (22/11 y 27/11). La del 27/11 alcanzó las 9 HU con DroidBot y envió 27.392 eventos con Monkey, con 0 crashes y 0 ANR ([plan y resultados](#pruebas-de-reconocimiento-aleatorias-y-de-exploración-sistemática)) |
| OBJ08 · Revisión de accesibilidad | Accessibility Scanner en el 100 % de las pantallas, con TalkBack y fuente ampliada | ✅ Todas las pantallas: las de los Sprints 1 y 2 ([#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113)) y las de HU08, HU09 y HU15 ([#120](https://github.com/dnunezd/IngSoftAppMobile/pull/120)) ([página](Sprint-3-Accesibilidad)) |
| OBJ09 · Análisis de desempeño | Memoria, CPU, red e hilos de todas las historias en tres dispositivos físicos, antes y después de las micro-optimizaciones | ✅ Nueve HU en tres dispositivos físicos y un emulador, sin ANR y sin HU que empeore ([plan](#análisis-de-desempeño) y [análisis](Sprint-3-Perfilamiento)) |

### Técnicas, niveles y tipos de prueba

| Nivel | Tipo | Técnica | Herramienta | Objetivo |
|---|---|---|---|---|
| Unitario | Caja blanca, funcional, positivas y negativas | TDD sobre cada criterio de aceptación, con partición de equivalencia por respuesta del backend (datos, vacío, 404, 5xx, sin conexión) | JUnit 4, coroutines-test | OBJ01 |
| Integración | Caja negra, funcional | Repositorio y `ServiceAdapter` contra un servidor simulado | MockWebServer | OBJ01 |
| Integración | Caja negra, funcional | Estados visibles, navegación y rotación con repositorios falsos | Compose Test | OBJ02 |
| Sistema | Caja negra, funcional, positivas | E2E contra BackVynils real en dispositivo físico, con evidencia en PDF | Compose Test, `EvidenciaE2E` | OBJ03 |
| Sistema | Caja negra, funcional, negativas | E2E de fallas que el backend real no provoca (caído, error del servidor) | Compose Test, MockWebServer | OBJ01 |
| Sistema | Caja negra, funcional | Suite instrumentada en tres entornos, incluida la API 23 | Nexus 5X, Pixel 8, Motorola Edge 30 | OBJ04 |
| Sistema | Caja negra, funcional y visual | Regresión: las E2E de cada versión, comparando su resultado y sus capturas paso a paso | Scripts de `herramientas/regresion-visual` | OBJ06 |
| Sistema | Caja negra, no funcional (robustez) | **Reconocimiento aleatorio**: eventos al azar por lotes de semillas fijas | Monkey de Android | OBJ07 |
| Sistema | Caja negra, funcional y no funcional | **Reconocimiento por exploración sistemática** en profundidad, con guion de Coleccionista | DroidBot | OBJ07 |
| Aceptación | Caja negra, no funcional (accesibilidad) | Revisión de cada pantalla con escáner, lector de pantalla y fuente al 200 % | Accessibility Scanner, TalkBack | OBJ08 |
| Sistema | Caja blanca, no funcional (desempeño) | **Análisis estático** para encontrar micro-optimizaciones | Lint, Inspect Code | OBJ09 |
| Sistema | Caja negra, no funcional (desempeño) | **Perfilamiento** de un recorrido fijo por HU, antes y después de las micro-optimizaciones | Android Studio Profiler | OBJ09 |
| Aceptación | Caja negra, funcional | Verificación manual de cada historia y exploración de los revisores de cada PR, con defectos como issues | — | OBJ04, OBJ05 |

### Trazabilidad por historia de usuario

✅ cubierta · ◐ cubierta en parte (ver la nota) · — no aplica o no alcanzada

| HU | E2E (escenarios) | Regresión | Monkey | DroidBot | Accesibilidad | Desempeño |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| HU00 · Ingreso | ✅ 3 | ✅ | ✅ | ✅ | ✅ | ✅ ¹ |
| HU01 · Catálogo de álbumes | ✅ 5 | ✅ | ✅ | ✅ | ✅ | ✅ |
| HU02 · Detalle de álbum | ✅ 3 | ✅ | ✅ | ✅ | ✅ | ✅ |
| HU03 · Listado de artistas | ✅ 7 | ✅ | ✅ | ✅ | ✅ | ✅ |
| HU04 · Detalle de artista | ✅ 7 | ✅ | ✅ | ✅ | ✅ | ✅ |
| HU07 · Crear álbum | ✅ 7 | ✅ | — | ◐ ² | ✅ | ✅ |
| HU08 · Agregar canción | ✅ 7 | ³ | — | ◐ ² | ✅ | ✅ |
| HU09 · Comentar álbum | ✅ 3 | ³ | — | ◐ ² | ✅ | ✅ |
| HU10 · Artistas favoritos | ✅ 8 | ✅ | — | ✅ | ✅ | ✅ |
| HU15 · Álbum a un artista | ✅ 3 | ³ | — | ◐ ² | ✅ | ✅ |

1. Todos los recorridos del perfilamiento pasan por el ingreso y la pantalla de inicio.
2. DroidBot abrió el formulario o la ventana, pero no completó el envío (ver las [limitaciones](#limitaciones-y-cómo-se-cubren)). El envío lo cubren las E2E.
3. Son nuevas en el Sprint 3: no hay una versión anterior con qué compararlas. Sus E2E están en verde en develop (OBJ03).

Las pruebas unitarias y de interfaz cubren todas las HU: su detalle por criterio está en `docs/pruebas/sprint-N/HUxx/`.

### Distribución del esfuerzo

![Distribución de esfuerzo del Sprint 3](images/gantt-sprint-3.png)

La primera semana se dedicó a implementar con TDD las tres historias, a corregir los hallazgos de accesibilidad y a evaluar y ejecutar las herramientas de reconocimiento. HU08 quedó parcial: las mejoras pedidas en la revisión de su PR se hicieron al inicio de la semana 8, junto con los E2E de las tres historias, la regresión funcional de todas las historias, la segunda corrida de reconocimiento, el perfilamiento y el release final v3.1.0. La versión [v3.0.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.0.0), con HU09 y HU15, se entregó al cierre de la semana 7.

### Pruebas E2E de todas las historias de usuario

Todas las historias del MVP tienen pruebas E2E automatizadas con Compose Test, que interopera con Espresso. Cada prueba recorre la app desde el ingreso, como lo haría la persona. Son **53 escenarios**:

- **Contra BackVynils real** (local, en Docker): los flujos completos y las validaciones.
- **Con `MockWebServer`:** las fallas que el backend real no provoca a voluntad (backend caído y error del servidor).

Cada escenario guarda su evidencia en PDF con `EvidenciaE2E`. La suite completa corre en el Nexus 5X (API 23), el Pixel 8 (API 34) y el Motorola Edge 30, y es también la base de la regresión (OBJ06).

| Historia | Escenarios | Clase de prueba | Sprint | Evidencia |
|---|---|---|:---:|---|
| HU00 · Ingreso | `FN00-ESC01` a `ESC03` (3) | `EntryE2ETest` | 1 | [Inventario del Sprint 1](Sprint-1#inventario-pruebas-e2e---sprint-1) |
| HU01 · Catálogo de álbumes | `FN01-ESC01` a `ESC05` (5) | `CatalogE2ETest` | 1 | [Inventario del Sprint 1](Sprint-1#inventario-pruebas-e2e---sprint-1) |
| HU02 · Detalle de álbum | `FN02-ESC01` a `ESC03` (3) | `AlbumDetailE2ETest`, `AlbumDetailBackendRealTest` | 1 | [Inventario del Sprint 1](Sprint-1#inventario-pruebas-e2e---sprint-1) |
| HU03 · Listado de artistas | `FN03-ESC01` a `ESC07` (7) | `ArtistsE2ETest` | 1 | [Inventario del Sprint 1](Sprint-1#inventario-pruebas-e2e---sprint-1) |
| HU04 · Detalle de artista | `FN04-ESC01` a `ESC07` (7) | `ArtistDetailE2ETest` | 2 | [`sprint-2/HU04`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/docs/pruebas/sprint-2/HU04) (7 PDF) |
| HU07 · Crear álbum | `FN07-ESC01` a `ESC07` (7) | `CreateAlbumE2ETest` | 2 | [`sprint-2/HU07`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/docs/pruebas/sprint-2/HU07) (7 PDF) |
| HU08 · Agregar canción | `FN08-ESC01` a `ESC07` (7) | `AddTrackE2ETest` | 3 | [`sprint-3/HU08`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/docs/pruebas/sprint-3/HU08) (7 PDF) |
| HU09 · Comentar álbum | `FN09-ESC01` a `ESC03` (3) | `AddCommentE2ETest` | 3 | [`sprint-3/HU09`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/docs/pruebas/sprint-3/HU09) (3 PDF) |
| HU10 · Artistas favoritos | `FN10-ESC01` a `ESC08` (8) | `FavoriteArtistsE2ETest` | 2 | [`sprint-2/HU10`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/docs/pruebas/sprint-2/HU10) (8 PDF) |
| HU15 · Álbum a un artista | `FN15-ESC01` a `ESC03` (3) | `AssociateAlbumE2ETest` | 3 | [`sprint-3/HU15`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/docs/pruebas/sprint-3/HU15) (3 PDF) |
| **Total** | **53** | | | |

Además, cinco clases `*SinConexionE2ETest` prueban el uso sin conexión, con lo guardado en Room. Cubren el selector de coleccionistas (HU00), el catálogo (HU01), el detalle de álbum (HU02), el listado de artistas (HU03) y los favoritos (HU10).

### Pruebas E2E del sprint

Las pruebas E2E del PR [#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116) siguen el formato de las de HU07 y HU10: un escenario por ID, evidencia en PDF y cambio de OpenSpec por historia. Por historia hay al menos tres escenarios: una validación o salida sin guardar, el flujo completo contra el backend real y el error con reintento. HU08 suma cuatro más (Visitante, cancelar, rotar y álbum eliminado); su detalle está en `docs/pruebas/sprint-3/HU08/README.md`.

| Historia | ESC01 (BackVynils) | ESC02 (BackVynils) | ESC03 (`MockWebServer`) |
|---|---|---|---|
| HU08 | Duración con formato inválido: error y "Guardar" deshabilitado hasta corregirla | Formulario completo, "Canción agregada" y la canción en el detalle y en el backend | "Guardando...", error con los datos conservados y reintento |
| HU09 | Salir sin publicar, con y sin algo escrito ("¿Descartar comentario?") | Álbum y coleccionista en pantalla, calificación, "Comentario publicado" y el comentario en el detalle y en el backend | "Publicando...", error con lo escrito conservado y reintento |
| HU15 | Búsqueda sin resultados y "Cancelar" sin asociar | Ventana con "Ya asociado", búsqueda y selección, "Álbum asociado"; la banda conserva sus otros álbumes | Envío en curso, error con la ventana y la selección conservadas y reintento |

### Regresión entre versiones

La regresión de la v1.1.0 a la v2.2.0 y de la v2.2.0 a develop (`827d420`), con las E2E de cada versión y con un recorrido por adb, está en **[Regresión entre versiones](Sprint-3-Regresion)** (PR [#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)). Resultado al 25/11: ninguna prueba que pasaba deja de pasar y cada diferencia visual corresponde a algo planeado. Es la última corrida de la regresión: develop (`827d420`) ya incluye las 9 HU.

### Pruebas de reconocimiento (aleatorias y de exploración sistemática)

Las pruebas de reconocimiento recorren la app sin un guion fijo de pasos, para encontrar cierres inesperados (crashes) y bloqueos por falta de respuesta (ANR, Application Not Responding) que las pruebas guionadas no buscan. Se combinan dos técnicas:

- **Aleatorias**, con **Monkey de Android**: envía toques, gestos y texto al azar. Mide la robustez de la app ante entradas que nadie planeó.
- **Exploración sistemática**, con **DroidBot**: recorre las pantallas de forma ordenada y construye un mapa de estados y transiciones. Mide hasta dónde llega una exploración automática y si algún camino rompe la app.

#### Plan

| Aspecto | Monkey (aleatorias) | DroidBot (exploración sistemática) |
|---|---|---|
| Objetivo | 0 crashes y 0 ANR de la app ante eventos al azar | Alcanzar las 9 HU del MVP sin crashes ni ANR |
| Alcance | Todas las pantallas a las que se llega desde el ingreso | Todas las pantallas, con las funciones del Coleccionista |
| Configuración | Lotes de 1.000 eventos con semillas consecutivas (1001, 1002, …) hasta completar 30 minutos; 300 ms entre eventos (`--throttle 300`); sin teclas de sistema (`--pct-syskeys 0`); `--monitor-native-crashes`; la app fijada en pantalla (`am task lock`) para que no salga a otras apps | Estrategia en profundidad (`dfs_greedy`), 30 minutos, un evento cada 2 s y permisos concedidos (`-grant_perm`). Un parche de una línea corrige su desplazamiento (scroll), que no movía la pantalla |
| Guion | — | `guion_9hu.json`: entra como Coleccionista (Manolo Bellon); en el inicio abre álbumes o artistas (45 % cada uno) y, cuando ve una acción del Coleccionista, la toca con una probabilidad: "Crear álbum" 15 %, "Agregar canción" 30 %, "Comentar álbum" 30 %, "Agregar Favorito" 30 % y "Agregar álbum" 35 % |
| Evidencia | Un script propio toma una captura cada 4 s y genera un reporte HTML; las capturas se clasifican por pantalla y HU | Mapa navegable de estados y transiciones en HTML, con una captura por estado, y el registro de eventos |
| Detección de fallas | `CRASH` o `ANR` en la salida de cada lote, y `FATAL EXCEPTION` o `ANR in` del paquete en el logcat | `FATAL EXCEPTION` o `ANR in` del paquete en el logcat |
| Si hay una falla | Issue con la semilla y el comando: con la misma semilla Monkey repite exactamente la misma secuencia | Issue con el estado, el evento y la captura del mapa |

**Entorno común:**
- **Dispositivo:** Motorola Edge 30 (Android 14), físico.
- **App:** compilada desde develop con otro identificador (`com.example.vinilos.revision`), para instalarla junto a la app original sin reemplazarla.
- **Backend:** una instancia propia de BackVynils en Docker con los datos de ejemplo, separada del backend compartido, porque las herramientas crean comentarios, favoritos y otros datos. Se conecta con `adb reverse`.
- **Ajustes del dispositivo:** se respaldan antes (teclado, accesibilidad, rotación) y se restauran al terminar.

**Criterio de salida:** 0 crashes y 0 ANR de la app sin issue abierto, y cada HU alcanzada por alguna de las dos herramientas o cubierta por otra prueba declarada.

**Cuándo:** al cierre de la semana 7 (22/11), con las HU integradas a esa fecha, y al cierre de la semana 8 (27/11), con las 9 HU en develop.

#### Por qué estas herramientas

Antes de ejecutarlas se evaluaron tres rippers en los emuladores Pixel 8 (API 34) y Nexus 5X (API 23), con la misma instancia de BackVynils.

| Herramienta | ¿Corre tal cual? | Historias alcanzadas | Decisión |
|---|---|:---:|---|
| RIP (The Software Design Lab) | No: se cuelga en Android 14 y falla al instalar con el adb actual, también en API 23 | 3 de 9, con tres parches | Descartada |
| DroidBot | Sí, pero sus desplazamientos no mueven la pantalla (parche de una línea) | 8 de 9, con guion | **Elegida** |
| Fastbot2 (ByteDance) | Sí | 6 de 9, guiado | Alternativa: no llega a las funciones del Coleccionista ni genera un mapa de pantallas |
| Monkey de Android | Sí, viene con el SDK | — | **Elegida** para las aleatorias: reproducible por semilla |

#### Resultados

| | 22/11 (semana 7) | 27/11 (semana 8) |
|---|---|---|
| App | develop con HU09 y HU15 | develop (`d7c6034`) con las 9 HU |
| **DroidBot** | 20 min · 8 de 9 HU · 25 estados | 29 min · **9 de 9 HU** (más el ingreso) · 26 estados y 48 transiciones · 173 eventos (146 toques, 16 desplazamientos y 4 textos, entre otros) |
| **Monkey** | 20 min · 26 lotes (1001 a 1026) · 17.935 eventos · 293 capturas | 30 min · 35 lotes (1001 a 1035) · **27.392 eventos** · 443 capturas, todas dentro de la app |
| Crashes y ANR de la app | 0 y 0 | **0 y 0** |

Pantallas que alcanzó DroidBot el 27/11: ingreso, selector de coleccionista e inicio (HU00); catálogo (HU01); detalle de álbum (HU02); listado y detalle de artista (HU03 y HU04); formulario de crear álbum (HU07); formulario de agregar canción (HU08); comentar álbum (HU09); favorito agregado (HU10), y la ventana para asociar un álbum (HU15).

#### Limitaciones y cómo se cubren

| Limitación | Cómo se cubre |
|---|---|
| DroidBot abrió los formularios de HU07, HU08 y HU09, pero solo escribe su texto por defecto ("Hello World"), que no pasa las validaciones; abrió la ventana de HU15 sin asociar un álbum | El envío completo de esas HU lo cubren sus E2E contra el backend real (FN07, FN08, FN09 y FN15) |
| Monkey no pasa del Visitante: llegó a HU00 a HU04, y el 75 % de sus capturas (330 de 443) quedó en el listado de artistas. En 30 minutos no llegó a entrar como Coleccionista | Las funciones del Coleccionista las recorre DroidBot con su guion |
| Las dos herramientas corren en un solo dispositivo (Android 14) | La compatibilidad con otras versiones la cubre la suite instrumentada en API 23 y 34 (OBJ04) |

📂 **[Evidencias de las pruebas de reconocimiento (OneDrive)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgBfLLiZWErdR5fnQxU0xjs3AQ3vRuiBB17hDohT9Cwek1I?e=Mrv8AC)**: mapa de pantallas de DroidBot, reporte de Monkey con sus capturas, los resúmenes por HU, el guion, los scripts y el respaldo de los ajustes del dispositivo. Se sugiere descargar la carpeta para ver los reportes HTML con normalidad.
