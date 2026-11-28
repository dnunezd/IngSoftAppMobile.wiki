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
| Regresión | [Regresión entre versiones](Sprint-3-Regresion): v1.1.0 → v2.2.0 → develop (`827d420`) con las E2E de cada versión y un recorrido por adb ([#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)) |
| Perfilamiento | [Análisis general del perfilamiento](Sprint-3-Perfilamiento): nueve HU, incluidas HU08, HU09 y HU15, en cuatro dispositivos, antes y después de las micro-optimizaciones del PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123) |
| Calidad: Lint e Inspect Code | [Revisión de calidad con Lint e Inspect Code](#revisión-de-calidad-con-lint-e-inspect-code): Inspect Code, Lint con todos los checks y microoptimizaciones ([#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123)) |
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
| T08-6 | Pruebas de regresión visual y funcional de HU08 | Prueba | Daniel Nuñez | [#46](https://github.com/dnunezd/IngSoftAppMobile/issues/46) | ✅ Cerrada el 25/11 ([#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)) |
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

Se mantiene la agrupación por **entidad del dominio**, no por historia: HU08 y HU09 se agregan a la entidad de álbumes y HU15 a la de artistas. `CommentRepository` es el único componente nuevo de la capa Model. La ventana de HU15 necesita el listado de álbumes, por eso los `ViewModel` de artistas también usan `AlbumRepository`. Las convenciones UML son las del [Sprint 1](Sprint-1#convenciones-uml-de-los-diagramas).

```mermaid
flowchart TB
    subgraph APP["«component» App Vinilos"]
        direction TB
        subgraph V["«layer» View"]
            NAV["«component»<br/>Navigation"]
            V_ALB["«component»<br/>Albums screens<br/>HU01 · HU02 · HU07 · HU08 · HU09"]
            V_ART["«component»<br/>Artists screens<br/>HU03 · HU04 · HU10 · HU15"]
            V_COL["«component»<br/>Collectors screens<br/>HU00"]
        end
        subgraph VMS["«layer» ViewModel"]
            SES["«component»<br/>Session"]
            VM_ALB["«component»<br/>Albums ViewModels<br/>HU01 · HU02 · HU07 · HU08 · HU09"]
            VM_ART["«component»<br/>Artists ViewModels<br/>HU03 · HU04 · HU15"]
            VM_COL["«component»<br/>Collectors ViewModels<br/>HU00 · HU10"]
        end
        subgraph M["«layer» Model"]
            R_COM["«component»<br/>CommentRepository"]
            R_ALB["«component»<br/>AlbumRepository"]
            R_ART["«component»<br/>ArtistRepository"]
            R_COL["«component»<br/>CollectorRepository"]
            R_FAV["«component»<br/>FavoriteRepository"]
            I_SA(("Backend access"))
            D_ALB["«component»<br/>AlbumDao"]
            D_ART["«component»<br/>ArtistDao"]
            D_COL["«component»<br/>CollectorDao"]
            D_FAV["«component»<br/>FavoriteDao"]
            SA["«component»<br/>ServiceAdapter"]
            DB_LOCAL[("«database»<br/>VinilosDb (Room)")]
            CACHE_HTTP[("«database»<br/>HTTP Cache")]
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
        R_FAV -.->|favorites| I_SA
        R_ART -.->|/musicians#nbsp;·#nbsp;/bands<br/>/performerprizes<br/>artist's albums| I_SA
        R_ALB -..->|cache| D_ALB
        R_ART -..->|cache| D_ART
        R_COL -..->|cache| D_COL
        R_FAV -..->|cache| D_FAV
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
        API["«component»<br/>Vinilos Services"]
        DB[("«database»<br/>Database")]
        API -.->|«use»| DB
    end
    SA -.->|«use»| I_REST
    I_REST --- API
    CACHE_HTTP ~~~ I_REST
    DB_LOCAL ~~~ I_REST
```

| Entidad | Historias | View | ViewModel | Model | Estado |
|---|---|---|---|---|---|
| Collectors | HU00 | `EntryScreen`, `CollectorsScreen`, `HomeScreen` | `CollectorsViewModel` | `CollectorRepository` → `GET /collectors` | En `develop` |
| Collectors | HU10 | Botón de favorito en `ArtistDetailScreen` | `FavoriteViewModel` | `FavoriteRepository` → `GET /collectors/{id}/performers`, `POST /collectors/{id}/musicians/{musicianId}` y `/bands/{bandId}` | En `develop` |
| Albums | HU01, HU02 | `CatalogScreen`, `AlbumDetailScreen` | `AlbumsViewModel`, `AlbumViewModel` | `AlbumRepository` → `GET /albums`, `GET /albums/{id}` | En `develop` |
| Albums | HU07 | `CreateAlbumScreen` | `CreateAlbumViewModel` | `AlbumRepository` → `POST /albums` | En `develop` |
| Albums | HU08 | `AddTrackScreen`, desde el detalle del álbum | `AddTrackViewModel` | `AlbumRepository.addTrack` → `POST /albums/{albumId}/tracks` | En `develop` |
| Albums | HU09 | `AddCommentScreen`, desde el detalle del álbum | `AddCommentViewModel` | `CommentRepository.postComment` → `POST /albums/{id}/comments`; `AlbumRepository` para mostrar el álbum | En `develop` |
| Artists | HU03, HU04 | `ArtistsScreen`, `ArtistDetailScreen` | `ArtistsViewModel`, `ArtistDetailViewModel` | `ArtistRepository` → `GET /musicians`, `/bands`, `/musicians/{id}`, `/bands/{id}`, `/performerprizes` | En `develop` |
| Artists | HU15 | `AssociateAlbumDialog`, en el detalle del artista | `AssociateAlbumViewModel` | `ArtistRepository.associateAlbum` → `POST /musicians/{id}/albums/{albumId}` o `PUT /bands/{id}/albums`; `AlbumRepository` → `GET /albums` | En `develop` |
| Shared | — | Navegación: `MainActivity`, `VinilosNavHost` | `SessionViewModel` | `ServiceAdapter` | En `develop` |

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
| `ui.comentar`, `ui.artistas`, `ui.crear` | `AddCommentScreen`, `AssociateAlbumDialog` y `AddTrackScreen` ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)), y los accesos desde los detalles del álbum y del artista. |
| `viewmodel` | `AddCommentViewModel`, `AssociateAlbumViewModel` y `AddTrackViewModel`, con su `UiState`, y la validación de la duración (`TrackValidation`). |
| `data.repository` | `CommentRepository` y su implementación (`CommentRepositoryImpl`); métodos nuevos en `ArtistRepository` (`associateAlbum`) y en `AlbumRepository` (`addTrack`). |
| `data.remote` | `CommentApi`, `TrackApi` y los métodos nuevos de `ArtistApi` (`associateAlbumWithPerformer` y `replaceBandAlbums`), con los DTO de las peticiones. |
| `data.model` | `NewComment` y `Track` (modelo de la canción de HU08). |

### Diagramas de clases

#### Agregar una canción a un álbum (HU08, en revisión)

Diseño de la rama de [#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115), que puede cambiar con las mejoras pedidas en la revisión. El formulario valida el nombre y la duración `m:ss` en cada cambio y conserva lo escrito si el guardado falla.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class AddTrackViewModel {
        -albumId: Int
        +uiState: StateFlow~AddTrackUiState~
        +changeName(value: String) Unit
        +changeDuration(value: String) Unit
        +save() Unit
    }
    class AddTrackUiState {
        <<dataclass>>
        +name: String
        +duration: String
        +errors: Map~TrackField, TrackError~
        +submission: TrackSubmission
        +albumInfo: TargetAlbumInfo?
        +/canSave: Boolean
    }
    class TrackSubmission {
        <<enumeration>>
        Editing
        Saving
        Added
        Failed
        AlbumNotAvailable
    }
    class AlbumRepository {
        <<interface>>
        +addTrack(albumId: Int, track: Track) Result~Unit~
    }
    class TrackApi {
        <<interface>>
        +addTrack(albumId: Int, track: CrearTrackDto) Response~Unit~
    }

    ViewModel <|-- AddTrackViewModel
    AddTrackViewModel ..> AddTrackUiState : «create»
    AddTrackUiState --> "1" TrackSubmission : +submission
    AddTrackViewModel --> "1" AlbumRepository : -repository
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
    class AddCommentViewModel {
        -albumId: Int
        -collectorId: Int
        +uiState: StateFlow~AddCommentUiState~
        +rate(rating: Int) Unit
        +changeOpinion(opinion: String) Unit
        +post() Unit
        +retry() Unit
        +requestExit() Unit
        +continueWriting() Unit
        +discard() Unit
    }
    class AddCommentUiState {
        <<dataclass>>
        +rating: Int?
        +opinion: String
        +confirmDiscard: Boolean
        +exit: Boolean
        +/canPublish: Boolean
        +/hasDraft: Boolean
    }
    class AlbumLoad {
        <<interface>>
    }
    class CommentSubmission {
        <<interface>>
    }
    class NewComment {
        <<dataclass>>
        +collectorId: Int
        +rating: Int
        +description: String
    }
    class CommentRepository {
        <<interface>>
        +postComment(albumId: Int, comment: NewComment) Result~Unit~
    }
    class CommentRepositoryImpl {
        -dispatcher: CoroutineDispatcher
    }
    class AlbumRepository {
        <<interface>>
        +getAlbum(id: Int) Result~Album~
    }
    class CommentApi {
        <<interface>>
    }
    class ServiceAdapter {
        +call(block: suspend → T) Result~T~
    }

    ViewModel <|-- AddCommentViewModel
    AddCommentViewModel ..> AddCommentUiState : «create»
    AddCommentUiState --> "1" AlbumLoad : +album
    AddCommentUiState --> "1" CommentSubmission : +submission
    AddCommentViewModel ..> NewComment : «create»
    AddCommentViewModel --> "1" CommentRepository : -commentRepository
    AddCommentViewModel --> "1" AlbumRepository : -albumRepository
    CommentRepository <|.. CommentRepositoryImpl
    CommentRepositoryImpl --> "1" ServiceAdapter : -adapter
    CommentRepositoryImpl --> "1" CommentApi : -api
    note for AlbumLoad "Loading, Ready(album) and Error"
    note for CommentSubmission "Editing, Sending, Failed (keeps what was written) and Published"
```

#### Agregar un álbum a un artista (HU15)

La ventana vive en la entrada de navegación del detalle del artista, así que la búsqueda y la selección sobreviven a la rotación. El `ViewModel` combina el catálogo (`AlbumRepository`) con los álbumes que el artista ya tiene, que le pasa el detalle al abrir la ventana, y asocia con `ArtistRepository`. "Asociar" solo se habilita con un álbum seleccionado que la búsqueda esté mostrando.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class AssociateAlbumViewModel {
        -type: ArtistType
        -artistId: Int
        +uiState: StateFlow~AssociateAlbumUiState~
        +open(associated: Set~Int~) Unit
        +search(text: String) Unit
        +select(id: Int) Unit
        +associate() Unit
        +cancel() Unit
        +retryLoad() Unit
        +associatedNotified() Unit
    }
    class AssociateAlbumUiState {
        <<dataclass>>
        +open: Boolean
        +search: String
        +selected: Int?
        +associating: Boolean
        +associateError: Boolean
        +associated: Set~Int~
        +associatedAlbum: AlbumSummary?
        +/visible: List~AlbumSummary~
        +/noneAvailable: Boolean
        +/canAssociate: Boolean
    }
    class AssociableList {
        <<interface>>
    }
    class ArtistType {
        <<enumeration>>
        MUSICIAN
        BAND
    }
    class ArtistRepository {
        <<interface>>
        +getDetail(type: ArtistType, id: Int) Result~ArtistDetail~
        +associateAlbum(type: ArtistType, artistId: Int, albumId: Int) Result~Unit~
    }
    class AlbumRepository {
        <<interface>>
        +getAlbums() Result~List~AlbumSummary~~
    }
    class ArtistApi {
        <<interface>>
        +associateAlbumWithPerformer(id: Int, albumId: Int) Response~Unit~
        +replaceBandAlbums(id: Int, albums: List~IdAlbumDto~) Response~Unit~
    }

    ViewModel <|-- AssociateAlbumViewModel
    AssociateAlbumViewModel ..> AssociateAlbumUiState : «create»
    AssociateAlbumUiState --> "1" AssociableList : +list
    AssociateAlbumViewModel --> "1" ArtistType : -type
    AssociateAlbumViewModel --> "1" ArtistRepository : -artists
    AssociateAlbumViewModel --> "1" AlbumRepository : -albums
    ArtistRepository ..> ArtistApi : «use»
    note for AssociableList "Loading, Ready(albums) and Error"
    note for ArtistApi "Bands: PUT with the full list plus the new one, because POST replaces the album's other performers"
```

### Diagrama de secuencia

Muestra cómo se publica un comentario (HU09). Agregar una canción (HU08) y asociar un álbum (HU15) siguen la misma secuencia con su `ViewModel`, su método de repositorio y su endpoint. Las flechas continuas con punta llena son llamadas síncronas, las de punta abierta son asíncronas (cada estado que publica el `ViewModel` y que la pantalla observa) y las punteadas son respuestas.

```mermaid
sequenceDiagram
    autonumber
    actor U as Coleccionista
    participant P as :AddCommentScreen
    participant VM as :AddCommentViewModel
    participant R as :CommentRepositoryImpl
    participant SA as :ServiceAdapter
    participant B as :BackVynils

    U->>P: toca "Publicar comentario"
    P->>VM: post()
    activate VM
    alt sin calificación, sin opinión o ya enviando
        Note over VM: puedePublicar = false: no hace nada
    else formulario completo
        VM-)P: uiState.envio = Enviando
        VM->>R: postComment(albumId, comentario)
        activate R
        Note over R: withContext(dispatcher)
        R->>SA: call { api.postComment(albumId, dto) }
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
            SA-->>R: Result.failure(LoadError)
            R-->>VM: Result.failure(LoadError)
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
| OBJ06 · Regresión funcional de las iteraciones 1 a 3 | E2E de HU00 a HU15 en verde al cierre | Corrida el 25/11 (v1.1.0 → v2.2.0 → develop (`827d420`)): sin regresiones ([página](Sprint-3-Regresion), [#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)); falta repetirla sobre la v3.1.0 |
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

La regresión de la v1.1.0 a la v2.2.0 y de la v2.2.0 a develop (`827d420`), con las E2E de cada versión y con un recorrido por adb, está en **[Regresión entre versiones](Sprint-3-Regresion)** (PR [#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)). Resultado al 25/11: ninguna prueba que pasaba deja de pasar y cada diferencia visual corresponde a algo planeado. Falta repetirla sobre la v3.1.0.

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

El perfilamiento de las nueve HU, incluidas HU08, HU09 y HU15, en tres dispositivos físicos y un emulador, está en **[Análisis general del perfilamiento](Sprint-3-Perfilamiento)**. Compara `develop` antes y después de las micro-optimizaciones del PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123). Ninguna HU empeora. El método puente `access$filtrar` desaparece de las pilas, y las ilustraciones del inicio pesan 232 KB menos sin cambiar la memoria. HU15 es la HU con más memoria del sprint.

## Revisión de calidad con Lint e Inspect Code

### Qué se hizo

Igual que en el Sprint 2, se ejecutó **Inspect Code** de Android Studio (perfil *Project Default*) sobre todo el proyecto y **Lint** de Android (`lintDebug`) como verificación. Lint también corre en la CI en cada Pull Request.

A diferencia del Sprint 2, en el perfil se activaron los checks de Lint que vienen **apagados por defecto** y que miden rendimiento y tamaño de la app: *Synthetic Accessor*, *Duplicate Strings*, *Convert to WebP* y el de comillas tipográficas. Sin ellos, Inspect Code y la CI solo reportaban versiones nuevas de dependencias. Por consola se hizo lo mismo con `lint { checkAllWarnings = true }`, de forma temporal y sin subirlo al repositorio.

Se compararon dos puntos de `develop`:

- **baseline:** `d7c6034` (PR [#122](https://github.com/dnunezd/IngSoftAppMobile/pull/122)), antes de las correcciones.
- **latest:** `278dedc` (PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123)), con las correcciones.

### Qué se detectó

Inspect Code reportó **46.333 ítems** en `baseline`. Igual que en el Sprint 2, la mayoría no son errores del código:

| Categoría | Ítems | Qué es |
|---|---|---|
| Proofreading: ortografía (*typos*) | 45.892 | El diccionario está en inglés y marca el texto en español. No es un error del proyecto. |
| Proofreading: gramática y estilo | 71 + 21 | Redacción de textos y documentación, no del código. |
| Android Lint: Performance | 105 | *Duplicate Strings* (103) y *Synthetic Accessor* (2). |
| Android Lint: Usability | 20 | Comillas tipográficas en los textos en inglés (19) y *Convert to WebP* (1). |
| Android Lint: Correctness | 8 | Versiones más nuevas de AGP y de librerías. |
| Resto (Android, XML, Java, Kotlin, HTML y Markdown) | 18 errores, 134 advertencias y 64 débiles | Sin cambios entre `baseline` y `latest`. |

### Antes y después en Inspect Code

Misma inspección (perfil *Project Default* con los checks activados) sobre `baseline` y sobre `latest`, leída del panel *Inspection Results*:

En Baseline:

![Inspect Code en baseline (d7c6034)](images/sprint3-inspect-code-baseline.webp)

En Latest:

![Inspect Code en latest (278dedc)](images/sprint3-inspect-code-latest.webp)

Resumen comparativo

| Grupo | baseline | latest |
|---|---|---|
| **Total de ítems** | **46.333** | **46.332** |
| **Errores** (Android 8 y XML 10) | **18** | **18** |
| **Advertencias (warnings)** | **267** | **265** |
| · Android Lint: Performance | 105 | 103 |
| &nbsp;&nbsp;· *Synthetic Accessor* | 2 | **0** |
| &nbsp;&nbsp;· *Duplicate Strings* | 103 | 103 |
| · Android Lint: Usability | 20 | 20 |
| &nbsp;&nbsp;· *Convert to WebP* | 1 (`inicio_artistas.png`) | 1 (`ingreso_visitante.jpg`) |
| &nbsp;&nbsp;· Comillas tipográficas | 19 | 19 |
| · Android Lint: Correctness | 8 | 8 |
| · Java | 92 | 92 |
| · Kotlin | 38 | 38 |
| · HTML y Markdown | 4 | 4 |
| **Advertencias débiles (weak)** | **64** | **64** |
| Proofreading: gramática y estilo | 92 | 92 |
| Ortografía (*typos*) | 45.892 | 45.893 |

- Los avisos de *Synthetic Accessor* bajan de 2 a 0; el resto de categorías no cambia.
- *Convert to WebP* es un único aviso para todo el proyecto que señala la imagen más pesada que se puede convertir. Al pasar a WebP las ilustraciones del inicio, el aviso pasó a señalar las fotos JPG de la pantalla de ingreso.
- La ortografía no es un indicador de calidad: el diccionario en inglés marca el texto en español y el conteo cambia entre corridas.
- Lint por consola con todos los checks confirma lo mismo: de 81 a 79 avisos. Inspect Code cuenta *Duplicate Strings* por cada aparición del texto (103) y Lint por valor repetido (42).

### Qué se cambió

En el PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123):

- **Accesores sintéticos (*Synthetic Accessor*):** `filtrar` en `ArtistsUiState.kt` y `CollectorsUiState.kt` pasó de `private` a `internal`. `Success` la llamaba desde otra clase del mismo archivo y el compilador generaba un método puente `access$filtrar` en cada llamada. Se verificó con `javap` que ahora la llamada es directa.
- **Imágenes a WebP (*Convert to WebP*):** las ilustraciones del inicio pasaron de PNG a WebP con calidad 90. Las imágenes son opacas y la pérdida no se nota (PSNR > 42 dB).

| Recurso | Antes (PNG) | Después (WebP) |
|---|---|---|
| `inicio_artistas` | 150 KB | 15 KB |
| `inicio_albumes` | 103 KB | 11 KB |

### Hallazgos que no se corrigieron

| Aviso | Ítems | Por qué |
|---|---|---|
| *Duplicate Strings* | 103 | Son textos iguales en pantallas distintas, como "Reintentar" o "Cancelar". Unificarlos ahorra muy poco y obliga a cambiar el texto en todas las pantallas a la vez. |
| Comillas tipográficas | 19 | Piden apóstrofos tipográficos en los textos en inglés. Es estilo, no rendimiento. |
| *Convert to WebP* | 1 | Señala las fotos JPG de la pantalla de ingreso (`ingreso_visitante` e `ingreso_coleccionista`). Ya vienen comprimidas: en WebP bajarían de 176 KB a 125 KB (29 %), frente al 90 % que se ganó con los PNG, así que se dejan como están. |
| Navigation 2.10 | 1 aviso | Se queda en 2.9.8 a propósito: la 2.10 exige minSdk 24 y la app soporta API 23. |
| Proofreading (ortografía) | 45.893 | El diccionario en inglés marca el texto en español. |

### Resultado después de las microoptimizaciones

- Los avisos de *Synthetic Accessor* bajaron de **2 a 0**.
- Las dos ilustraciones del inicio pesan **26 KB en lugar de 258 KB**.
- Inspect Code pasó de 267 a 265 advertencias; los errores (18) y las advertencias débiles (64) no cambian. Lint con los checks por defecto (los de la CI) sigue sin errores.
- Las pruebas unitarias pasan sin fallos (540).

## Retrospectiva Sprint 3

| Qué salió bien | Qué se puede mejorar | Acciones para el siguiente sprint |
|---|---|---|
| *Por completar al cierre del sprint* | *Por completar al cierre del sprint* | *Por completar al cierre del sprint* |