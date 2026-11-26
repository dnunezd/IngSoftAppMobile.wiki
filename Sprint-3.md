## Información Sprint 3

| Campo | Detalle |
|---|---|
| Fechas | **2026-11-16 a 2026-11-28** · semanas 7 y 8 · milestone [Sprint 3](https://github.com/dnunezd/IngSoftAppMobile/milestone/4) |
| Objetivo | Completar las acciones del coleccionista sobre el catálogo: agregar tracks, comentar álbumes y asociar álbumes a un artista, y cerrar la integración y las pruebas finales. |
| Historias y puntos | **11 puntos**<br>• [HU08](HU08) · Asociar tracks con un álbum · 3 puntos<br>• [HU09](HU09) · Comentar un álbum · 3 puntos<br>• [HU15](HU15) · Agregar un álbum a un artista · 5 puntos |
| Avance al cierre de la semana 7 (22/11) | • **8 de 11 puntos integrados en `develop`:** HU09 ([#112](https://github.com/dnunezd/IngSoftAppMobile/pull/112)) y HU15 ([#114](https://github.com/dnunezd/IngSoftAppMobile/pull/114))<br>• **HU08 en revisión:** [#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115), con mejoras pedidas por los revisores<br>• **Pruebas E2E de HU08, HU09 y HU15 en revisión:** [#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)<br>• **Accesibilidad:** hallazgos del Accessibility Scanner corregidos ([#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113))<br>• **Pruebas de reconocimiento:** ejecutadas en dispositivo físico ([resultados](#pruebas-de-reconocimiento))<br>• **Release [v3.0.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.0.0)** publicado con su APK ([#118](https://github.com/dnunezd/IngSoftAppMobile/pull/118)) |
| Tablero e issues | • **Tablero:** [GitHub Projects](https://github.com/users/dnunezd/projects/1/views/1)<br>• **Tareas T08, T09 y T15:** [milestone Sprint 3](https://github.com/dnunezd/IngSoftAppMobile/milestone/4) (9 cerrados y 13 abiertos al 22/11)<br>• **Hallazgos del perfilamiento del Sprint 2:** [#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108) a [#111](https://github.com/dnunezd/IngSoftAppMobile/issues/111) |
| Versión entregada | **[v3.0.0 – Sprint 3 (Week 7)](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.0.0)** · `versionName` 3.0.0 · `versionCode` 6 · Android 6.0 o superior<br>• **Publicada** el 22/11/2026 desde `main` ([#118](https://github.com/dnunezd/IngSoftAppMobile/pull/118)), con el APK adjunto.<br>• **Incluye:** HU09 y HU15 completas y las correcciones de accesibilidad. HU08 queda para la versión final.<br>• **Versión final del sprint:** v3.1.0, al cierre (28/11), con HU08, sus mejoras y las pruebas finales. |
| APK de la aplicación | 📦 **[Descargar `vinilos-v3.0.0.apk`](https://github.com/dnunezd/IngSoftAppMobile/releases/download/v3.0.0/vinilos-v3.0.0.apk)** (adjunto al release v3.0.0)<br>• **Backend:** BackVynils local (`http://localhost:3000/`), porque el desplegado de los tutores no responde (verificado el 22/11/2026).<br>• **Para usarlo:** levantar BackVynils con Docker ([README, opción B](https://github.com/dnunezd/IngSoftAppMobile#opción-b-backend-local-con-docker)) y ejecutar `adb reverse tcp:3000 tcp:3000` con el teléfono o el emulador conectado. |
| Arquitectura | [Decisiones de diseño y diagramas](#arquitectura): componentes, paquetes, clases y secuencia |
| Estrategia de pruebas | • [Estrategia de pruebas de los Sprints 1, 2 y 3 (Word)](https://uniandes-my.sharepoint.com/:w:/g/personal/ma_morap1_uniandes_edu_co/IQAiG90_uju1RJnlNqklWpknATpIJX1v4HtSE6_3_biDTrE?e=FrNaP1)<br>• [Resumen del Sprint 3 en esta página](#estrategia-de-pruebas-del-sprint-3): objetivos, distribución del esfuerzo, E2E, reconocimiento, accesibilidad y desempeño |
| Pruebas E2E del sprint | Un PDF de evidencia por escenario, en [#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116) (en revisión).<br>• **HU08:** `FN08-ESC01` a `ESC03` · **HU09:** `FN09-ESC01` a `ESC03` · **HU15:** `FN15-ESC01` a `ESC03`<br>• **Pruebas unitarias:** [resultado de la CI en cada PR](#evidencias-de-pruebas-unitarias-en-github-actions-por-pr) |
| Pruebas de reconocimiento | • **Exploración sistemática:** DroidBot · **Aleatorias:** Monkey de Android<br>• [Resultados y herramientas evaluadas](#pruebas-de-reconocimiento)<br>• 📂 **[Evidencias (OneDrive)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgBYwe_EYlK7Q4jvhFK9CDLhAUHs2XRQaEXLKksf2ddsiPU?e=NYb04v)** (se sugiere descargar la carpeta para ver los reportes HTML) |
| Accesibilidad | [Adopción de accesibilidad](Sprint-3-Accesibilidad): Accessibility Scanner, fuente ampliada y TalkBack ([#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113)) |
| Perfilamiento | Se perfilan HU08, HU09 y HU15 en la semana 8 con el mismo procedimiento del [Sprint 2](Sprint-2-Perfilamiento). |
| Retrospectivas | • **Sprint 2:** [Retrospectiva](Sprint-2#retrospectiva-del-sprint-2), [Burndown Chart](Sprint-2#burndownchart-sprint-2) y [reflexión sobre la estimación](#reflexión-sobre-la-estimación-del-sprint-2)<br>• **Sprint 3:** [Retrospectiva](#retrospectiva-sprint-3), al cierre del sprint |

## Retrospectiva Sprint 2

Haciendo [click aquí](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-2#retrospectiva-del-sprint-2), podrán consultar la retrospectiva del Sprint 2, en la que recopilamos los principales puntos conversados durante la reunión, las situaciones que identificamos como equipo y las oportunidades de mejora que propusimos para seguir fortaleciendo nuestra forma de trabajo en el próximo sprint.

## Burndown Chart Sprint 2

Para consultar el análisis del Burndown Chart del Sprint 2, donde se revisan los resultados obtenidos, las situaciones que afectaron su comportamiento y las oportunidades de mejora identificadas para el siguiente sprint, pueden hacer [click aquí](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-2#burndownchart-sprint-2)

## Reflexión sobre la estimación del Sprint 2

El Sprint 2 se planeó con **13 puntos**, por debajo de la velocidad del Sprint 1 (16 puntos), para dejar margen al trabajo transversal ([reflexión del Sprint 1](Sprint-1#reflexión-sobre-la-estimación-del-sprint-1)). Al cierre comparamos esa estimación con lo que pasó.

### Lo planeado frente a lo entregado

| Historia | Puntos | Tareas | Estimación de las tareas (tablero) | Integrada en `develop` |
|---|:---:|:---:|:---:|---|
| [HU04](HU04) Detalle de un artista | 3 | 5 | 10 | 07/11 ([#82](https://github.com/dnunezd/IngSoftAppMobile/pull/82)) |
| [HU07](HU07) Crear un álbum | 5 | 6 | 17 | 07/11 ([#83](https://github.com/dnunezd/IngSoftAppMobile/pull/83)) |
| [HU10](HU10) Agregar artistas favoritos | 5 | 6 | 17 | 10/11 ([#86](https://github.com/dnunezd/IngSoftAppMobile/pull/86)) |
| **Total** | **13** | **17** | **44** | Release [v2.2.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v2.2.0) el 16/11 |

- **Se entregaron los 13 puntos planeados.** Las tres historias quedaron integradas con sus pruebas E2E ([#84](https://github.com/dnunezd/IngSoftAppMobile/pull/84), [#85](https://github.com/dnunezd/IngSoftAppMobile/pull/85) y [#90](https://github.com/dnunezd/IngSoftAppMobile/pull/90), entre el 11 y el 12 de noviembre). La **velocidad del Sprint 2 es de 13 puntos**.
- **La escala de puntos se mantuvo coherente.** La historia de 3 puntos sumó 10 en la estimación de sus tareas y las de 5 sumaron 17 cada una.
- **Las integraciones se adelantaron.** A diferencia del Sprint 1, las tres historias se integraron en la primera mitad del sprint y las tareas se cerraron entre el 7 y el 14 de noviembre.
- **El trabajo sin estimar creció.** Caché con Room ([#89](https://github.com/dnunezd/IngSoftAppMobile/pull/89), [#93](https://github.com/dnunezd/IngSoftAppMobile/pull/93)), refactor de la capa de datos ([#92](https://github.com/dnunezd/IngSoftAppMobile/pull/92)), micro-optimizaciones ([#95](https://github.com/dnunezd/IngSoftAppMobile/pull/95)), Inspect Code ([#96](https://github.com/dnunezd/IngSoftAppMobile/pull/96)) y tres releases: 10 de los 16 PR integrados en el sprint no correspondían a una tarea estimada. El margen de 3 puntos frente al Sprint 1 fue el que permitió absorberlo.
- **Dos tareas se cerraron tarde.** La actualización de la wiki de HU04 y HU10 (T04-6 y T10-7) se cerró el 16/11, un día después del cierre (ver el [análisis del Burndown Chart](Sprint-2#burndownchart-sprint-2)).

### Qué ajustamos para el Sprint 3

| Aprendizaje | Ajuste |
|---|---|
| Con 13 puntos el sprint se completó, pero con mucho trabajo transversal sin estimar. | El Sprint 3 se planeó con **11 puntos** (HU08, HU09 y HU15). El margen cubre el trabajo transversal ya conocido: accesibilidad, pruebas de reconocimiento, perfilamiento de las historias nuevas y el release final. |
| La documentación de la wiki se cerraba al final. | La wiki de cada historia se actualiza junto con su código: T09-6 se cerró el 20/11, un día después de integrar HU09. |
| Los PR esperaban revisión (retrospectiva del Sprint 2). | Los PR de HU09, accesibilidad y HU15 se revisaron e integraron en un día o menos. |
| Los hallazgos del perfilamiento no tenían seguimiento. | Se registraron como issues ([#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108) a [#111](https://github.com/dnunezd/IngSoftAppMobile/issues/111)). |

## Historias de usuario del sprint

| Historia | Nombre | Puntos | Estado al 22/11 |
|---|---|:---:|---|
| [HU08](HU08) | Asociar tracks con un álbum | 3 | En revisión ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)): CI en verde y mejoras pedidas por los revisores |
| [HU09](HU09) | Comentar un álbum | 3 | Integrada en `develop` el 19/11 ([#112](https://github.com/dnunezd/IngSoftAppMobile/pull/112)) |
| [HU15](HU15) | Agregar un álbum a un artista | 5 | Integrada en `develop` el 20/11 ([#114](https://github.com/dnunezd/IngSoftAppMobile/pull/114)) |

## Tareas del sprint

| Id | Tarea | Tipo | Responsable | Issue | Estado al 22/11 |
|---|---|---|---|---|---|
| T08-2 | Implementar consumo de `POST /albums/{albumId}/tracks` | Desarrollo | Lorena Nossa | [#42](https://github.com/dnunezd/IngSoftAppMobile/issues/42) | En revisión ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)) |
| T08-3 | Implementar el formulario de agregar canción y su lógica | Desarrollo | Lorena Nossa | [#43](https://github.com/dnunezd/IngSoftAppMobile/issues/43) | En revisión ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)) |
| T08-4 | Integrar el acceso desde el detalle del álbum | Desarrollo | Lorena Nossa | [#44](https://github.com/dnunezd/IngSoftAppMobile/issues/44) | En revisión ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)) |
| T08-5 | Pruebas E2E de agregar canción | Prueba | Daniel Nuñez | [#45](https://github.com/dnunezd/IngSoftAppMobile/issues/45) | En revisión ([#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)) |
| T08-6 | Pruebas de regresión visual y funcional de HU08 | Prueba | Daniel Nuñez | [#46](https://github.com/dnunezd/IngSoftAppMobile/issues/46) | Por hacer |
| T08-7 | Actualizar la wiki y los mockups de HU08 | Documentación | Lorena Nossa | [#47](https://github.com/dnunezd/IngSoftAppMobile/issues/47) | Por hacer |
| T09-2 | Implementar consumo de `POST /albums/{id}/comments` | Desarrollo | Michael Mora | [#48](https://github.com/dnunezd/IngSoftAppMobile/issues/48) | ✅ Cerrada el 20/11 |
| T09-3 | Implementar la pantalla de comentar un álbum y su lógica | Desarrollo | Michael Mora | [#49](https://github.com/dnunezd/IngSoftAppMobile/issues/49) | ✅ Cerrada el 20/11 |
| T09-4 | Integrar el acceso y la elección del álbum | Desarrollo | Michael Mora | [#50](https://github.com/dnunezd/IngSoftAppMobile/issues/50) | ✅ Cerrada el 20/11 |
| T09-5 | Pruebas E2E de comentar un álbum | Prueba | Daniel Nuñez | [#51](https://github.com/dnunezd/IngSoftAppMobile/issues/51) | En revisión ([#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)) |
| T09-6 | Actualizar la wiki y los mockups de HU09 | Documentación | Michael Mora | [#52](https://github.com/dnunezd/IngSoftAppMobile/issues/52) | ✅ Cerrada el 20/11 |
| T15-2 | Implementar consumo de álbumes y asociación a artista | Desarrollo | Jeffrey Díaz | [#53](https://github.com/dnunezd/IngSoftAppMobile/issues/53) | ✅ Cerrada el 21/11 |
| T15-3 | Implementar la ventana de selección y su lógica | Desarrollo | Jeffrey Díaz | [#54](https://github.com/dnunezd/IngSoftAppMobile/issues/54) | ✅ Cerrada el 21/11 |
| T15-4 | Integrar el acceso y la actualización de la lista de álbumes | Desarrollo | Jeffrey Díaz | [#55](https://github.com/dnunezd/IngSoftAppMobile/issues/55) | ✅ Cerrada el 21/11 |
| T15-5 | Pruebas E2E de asociar un álbum a un artista | Prueba | Daniel Nuñez | [#56](https://github.com/dnunezd/IngSoftAppMobile/issues/56) | En revisión ([#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)) |
| T15-6 | Actualizar la wiki y los mockups de HU15 | Documentación | Jeffrey Díaz | [#57](https://github.com/dnunezd/IngSoftAppMobile/issues/57) | Por hacer |

## Reuniones del sprint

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

La arquitectura se mantiene: sigue siendo **MVVM** con **Repository** y el **Service Adapter** como único acceso al backend (ver la [arquitectura del Sprint 1](Sprint-1#arquitectura) para las capas, las convenciones UML y la base común, y la del [Sprint 2](Sprint-2#arquitectura) para la caché con Room y la capa de datos con interfaces). El Sprint 3 agrega tres escrituras sobre el backend, todas exclusivas del Coleccionista: **agregar una canción** a un álbum (HU08), **comentar un álbum** (HU09) y **asociar un álbum a un artista** (HU15). Siguen el patrón de las escrituras del Sprint 2 (crear álbum y agregar favorito): cada una tiene su pantalla, su `ViewModel` y un método de repositorio, y necesita conexión, porque Room solo guarda lecturas.

Los comentarios tienen un repositorio propio, `ComentarioRepository`, porque su recurso (`/albums/{id}/comments`) no se lee ni se guarda en la caché: solo se publica. La canción se agrega con un método nuevo de `AlbumRepository` y la asociación con uno de `ArtistRepository`, porque cada operación pertenece al recurso del que cuelga. El código usa identificadores en español, como los de las pantallas y los `ViewModel` (`PantallaComentarAlbum`, `ComentarAlbumViewModel`); se conservan en inglés los nombres heredados de los primeros sprints (`AlbumRepository`, `ArtistRepository`, `ServiceAdapter`).

### Tecnologías

Las mismas del [Sprint 2](Sprint-2#arquitectura): Kotlin 2.4.21 y Jetpack Compose con Material 3; `ViewModel`, `StateFlow` y corrutinas con dispatchers inyectados; Navigation Compose; Retrofit 3.0.0, OkHttp 5.5.1 y Gson para la red; Room 2.8.5 para la caché local; Coil para las imágenes; JUnit 4, MockWebServer, Compose UI Test y Espresso para las pruebas. `minSdk` 23 y `targetSdk` 37; las versiones están en `gradle/libs.versions.toml`.

### Conexión con el backend

La app consume [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils). En el Sprint 3 agrega `POST /albums/{albumId}/tracks`, `POST /albums/{id}/comments`, `POST /musicians/{id}/albums/{albumId}` y `PUT /bands/{id}/albums` a los recursos de los sprints anteriores (`/collectors`, `/albums`, `/musicians`, `/bands`, `/performerprizes` y los favoritos de `/collectors/{id}`). La URL base se define al compilar con la propiedad `baseUrl`. La puesta en marcha del backend local y la conexión de un dispositivo físico están en el [README](https://github.com/dnunezd/IngSoftAppMobile#readme).

### Decisiones de diseño del Sprint 3

| Tema | Lo que hace el backend | Decisión de la app |
|---|---|---|
| Agregar canción (HU08) | `POST /albums/{albumId}/tracks` responde 200 con el track; 404 si el álbum no existe; 400 si falta el nombre o la duración. La duración es texto libre | La app exige nombre y duración con formato `m:ss` (por ejemplo, `5:05`) y deshabilita "Guardar" mientras no sean válidos. Si el álbum ya no existe, muestra "El álbum ya no está disponible". Al guardar, vuelve al detalle del álbum |
| Comentar (HU09) | `POST /albums/{id}/comments` recibe `description`, `rating` y `collector.id`; 404 si no existe el álbum o el coleccionista; 400 si los datos son inválidos. Acepta calificaciones de 0 a 5 e incluso decimales, y comentarios repetidos | La app limita la calificación a enteros de 1 a 5 y exige la opinión (máximo 400 caracteres). El coleccionista sale de la sesión. El `ViewModel` ignora un segundo toque mientras publica, para no duplicar el comentario. Si el usuario sale con algo escrito, pregunta "¿Descartar comentario?" |
| Asociar a un músico (HU15) | `POST /musicians/{id}/albums/{albumId}` agrega el músico a los intérpretes del álbum sin quitar a los demás. No evita duplicados | La app muestra deshabilitados, con la etiqueta "Ya asociado", los álbumes que el artista ya tiene |
| Asociar a una banda (HU15) | `POST /bands/{id}/albums/{albumId}` **reemplaza** a todos los intérpretes del álbum por la banda | La app no usa ese endpoint: envía con `PUT /bands/{id}/albums` la lista completa de álbumes de la banda más el nuevo, así ningún álbum pierde a sus otros intérpretes |
| Quién puede hacerlo | El backend no distingue roles | Las tres acciones se muestran solo si la sesión es de Coleccionista |

### Diagrama de componentes

Se mantiene la agrupación por **entidad del dominio**, no por historia: HU08 y HU09 se agregan a la entidad de álbumes y HU15 a la de artistas. `ComentarioRepository` es el único componente nuevo de la capa Model. La ventana de HU15 necesita el listado de álbumes, por eso los `ViewModel` de artistas también usan `AlbumRepository`. Las convenciones UML son las del [Sprint 1](Sprint-1#convenciones-uml-de-los-diagramas).

```mermaid
flowchart TB
    subgraph APP["«component» App Vinilos"]
        direction TB
        subgraph V["«layer» View"]
            NAV["«component»<br/>Navegación"]
            V_ALB["«component»<br/>Pantallas de álbumes<br/>HU01 · HU02 · HU07 · HU08 · HU09"]
            V_ART["«component»<br/>Pantallas de artistas<br/>HU03 · HU04 · HU10 · HU15"]
            V_COL["«component»<br/>Pantallas de coleccionistas<br/>HU00"]
        end
        subgraph VMS["«layer» ViewModel"]
            SES["«component»<br/>Sesión"]
            VM_ALB["«component»<br/>ViewModels de álbumes<br/>HU01 · HU02 · HU07 · HU08 · HU09"]
            VM_ART["«component»<br/>ViewModels de artistas<br/>HU03 · HU04 · HU15"]
            VM_COL["«component»<br/>ViewModels de coleccionistas<br/>HU00 · HU10"]
        end
        subgraph M["«layer» Model"]
            R_COM["«component»<br/>ComentarioRepository"]
            R_ALB["«component»<br/>AlbumRepository"]
            R_ART["«component»<br/>ArtistRepository"]
            R_COL["«component»<br/>CollectorRepository"]
            R_FAV["«component»<br/>FavoriteRepository"]
            I_SA(("Acceso al backend"))
            D_ALB["«component»<br/>AlbumDao"]
            D_ART["«component»<br/>ArtistaDao"]
            D_COL["«component»<br/>ColeccionistaDao"]
            D_FAV["«component»<br/>FavoritoDao"]
            SA["«component»<br/>ServiceAdapter"]
            DB_LOCAL[("«database»<br/>VinilosDb (Room)")]
            CACHE_HTTP[("«database»<br/>Caché HTTP")]
        end
        NAV -.->|«use»| SES
        V_ALB -.->|«use»| VM_ALB
        V_ART -.->|«use»| VM_ART
        V_ART -.->|«use»| VM_COL
        V_COL -.->|«use»| VM_COL
        VM_ALB -.->|«use»| R_COM
        VM_ALB -.->|«use»| R_ALB
        VM_ART -.->|«use»<br/>HU15| R_ALB
        VM_ART -.->|«use»| R_ART
        VM_COL -.->|«use»| R_COL
        VM_COL -.->|«use»| R_FAV
        R_COM -.->|comments| I_SA
        R_ALB -.->|/albums · tracks| I_SA
        R_COL -.->|/collectors| I_SA
        R_FAV -.->|favoritos| I_SA
        R_ART -.->|/musicians#nbsp;·#nbsp;/bands<br/>/performerprizes<br/>álbumes del artista| I_SA
        R_ALB -..->|caché| D_ALB
        R_ART -..->|caché| D_ART
        R_COL -..->|caché| D_COL
        R_FAV -..->|caché| D_FAV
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
| Coleccionistas | HU00 | `PantallaIngreso`, `PantallaColeccionistas`, `PantallaInicio` | `CollectorsViewModel` | `CollectorRepository` → `GET /collectors` | En `develop` |
| Coleccionistas | HU10 | Botón de favorito en `PantallaDetalleArtista` | `FavoritoViewModel` | `FavoriteRepository` → `GET /collectors/{id}/performers`, `POST /collectors/{id}/musicians/{musicianId}` y `/bands/{bandId}` | En `develop` |
| Álbumes | HU01, HU02 | `PantallaCatalogo`, `PantallaDetalleAlbum` | `AlbumsViewModel`, `AlbumViewModel` | `AlbumRepository` → `GET /albums`, `GET /albums/{id}` | En `develop` |
| Álbumes | HU07 | `PantallaCrearAlbum` | `CrearAlbumViewModel` | `AlbumRepository` → `POST /albums` | En `develop` |
| Álbumes | HU08 | `PantallaAgregarCancion`, desde el detalle del álbum | `AgregarCancionViewModel` | `AlbumRepository.agregarCancion` → `POST /albums/{albumId}/tracks` | En revisión ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)) |
| Álbumes | HU09 | `PantallaComentarAlbum`, desde el detalle del álbum | `ComentarAlbumViewModel` | `ComentarioRepository.publicarComentario` → `POST /albums/{id}/comments`; `AlbumRepository` para mostrar el álbum | En `develop` |
| Artistas | HU03, HU04 | `PantallaArtistas`, `PantallaDetalleArtista` | `ArtistsViewModel`, `ArtistaDetalleViewModel` | `ArtistRepository` → `GET /musicians`, `/bands`, `/musicians/{id}`, `/bands/{id}`, `/performerprizes` | En `develop` |
| Artistas | HU15 | `VentanaAsociarAlbum`, en el detalle del artista | `AsociarAlbumViewModel` | `ArtistRepository.asociarAlbum` → `POST /musicians/{id}/albums/{albumId}` o `PUT /bands/{id}/albums`; `AlbumRepository` → `GET /albums` | En `develop` |
| Compartidos | — | Navegación: `MainActivity`, `VinilosNavHost` | Sesión | `ServiceAdapter` | En `develop` |

### Diagrama de paquetes

Los paquetes no cambian en este sprint: cada historia agrega clases a los paquetes existentes. Las dependencias `«import»` siguen yendo hacia abajo, sin ciclos.

```mermaid
flowchart TB
    ROOT["«package»<br/>com.example.vinilos"]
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
            LOCAL["«package»<br/>local"]
            REMOTE["«package»<br/>remote"]
            MODEL["«package»<br/>model"]
        end
    end
    ROOT -.->|«import»| NAV
    NAV -.->|«import»| UI
    NAV -.->|«import»| VM
    UI -.->|«import»| VM
    VM -.->|«import»| REPO
    REPO -.->|«import»| LOCAL
    REPO -.->|«import»| REMOTE
    REPO -.->|«import»| MODEL
```

| Paquete | Contenido nuevo del sprint |
|---|---|
| `ui` | `PantallaComentarAlbum` (subpaquete `comentar`), `VentanaAsociarAlbum` (subpaquete `artistas`) y `PantallaAgregarCancion` (subpaquete `crear`, en [#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)), y los accesos desde los detalles del álbum y del artista. |
| `viewmodel` | `ComentarAlbumViewModel`, `AsociarAlbumViewModel` y `AgregarCancionViewModel`, con su `UiState`, y la validación de la duración (`ValidacionCancion`). |
| `data.repository` | `ComentarioRepository` y su implementación; métodos nuevos en `ArtistRepository` (`asociarAlbum`) y en `AlbumRepository` (`agregarCancion`). |
| `data.remote` | `ComentarioApi`, `TrackApi` y los métodos nuevos de `ArtistApi` (`asociarAlbumAMusico` y `reemplazarAlbumesDeBanda`), con los DTO de las peticiones. |
| `data.model` | `ComentarioNuevo` y la canción nueva de HU08. |

### Diagramas de clases

#### Agregar una canción a un álbum (HU08, en revisión)

Diseño de la rama de [#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115), que puede cambiar con las mejoras pedidas en la revisión. El formulario valida el nombre y la duración `m:ss` en cada cambio y conserva lo escrito si el guardado falla.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class AgregarCancionViewModel {
        -albumId: Int
        +uiState: StateFlow~AgregarCancionUiState~
        +cambiarNombre(valor: String) Unit
        +cambiarDuracion(valor: String) Unit
        +guardar() Unit
    }
    class AgregarCancionUiState {
        <<dataclass>>
        +nombre: String
        +duracion: String
        +errores: Map~CampoCancion, ErrorCancion~
        +albumInfo: InfoAlbumDestino?
        +/puedeGuardar: Boolean
    }
    class EnvioCancion {
        <<enumeration>>
        Editando
        Guardando
        Agregada
        Fallida
        AlbumNoDisponible
    }
    class AlbumRepository {
        <<interface>>
        +agregarCancion(albumId: Int, cancion: Cancion) Result~Unit~
    }
    class TrackApi {
        <<interface>>
        +agregarCancion(albumId: Int, cancion: CrearCancionDto) Response~Unit~
    }

    ViewModel <|-- AgregarCancionViewModel
    AgregarCancionViewModel ..> AgregarCancionUiState : «create»
    AgregarCancionUiState --> "1" EnvioCancion : +envio
    AgregarCancionViewModel --> "1" AlbumRepository : -repositorio
    AlbumRepository ..> TrackApi : «use»
```

#### Comentar un álbum (HU09)

El `ViewModel` carga el álbum para mostrarlo arriba del formulario y publica con el coleccionista de la sesión. Su estado no es sellado, como el de crear álbum: lo escrito se conserva en todas las etapas del envío, también si falla.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class ComentarAlbumViewModel {
        -albumId: Int
        -coleccionistaId: Int
        +uiState: StateFlow~ComentarAlbumUiState~
        +calificar(calificacion: Int) Unit
        +cambiarOpinion(opinion: String) Unit
        +publicar() Unit
        +reintentar() Unit
        +pedirSalir() Unit
        +continuarEscribiendo() Unit
        +descartar() Unit
    }
    class ComentarAlbumUiState {
        <<dataclass>>
        +calificacion: Int?
        +opinion: String
        +confirmarDescarte: Boolean
        +salir: Boolean
        +/puedePublicar: Boolean
        +/tieneBorrador: Boolean
    }
    class CargaAlbum {
        <<interface>>
    }
    class EnvioComentario {
        <<interface>>
    }
    class ComentarioNuevo {
        <<dataclass>>
        +coleccionistaId: Int
        +calificacion: Int
        +descripcion: String
    }
    class ComentarioRepository {
        <<interface>>
        +publicarComentario(albumId: Int, comentario: ComentarioNuevo) Result~Unit~
    }
    class ComentarioRepositoryImpl {
        -dispatcher: CoroutineDispatcher
    }
    class AlbumRepository {
        <<interface>>
        +obtenerAlbum(id: Int) Result~Album~
    }
    class ComentarioApi {
        <<interface>>
    }
    class ServiceAdapter {
        +llamar(bloque: suspend → T) Result~T~
    }

    ViewModel <|-- ComentarAlbumViewModel
    ComentarAlbumViewModel ..> ComentarAlbumUiState : «create»
    ComentarAlbumUiState --> "1" CargaAlbum : +album
    ComentarAlbumUiState --> "1" EnvioComentario : +envio
    ComentarAlbumViewModel ..> ComentarioNuevo : «create»
    ComentarAlbumViewModel --> "1" ComentarioRepository : -comentarioRepository
    ComentarAlbumViewModel --> "1" AlbumRepository : -albumRepository
    ComentarioRepository <|.. ComentarioRepositoryImpl
    ComentarioRepositoryImpl --> "1" ServiceAdapter : -adaptador
    ComentarioRepositoryImpl --> "1" ComentarioApi : -api
    note for CargaAlbum "Cargando, Listo(album) y Error"
    note for EnvioComentario "Editando, Enviando, Fallido (conserva lo escrito) y Publicado"
```

#### Agregar un álbum a un artista (HU15)

La ventana vive en la entrada de navegación del detalle del artista, así que la búsqueda y la selección sobreviven a la rotación. El `ViewModel` combina el catálogo (`AlbumRepository`) con los álbumes que el artista ya tiene, que le pasa el detalle al abrir la ventana, y asocia con `ArtistRepository`. "Asociar" solo se habilita con un álbum seleccionado que la búsqueda esté mostrando.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class AsociarAlbumViewModel {
        -tipo: ArtistType
        -idArtista: Int
        +uiState: StateFlow~AsociarAlbumUiState~
        +abrir(asociados: Set~Int~) Unit
        +buscar(texto: String) Unit
        +seleccionar(id: Int) Unit
        +asociar() Unit
        +cancelar() Unit
        +reintentarCarga() Unit
        +asociadoNotificado() Unit
    }
    class AsociarAlbumUiState {
        <<dataclass>>
        +abierta: Boolean
        +busqueda: String
        +seleccionado: Int?
        +asociando: Boolean
        +errorAlAsociar: Boolean
        +asociados: Set~Int~
        +albumAsociado: AlbumResumen?
        +/visibles: List~AlbumResumen~
        +/sinDisponibles: Boolean
        +/puedeAsociar: Boolean
    }
    class ListadoAsociable {
        <<interface>>
    }
    class ArtistType {
        <<enumeration>>
        MUSICO
        BANDA
    }
    class ArtistRepository {
        <<interface>>
        +obtenerDetalle(tipo: ArtistType, id: Int) Result~ArtistaDetalle~
        +asociarAlbum(tipo: ArtistType, idArtista: Int, idAlbum: Int) Result~Unit~
    }
    class AlbumRepository {
        <<interface>>
        +obtenerAlbumes() Result~List~AlbumResumen~~
    }
    class ArtistApi {
        <<interface>>
        +asociarAlbumAMusico(id: Int, albumId: Int) Response~Unit~
        +reemplazarAlbumesDeBanda(id: Int, albumes: List~IdAlbumDto~) Response~Unit~
    }

    ViewModel <|-- AsociarAlbumViewModel
    AsociarAlbumViewModel ..> AsociarAlbumUiState : «create»
    AsociarAlbumUiState --> "1" ListadoAsociable : +listado
    AsociarAlbumViewModel --> "1" ArtistType : -tipo
    AsociarAlbumViewModel --> "1" ArtistRepository : -artistas
    AsociarAlbumViewModel --> "1" AlbumRepository : -albumes
    ArtistRepository ..> ArtistApi : «use»
    note for ListadoAsociable "Cargando, Listo(albumes) y Error"
    note for ArtistApi "Bandas: PUT con la lista completa más el nuevo, porque el POST reemplaza a los demás intérpretes del álbum"
```

### Diagrama de secuencia

Muestra cómo se publica un comentario (HU09). Agregar una canción (HU08) y asociar un álbum (HU15) siguen la misma secuencia con su `ViewModel`, su método de repositorio y su endpoint. Las flechas continuas con punta llena son llamadas síncronas, las de punta abierta son asíncronas (cada estado que publica el `ViewModel` y que la pantalla observa) y las punteadas son respuestas.

```mermaid
sequenceDiagram
    autonumber
    actor U as Coleccionista
    participant P as :PantallaComentarAlbum
    participant VM as :ComentarAlbumViewModel
    participant R as :ComentarioRepositoryImpl
    participant SA as :ServiceAdapter
    participant B as :BackVynils

    U->>P: toca "Publicar comentario"
    P->>VM: publicar()
    activate VM
    alt sin calificación, sin opinión o ya enviando
        Note over VM: puedePublicar = false: no hace nada
    else formulario completo
        VM-)P: uiState.envio = Enviando
        VM->>R: publicarComentario(albumId, comentario)
        activate R
        Note over R: withContext(dispatcher)
        R->>SA: llamar { api.publicarComentario(albumId, dto) }
        activate SA
        SA->>B: POST /albums/{id}/comments
        alt respuesta 200
            B-->>SA: comentario creado
            SA-->>R: Result.success
            R-->>VM: Result.success(Unit)
            VM-)P: uiState.envio = Publicado
            Note over P: muestra "Comentario publicado" y el detalle vuelve a consultarse
        else 404, 400, sin conexión o error del servidor
            B--xSA: falla
            SA-->>R: Result.failure(ErrorDeCarga)
            R-->>VM: Result.failure(ErrorDeCarga)
            VM-)P: uiState.envio = Fallido (conserva lo escrito)
        end
        deactivate SA
        deactivate R
    end
    deactivate VM
```

## Evidencias de pruebas unitarias en GitHub Actions por PR

Como en los sprints anteriores, cada historia se desarrolla en una rama `feature/*` que sale de `develop` y vuelve a ella por Pull Request (GitFlow). Cada PR ejecuta el flujo de integración continua ([`ci.yml`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/.github/workflows/ci.yml)), con Android Lint y las pruebas unitarias, y solo se integra con *squash and merge*, el flujo en verde y la revisión de dos integrantes. Cada release pasa por una rama `release/*` que lleva la versión a `main`, donde se etiqueta: `release/3.0.0` en la semana 7 y `release/3.1.0` al cierre del sprint.

| PR | Alcance | Autor | Estado al 22/11 | Resultado de la CI |
|---|---|---|---|---|
| [#112](https://github.com/dnunezd/IngSoftAppMobile/pull/112) feat(HU09): comentar un álbum | HU09 | Michael Mora | Integrado el 19/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/44447311209) |
| [#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113) feat(accesibilidad): hallazgos del Accessibility Scanner, fuente ampliada y TalkBack | Accesibilidad | Daniel Nuñez | Integrado el 20/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/44649792255) |
| [#114](https://github.com/dnunezd/IngSoftAppMobile/pull/114) feat(HU15): agregar un álbum a un artista | HU15 | Jeffrey Díaz | Integrado el 20/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/44668871272) |
| [#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115) Feature/hu08 asociar tracks con álbum | HU08 | Lorena Nossa | En revisión: mejoras pedidas | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/44950963628) |
| [#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116) test(HU08, HU09, HU15): pruebas E2E | HU08, HU09 y HU15 | Daniel Nuñez | En revisión: depende de #115 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45050498337) |
| [#118](https://github.com/dnunezd/IngSoftAppMobile/pull/118) chore(release): versión 3.0.0 (Sprint 3) | Release v3.0.0 hacia `main` | Jeffrey Díaz | Integrado el 22/11 con *merge commit* | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45085947042) |

Las pruebas instrumentadas y E2E necesitan un dispositivo, así que se corren a mano antes de integrar, en paralelo en el emulador Nexus 5X (API 23), el emulador Pixel 8 (API 34) y un Motorola Edge 30, cada uno con su propio BackVynils en Docker. Los resultados de cada historia están en `docs/pruebas/sprint-3/` del repositorio (por ejemplo, [HU15](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-3/HU15/resultados.md)).

## Estrategia de pruebas del Sprint 3

La estrategia completa de los tres sprints está en el documento [Estrategia de pruebas de los Sprints 1, 2 y 3 (Word)](https://uniandes-my.sharepoint.com/:w:/g/personal/ma_morap1_uniandes_edu_co/IQAiG90_uju1RJnlNqklWpknATpIJX1v4HtSE6_3_biDTrE?e=FrNaP1). Esta sección resume lo que agrega el Sprint 3 y el avance de su ejecución.
### Objetivos

| Objetivo | Qué mide | Avance al 22/11 |
|---|---|---|
| OBJ01 · Cobertura de criterios con pruebas unitarias y de integración | Cada criterio de aceptación con al menos una prueba automatizada, con TDD | HU09 y HU15 con sus ciclos de TDD documentados en `docs/pruebas/sprint-3/`; HU08 en revisión |
| OBJ02 · Interfaz y navegación con Compose Test | Todos los estados visibles y rutas de navegación de las historias del sprint | En verde: HU09 en el emulador Pixel 8 y HU15 en tres entornos; HU08 en revisión |
| OBJ03 · E2E contra el backend real | Al menos 2 escenarios por historia, con evidencia en PDF | 3 escenarios por historia en [#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116) (en revisión) |
| OBJ04 · Compatibilidad en versiones de Android | Suite instrumentada y verificación manual en al menos dos entornos, incluida la API 23 | HU15 y HU08 en el Nexus 5X (API 23), el Pixel 8 (API 34) y el Motorola Edge 30; HU09 falta en API 23 |
| OBJ05 · Reporte de resultados y defectos | Resultados en el repositorio y defectos como issues | Resultados por historia en `docs/pruebas/sprint-3/` |
| OBJ06 · Regresión funcional de las iteraciones 1 a 3 | E2E de HU00 a HU15 en verde al cierre | Corrida el 25/11 sobre `develop` (v1.1.0 → v2.2.0 → develop): sin regresiones ([resultado](#regresión-entre-versiones), [#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)); falta repetirla sobre la v3.1.0 |
| OBJ07 · Pruebas de reconocimiento | Aleatorias con Monkey y exploración sistemática con DroidBot, sin cierres ni ANR sin issue | ✅ Ejecutadas en el Motorola Edge 30 ([resultados](#pruebas-de-reconocimiento)) |
| OBJ08 · Revisión de accesibilidad | Accessibility Scanner en el 100 % de las pantallas, con TalkBack y fuente ampliada | Ocho pantallas revisadas y corregidas ([página](Sprint-3-Accesibilidad)); faltan las pantallas de HU08, HU09 y HU15 |
| OBJ09 · Análisis de desempeño | Memoria y CPU de todas las historias en tres dispositivos físicos | Semana 8, para HU08, HU09 y HU15 |

### Distribución del esfuerzo

![Distribución de esfuerzo del Sprint 3](images/gantt-sprint-3.png)

La primera semana se dedicó a implementar con TDD las tres historias, a corregir los hallazgos de accesibilidad y a evaluar y ejecutar las herramientas de reconocimiento. HU08 quedó parcial: las mejoras pedidas en la revisión de su PR se hacen al inicio de la semana 8, junto con los E2E de las tres historias, la regresión funcional de todas las historias, el perfilamiento y el release final v3.1.0. La versión [v3.0.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.0.0), con HU09 y HU15, se entregó al cierre de la semana 7.

### Pruebas E2E del sprint

Las pruebas E2E del PR [#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116) siguen el formato de las de HU07 y HU10: un escenario por ID, evidencia en PDF y cambio de OpenSpec por historia. Por historia quedan los tres escenarios más importantes: una validación o salida sin guardar, el flujo completo contra el backend real y el error con reintento.

| Historia | ESC01 (BackVynils) | ESC02 (BackVynils) | ESC03 (`MockWebServer`) |
|---|---|---|---|
| HU08 | Duración con formato inválido: error y "Guardar" deshabilitado hasta corregirla | Formulario completo, "Canción agregada" y la canción en el detalle y en el backend | "Guardando...", error con los datos conservados y reintento |
| HU09 | Salir sin publicar, con y sin algo escrito ("¿Descartar comentario?") | Álbum y coleccionista en pantalla, calificación, "Comentario publicado" y el comentario en el detalle y en el backend | "Publicando...", error con lo escrito conservado y reintento |
| HU15 | Búsqueda sin resultados y "Cancelar" sin asociar | Ventana con "Ya asociado", búsqueda y selección, "Álbum asociado"; la banda conserva sus otros álbumes | Envío en curso, error con la ventana y la selección conservadas y reintento |

### Regresión entre versiones

Resultado de la regresión del Sprint 3 (OBJ06 y T08-6, [#46](https://github.com/dnunezd/IngSoftAppMobile/issues/46)), corrida con las herramientas de [`herramientas/regresion-visual`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/herramientas/regresion-visual) (PR [#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)). Compara cada entrega con la anterior. Una regresión solo puede medirse sobre lo que ya existía, así que hay dos comparaciones:

- **v1.1.0 → v2.2.0 (iteración 1 → 2):** lo que había en la v1.1.0 (HU00 a HU03).
- **v2.2.0 → develop (iteración 2 → 3):** lo que había en la v2.2.0 (suma HU04, HU07 y HU10). Lo nuevo de `develop` (HU08, HU09 y HU15) no tiene con qué compararse.

`develop` es el commit `827d420` (25/11/2026), que incluye la HU08 (#115), la accesibilidad completa e inglés (#120) y las E2E de #116. No es un release: es el candidato a la v3.1.0.

Se usaron dos métodos que se complementan:

| | [1. E2E de cada versión](#1-regresión-con-las-e2e) (principal) | [2. Recorrido por adb](#2-recorrido-por-adb-complementario) (complementario) |
|---|---|---|
| Qué compara | Las capturas que toman las E2E en cada paso, escenario por escenario | Una captura por pantalla, con el mismo recorrido en todas las versiones |
| Funcional | Sí: cada prueba pasa o falla | No |
| Puntos de comparación | 58 (1 → 2) y 143 (2 → 3), con errores, reintentos, rotación y estados vacíos | 14 (1 → 2) y 16 (2 → 3), solo el camino feliz |
| Necesita el código de la versión | Sí: cada versión corre su propia copia de las pruebas | No: maneja la app desde afuera |
| Dispositivo de esta corrida | Samsung SM-S938B (Android 17) | Emulador API 35 |

#### 1. Regresión con las E2E

##### Cómo se hizo

1. Se compilaron la app y sus pruebas desde cada etiqueta (`v1.1.0`, `v2.2.0`) y desde `develop`, con `-PbaseUrl=http://localhost:3000/`.
2. [`correr_e2e.py`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/herramientas/regresion-visual) instala cada versión y corre sus E2E en el mismo Samsung, contra el mismo BackVynils local, guarda el resultado de cada prueba y trae las capturas de `EvidenciaE2E`.
3. **Cada versión corre su propia copia de las pruebas.** Las de una versión no compilan contra el código de la siguiente (desde la v2.2.0 los repositorios son interfaces, #92), pero los escenarios y los nombres de los pasos con captura son idénticos en las tres versiones, así que cada captura tiene su pareja exacta (`FN01_ESC03/02_backend_caido.png`). Entre versiones, las pruebas solo cambiaron en dos verificaciones, por cambios intencionales: `ArtistasE2ETest` ya no busca "Detalle del artista" (la pantalla provisional pasó a ser el detalle real, HU04) y `ArtistaDetalleE2ETest` verifica la fecha con su nuevo formato.
4. Cada versión se corrió **dos veces**. Un paso que cambia entre dos corridas de la misma versión es **inestable** y no se usa para comparar versiones.
5. [`comparar_e2e.py`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/herramientas/regresion-visual) compara paso por paso (con la alineación vertical de `comparar.py`) y cruza el estado de cada prueba en las dos versiones. Cada paso que cambió se revisó a mano.

Clases: `IngresoE2ETest`, `CatalogoE2ETest`, `AlbumDetalleE2ETest`, `ArtistasE2ETest` y `AlbumDetalleBackendRealTest` (v1.1.0), más `ArtistaDetalleE2ETest`, `ArtistasFavoritosE2ETest`, `CrearAlbumE2ETest` y las cinco `*SinConexionE2ETest` (v2.2.0 y develop).

##### Resultado de las pruebas

| Versión | Pruebas | Resultado (las dos corridas) |
|---|---|---|
| v1.1.0 | 19 | 19 OK |
| v2.2.0 | 51 | 50 OK, 1 omitida |
| develop | 51 | 50 OK, 1 omitida |

La omitida es `FN04-ESC04` ("artista sin álbumes ni premios"): se salta sola porque el backend no tiene un artista así. **Ninguna prueba que pasaba en una versión deja de pasar en la siguiente** .

##### Ruido

| Versión | Pasos | Iguales en las dos corridas | Inestables |
|---|---|---|---|
| v1.1.0 | 58 | 56 | 2: el catálogo capturado a veces mientras aún dice "Cargando catálogo de vinilos..." (`FN00_ESC02/04`, `FN02_ESC01/02`) |
| v2.2.0 | 143 | 139 | 4: lo mismo en `FN02_ESC01/02`; en `FN07_ESC02` y `ESC07` el álbum creado lleva la hora en el nombre y el catálogo queda en otra posición |
| develop | 143 | 143 | 0 |

##### v1.1.0 → v2.2.0

58 pasos: **42 iguales, 2 inestables, 14 con cambios**. [Imágenes de los cambios](#galeria-e2e-v1-v2)

| Pasos | Qué cambió | Clasificación |
|---|---|---|
| 11 pasos del catálogo y del detalle (`FN00_ESC01/03`, `FN01_ESC01/02`, `FN01_ESC02/02` y `/03`, `FN01_ESC03/02` y `/03`, `FN01_ESC04/02` y `/03`, `FN01_ESC05/02` y `/03`, `FN02_ESC01/06`), entre 0,2 % y 2,6 % | Mientras carga o sin portada se ve un ícono de disco en lugar de la ilustración "LP EDITION", y la portada tiene un fondo gris propio | Esperado: `PortadaAlbum` con "imagen genérica liviana" (`optimizar-cache-e-imagenes`, #95) |
| [`FN00_ESC03/05`](images/regresion-e2e-v1-v2-FN00_ESC03-05_catalogo_coleccionista.webp) (13,1 %), [`FN01_ESC01/04`](images/regresion-e2e-v1-v2-FN01_ESC01-04_catalogo_coleccionista.webp) (3,3 %) | Lo anterior y el botón "Crear álbum" para el Coleccionista | Esperado: #95 y HU07 |
| [`FN03_ESC04/03`](images/regresion-e2e-v1-v2-FN03_ESC04-03_detalle_objetivo.webp) (6,5 %) | La pantalla provisional del artista pasó a ser el detalle real | Esperado: HU04 |

**Regresiones: ninguna.**

##### v2.2.0 → develop

143 pasos: **122 iguales, 4 inestables, 17 con cambios**. [Imágenes de los cambios](#galeria-e2e-v2-v3)

| Pasos | Qué cambió | Clasificación |
|---|---|---|
| [`FN00_ESC02/02`](images/regresion-e2e-v2-v3-FN00_ESC02-02_listado_coleccionistas.webp), `FN00_ESC03/02` y `/03` (0,6 % a 1,1 %) | Avatares y flechas del selector con colores más oscuros | Esperado: contraste (Accessibility Scanner, #113) |
| 13 pasos de `FN10_ESC02` a `ESC08` (0,9 % a 4,2 %) | "Agregar álbum" junto a "Álbumes" en el detalle del artista del Coleccionista, y "Agregar Favorito" más oscuro | Esperado: HU15 y #113 |
| [`FN10_ESC04/04`](images/regresion-e2e-v2-v3-FN10_ESC04-04_app_abierta_de_nuevo.webp) (0,11 %) | El saludo muestra el coleccionista de prueba, cuyo nombre lleva la hora | Dato dinámico, no es un cambio |

Quedaron idénticos todos los pasos de HU00 a HU04 que recorre el Visitante y los estables de crear un álbum (HU07); los escenarios sin conexión no capturan, pero siguen pasando. **Regresiones: ninguna.**

#### 2. Recorrido por adb (complementario)

##### Cómo se hizo

[`capturar.py`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/herramientas/regresion-visual) recorre la app desde afuera con adb: lee la pantalla con `uiautomator dump`, toca por texto y captura con `screencap`. No usa el código de ninguna versión, así que el mismo recorrido sirve para las tres. Las tres versiones se capturaron seguidas en el emulador (API 35, 1080×2400), sin animaciones, con la barra de estado en modo demo y con la app en español (`cmd locale set-app-locales`, porque `develop` también tiene inglés). `comparar.py` quita las barras del sistema y alinea las capturas antes de comparar.

##### Ruido

0 % en 45 de 46 pantallas repetidas; 0,65 % en `09_detalle_album_canciones` de `develop`, donde el botón flotante "Comentar álbum" no se mueve con la lista. La primera versión del recorrido deslizaba rápido y daba hasta 9,5 % por la inercia; se cambió a un gesto lento.

##### v1.1.0 → v2.2.0

14 pantallas: 9 iguales y 5 con cambios. [Imágenes](#galeria-adb-v1-v2)

| Pantalla | % | Qué cambió | Clasificación |
|---|---|---|---|
| [06 Catálogo (Coleccionista)](images/regresion-adb-v1-v2-06_catalogo_coleccionista.webp) | 21,98 | "Crear álbum"; portadas completas en lugar de recortadas | HU07; portadas: ver abajo |
| [16 Catálogo (Visitante)](images/regresion-adb-v1-v2-16_catalogo_visitante.webp) | 20,19 | Las mismas portadas | Ver abajo |
| [08](images/regresion-adb-v1-v2-08_detalle_album.webp) y [09](images/regresion-adb-v1-v2-09_detalle_album_canciones.webp) Detalle del álbum | 0,41 | Fondo gris detrás de la portada; foto del artista con otro encuadre | #95 |
| [13 Detalle del artista](images/regresion-adb-v1-v2-13_detalle_artista.webp) | 12,73 | La pantalla provisional pasó a ser el detalle real | HU04 y HU10 |

**Las portadas recortadas dependen del dispositivo, no de la versión.** En el emulador, la v1.1.0 mostraba las portadas del catálogo ampliadas y recortadas; en el Samsung (método 1), la misma v1.1.0 las muestra completas, igual que la v2.2.0. Así que no es un cambio visual de la v2.2.0: lo más probable es que la v1.1.0 calculara mal el tamaño de la portada en algunas pantallas y que eso dejara de pasar al reescribirse `PortadaAlbum` en #95. Ninguna versión pierde información.

##### v2.2.0 → develop

16 pantallas: 10 iguales y 6 con cambios. [Imágenes](#galeria-adb-v2-v3)

| Pantalla | % | Qué cambió | Clasificación |
|---|---|---|---|
| [03](images/regresion-adb-v2-v3-03_selector_coleccionistas.webp) y [04](images/regresion-adb-v2-v3-04_selector_busqueda.webp) Selector | 1,03 y 0,56 | Avatares y flechas más oscuros | #113 |
| [08 Detalle del álbum](images/regresion-adb-v2-v3-08_detalle_album.webp) | 2,77 | "Comentar álbum" | HU09 |
| [09 Detalle del álbum, canciones](images/regresion-adb-v2-v3-09_detalle_album_canciones.webp) | 7,55 | "Agregar canción" y "Comentar álbum" | HU08 y HU09 |
| [13](images/regresion-adb-v2-v3-13_detalle_artista.webp) y [14](images/regresion-adb-v2-v3-14_detalle_artista_albumes.webp) Detalle del artista | 5,47 y 5,71 | "Agregar álbum" y "Agregar Favorito" más oscuro | HU15 y #113 |

Las dos pantallas que el método 1 no ve (porque las E2E no las capturan con el Coleccionista) son el detalle del álbum con "Agregar canción" y "Comentar álbum": el recorrido sí las cubre.

#### Conclusión

**No hay regresiones de la v1.1.0 a la v2.2.0 ni de la v2.2.0 a `develop`.** Todas las pruebas que pasaban siguen pasando y cada diferencia visual corresponde a algo planeado: las historias nuevas (HU04, HU07, HU08, HU09, HU10 y HU15), la "imagen genérica liviana" (#95) y las correcciones de contraste (#113).

#### Qué tan confiable es

**Lo que está bien planteado:**

- Comparar solo lo que existía en la versión anterior es lo correcto: una pantalla nueva no tiene línea base, y su regresión se mide en la siguiente entrega.
- Las líneas base salen de las etiquetas del repositorio y se pueden regenerar.
- El ruido se midió con dos corridas por versión, y los pasos inestables se excluyen en lugar de contarse como cambios.
- Con las E2E, la parte funcional (pasa o falla) y la visual se miden en los mismos puntos, los que definió el equipo para cada escenario.
- Los dos métodos coinciden en todo, salvo en las portadas de la v1.1.0, y esa diferencia se explica por el dispositivo.

**Lo que hay que tener en cuenta:**

1. **Detecta cambios, no regresiones.** Entre releases casi todo cambio es intencional. El porcentaje solo dice dónde mirar; la clasificación se hace a mano contra lo que planeaba cada entrega.
2. **"La misma prueba" es la copia de cada versión.** Las pruebas viejas no compilan contra el código nuevo. Aquí las copias son equivalentes (mismos escenarios y pasos, y solo dos verificaciones adaptadas a cambios intencionales), pero hay que revisarlo en cada corrida.
3. **`develop` no es un release.** La comparación 2 → 3 vale para `827d420`; lo ideal es repetirla sobre la etiqueta `v3.1.0`.
4. **Datos dinámicos.** Los escenarios que crean datos ponen la hora en los nombres; esos pasos salen como inestables o con diferencias mínimas que hay que reconocer como tales.
5. **Cobertura.** Solo se compara lo que las E2E capturan (las pruebas sin conexión no capturan nada) y lo que recorre `capturar.py`. No se compara la app en inglés, en modo oscuro o con la fuente ampliada.
6. **Dispositivo.** Cada método corrió en un solo dispositivo, y las portadas muestran que el resultado puede depender de él. Para la entrega conviene correr el método 1 también en la API 23.
7. **Estado del backend.** Todo se corrió contra el mismo BackVynils, que tiene datos de pruebas anteriores (por ejemplo, canciones "Prueba" y "abc" en "Buscando América"). Son iguales para todas las versiones y no afectan la comparación, pero esas capturas no sirven como imagen "oficial" de la app.
8. **APK de depuración**, no los publicados (que apuntan al backend desplegado). El código de la interfaz es el mismo.

#### Galería de cambios
Cada imagen muestra la versión anterior, la nueva y las diferencias en rojo. Solo se incluyen los pasos y pantallas que cambiaron.

<a id="galeria-e2e-v1-v2"></a>

##### E2E · v1.1.0 → v2.2.0

<details>
<summary>14 imágenes</summary>

**FN00_ESC01/03_catalogo_visitante**

![FN00_ESC01/03_catalogo_visitante](images/regresion-e2e-v1-v2-FN00_ESC01-03_catalogo_visitante.webp)

**FN00_ESC03/05_catalogo_coleccionista**

![FN00_ESC03/05_catalogo_coleccionista](images/regresion-e2e-v1-v2-FN00_ESC03-05_catalogo_coleccionista.webp)

**FN01_ESC01/02_catalogo_visitante**

![FN01_ESC01/02_catalogo_visitante](images/regresion-e2e-v1-v2-FN01_ESC01-02_catalogo_visitante.webp)

**FN01_ESC01/04_catalogo_coleccionista**

![FN01_ESC01/04_catalogo_coleccionista](images/regresion-e2e-v1-v2-FN01_ESC01-04_catalogo_coleccionista.webp)

**FN01_ESC02/02_final_del_catalogo**

![FN01_ESC02/02_final_del_catalogo](images/regresion-e2e-v1-v2-FN01_ESC02-02_final_del_catalogo.webp)

**FN01_ESC02/03_tras_actualizar**

![FN01_ESC02/03_tras_actualizar](images/regresion-e2e-v1-v2-FN01_ESC02-03_tras_actualizar.webp)

**FN01_ESC03/02_backend_caido**

![FN01_ESC03/02_backend_caido](images/regresion-e2e-v1-v2-FN01_ESC03-02_backend_caido.webp)

**FN01_ESC03/03_recuperado**

![FN01_ESC03/03_recuperado](images/regresion-e2e-v1-v2-FN01_ESC03-03_recuperado.webp)

**FN01_ESC04/02_antes_de_girar**

![FN01_ESC04/02_antes_de_girar](images/regresion-e2e-v1-v2-FN01_ESC04-02_antes_de_girar.webp)

**FN01_ESC04/03_despues_de_girar**

![FN01_ESC04/03_despues_de_girar](images/regresion-e2e-v1-v2-FN01_ESC04-03_despues_de_girar.webp)

**FN01_ESC05/02_detalle**

![FN01_ESC05/02_detalle](images/regresion-e2e-v1-v2-FN01_ESC05-02_detalle.webp)

**FN01_ESC05/03_regreso_al_catalogo**

![FN01_ESC05/03_regreso_al_catalogo](images/regresion-e2e-v1-v2-FN01_ESC05-03_regreso_al_catalogo.webp)

**FN02_ESC01/06_regreso_catalogo**

![FN02_ESC01/06_regreso_catalogo](images/regresion-e2e-v1-v2-FN02_ESC01-06_regreso_catalogo.webp)

**FN03_ESC04/03_detalle_objetivo**

![FN03_ESC04/03_detalle_objetivo](images/regresion-e2e-v1-v2-FN03_ESC04-03_detalle_objetivo.webp)

</details>

<a id="galeria-e2e-v2-v3"></a>

##### E2E · v2.2.0 → develop

<details>
<summary>17 imágenes</summary>

**FN00_ESC02/02_listado_coleccionistas**

![FN00_ESC02/02_listado_coleccionistas](images/regresion-e2e-v2-v3-FN00_ESC02-02_listado_coleccionistas.webp)

**FN00_ESC03/02_listado_coleccionistas**

![FN00_ESC03/02_listado_coleccionistas](images/regresion-e2e-v2-v3-FN00_ESC03-02_listado_coleccionistas.webp)

**FN00_ESC03/03_busqueda_filtrada**

![FN00_ESC03/03_busqueda_filtrada](images/regresion-e2e-v2-v3-FN00_ESC03-03_busqueda_filtrada.webp)

**FN10_ESC02/02_agregar_favorito**

![FN10_ESC02/02_agregar_favorito](images/regresion-e2e-v2-v3-FN10_ESC02-02_agregar_favorito.webp)

**FN10_ESC03/02_agregar_favorito**

![FN10_ESC03/02_agregar_favorito](images/regresion-e2e-v2-v3-FN10_ESC03-02_agregar_favorito.webp)

**FN10_ESC03/03_favorito_con_confirmacion**

![FN10_ESC03/03_favorito_con_confirmacion](images/regresion-e2e-v2-v3-FN10_ESC03-03_favorito_con_confirmacion.webp)

**FN10_ESC03/04_confirmacion_oculta**

![FN10_ESC03/04_confirmacion_oculta](images/regresion-e2e-v2-v3-FN10_ESC03-04_confirmacion_oculta.webp)

**FN10_ESC04/02_agregar_favorito**

![FN10_ESC04/02_agregar_favorito](images/regresion-e2e-v2-v3-FN10_ESC04-02_agregar_favorito.webp)

**FN10_ESC04/04_app_abierta_de_nuevo**

![FN10_ESC04/04_app_abierta_de_nuevo](images/regresion-e2e-v2-v3-FN10_ESC04-04_app_abierta_de_nuevo.webp)

**FN10_ESC05/02_ya_es_favorito**

![FN10_ESC05/02_ya_es_favorito](images/regresion-e2e-v2-v3-FN10_ESC05-02_ya_es_favorito.webp)

**FN10_ESC06/02_no_se_pudo_comprobar**

![FN10_ESC06/02_no_se_pudo_comprobar](images/regresion-e2e-v2-v3-FN10_ESC06-02_no_se_pudo_comprobar.webp)

**FN10_ESC06/03_comprobado_al_reintentar**

![FN10_ESC06/03_comprobado_al_reintentar](images/regresion-e2e-v2-v3-FN10_ESC06-03_comprobado_al_reintentar.webp)

**FN10_ESC07/02_agregar_favorito**

![FN10_ESC07/02_agregar_favorito](images/regresion-e2e-v2-v3-FN10_ESC07-02_agregar_favorito.webp)

**FN10_ESC07/03_guardando**

![FN10_ESC07/03_guardando](images/regresion-e2e-v2-v3-FN10_ESC07-03_guardando.webp)

**FN10_ESC07/04_error_al_guardar**

![FN10_ESC07/04_error_al_guardar](images/regresion-e2e-v2-v3-FN10_ESC07-04_error_al_guardar.webp)

**FN10_ESC07/05_guardado_al_reintentar**

![FN10_ESC07/05_guardado_al_reintentar](images/regresion-e2e-v2-v3-FN10_ESC07-05_guardado_al_reintentar.webp)

**FN10_ESC08/02_artista_no_disponible**

![FN10_ESC08/02_artista_no_disponible](images/regresion-e2e-v2-v3-FN10_ESC08-02_artista_no_disponible.webp)

</details>

<a id="galeria-adb-v1-v2"></a>

##### Recorrido por adb · v1.1.0 → v2.2.0

<details>
<summary>5 imágenes</summary>

**06_catalogo_coleccionista**

![06_catalogo_coleccionista](images/regresion-adb-v1-v2-06_catalogo_coleccionista.webp)

**08_detalle_album**

![08_detalle_album](images/regresion-adb-v1-v2-08_detalle_album.webp)

**09_detalle_album_canciones**

![09_detalle_album_canciones](images/regresion-adb-v1-v2-09_detalle_album_canciones.webp)

**13_detalle_artista**

![13_detalle_artista](images/regresion-adb-v1-v2-13_detalle_artista.webp)

**16_catalogo_visitante**

![16_catalogo_visitante](images/regresion-adb-v1-v2-16_catalogo_visitante.webp)

</details>

<a id="galeria-adb-v2-v3"></a>

##### Recorrido por adb · v2.2.0 → develop

<details>
<summary>6 imágenes</summary>

**03_selector_coleccionistas**

![03_selector_coleccionistas](images/regresion-adb-v2-v3-03_selector_coleccionistas.webp)

**04_selector_busqueda**

![04_selector_busqueda](images/regresion-adb-v2-v3-04_selector_busqueda.webp)

**08_detalle_album**

![08_detalle_album](images/regresion-adb-v2-v3-08_detalle_album.webp)

**09_detalle_album_canciones**

![09_detalle_album_canciones](images/regresion-adb-v2-v3-09_detalle_album_canciones.webp)

**13_detalle_artista**

![13_detalle_artista](images/regresion-adb-v2-v3-13_detalle_artista.webp)

**14_detalle_artista_albumes**

![14_detalle_artista_albumes](images/regresion-adb-v2-v3-14_detalle_artista_albumes.webp)

</details>

#### Cómo repetirla

Las herramientas y los comandos están en el repositorio: [`herramientas/regresion-visual`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/herramientas/regresion-visual).

### Pruebas de reconocimiento

Se ejecutaron el 22/11 en un **Motorola Edge 30 (Android 14)**, 20 minutos por herramienta, sobre una variante de la app con otro identificador (`com.example.vinilos.revision`) y contra una instancia propia de BackVynils en Docker, porque las herramientas crean comentarios, favoritos y otros datos. Ninguna encontró cierres inesperados (crashes) ni bloqueos por falta de respuesta (ANR) de la app.

| Prueba | Herramienta y ajustes | Resultado |
|---|---|---|
| Exploración sistemática | **DroidBot**, estrategia sistemática en profundidad (`dfs_greedy`). Dos ajustes: un parche de una línea que corrige un error de DroidBot por el cual sus gestos de desplazamiento no movían la pantalla, y un guion JSON que entra como Coleccionista (Manolo Bellon) y, desde el inicio, abre el listado de artistas el 60 % de las veces | **8 de las 9 historias integradas** (HU00 a HU04, HU09, HU10 y HU15) y 25 estados distintos; agregó un favorito en el backend de prueba. Abrió la ventana de HU15 sin completar una asociación. Genera un mapa navegable de pantallas en HTML |
| Aleatorias | **Monkey de Android** por lotes de semillas fijas (1001 a 1026), con 300 ms entre eventos y sin teclas de sistema (`--pct-syskeys 0`), con la app fijada en pantalla (`am task lock`). Un script propio toma una captura cada 4 segundos y genera un reporte HTML | **17.935 eventos**, 0 crashes y 0 ANR; las 293 capturas quedaron dentro de la app. Cada semilla se puede repetir con su comando para reproducir una falla |

HU08 se explorará cuando se integre su PR. HU10 y HU15 se completan con exploración manual guiada, porque DroidBot abrió sus pantallas pero no completó un favorito nuevo por la interfaz ni una asociación.

**Por qué estas herramientas:** antes de ejecutarlas se evaluaron tres rippers en los emuladores Pixel 8 (API 34) y Nexus 5X (API 23), con la misma instancia de BackVynils.

| Herramienta | ¿Corre tal cual? | Historias alcanzadas | Decisión |
|---|---|:---:|---|
| RIP (The Software Design Lab) | No: se cuelga en Android 14 y falla al instalar con el adb actual, también en API 23 | 3 de 9, con tres parches | Descartada |
| DroidBot | Sí, pero sus desplazamientos no mueven la pantalla (parche de una línea) | 8 de 9, con guion | **Elegida** |
| Fastbot2 (ByteDance) | Sí | 6 de 9, guiado | Alternativa: no llega a las funciones del Coleccionista ni genera un mapa de pantallas |
| Monkey de Android | Sí, viene con el SDK | — | **Elegida** para las aleatorias: reproducible por semilla |

📂 **[Evidencias de las pruebas de reconocimiento (OneDrive)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgBYwe_EYlK7Q4jvhFK9CDLhAUHs2XRQaEXLKksf2ddsiPU?e=NYb04v)**: mapa de pantallas de DroidBot, reporte de Monkey con sus capturas, el guion, el script y el respaldo de los ajustes del dispositivo. Se sugiere descargar la carpeta para ver los reportes HTML con normalidad.

### Accesibilidad

La revisión con el Accessibility Scanner, la fuente ampliada al 200 % y TalkBack de las ocho pantallas de los Sprints 1 y 2 está en **[Adopción de accesibilidad](Sprint-3-Accesibilidad)** (PR [#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113)). Las pantallas de HU08, HU09 y HU15 se revisan con el mismo procedimiento en la semana 8.

### Perfilamiento

HU08, HU09 y HU15 se perfilan en la semana 8 en los tres dispositivos físicos, con el procedimiento del [análisis del Sprint 2](Sprint-2-Perfilamiento), y sus resultados se agregan a esta página.

## Retrospectiva Sprint 3

| Qué salió bien | Qué se puede mejorar | Acciones para el siguiente sprint |
|---|---|---|
| *Por completar al cierre del sprint* | *Por completar al cierre del sprint* | *Por completar al cierre del sprint* |
