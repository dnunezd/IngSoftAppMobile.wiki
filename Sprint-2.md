## Información Sprint 2

| Campo | Detalle |
|---|---|
| Fechas | **2026-11-02 a 2026-11-15** · semanas 5 y 6 · milestone [Sprint 2](https://github.com/dnunezd/IngSoftAppMobile/milestone/3) |
| Objetivo | Completar la consulta del detalle de un artista y habilitar las primeras acciones del coleccionista: marcar artistas favoritos y crear álbumes. |
| Historias y puntos | **13 puntos**<br>• [HU04](HU04) · Consultar el detalle de un artista · 3 puntos<br>• [HU07](HU07) · Crear un álbum · 5 puntos<br>• [HU10](HU10) · Agregar artistas favoritos · 5 puntos |
| Tablero e issues | • **Tablero:** [GitHub Projects](https://github.com/users/dnunezd/projects/1/views/1)<br>• **Tareas T04, T07 y T10:** [milestone Sprint 2](https://github.com/dnunezd/IngSoftAppMobile/milestone/3) (22 issues cerrados)<br>• **Micro-optimizaciones:** [#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97) a [#101](https://github.com/dnunezd/IngSoftAppMobile/issues/101)<br>• **Calidad y rendimiento:** [#105](https://github.com/dnunezd/IngSoftAppMobile/issues/105) a [#107](https://github.com/dnunezd/IngSoftAppMobile/issues/107) |
| Versión entregada | **[v2.2.0 – Sprint 2 (Week 6)](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v2.2.0)** · `versionName` 2.2.0 · `versionCode` 5 · Android 6.0 o superior<br>• **Incluye:** HU04, HU07 y HU10 completas, consultas sin conexión con Room y micro-optimizaciones.<br>• **Releases anteriores del sprint:** [v2.0.0 (Week 5)](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v2.0.0), con HU04 y la parte 1 de HU07 · [v2.1.0 (Week 6)](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v2.1.0), línea base del perfilamiento. |
| APK de la aplicación | 📦 **[Descargar `vinilos-v2.2.0.apk`](https://github.com/dnunezd/IngSoftAppMobile/releases/download/v2.2.0/vinilos-v2.2.0.apk)** (adjunto al release v2.2.0)<br>• **Backend:** BackVynils local (`http://localhost:3000/`), porque el desplegado de los tutores responde `500` (verificado el 15/11/2026).<br>• **Para usarlo:** levantar BackVynils con Docker ([README, opción B](https://github.com/dnunezd/IngSoftAppMobile#opción-b-backend-local-con-docker)) y ejecutar `adb reverse tcp:3000 tcp:3000` con el teléfono o el emulador conectado. |
| Arquitectura | [Decisiones de diseño y diagramas](#arquitectura): componentes, paquetes, clases y secuencia |
| Estrategia de pruebas | [Estrategia de pruebas del Sprint 2 (Word)](https://uniandes-my.sharepoint.com/:w:/g/personal/ma_morap1_uniandes_edu_co/IQAiG90_uju1RJnlNqklWpknATpIJX1v4HtSE6_3_biDTrE?e=a8DJSb) |
| Pruebas E2E del sprint | Un PDF de evidencia por escenario.<br>• **HU04:** `FN04-ESC01` a `ESC07` ([#84](https://github.com/dnunezd/IngSoftAppMobile/pull/84)) · Motorola Edge 30 (Android 14), emulador Pixel 8 (API 34) y emulador Nexus 5X (API 23)<br>• **HU07:** `FN07-ESC01` a `ESC07` ([#85](https://github.com/dnunezd/IngSoftAppMobile/pull/85)) · los mismos tres dispositivos<br>• **HU10:** `FN10-ESC01` a `ESC08` ([#90](https://github.com/dnunezd/IngSoftAppMobile/pull/90)) · emulador Pixel 8 (API 34)<br>• **Pruebas unitarias:** [resultado de la CI en cada PR](#evidencias-de-pruebas-unitarias-en-github-actions-por-pr)<br>• **Evidencias:** [Inventario de pruebas E2E](https://uniandes-my.sharepoint.com/:x:/g/personal/ma_morap1_uniandes_edu_co/IQCMtBNA2vLmRYdOSdQH-DiyARfhYOd75t1h_caLU00vBlE?e=t9Uj2j) |
| Calidad: Lint e Inspect Code | [Revisión de calidad con Lint e Inspect Code](#revisión-de-calidad-con-lint-e-inspect-code) |
| Perfilamiento y micro-optimizaciones | • **Análisis:** [Análisis general del perfilamiento](Sprint-2-Perfilamiento) (baseline vs latest)<br>• **Micro-optimizaciones:** [cuáles se aplicaron](Sprint-2-Perfilamiento#12-micro-optimizaciones-aplicadas) y [efecto medido de cada una](Sprint-2-Perfilamiento#4-efecto-de-cada-micro-optimización) (PR [#95](https://github.com/dnunezd/IngSoftAppMobile/pull/95))<br>• **Buenas prácticas:** [memoria y hilo principal (ANR)](#buenas-prácticas-de-memoria-y-para-evitar-anr)<br>• 📂 **[Resultados completos (SharePoint)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgDWd6d1zDehTbhiFewDNDv8Aak9sX0i7pBva4-fLI0ytKQ?e=0ZXPBX)** |
| Retrospectivas | • **Sprint 1:** [Retrospectiva](#retrospectiva-sprint-1), [Burndown Chart](#burndown-chart-sprint-1) y [reflexión sobre la estimación](Sprint-1#reflexión-sobre-la-estimación-del-sprint-1)<br>• **Sprint 2:** [Retrospectiva](#retrospectiva-sprint-2) |

## Retrospectiva Sprint 1

Haciendo [click aquí](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-1#retrospectiva-sprint-1), podrán consultar la retrospectiva del Sprint 1, en la que recopilamos los principales puntos conversados durante la reunión, las situaciones que identificamos como equipo y las oportunidades de mejora que propusimos para seguir fortaleciendo nuestra forma de trabajo en los próximos sprints.

## Burndown Chart Sprint 1

Para consultar el análisis del Burndown Chart del Sprint 1, donde se revisan los resultados obtenidos, las situaciones que afectaron su comportamiento y las oportunidades de mejora identificadas para el siguiente sprint, pueden hacer [click aquí](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-1#an%C3%A1lisis-del-burndown-chart--sprint-1)

La reflexión sobre la estimación del Sprint 1 (puntos planeados frente a entregados, velocidad y ajustes para el Sprint 2) está en [Sprint 1 → Reflexión sobre la estimación](Sprint-1#reflexión-sobre-la-estimación-del-sprint-1).

## Historias de usuario del sprint 2

| Historia | Nombre | Puntos |
|---|---|---|
| [HU04](HU04) | Consultar la información detallada de un artista | 3 |
| [HU10](HU10) | Agregar artistas favoritos | 5 |
| [HU07](HU07) | Crear un álbum | 5 |

## Tareas del sprint 2

| Id | Tarea | Tipo | Responsable | Issue |
|---|---|---|---|---|
| T04-2 | Implementar consumo de músico, banda y premios | Desarrollo | Daniel Nuñez | [#25](https://github.com/dnunezd/IngSoftAppMobile/issues/25) |
| T04-3 | Implementar la pantalla del detalle del artista y su lógica | Desarrollo | Daniel Nuñez | [#26](https://github.com/dnunezd/IngSoftAppMobile/issues/26) |
| T04-4 | Integrar la navegación desde el listado y hacia el álbum | Desarrollo | Daniel Nuñez | [#27](https://github.com/dnunezd/IngSoftAppMobile/issues/27) |
| T04-5 | Pruebas E2E del detalle del artista | Prueba | Michael Mora | [#28](https://github.com/dnunezd/IngSoftAppMobile/issues/28) |
| T04-6 | Actualizar la wiki y los mockups de HU04 | Documentación | Daniel Nuñez | [#29](https://github.com/dnunezd/IngSoftAppMobile/issues/29) |
| T10-2 | Implementar consumo de coleccionista y favoritos | Desarrollo | Lorena Nossa | [#30](https://github.com/dnunezd/IngSoftAppMobile/issues/30) |
| T10-3 | Implementar el botón de favorito en el detalle del artista | Desarrollo | Lorena Nossa | [#31](https://github.com/dnunezd/IngSoftAppMobile/issues/31) |
| T10-4 | Implementar los mensajes de confirmación y de error | Desarrollo | Lorena Nossa | [#32](https://github.com/dnunezd/IngSoftAppMobile/issues/32) |
| T10-5 | Pruebas E2E de artistas favoritos | Prueba | Michael Mora | [#33](https://github.com/dnunezd/IngSoftAppMobile/issues/33) |
| T10-6 | Pruebas de regresión visual y funcional de HU10. **No se hará** (decisión del equipo) | Prueba | Michael Mora | [#34](https://github.com/dnunezd/IngSoftAppMobile/issues/34) |
| T10-7 | Actualizar la wiki y los mockups de HU10 | Documentación | Lorena Nossa | [#35](https://github.com/dnunezd/IngSoftAppMobile/issues/35) |
| T07-2 | Implementar consumo de `POST /albums` | Desarrollo | Jeffrey Díaz | [#36](https://github.com/dnunezd/IngSoftAppMobile/issues/36) |
| T07-3 | Implementar el formulario de crear álbum y su lógica | Desarrollo | Jeffrey Díaz | [#37](https://github.com/dnunezd/IngSoftAppMobile/issues/37) |
| T07-4 | Integrar el acceso al formulario solo para el Coleccionista | Desarrollo | Jeffrey Díaz | [#38](https://github.com/dnunezd/IngSoftAppMobile/issues/38) |
| T07-5 | Pruebas E2E de crear álbum | Prueba | Michael Mora | [#39](https://github.com/dnunezd/IngSoftAppMobile/issues/39) |
| T07-6 | Pruebas de regresión visual y funcional de HU07. **No se hará** (decisión del equipo) | Prueba | Michael Mora | [#40](https://github.com/dnunezd/IngSoftAppMobile/issues/40) |
| T07-7 | Actualizar la wiki y los mockups de HU07 | Documentación | Jeffrey Díaz | [#41](https://github.com/dnunezd/IngSoftAppMobile/issues/41) |

Adicionalmente para el Sprint 2 se definieron tres issues orientados a identificar oportunidades de mejora en la aplicación Android, aplicar microoptimizaciones y evaluar su impacto en la calidad del código y el rendimiento.

1. **Análisis estático de código con Android Lint:** ejecutar Android Lint sobre el proyecto para identificar, clasificar y documentar posibles problemas de calidad, rendimiento, uso de recursos y buenas prácticas, estableciendo una línea base inicial.

   - [Issue 1 – Análisis estático con Android Lint](https://github.com/dnunezd/IngSoftAppMobile/issues/105)

2. **Análisis de rendimiento con CPU Profiler:** analizar el consumo de CPU, la actividad de los hilos y los tiempos de ejecución de las cinco historias de usuario seleccionadas, utilizando tres dispositivos físicos para identificar posibles cuellos de botella.

   - [Issue 2 – Análisis de rendimiento con CPU Profiler](https://github.com/dnunezd/IngSoftAppMobile/issues/106)

3. **Aplicación de microoptimizaciones y análisis comparativo:** utilizar los hallazgos de los dos análisis anteriores para implementar mejoras, repetir las pruebas y comparar los resultados iniciales y finales, determinando si hubo mejoras y justificando las conclusiones.

   - [Issue 3 – Aplicación de microoptimizaciones y análisis comparativo de resultados](https://github.com/dnunezd/IngSoftAppMobile/issues/107)

## Reuniones del sprint 2

Se mantienen las reuniones acordadas por el equipo: planeación (lunes 9:00 p. m., obligatoria), seguimiento (miércoles 9:00 p. m.), avances (viernes 9:00 p. m.) y trabajo colaborativo (sábado 9:00 a. m.). Las actas están en [Actas de reunión](Actas-de-reunión).

## Definición de terminado

1. Se cumplen todos los criterios de aceptación de la historia.
2. El proyecto compila sin errores, el análisis estático (lint) no reporta problemas y las pruebas unitarias pasan.
3. Las pruebas E2E de la historia pasan contra el backend real.
4. La funcionalidad se probó en un emulador y no rompe las historias ya integradas.
5. Se manejan los estados de carga, vacío y error, la app no se cierra ante fallos de red o del servidor y la rotación de pantalla no pierde datos.
6. Los textos y las pantallas coinciden con los criterios de aceptación y con el wireframe.
7. Cada Pull Request fue revisado por al menos dos miembros del equipo y se integró con *squash and merge* a `develop`.
8. El Pull Request enlaza su issue (`Closes #n`) y explica qué cambia y cómo probarlo.
9. La wiki y los mockups de la historia están actualizados y los issues están en Done.
10. Al cierre del sprint hay una versión instalable (APK) etiquetada en `main` y la retrospectiva está completa.

## Arquitectura

La arquitectura se mantiene: sigue siendo **MVVM** con **Repository** y el **Service Adapter** como único acceso al backend (ver la [arquitectura del Sprint 1](Sprint-1#arquitectura) para las capas, las convenciones UML y la base común). Este sprint agrega cuatro novedades: **la primera escritura sobre el backend** (crear álbum y agregar favorito, con `POST`), **un detalle que combina varios recursos** (artista con sus premiaciones), **una caché local con Room** para que las consultas de lectura se vean sin conexión, y **escribir en esa caché solo lo que cambió**, apoyándose en la versión (`ETag`) de cada respuesta y en una caché HTTP. Las pantallas siguen sin estado: `Navegación` lee la `Sesión` y les indica si deben mostrar las acciones del Coleccionista.

Room guarda la última respuesta de cada consulta de lectura: catálogo y detalle de álbumes, coleccionistas, listado de artistas, detalle de cada artista abierto y favoritos confirmados. El backend sigue siendo la fuente de verdad: Room solo guarda lo que el backend devuelve, y las escrituras (crear un álbum, agregar un favorito) siguen necesitando conexión. La caché se adoptó primero para el catálogo (cambio `add-cache-catalogo`) y se extendió a las demás consultas (`add-cache-consultas`).

La capa de datos también cambió de forma: cada repositorio es una **interfaz** con su implementación (`AlbumRepository` y `AlbumRepositoryImpl`, y lo mismo para artistas, coleccionistas y favoritos), y las implementaciones reciben su DAO (opcional) y un `CoroutineDispatcher` por constructor. Retrofit y Room hacen su I/O en sus propios hilos; lo que corre en el dispatcher (`Dispatchers.Default` por defecto) es el trabajo de CPU, como convertir, ordenar y comparar, así que los repositorios se pueden llamar desde el hilo principal sin bloquearlo.

A las tecnologías del Sprint 1 se suman **Room 2.8.5** y **KSP 2.3.10**. Con ellas el proyecto subió a **Kotlin 2.4.21** (el Sprint 1 usaba Kotlin 1.9), junto con AGP 9.5.1, Retrofit 3.0.0 y OkHttp 5.5.1; las versiones están en `gradle/libs.versions.toml`.

### Decisiones de diseño del Sprint 2

| Tema | Lo que hace el backend | Decisión de la app |
|---|---|---|
| Músico o banda (HU04) | Son dos recursos: `GET /musicians/{id}` y `GET /bands/{id}` | El listado (HU03) ya conoce el tipo (`ArtistType`); la navegación pasa el id y el tipo, y el repositorio elige el endpoint |
| Premios (HU04) | Los recursos del artista traen `performerPrizes` solo con id y fecha | Si el artista tiene alguna, el repositorio consulta `GET /performerprizes` y cruza el id de cada premiación para obtener el nombre y la organización del premio. Todo va en una sola llamada al adaptador: si falla la de premiaciones, falla el detalle, porque "Sin premios" sería falso |
| Favoritos (HU10) | Se agregan con `POST /collectors/{id}/musicians/{musicianId}` o `/bands/{bandId}`; la lista sale de `GET /collectors/{id}/performers`. No comprueba si ya era favorito | La app consulta primero si el artista ya es favorito y, si lo es, muestra "Ya es favorito" sin ofrecer agregarlo. Si el `POST` responde 404, el repositorio señala `ArtistaNoDisponible` |
| Quitar favorito | `DELETE` responde 204 pero **no elimina** el favorito (defecto del backend) | HU10 solo agrega; no se ofrece quitar. Se registra como issue del backend, no de la app |
| Crear álbum (HU07) | `POST /albums` responde 200 con el álbum; datos inválidos responden 400. Género y disquera son valores fijos | La app valida los campos obligatorios y la URL de la portada antes de enviar y limita género (Classical, Salsa, Rock, Folk) y disquera (Sony Music, EMI, Discos Fuentes, Elektra, Fania Records) a listas desplegables. El álbum que devuelve el backend se guarda de inmediato en Room, para que el catálogo lo muestre sin esperar `GET /albums` |
| Consultas sin conexión (Room) | El backend desplegado se duerme, y la app corta cada consulta a los 10 s, así que la primera apertura podía terminar en error | Cada pantalla de lectura pide primero lo guardado y después consulta el backend. Si la consulta sale bien, lo guardado queda igual a la respuesta, así que un registro borrado en el backend desaparece. Si falla, se conserva lo guardado con un aviso breve ("No pudimos actualizar el catálogo", y su equivalente en el detalle de artista); la pantalla de error queda solo para cuando no hay nada guardado. El orden se sigue calculando en Kotlin, porque SQLite no ignora tildes. Si la base local falla, la pantalla sigue solo con la red |
| Detalle de álbum y del artista guardados | `GET /albums` ya trae canciones, intérpretes y comentarios | El catálogo y los detalles de álbum se guardan con la misma respuesta de `GET /albums`. El detalle de un artista se guarda solo cuando se abre. Un 404 borra lo guardado de ese registro y lleva a la pantalla de error aunque hubiera algo guardado |
| Esquema de la caché | No aplica | La base es una caché que la siguiente consulta vuelve a llenar, así que un cambio de esquema la borra en lugar de migrar datos (`fallbackToDestructiveMigration`). Va en la versión 2 y exporta su esquema en `app/schemas/` |
| Escribir solo lo que cambió | Cada respuesta `GET` trae una cabecera `ETag` | Cada repositorio recuerda en memoria las filas que escribió en cada tabla (`CopiaTabla`) y la `ETag` de cada consulta (`Versiones`). Con la misma versión no compara ni escribe; si el contenido cambió, guarda solo las filas nuevas o modificadas y borra las que ya no llegan, todo en una transacción por consulta. Sin saber qué hay guardado (al abrir la app o tras un fallo de escritura), reemplaza la tabla entera. Toda escritura pasa por un único punto protegido con un `Mutex` |
| Caché HTTP | Responde 304 sin cuerpo si la `ETag` no cambió | El cliente de red guarda las respuestas en `cacheDir/http` (10 MiB) y un interceptor las revalida siempre (`max-age=0`): una consulta repetida envía `If-None-Match` y, si nada cambió, el backend responde 304. Sin conexión la consulta falla como antes y cada pantalla muestra lo que guardó Room. Sin carpeta de caché (pruebas), el cliente no guarda nada |
| Errores del servidor | Un recurso inexistente responde 404 | El `ServiceAdapter` traduce los fallos a `ErrorDeCarga` y, para un 404, a `RecursoNoEncontrado` (que sigue siendo un `ErrorDeCarga`). Cada repositorio decide qué hace con él: `AlbumRepository` lo vuelve `AlbumNoDisponible` (HU02) y `FavoriteRepository`, `ArtistaNoDisponible` (HU10) |
| Imágenes sin conexión | Las portadas y fotos vienen de servidores externos al backend | Room guarda solo la URL. Las imágenes quedan en la caché de disco de Coil (`image_cache`, 2 % del espacio disponible), que `VinilosApplication` declara como `ImageLoaderFactory`: sin conexión se ven las ya descargadas y las demás muestran la imagen genérica. Es una carpeta distinta de la caché HTTP, porque OkHttp y Coil no pueden compartirla |

### Diagrama de componentes

Se mantiene la agrupación por entidad: HU04 y HU10 se agregan a la entidad de artistas y de coleccionistas, y HU07 a la de álbumes. La pantalla de artistas usa el `ViewModel` de favoritos, que pertenece a la entidad de coleccionistas porque el recurso que consulta es `/collectors`; su repositorio, `FavoriteRepository`, es propio. Con Room, la capa Model suma la base local: cada repositorio guarda y lee sus consultas a través de su DAO, y ningún otro componente conoce la base. El cliente de red del `ServiceAdapter` suma la caché HTTP.

```mermaid
flowchart TB
    subgraph APP["«component» App Vinilos"]
        direction TB
        subgraph V["«layer» View"]
            NAV["«component»<br/>Navegación"]
            V_ALB["«component»<br/>Pantallas de álbumes<br/>HU01 · HU02 · HU07"]
            V_COL["«component»<br/>Pantallas de coleccionistas<br/>HU00"]
            V_ART["«component»<br/>Pantallas de artistas<br/>HU03 · HU04 · HU10"]
        end
        subgraph VMS["«layer» ViewModel"]
            SES["«component»<br/>Sesión"]
            VM_ALB["«component»<br/>ViewModels de álbumes"]
            VM_COL["«component»<br/>ViewModels de coleccionistas<br/>HU00 · HU10"]
            VM_ART["«component»<br/>ViewModels de artistas"]
        end
        subgraph M["«layer» Model"]
            R_ALB["«component»<br/>AlbumRepository"]
            R_COL["«component»<br/>CollectorRepository"]
            R_FAV["«component»<br/>FavoriteRepository"]
            R_ART["«component»<br/>ArtistRepository"]
            I_SA(("Acceso al backend"))
            D_ALB["«component»<br/>AlbumDao"]
            D_COL["«component»<br/>ColeccionistaDao"]
            D_FAV["«component»<br/>FavoritoDao"]
            D_ART["«component»<br/>ArtistaDao"]
            SA["«component»<br/>ServiceAdapter"]
            DB_LOCAL[("«database»<br/>VinilosDb (Room)")]
            CACHE_HTTP[("«database»<br/>Caché HTTP")]
        end
        NAV -.->|«use»| SES
        V_ALB -.->|«use»| VM_ALB
        V_COL -.->|«use»| VM_COL
        V_ART -.->|«use»| VM_COL
        V_ART -.->|«use»| VM_ART
        VM_ALB -.->|«use»| R_ALB
        VM_COL -.->|«use»| R_COL
        VM_COL -.->|«use»| R_FAV
        VM_ART -.->|«use»| R_ART
        R_ALB -.->|/albums| I_SA
        R_COL -.->|/collectors| I_SA
        R_FAV -.->|favoritos| I_SA
        R_ART -.->|/musicians#nbsp;·#nbsp;/bands<br/>/performerprizes| I_SA
        R_ALB -..->|caché| D_ALB
        R_COL -..->|caché| D_COL
        R_FAV -..->|caché| D_FAV
        R_ART -..->|caché| D_ART
        I_SA --- SA
        D_ALB -.->|«use»| DB_LOCAL
        D_COL -.->|«use»| DB_LOCAL
        D_FAV -.->|«use»| DB_LOCAL
        D_ART -.->|«use»| DB_LOCAL
        SA -.->|«use»| CACHE_HTTP
    end
    I_REST(("API REST"))
    subgraph BACK["«subsystem» BackVynils"]
        direction TB
        API["«component»<br/>Servicios de Vinilos"]
        DB[("«database»<br/>Base de datos")]
        API -.->|«use»| DB
    end
    SA -.->|«use»| I_REST
    I_REST --- API
    CACHE_HTTP ~~~ I_REST
    DB_LOCAL ~~~ I_REST
```

| Entidad | Historias | View | ViewModel | Model | Estado |
|---|---|---|---|---|---|
| Coleccionistas | HU00 | `PantallaIngreso`, `PantallaColeccionistas`, `PantallaInicio` | `CollectorsViewModel` | `CollectorRepository` → `GET /collectors`; selector guardado con `ColeccionistaDao` (Room) | En `develop` |
| Coleccionistas | HU10 | Botón de favorito en `PantallaDetalleArtista` | `FavoritoViewModel` | `FavoriteRepository` → `GET /collectors/{id}/performers`, `POST /collectors/{id}/musicians/{musicianId}` y `/bands/{bandId}`; favoritos guardados con `FavoritoDao` (Room) | En `develop` |
| Álbumes | HU01, HU02 | `PantallaCatalogo`, `PantallaDetalleAlbum` | `AlbumsViewModel`, `AlbumViewModel` | `AlbumRepository` → `GET /albums`, `GET /albums/{id}`; catálogo y detalles guardados con `AlbumDao` (Room) | En `develop` |
| Álbumes | HU07 | `PantallaCrearAlbum` | `CrearAlbumViewModel` | `AlbumRepository` → `POST /albums` | En `develop` |
| Artistas | HU03 | `PantallaArtistas` | `ArtistsViewModel` | `ArtistRepository` → `GET /musicians`, `GET /bands`; listado guardado con `ArtistaDao` (Room) | En `develop` |
| Artistas | HU04 | `PantallaDetalleArtista` | `ArtistaDetalleViewModel` | `ArtistRepository` → `GET /musicians/{id}`, `GET /bands/{id}`, `GET /performerprizes`; detalle guardado con `ArtistaDao` (Room) | En `develop` |
| Compartidos | — | Navegación: `MainActivity`, `VinilosNavHost`, `Rutas` | Sesión: `SessionViewModel` | `ServiceAdapter` | En `develop` |

### Diagrama de paquetes

Las nuevas clases de las historias entran en los paquetes existentes. La caché con Room agrega un paquete, `data.local`, en la capa Model, que solo importa `data.repository`. Las dependencias siguen yendo hacia abajo, sin ciclos.

```mermaid
flowchart TB
    RAIZ["«package»<br/>com.example.vinilos"]
    subgraph V["«layer» View"]
        direction LR
        NAV["«package»<br/>navigation"]
        UI["«package»<br/>ui"]
    end
    subgraph VMS["«layer» ViewModel"]
        VM["«package»<br/>viewmodel"]
    end
    subgraph M["«layer» Model"]
        subgraph DATA["«package» data"]
            direction LR
            REPO["«package»<br/>repository"]
            REMOTE["«package»<br/>remote"]
            LOCAL["«package»<br/>local"]
            MODEL["«package»<br/>model"]
        end
    end
    RAIZ -.->|«import»| NAV
    NAV -.->|«import»| UI
    NAV -.->|«import»| VM
    UI -.->|«import»| VM
    VM -.->|«import»| REPO
    REPO -.->|«import»| REMOTE
    REPO -.->|«import»| LOCAL
    REPO -.->|«import»| MODEL
```

Como en el Sprint 1, se omiten las dependencias que no aportan a la lectura: todos los paquetes usan `data.model`, y la raíz y `navigation` importan los demás para crear las dependencias (la raíz también crea la base local y la caché HTTP).

| Paquete | Contenido nuevo del sprint |
|---|---|
| `ui` | Subpaquetes `artistas` (ahora también el detalle del artista y el botón de favorito) y `crear` (formulario de álbum nuevo). |
| `viewmodel` | `ArtistaDetalleViewModel`, `FavoritoViewModel` y `CrearAlbumViewModel`, con su estado (`ArtistaDetalleUiState`, `FavoritoUiState` y `CrearAlbumUiState`). |
| `data.repository` | Cada repositorio es una interfaz con su `*RepositoryImpl`. Se suma `FavoriteRepository` (HU10), y `ArtistRepository`, `CollectorRepository` y `AlbumRepository` se amplían con las consultas guardadas. `CopiaTabla` y `Versiones` llevan la cuenta de lo último escrito; `OrdenAlbumes` ordena sin distinguir tildes. |
| `data.remote` | `ArtistApi` (con `performerprizes`), `CollectorApi` (favoritos) y los DTO de artista, premiación, creación de álbum y favoritos. `ConVersion` lleva la `ETag` de cada respuesta y `AgenteDeUsuarioInterceptor` identifica a la app. `ServiceAdapter` suma la caché HTTP y `RecursoNoEncontrado`. |
| `data.local` (nuevo) | Caché con Room: seis entidades (`AlbumEntity`, `AlbumDetalleEntity`, `ColeccionistaEntity`, `ArtistaEntity`, `ArtistaDetalleEntity` y `FavoritoEntity`), cuatro DAO (`AlbumDao`, `ColeccionistaDao`, `ArtistaDao` y `FavoritoDao`), `VinilosDb`, `Conversores` (listas guardadas como JSON) y `CambiosDeTabla` (qué escribir en cada tabla). El esquema se exporta en `app/schemas/`. |
| `data.model` | `ArtistaDetalle` con `IntegranteArtista`, `AlbumArtista` y `PremioArtista`; `AlbumNuevo` y las listas de géneros y disqueras (`OpcionesAlbum`). |

### Diagramas de clases

Los diagramas muestran las clases nuevas de cada historia. La base común (`AppContainer`, `ServiceAdapter`, `Session`) conserva su papel: el `ServiceAdapter` ya es genérico y sirve igual para las escrituras. Los repositorios se dibujan como interfaz y, cuando importa, con su implementación; las dependencias de caché (DAO, dispatcher) se muestran en el diagrama de la caché.

#### Detalle de artista (HU04)

Sigue el patrón del detalle de álbum (HU02), con una diferencia: no tiene un estado propio para el 404. Un `RecursoNoEncontrado` lleva a `Error` aunque haya un detalle guardado, porque el artista ya no existe. La novedad es que el repositorio combina el recurso del artista con las premiaciones, que solo consulta si el artista tiene alguna.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class ArtistaDetalleViewModel {
        +uiState: StateFlow~ArtistaDetalleUiState~
        +reintentar() Unit
        +avisoMostrado() Unit
        -cargar() Unit
    }
    class ArtistaDetalleUiState {
        <<interface>>
    }
    class AuCargando["ArtistaDetalleUiState.Cargando"] {
        <<object>>
    }
    class AuExito["ArtistaDetalleUiState.Exito"] {
        <<dataclass>>
        +actualizando: Boolean
        +errorAlActualizar: Boolean
    }
    class AuError["ArtistaDetalleUiState.Error"] {
        <<object>>
    }
    class ArtistRepository {
        <<interface>>
        +obtenerDetalle(tipo: ArtistType, id: Int) Result~ArtistaDetalle~
        +obtenerDetalleGuardado(tipo: ArtistType, id: Int) ArtistaDetalle?
    }
    class ArtistRepositoryImpl
    class ServiceAdapter
    class ArtistApi {
        <<interface>>
        +getMusician(id: Int) Response~ArtistaDetalleDto~
        +getBand(id: Int) Response~ArtistaDetalleDto~
        +getPerformerPrizes() Response~List~PremiacionDto~~
    }
    class ArtistaDetalle {
        <<dataclass>>
        +id: Int
        +nombre: String
        +imagen: String?
        +descripcion: String?
        +tipo: ArtistType
        +fecha: String?
    }
    class IntegranteArtista {
        <<dataclass>>
    }
    class AlbumArtista {
        <<dataclass>>
    }
    class PremioArtista {
        <<dataclass>>
        +nombre: String
        +organizacion: String
        +fecha: String?
    }

    ViewModel <|-- ArtistaDetalleViewModel
    ArtistaDetalleViewModel ..> ArtistaDetalleUiState : «create»
    ArtistaDetalleUiState <|.. AuCargando
    ArtistaDetalleUiState <|.. AuExito
    ArtistaDetalleUiState <|.. AuError
    AuExito --> "1" ArtistaDetalle : +detalle
    ArtistaDetalleViewModel --> "1" ArtistRepository : -repositorio
    ArtistRepository <|.. ArtistRepositoryImpl
    ArtistRepositoryImpl --> "1" ServiceAdapter : -adaptador
    ArtistRepositoryImpl --> "1" ArtistApi : -api
    ArtistRepositoryImpl ..> ArtistaDetalle : «create»
    ArtistaDetalle *-- "0..*" IntegranteArtista : +integrantes
    ArtistaDetalle *-- "0..*" AlbumArtista : +albumes
    ArtistaDetalle *-- "0..*" PremioArtista : +premios
```

#### Crear álbum (HU07)

Es la primera escritura de la app. El `ViewModel` guarda el formulario como un solo estado (`CrearAlbumUiState`), valida los campos obligatorios y la URL de la portada antes de enviarlo (`validarAlbum` devuelve el error de cada campo) y publica el resultado en `envio`. Si el servidor falla, el formulario se conserva.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class CrearAlbumViewModel {
        +uiState: StateFlow~CrearAlbumUiState~
        +cambiarNombre(valor: String) Unit
        +cambiarPortada(valor: String) Unit
        +cambiarFecha(millis: Long) Unit
        +cambiarGenero(valor: String) Unit
        +cambiarDisquera(valor: String) Unit
        +cambiarDescripcion(valor: String) Unit
        +crear() Unit
    }
    class CrearAlbumUiState {
        <<dataclass>>
        +nombre: String
        +portada: String
        +descripcion: String
        +fechaMillis: Long?
        +genero: String?
        +disquera: String?
        +errores: Map
        +intentosFallidos: Int
        +envio: EnvioAlbum
    }
    class EnvioAlbum {
        <<interface>>
    }
    class EaEditando["EnvioAlbum.Editando"] {
        <<object>>
    }
    class EaEnviando["EnvioAlbum.Enviando"] {
        <<object>>
    }
    class EaCreado["EnvioAlbum.Creado"] {
        <<dataclass>>
        +id: Int
    }
    class EaFallido["EnvioAlbum.Fallido"] {
        <<object>>
    }
    class CampoAlbum {
        <<enumeration>>
        Nombre
        Portada
        Fecha
        Genero
        Disquera
        Descripcion
    }
    class ErrorCampo {
        <<enumeration>>
        Obligatorio
        UrlInvalida
    }
    class AlbumNuevo {
        <<dataclass>>
        +nombre: String
        +portada: String
        +fechaLanzamientoMillis: Long
        +descripcion: String
        +genero: String
        +disquera: String
    }
    class AlbumRepository {
        <<interface>>
        +crearAlbum(album: AlbumNuevo) Result~Int~
    }
    class AlbumRepositoryImpl
    class ServiceAdapter
    class AlbumApi {
        <<interface>>
        +crearAlbum(album: CrearAlbumDto) AlbumDto
    }
    class CrearAlbumDto {
        <<DTO>>
    }

    ViewModel <|-- CrearAlbumViewModel
    CrearAlbumViewModel ..> CrearAlbumUiState : «create»
    CrearAlbumUiState --> "1" EnvioAlbum : +envio
    EnvioAlbum <|.. EaEditando
    EnvioAlbum <|.. EaEnviando
    EnvioAlbum <|.. EaCreado
    EnvioAlbum <|.. EaFallido
    CrearAlbumUiState --> "0..*" CampoAlbum : +errores
    CrearAlbumUiState --> "0..*" ErrorCampo : +errores
    CrearAlbumViewModel ..> AlbumNuevo : «create»
    CrearAlbumViewModel --> "1" AlbumRepository : -repositorio
    AlbumRepository <|.. AlbumRepositoryImpl
    AlbumRepositoryImpl --> "1" ServiceAdapter : -adaptador
    AlbumRepositoryImpl --> "1" AlbumApi : -api
    AlbumApi ..> CrearAlbumDto : «use»
```

#### Agregar artistas favoritos (HU10)

El `FavoritoViewModel` pertenece al detalle del artista y recibe el id del coleccionista, el del artista y su tipo. Al abrirlo comprueba si el artista ya es favorito, porque el backend no evita duplicados, y después solo permite agregarlo. No existe un estado para quitar, por el defecto del `DELETE` del backend. Si el artista ya no existe (404), el estado es `NoDisponible`.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class Exception["kotlin.Exception"]
    class FavoritoViewModel {
        +uiState: StateFlow~FavoritoUiState~
        +agregarFavorito() Unit
        +reintentarComprobacion() Unit
        +confirmacionMostrada() Unit
        -comprobar() Unit
    }
    class FavoritoUiState {
        <<interface>>
    }
    class FvComprobando["FavoritoUiState.Comprobando"] {
        <<object>>
    }
    class FvErrorComprobacion["FavoritoUiState.ErrorComprobacion"] {
        <<object>>
    }
    class FvNoFavorito["FavoritoUiState.NoFavorito"] {
        <<object>>
    }
    class FvGuardando["FavoritoUiState.Guardando"] {
        <<object>>
    }
    class FvFavorito["FavoritoUiState.Favorito"] {
        <<dataclass>>
        +mostrarConfirmacion: Boolean
    }
    class FvErrorGuardado["FavoritoUiState.ErrorGuardado"] {
        <<object>>
    }
    class FvNoDisponible["FavoritoUiState.NoDisponible"] {
        <<object>>
    }
    class FavoriteRepository {
        <<interface>>
        +esFavorito(collectorId: Int, artistId: Int) Result~Boolean~
        +agregarFavorito(collectorId: Int, artistId: Int, tipo: ArtistType) Result~Unit~
        +esFavoritoGuardado(collectorId: Int, artistId: Int) Boolean
    }
    class FavoriteRepositoryImpl
    class ArtistaNoDisponible
    class ServiceAdapter
    class CollectorApi {
        <<interface>>
        +getFavoritePerformers(collectorId: Int) Response~List~PerformerDto~~
        +addFavoriteMusician(collectorId: Int, musicianId: Int) PerformerDto
        +addFavoriteBand(collectorId: Int, bandId: Int) PerformerDto
    }

    ViewModel <|-- FavoritoViewModel
    Exception <|-- ArtistaNoDisponible
    FavoritoViewModel ..> FavoritoUiState : «create»
    FavoritoUiState <|.. FvComprobando
    FavoritoUiState <|.. FvErrorComprobacion
    FavoritoUiState <|.. FvNoFavorito
    FavoritoUiState <|.. FvGuardando
    FavoritoUiState <|.. FvFavorito
    FavoritoUiState <|.. FvErrorGuardado
    FavoritoUiState <|.. FvNoDisponible
    FavoritoViewModel --> "1" FavoriteRepository : -repositorio
    FavoriteRepository <|.. FavoriteRepositoryImpl
    FavoriteRepositoryImpl --> "1" ServiceAdapter : -adaptador
    FavoriteRepositoryImpl --> "1" CollectorApi : -api
    FavoriteRepositoryImpl ..> ArtistaNoDisponible : «create»
```

#### Consultas sin conexión (Room)

La caché no cambia las pantallas: lo guardado se muestra con los mismos estados que ya usaba deslizar para actualizar (`Exito` con `actualizando` o con `errorAlActualizar`). Los `ViewModel` solo cambian su carga inicial, que primero pide lo guardado al repositorio. Cada repositorio recibe su DAO como dependencia opcional (multiplicidad `0..1`): sin él se comporta como si no hubiera caché, que es lo que usan las pruebas sin `Context`. `VinilosApplication` crea la base en `onCreate` y entrega los cuatro DAO y la carpeta de la caché HTTP a `AppContainer`, que construye una sola vez el `ServiceAdapter` y los repositorios.

El diagrama muestra el caso del catálogo y los detalles de álbum, el más completo; los otros tres repositorios (`ArtistRepositoryImpl`, `CollectorRepositoryImpl` y `FavoriteRepositoryImpl`) siguen el mismo patrón con su propio DAO, y la tabla de abajo resume qué guarda cada uno.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class RoomDatabase["androidx.room.RoomDatabase"] {
        <<abstract>>
    }
    class AlbumsViewModel {
        +uiState: StateFlow~AlbumsUiState~
        +actualizar() Unit
        -cargar() Unit
    }
    class AlbumRepository {
        <<interface>>
        +obtenerAlbumes() Result~List~AlbumResumen~~
        +obtenerAlbumesGuardados() List~AlbumResumen~
        +obtenerAlbum(id: Int) Result~Album~
        +obtenerAlbumGuardado(id: Int) Album?
    }
    class AlbumRepositoryImpl {
        -dispatcher: CoroutineDispatcher
        -escritura: Mutex
        -versionCatalogo: String?
        -escribir(bloque) Unit
    }
    class CopiaTabla {
        <<internal>>
        +completa: Boolean
        +cambiosPara(nuevas: List) CambiosDeTabla
        +aplicar(cambios: CambiosDeTabla) Unit
        +descartar() Unit
    }
    class Versiones {
        <<internal>>
        +igual(consulta, version: String?) Boolean
        +anotar(consulta, version: String?) Unit
    }
    class CambiosDeTabla {
        <<dataclass>>
        +reemplazarTodo: Boolean
        +guardar: List
        +borrar: List
    }
    class AlbumDao {
        <<abstract>>
        +todos() List~AlbumEntity~
        +detalle(id: Int) AlbumDetalleEntity?
        +aplicarCatalogo(albumes: CambiosDeTabla, detalles: CambiosDeTabla) Unit
        +borrarAlbum(id: Int) Unit
    }
    class AlbumEntity {
        <<entity>>
        +id: Int
        +nombre: String
        +portada: String?
        +genero: String
        +artista: String
        +anio: String?
    }
    class AlbumDetalleEntity {
        <<entity>>
        +id: Int
        +nombre: String
        +canciones: List~Cancion~
        +artistas: List~Artista~
        +comentarios: List~Comentario~
    }
    class VinilosDb {
        <<abstract>>
        +albumDao() AlbumDao
        +coleccionistaDao() ColeccionistaDao
        +artistaDao() ArtistaDao
        +favoritoDao() FavoritoDao
        +crear(context: Context)$ VinilosDb
    }
    class ServiceAdapter {
        +llamar(bloque) Result~T~
        +clientePorDefecto(carpetaCache: File?)$ OkHttpClient
    }
    class ConVersion {
        <<dataclass>>
        +valor: Any
        +version: String?
    }
    class RecursoNoEncontrado
    class ErrorDeCarga
    class VinilosApplication
    class AppContainer
    class AlbumResumen

    ViewModel <|-- AlbumsViewModel
    RoomDatabase <|-- VinilosDb
    ErrorDeCarga <|-- RecursoNoEncontrado
    AlbumsViewModel --> "1" AlbumRepository : -repositorio
    AlbumRepository <|.. AlbumRepositoryImpl
    AlbumRepositoryImpl --> "1" ServiceAdapter : -adaptador
    AlbumRepositoryImpl --> "0..1" AlbumDao : -albumDao
    AlbumRepositoryImpl --> "2" CopiaTabla : -copias
    AlbumRepositoryImpl --> "1" Versiones : -versionesDetalle
    AlbumRepositoryImpl ..> ConVersion : «use»
    AlbumRepositoryImpl ..> AlbumResumen : «create»
    CopiaTabla ..> CambiosDeTabla : «create»
    AlbumDao ..> AlbumEntity : «use»
    AlbumDao ..> AlbumDetalleEntity : «use»
    AlbumDao ..> CambiosDeTabla : «use»
    ServiceAdapter ..> RecursoNoEncontrado : «create»
    VinilosDb ..> AlbumDao : «create»
    VinilosApplication ..> VinilosDb : «create»
    VinilosApplication --> "1" AppContainer : +container
    AppContainer --> "1" AlbumRepository : +albumRepository
    AppContainer --> "1" ServiceAdapter : +serviceAdapter
```

| Repositorio | Qué guarda en Room | Tabla (entidad) |
|---|---|---|
| `AlbumRepository` | Catálogo y detalle de cada álbum (los dos salen de `GET /albums`); el álbum recién creado | `albumes`, `album_detalle` |
| `CollectorRepository` | Coleccionistas del selector, en el orden del backend (columna `posicion`) | `coleccionistas` |
| `ArtistRepository` | Listado de músicos y bandas (clave `tipo` + `id`) y detalle de cada artista abierto | `artistas`, `artista_detalle` |
| `FavoriteRepository` | Favoritos confirmados de cada coleccionista, solo con los ids de artista | `favoritos` |

### Diagramas de secuencia

Muestra la primera escritura de la app con el formulario de crear álbum (HU07). Agregar un favorito (HU10) sigue la misma secuencia con `POST /collectors/{id}/musicians/{musicianId}` (o `/bands/{bandId}`), precedida por la consulta de favoritos para saber si el artista ya lo era.

```mermaid
sequenceDiagram
    autonumber
    actor U as Coleccionista
    participant P as :PantallaCrearAlbum
    participant VM as :CrearAlbumViewModel
    participant R as :AlbumRepositoryImpl
    participant SA as :ServiceAdapter
    participant B as :BackVynils

    U->>P: Guardar álbum
    P->>VM: crear()
    activate VM
    alt faltan campos obligatorios o la portada no es una URL
        VM-)P: uiState = errores por campo, envio = Editando
    else formulario válido
        VM-)P: uiState = envio Enviando
        VM->>R: crearAlbum(álbumNuevo)
        activate R
        R->>SA: llamar { api.crearAlbum(cuerpo) }
        activate SA
        SA->>B: POST /albums
        alt respuesta 200
            B-->>SA: AlbumDto con id
            SA-->>R: Result.success(dto)
            R->>R: guardar el álbum creado en Room
            R-->>VM: Result.success(id)
            VM-)P: uiState = envio Creado(id)
            Note over P: navega al catálogo, donde el álbum aparece marcado como nuevo
        else error 400, sin conexión o error del servidor
            B--xSA: falla
            SA-->>R: Result.failure(ErrorDeCarga)
            R-->>VM: Result.failure(ErrorDeCarga)
            VM-)P: uiState = envio Fallido (se conserva el formulario)
        end
        deactivate SA
        deactivate R
    end
    deactivate VM
```

La apertura del catálogo primero lee lo guardado y después consulta el backend. Si la consulta sale bien, escribe en Room solo lo que cambió respecto de lo último que guardó. Si falla, el resultado depende de si había algo guardado.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant P as :PantallaCatalogo
    participant VM as :AlbumsViewModel
    participant R as :AlbumRepositoryImpl
    participant D as :AlbumDao
    participant SA as :ServiceAdapter
    participant B as :BackVynils

    U->>P: Ver álbumes
    P->>VM: cargar()
    activate VM
    VM-)P: uiState = Cargando
    VM->>R: obtenerAlbumesGuardados()
    activate R
    R->>D: todos()
    D-->>R: álbumes guardados
    R-->>VM: álbumes guardados, ordenados
    deactivate R
    opt hay álbumes guardados
        VM-)P: uiState = Exito(guardados, actualizando)
    end
    VM->>R: obtenerAlbumes()
    activate R
    R->>SA: llamar { api.obtenerAlbumes() }
    activate SA
    SA->>B: GET /albums (If-None-Match si hay respuesta en la caché HTTP)
    alt respuesta 200 o 304
        B-->>SA: lista de AlbumDto y ETag
        SA-->>R: Result.success(álbumes, versión)
        alt la versión es la misma de lo último escrito
            Note over R: no compara ni escribe
        else la versión cambió
            R->>R: calcular qué filas son nuevas, cambiadas o ya no llegan
            opt hay cambios
                R->>D: aplicarCatalogo(cambios del catálogo, cambios de los detalles)
            end
        end
        R-->>VM: Result.success(álbumes)
        VM-)P: uiState = Exito(álbumes) o Vacio
    else sin conexión, backend dormido o error del servidor
        B--xSA: falla
        SA-->>R: Result.failure(ErrorDeCarga)
        R-->>VM: Result.failure(ErrorDeCarga)
        alt había álbumes guardados
            VM-)P: uiState = Exito(guardados, errorAlActualizar)
            Note over P: aviso "No pudimos actualizar el catálogo"
        else no había nada guardado
            VM-)P: uiState = Error
            Note over P: "No pudimos cargar el catálogo" y "Reintentar"
        end
    end
    deactivate SA
    deactivate R
    deactivate VM
```

## Evidencias de pruebas unitarias en GitHub Actions por PR

Igual que en el Sprint 1, cada Pull Request hacia `develop` ejecuta el flujo de integración continua ([`ci.yml`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/.github/workflows/ci.yml)): Android Lint y las pruebas unitarias con JDK 17. Un PR solo se integra con el flujo en verde y la revisión de dos integrantes.

| PR | Alcance | Autor | Resultado de la CI |
|---|---|---|---|
| [#82](https://github.com/dnunezd/IngSoftAppMobile/pull/82) feat(HU04): consultar el detalle de un artista | HU04 | Daniel Nuñez | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/42155398964) |
| [#83](https://github.com/dnunezd/IngSoftAppMobile/pull/83) feat(crear-album): crear un álbum desde el catálogo | HU07 | Jeffrey Díaz | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/42325513576) |
| [#86](https://github.com/dnunezd/IngSoftAppMobile/pull/86) Agregar artistas favoritos | HU10 | Lorena Nossa | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/42740812940) |
| [#89](https://github.com/dnunezd/IngSoftAppMobile/pull/89) feat(room): guardar el catálogo de álbumes en el dispositivo | HU01 | Daniel Nuñez | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/42762000552) |
| [#84](https://github.com/dnunezd/IngSoftAppMobile/pull/84) test(HU04): pruebas E2E del detalle del artista | HU04 | Michael Mora | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/42744181736) |
| [#85](https://github.com/dnunezd/IngSoftAppMobile/pull/85) test(HU07): pruebas E2E de crear un álbum | HU07 | Michael Mora | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/43138515260) |
| [#90](https://github.com/dnunezd/IngSoftAppMobile/pull/90) test(HU10): pruebas E2E de artistas favoritos | HU10 | Michael Mora | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/43139166282) |
| [#92](https://github.com/dnunezd/IngSoftAppMobile/pull/92) refactor(capa-de-datos): interfaces, dispatcher inyectado y 404 | Capa de datos | Daniel Nuñez | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/43430232411) |
| [#93](https://github.com/dnunezd/IngSoftAppMobile/pull/93) feat(cache): consultas guardadas para usar la app sin conexión | HU00 a HU04 y HU10 | Daniel Nuñez | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/43537050122) |
| [#95](https://github.com/dnunezd/IngSoftAppMobile/pull/95) perf(cache): escribir en Room solo lo que cambió, caché HTTP e imagen liviana | Micro-optimizaciones | Daniel Nuñez | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/43679228803) |
| [#96](https://github.com/dnunezd/IngSoftAppMobile/pull/96) chore(calidad): inspecciones de Inspect Code y dependencias | Calidad | Michael Mora | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/43682425114) |

Las pruebas unitarias pasaron de 341 a 404 con el PR [#95](https://github.com/dnunezd/IngSoftAppMobile/pull/95), que agregó las de la caché HTTP y de la escritura en Room. Las pruebas instrumentadas y E2E necesitan un dispositivo, así que se corren a mano antes de integrar; su evidencia es un PDF por escenario (ver [Pruebas E2E del sprint](#información-sprint-2)).


## Buenas prácticas de memoria y para evitar ANR

Estas son las prácticas que la app aplica para cuidar la memoria y no bloquear el hilo principal. Las cifras vienen del [análisis del perfilamiento](Sprint-2-Perfilamiento), que compara v2.1.0 (baseline) con v2.2.0 (latest) en cuatro dispositivos.

### Memoria

| Práctica | Dónde | Efecto medido |
|---|---|---|
| **Imagen de espera vectorial.** Cada portada es un solo `AsyncImage` con un ícono vectorial como `placeholder`, `error` y `fallback`, en lugar de decodificar una ilustración de 852×480 px por portada. | `PortadaAlbum` ([#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97), PR [#95](https://github.com/dnunezd/IngSoftAppMobile/pull/95)) | Los `BitmapPainter` bajan un **74 %**; Compose asigna un **32 %** menos de KB. |
| **Un solo cargador de imágenes para toda la app**, con caché en memoria y caché en disco (2 % del almacenamiento). Una portada ya vista no se descarga ni se decodifica de nuevo. | `VinilosApplication.newImageLoader()` (Coil) | Las portadas se muestran sin conexión desde la caché. |
| **Listas perezosas con clave estable.** Catálogo, artistas, coleccionistas y detalles usan `LazyColumn` o `LazyVerticalGrid` con `key` (y `contentType` en el catálogo), así que solo se componen las filas visibles y se reutilizan al desplazarse. | `ui/catalogo`, `ui/artistas`, `ui/ingreso` | La memoria crece igual al recorrer las listas en ambas fases, sin fugas. |
| **Escribir en Room solo lo que cambió.** Cada repositorio recuerda lo último que escribió y la `ETag` de cada consulta; si nada cambió, no escribe. | Repositorios y DAO ([#98](https://github.com/dnunezd/IngSoftAppMobile/issues/98)) | Menos objetos temporales por consulta repetida. |
| **Tipos de Gson creados una sola vez** para leer las listas guardadas en Room. | `Conversores` ([#101](https://github.com/dnunezd/IngSoftAppMobile/issues/101)) | Ya no se crea un `TypeToken` en cada lectura. |
| **Caché HTTP revalidada.** Una consulta repetida recibe 304 sin cuerpo si nada cambió. | `ServiceAdapter` ([#99](https://github.com/dnunezd/IngSoftAppMobile/issues/99)) | **−12 %** de KB descargados de la API (**−17 %** y **−23 %** al volver a abrir un detalle). |
| **ViewModels sin referencias a vistas ni a `Context`**, con el estado en `StateFlow`. La interfaz lo recolecta con `collectAsStateWithLifecycle`, que deja de escuchar cuando la pantalla no está visible. | `viewmodel/`, `VinilosNavHost` | El estado sobrevive a la rotación sin retener la `Activity`. |

**Resultado:** el código de la app crea un **53 % menos de objetos**; en total se asignan un **12 % menos de MB**; la memoria crece igual durante el uso (sin fugas) y hay de 0 a 8 recolecciones de basura por grabación. La app arranca con 6 a 12 MB más por las librerías nuevas y Room, un costo fijo aceptado a cambio de usar la app sin conexión.

### Hilo principal (ANR)

| Práctica | Dónde | Efecto |
|---|---|---|
| **El trabajo de CPU de los repositorios corre en `Dispatchers.Default`.** Convertir DTO, ordenar listas y validar fechas pasa en `withContext(dispatcher)`, y el dispatcher se inyecta para poder reemplazarlo en pruebas. | `*RepositoryImpl`, `AppContainer` (PR [#92](https://github.com/dnunezd/IngSoftAppMobile/pull/92)) | Los ViewModel pueden llamar a los repositorios desde el hilo principal sin bloquearlo. |
| **Red y base de datos asíncronas.** Las interfaces de Retrofit y los DAO de Room son funciones `suspend`, así que su I/O nunca corre en el hilo principal. | `data/remote/*Api`, `data/local/*Dao` | |
| **Corrutinas atadas al ciclo de vida.** Cada carga se lanza en `viewModelScope` y se cancela al cerrar la pantalla; el `ServiceAdapter` relanza la `CancellationException` en lugar de tragársela. | ViewModels, `ServiceAdapter.llamar` | No queda trabajo corriendo para pantallas que ya no existen. |
| **Tiempos límite de 10 s** en la conexión y la lectura, con estados de carga, error y «Reintentar» en cada pantalla. | `ServiceAdapter` | Una red lenta o un backend caído no deja la pantalla esperando sin respuesta. |
| **Imágenes decodificadas fuera del hilo principal** por Coil. | `AsyncImage` | |

**Resultado:** la CPU promedio de la app es menor al 3 % en todas las HU y los picos (22 % a 70 %) coinciden con abrir pantallas y decodificar portadas. El hilo principal no se saturó en ninguna grabación y no hubo ANR en ninguna fase. El punto más exigente sigue siendo el formulario de HU07, con el 21 % de cuadros lentos en el Edge 30; su mejora está en [#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108).

## Perfilamiento de las HU: cómo se hizo

### Introducción

Este documento explica cómo se hicieron las pruebas de rendimiento de las historias de usuario **HU01, HU02, HU03, HU04, HU07 y HU10** de la app Vinilos, y cómo se analizaron los datos de cada reporte. El mismo procedimiento se repite con cada teléfono, se utilizaron tres dispositivos físicos y un emulador de Android Studio. Esto permitió evaluar el comportamiento de la aplicación en diferentes configuraciones de hardware y versiones de Android, facilitando la comparación de los resultados.

**Dispositivos físicos:**
- Samsung A35 5G (SM-A356E)
- Samsung Galaxy S25 Ultra
- Motorola Edge 30

**Dispositivo virtual:**
- Emulador Pixel 8

Los dispositivos físicos permitieron evaluar el comportamiento de la aplicación en condiciones reales de uso, mientras que el emulador facilitó pruebas complementarias en un entorno controlado.

**Qué se compara.** Cada HU se perfila dos veces: `baseline` es la ejecución antes del cambio y `latest` es la ejecución con el cambio ya instalado. Las dos usan el mismo guion de pasos, los mismos tiempos de espera y la app con los datos en el mismo estado inicial, para que la comparación sea justa.

**Antes de grabar.** Se deja listo el backend con datos conocidos, el APK de perfilamiento instalado, el teléfono conectado por ADB y la app abierta desde cero. También se verifica que `latest` realmente incluya el cambio y no sea el APK anterior.

**Qué se graba.** Con Android Studio Profiler se hacen dos grabaciones por ejecución:

1. *Live Telemetry con Network Inspector:* se ejecuta el guion de la HU mientras se registran la CPU, la memoria, los hilos y las peticiones de red.
2. *Allocations (Java/Kotlin):* se repite el mismo guion desde cero y se mide cuántos objetos se crean en cada paso.

De cada grabación se exporta una captura (`.png`) y el archivo de datos (`.asdb`, y `connections.json` para la red). Son 6 archivos por ejecución.

**Cómo se analiza.** Primero se ubica cada paso del guion en el tiempo, usando los toques registrados y los picos de actividad. Luego se comparan `baseline` y `latest` paso a paso: CPU, memoria, peticiones de red (código y bytes) y objetos creados. Antes de concluir se revisan las condiciones de cada grabación (hora, estado inicial de la memoria, versiones de librerías) para no atribuir al cambio una diferencia que viene de otro lado.

**Cómo se organiza por teléfono.** Cada equipo tiene su carpeta `<persona--dispositivo>/HUxx/baseline` y `latest`, con su ficha del dispositivo. Los teléfonos se analizan por separado y solo después se comparan entre sí.

**Cómo leer la tabla.** Se muestra una sola tabla, la de HU01, como ejemplo de lo que se captura. La columna A es el proceso y la columna B es el resultado: la captura de `baseline` y, debajo, la de `latest`. Las demás HU se tomaron igual, y de ellas se describe el escenario. Todas las evidencias se encuentran en este [folder](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgDWd6d1zDehTbhiFewDNDv8Aak9sX0i7pBva4-fLI0ytKQ)

### HU01 — Catálogo de álbumes

**Escenario.** El usuario entra como Visitante y abre el catálogo de álbumes. Se espera a que cargue la lista, se baja hasta el final y se vuelve al inicio sin arrastrar más allá del tope, porque eso dispara «deslizar para actualizar» y agrega otra consulta. Sirve para ver cómo se comporta la carga inicial de la lista y el desplazamiento por ella.

**Pasos** (cada paso es una acción seguida de 5 s de espera). 1. Tarjeta **Visitante** > **Entrar** → 2. **Ver álbumes** → 3. Bajar hasta el final de la lista → 4. Subir hasta el inicio, sin arrastrar más allá del tope.

| A · Proceso | B · Resultado (baseline y latest) |
|---|---|
| **Grabación 1 · Live Telemetry**<br>Se ejecuta el guion y se mira CPU, memoria e hilos. | **<img width="auto" height="auto" alt="live-telemetry" src="https://github.com/user-attachments/assets/f0fb7627-2643-4017-8091-0d9560c451d9" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**<img width="auto" height="auto" alt="live-telemetry" src="https://github.com/user-attachments/assets/a73fbfc1-aa54-4875-944a-10adba74925b" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 1 · Network Inspector**<br>En la misma corrida se registran las peticiones de red. | **<img width="auto" height="auto" alt="connections" src="https://github.com/user-attachments/assets/7be8b810-6c0b-483c-b7fd-f168d88beb38" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**<img width="auto" height="auto" alt="connections" src="https://github.com/user-attachments/assets/8c07f0d6-846e-420d-b251-65c7c1fa98b1" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 2 · Allocations**<br>Se repite el guion desde cero y se miden los objetos creados. | **<img width="auto" height="auto" alt="track-memory" src="https://github.com/user-attachments/assets/6c517954-83bb-476f-85d5-4a976ec45aff" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**<img width="auto" height="auto" alt="track-memory" src="https://github.com/user-attachments/assets/5757f0d3-1ea6-42ec-915d-d8f8d0131594" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |

### HU02 — Detalle de álbum

**Escenario.** El usuario elige un álbum que tenga artistas, canciones y comentarios, y se abre su detalle. Se espera a que cargue, se recorre el contenido, se vuelve al catálogo y se abre el mismo álbum otra vez. Sirve para ver el costo de cargar un detalle y de volver a pedir uno ya consultado.

**Pasos.** 1. Abrir un álbum desde el catálogo → 2. Esperar 5 s → 3. Desplazarse por el contenido; esperar 3 s → 4. Volver al catálogo y abrir el mismo álbum → 5. Esperar 5 s y detener.

**Se tomó igual que HU01:** Live Telemetry con Network Inspector y Allocations, en `baseline` y en `latest`.

### HU03 — Listado y búsqueda de artistas

**Escenario.** El usuario entra como Visitante al listado de artistas y usa el buscador: busca un artista que existe, luego uno sin coincidencias y borra la búsqueda. Sirve para ver cómo responde la búsqueda al escribir y borrar.

**Pasos** (cada paso es una acción seguida de 5 s de espera). 1. Tarjeta **Visitante** > **Entrar** → 2. **Ver artistas** → 3. Tocar el buscador y escribir `Queen` → 4. Borrar y escribir `Juan`, que no tiene coincidencias («No se encontraron artistas») → 5. Borrar el texto y cerrar el teclado.

> **Atención:** No rotar la pantalla en este escenario (bug conocido del buscador en emuladores API 23).

**Se tomó igual que HU01:** Live Telemetry con Network Inspector y Allocations, en `baseline` y en `latest`.

### HU04 — Detalle de artista

**Escenario.** El usuario abre un artista con discografía, recorre su biografía y estadísticas, abre uno de sus álbumes y regresa al artista y al listado. Sirve para ver la navegación entre el artista y sus álbumes.

**Pasos.** 1. Abrir un artista con discografía; esperar 5 s → 2. Desplazarse por biografía y estadísticas → 3. Abrir un álbum de la discografía; esperar 5 s → 4. Regresar al artista; esperar 3 s → 5. Volver al listado y detener.

**Se tomó igual que HU01:** Live Telemetry con Network Inspector y Allocations, en `baseline` y en `latest`.

### HU07 — Crear un álbum

**Escenario.** El usuario entra como Coleccionista, abre la creación de álbum, llena los campos con datos válidos y lo envía, esperando la respuesta (máximo 10 s). Sirve para ver el costo de enviar el formulario y de mostrar el resultado.

**Pasos.** 1. Entrar como Coleccionista y abrir creación; esperar 3 s → 2. Llenar campos válidos; esperar 2 s → 3. Enviar y observar hasta la respuesta → 4. Verificar el resultado y detener.

> **Atención:** Usar datos únicos en cada corrida (por ejemplo, otro título de álbum) y no repetir envíos solo para generar actividad.

**Se tomó igual que HU01:** Live Telemetry con Network Inspector y Allocations, en `baseline` y en `latest`.

### HU10 — Favoritos de artistas

**Escenario.** El usuario entra como Coleccionista (Manolo Bellon), abre un artista que no es favorito, lo agrega a favoritos, vuelve al listado y abre el artista otra vez para comprobar que sigue como favorito. Sirve para ver el costo de agregar un favorito y de volver a consultar un detalle ya visto. Antes de cada grabación se quitan los favoritos del coleccionista 100 en la base de datos local, porque la API no permite quitarlos.

**Pasos** (cada paso es una acción seguida de 5 s de espera). 1. Tarjeta **Coleccionista** > **Entrar** > **Manolo Bellon** → 2. **Ver artistas** → 3. Abrir **Queen** → 4. **Agregar Favorito**; el botón cambia a **Favorito** → 5. **Atrás**, al listado → 6. Abrir **Queen** otra vez; sigue en **Favorito**.

**Se tomó igual que HU01:** Live Telemetry con Network Inspector y Allocations, en `baseline` y en `latest`.


## Revisión de calidad con Lint e Inspect Code

### Qué se hizo

Se ejecutó **Inspect Code** de Android Studio (perfil *Project Default*) sobre todo el proyecto, y **Lint** de Android (`lintDebug`) como verificación. Lint también corre en la CI en cada Pull Request.

### Qué se detectó

Inspect Code reportó **33.263 ítems**. La mayoría no eran errores reales:

| Categoría | Ítems | Qué es |
|---|---|---|
| Ortografía | 31.643 | El diccionario está en inglés y marca el texto en español. No es un error del proyecto. |
| Llamadas a funciones Compose | 1.349 | Falso positivo: el perfil usado no reconoce el plugin de Compose del proyecto. |
| **Ítems accionables** | **271** | Mejoras reales, recogidas en `docs/calidad/informe-inspecciones.md`. |

### Antes y después en Inspect Code

Misma inspección (perfil *Project Default*) sobre `baseline` y sobre `latest`, leída del panel *Inspection Results*:

En Baseline: 

<img width="auto" height="auto" alt="lint-baseine" src="https://github.com/user-attachments/assets/98200cf8-abe4-4bc9-ba5a-3450f8119e1f" />

En Lastest:

<img width="auto" height="auto" alt="lint-lastest" src="https://github.com/user-attachments/assets/23275278-d230-4d2a-afbd-145044cd825f" />

Resumen comparativo

| Grupo | baseline | latest |
|---|---|---|
| **Errores** | **1.353** | **1.324** |
| · Compose (falso positivo) | 1.349 | 1.324 |
| · General | 4 | 0 |
| **Advertencias (warnings)** | **119** | **35** |
| · Android Lint: Correctness | 32 | sin avisos contados |
| · Android Lint: Performance | 7 | 0 |
| · Java (*Unused declaration* y *Method parameter always has the same value*) | 50 | 34 |
| · Kotlin | 20 | 1 |
| · Markdown | 5 | 0 |
| · JVM languages | 4 | 0 |
| · Gradle | 1 | 0 |
| **Advertencias débiles (weak)** | **81** | **1** |
| · Markdown | 66 | 1 |
| · Kotlin | 15 | 0 |
| Error de gramática | 1 | 0 |
| Ortografía (*typos*) | 31.641 | 33.189 |

- Las advertencias bajan de 119 a 35 y las débiles de 81 a 1.
- Los 1.324 errores que quedan son todos el falso positivo de Compose, no errores del código.
- La ortografía no es un indicador de calidad: el diccionario en inglés marca el texto en español y el conteo cambia entre corridas.
- Dentro de Java, *Unused declaration* baja de 40 a 33 y *Method parameter always has the same value* de 10 a 1.


### Qué se cambió

Con los 271 ítems accionables se hicieron correcciones pequeñas de código y documentación:

- Imports sin uso, tipos nullables redundantes, enlaces rotos de KDoc, `suspend` redundante.
- `values()` → `entries` y `Math.round` → `roundToInt`.
- Constantes de `Rutas` en `UPPER_SNAKE_CASE`, colores sin uso y ícono en `drawable-v24`.
- `Duration`, `@Suppress("UnstableApiUsage")`, label redundante y ayudantes de prueba.
- 66 tablas Markdown, enlaces a carpetas y gramática en la documentación.
- Actualización de versiones: Gradle 9.9.1, AGP 9.5.1, Kotlin 2.4.21, Java 17 y las librerías.

### Hallazgos que no eran errores

Algunos ítems accionables tampoco se corrigieron, porque el aviso no aplica:

| Aviso | Ítems | Por qué no es un error |
|---|---|---|
| *Unused declaration* | 40 → 33 | Son parámetros que exige la interfaz implementada, que Retrofit usa por `@Path`/`@Body`, o que se invocan como lambda de extensión. La inspección no detecta ese uso. |
| *Method parameter always has the same value* | 10 → 1 | El valor fijo sale de las pruebas; en la app el valor cambia según el coleccionista de la sesión. |
| Gramática y estilo | 47 | Están en archivos de OpenSpec que no forman parte del repositorio. |
| Navigation 2.10 | 1 aviso | Se queda en 2.9.8 a propósito: la 2.10 exige minSdk 24 y la app soporta API 23. |

 
### Resultado después de las microoptimizaciones

Las inspecciones se **redujeron**: las advertencias bajaron de 119 a 35 y las débiles de 81 a 1. Los errores que quedan en Inspect Code corresponden al falso positivo de Compose. Las pruebas unitarias pasan sin fallos (404 tras traer `develop`).

## Resultados y análisis del perfilamiento

El análisis de los resultados de los cuatro dispositivos, con el efecto de cada micro-optimización ([#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97) a [#101](https://github.com/dnunezd/IngSoftAppMobile/issues/101)), está en **[Sprint 2 · Análisis del perfilamiento](Sprint-2-Perfilamiento)**.

> 📂 **[Resultados completos del perfilamiento (SharePoint)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgDWd6d1zDehTbhiFewDNDv8Aak9sX0i7pBva4-fLI0ytKQ?e=0ZXPBX)**: capturas `.asdb`, `connections.json` y pantallazos de los cuatro dispositivos, en baseline y latest.

## Burndownchart Sprint 2

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/ec0748b1-4aab-4462-b0fe-1f9c66de46e9" />

Al revisar el Burndown Chart del Sprint 2, se observa que inicialmente las 17 actividades permanecieron abiertas y que, a partir del 7 de noviembre, comenzó una reducción progresiva del trabajo pendiente. Para el cierre del sprint se registraron **15 actividades completadas y 2 actividades que permanecieron abiertas**, lo que evidencia una mejora en la distribución de los cierres frente al Sprint 1.

A diferencia de la iteración anterior, en esta ocasión el cierre de las tareas fue más fluido y se distribuyó durante varios días, en lugar de concentrarse principalmente al final. Esto refleja una mejora en el seguimiento del tablero y en la gestión de las actividades por parte del equipo.

Sin embargo, todavía identificamos algunos aspectos por mejorar:

- **Cierre oportuno de actividades:** Aunque se logró una dinámica más progresiva, dos actividades no alcanzaron a cerrarse dentro del tiempo establecido para el sprint.
- **Seguimiento del tablero:** Es importante continuar actualizando los estados de las tareas conforme avanza su desarrollo, para que el Burndown Chart represente fielmente el trabajo realizado.
- **Distribución del trabajo:** Aunque mejoramos respecto al Sprint 1, buscamos evitar que las actividades pendientes se acumulen hacia los últimos días de la iteración.

### Oportunidades de mejora para el Sprint 3

A partir de esta experiencia, proponemos:

1. Mantener actualizado el tablero diariamente, reflejando el estado real de cada actividad.
2. Procurar cerrar las tareas tan pronto como finalicen, evitando dejar actividades terminadas pendientes de actualización.
3. Distribuir el trabajo y los cierres de manera más uniforme durante todo el sprint.
4. Identificar oportunamente los bloqueos que puedan retrasar la finalización de las actividades.

### Conclusión

En general, el Sprint 2 refleja una mejora en la dinámica de seguimiento y cierre de actividades respecto al Sprint 1. Aunque quedaron dos actividades pendientes al finalizar la iteración, logramos distribuir mejor los cierres durante el sprint. Para el Sprint 3, nuestro objetivo será consolidar esta mejora y avanzar hacia un cumplimiento más oportuno de las actividades planeadas, procurando que todas se completen dentro del tiempo establecido.

## Retrospectiva del Sprint 2

<img width="auto" height="auto" alt="Retrospectiva Estrella de Mar — Sprint 2" src="https://github.com/user-attachments/assets/75979982-fcf3-4dc8-8565-9849af5e35de" />

| N.º | Qué salió bien | Qué se puede mejorar | Acciones para el siguiente sprint (Sprint 3) |
| :---: | :--- | :--- | :--- |
| **1** | Se mantuvo la comunicación oportuna sobre cambios de arquitectura y bloqueos técnicos. | Falta de visibilidad sobre los Pull Requests que están abiertos para su revisión. | **Fijar un tiempo máximo para revisión de PRs** e implementar una forma clara de saber de inmediato qué PRs están pendientes. |
| **2** | Se ejecutaron refactorizaciones continuas aplicando aprendizajes del proyecto. | Las pruebas de rendimiento (performance) suelen dejarse para última hora en el sprint. | **Planificar e iniciar las pruebas de performance desde temprano** en la planeación del Sprint 3. |
| **3** | Se mantuvieron las pruebas en múltiples dispositivos, elevando la cobertura y calidad. | Tendencia a postergar la redacción y actualización de la documentación para el final del sprint. | **Evitar acumular la documentación**; actualizar los acuerdos, diagramas y wiki de forma continua durante el sprint. |
| **4** | El flujo de Integración Continua (CI/CD) y Linter detectó y corrigió errores a tiempo. | El tablero Kanban no siempre se actualizaba diariamente, acumulando cambios hacia el cierre. | **Mantener un movimiento fluido de tareas diario** en el tablero Kanban en lugar de moverlas únicamente al final. |
| **5** | El equipo realizó sincronizaciones breves cada vez que fue necesario destrabar tareas. | Mover tareas únicamente al final del sprint genera distorsiones severas en el Burndown Chart. | **Parar el movimiento extemporáneo de tareas** para que el Burndown Chart refleje el progreso verdadero día a día. |
| **6** | Se mejoró el seguimiento diario del avance respecto a sprints anteriores. | Algunas tareas o cambios en la arquitectura pasaban días sin registrarse en la wiki. | **No dejar la documentación desactualizada**; registrar decisiones clave en la wiki en el momento en que ocurren. |
---



