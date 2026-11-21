## Información Sprint 3

| Campo | Detalle |
|---|---|
| Fechas | 2026-11-16 a 2026-11-28 (milestone [Sprint 3](https://github.com/dnunezd/IngSoftAppMobile/milestones)) |
| Objetivo | Completar las acciones del coleccionista sobre el catálogo: agregar tracks, comentar álbumes y asociar álbumes a un artista, y cerrar la integración y las pruebas finales. |
| Puntos de historia | 11 |
| Tablero | [GitHub Projects](https://github.com/users/dnunezd/projects/1/views/1) |

## Retrospectiva Sprint 2

Haciendo [click aquí](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-2#retrospectiva-del-sprint-2), podrán consultar la retrospectiva del Sprint 2, en la que recopilamos los principales puntos conversados durante la reunión, las situaciones que identificamos como equipo y las oportunidades de mejora que propusimos para seguir fortaleciendo nuestra forma de trabajo en el próximo sprint.

## Burndown Chart Sprint 2

Para consultar el análisis del Burndown Chart del Sprint 2, donde se revisan los resultados obtenidos, las situaciones que afectaron su comportamiento y las oportunidades de mejora identificadas para el siguiente sprint, pueden hacer [click aquí](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-2#burndownchart-sprint-2)

## Historias de usuario del sprint

| Historia | Nombre | Puntos |
|---|---|---|
| [HU08](HU08) | Asociar tracks con un álbum | 3 |
| [HU09](HU09) | Comentar un álbum | 3 |
| [HU15](HU15) | Agregar un álbum a un artista | 5 |

## Tareas del sprint

| Id | Tarea | Tipo | Responsable | Issue |
|---|---|---|---|---|
| T08-2 | Implementar consumo de `POST /albums/{albumId}/tracks` | Desarrollo | Lorena Nossa | [#42](https://github.com/dnunezd/IngSoftAppMobile/issues/42) |
| T08-3 | Implementar el formulario de agregar canción y su lógica | Desarrollo | Lorena Nossa | [#43](https://github.com/dnunezd/IngSoftAppMobile/issues/43) |
| T08-4 | Integrar el acceso desde el detalle del álbum | Desarrollo | Lorena Nossa | [#44](https://github.com/dnunezd/IngSoftAppMobile/issues/44) |
| T08-5 | Pruebas E2E de agregar canción | Prueba | Daniel Nuñez | [#45](https://github.com/dnunezd/IngSoftAppMobile/issues/45) |
| T08-6 | Pruebas de regresión visual y funcional de HU08 | Prueba | Daniel Nuñez | [#46](https://github.com/dnunezd/IngSoftAppMobile/issues/46) |
| T08-7 | Actualizar la wiki y los mockups de HU08 | Documentación | Lorena Nossa | [#47](https://github.com/dnunezd/IngSoftAppMobile/issues/47) |
| T09-2 | Implementar consumo de `POST /albums/{id}/comments` | Desarrollo | Michael Mora | [#48](https://github.com/dnunezd/IngSoftAppMobile/issues/48) |
| T09-3 | Implementar la pantalla de comentar un álbum y su lógica | Desarrollo | Michael Mora | [#49](https://github.com/dnunezd/IngSoftAppMobile/issues/49) |
| T09-4 | Integrar el acceso y la elección del álbum | Desarrollo | Michael Mora | [#50](https://github.com/dnunezd/IngSoftAppMobile/issues/50) |
| T09-5 | Pruebas E2E de comentar un álbum | Prueba | Daniel Nuñez | [#51](https://github.com/dnunezd/IngSoftAppMobile/issues/51) |
| T09-6 | Actualizar la wiki y los mockups de HU09 | Documentación | Michael Mora | [#52](https://github.com/dnunezd/IngSoftAppMobile/issues/52) |
| T15-2 | Implementar consumo de álbumes y asociación a artista | Desarrollo | Jeffrey Díaz | [#53](https://github.com/dnunezd/IngSoftAppMobile/issues/53) |
| T15-3 | Implementar la ventana de selección y su lógica | Desarrollo | Jeffrey Díaz | [#54](https://github.com/dnunezd/IngSoftAppMobile/issues/54) |
| T15-4 | Integrar el acceso y la actualización de la lista de álbumes | Desarrollo | Jeffrey Díaz | [#55](https://github.com/dnunezd/IngSoftAppMobile/issues/55) |
| T15-5 | Pruebas E2E de asociar un álbum a un artista | Prueba | Daniel Nuñez | [#56](https://github.com/dnunezd/IngSoftAppMobile/issues/56) |
| T15-6 | Actualizar la wiki y los mockups de HU15 | Documentación | Jeffrey Díaz | [#57](https://github.com/dnunezd/IngSoftAppMobile/issues/57) |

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

NOTA falta ajustar los nombres en  inglés dento del código

La aplicación Android se construye con **Kotlin y Jetpack Compose (Material 3)** siguiendo el patrón **MVVM (Model–View–ViewModel)**, con una capa de datos organizada con el patrón **Repository** y un **Service Adapter** como único punto de acceso al backend BackVynils. Los principios son los de la [arquitectura del Sprint 1](Sprint-1#arquitectura) y del [Sprint 2](Sprint-2#arquitectura); esta sección describe cómo quedó la aplicación al iniciar el Sprint 3 y qué agregan HU08, HU09 y HU15. El código y los diagramas usan identificadores en inglés; los textos de la interfaz están en español.

Desde el Sprint 1 la arquitectura evolucionó en cuatro puntos:

1. **Los repositorios son interfaces.** `AlbumRepository`, `ArtistRepository`, `CollectorRepository` y `FavoriteRepository` solo declaran el contrato (con sus excepciones, como `AlbumNotAvailable`), y su lógica está en `AlbumRepositoryImpl`, `ArtistRepositoryImpl`, `CollectorRepositoryImpl` y `FavoriteRepositoryImpl`. Los `ViewModel` dependen de la interfaz, y las pruebas la implementan con falsos en lugar de heredar del repositorio real.
2. **Cada repositorio recibe su dispatcher.** Por defecto `Dispatchers.Default`: la conversión, el ordenamiento y la validación se ejecutan fuera del hilo principal, y las pruebas pueden reemplazarlo.
3. **El `ServiceAdapter` distingue el 404.** Reporta `ResourceNotFound`, subclase de `LoadError`: quien no lo distingue lo sigue tratando como un error de carga, y los repositorios lo traducen a su excepción del contrato. Ningún repositorio ni `ViewModel` importa Retrofit.
4. **Room guarda el catálogo en el dispositivo.** El repositorio de álbumes combina la red y la base local para mostrar el catálogo sin conexión.

El Sprint 3 agrega tres escrituras más sobre el backend, todas exclusivas del Coleccionista: **agregar un track** a un álbum (HU08), **comentar un álbum** (HU09) y **asociar un álbum a un artista** (HU15). Siguen el mismo patrón de las escrituras del Sprint 2 (crear álbum y agregar favorito) y no necesitan repositorios nuevos: se agregan métodos a `AlbumRepository` y `ArtistRepository`, porque cada operación pertenece al recurso del que cuelga.

### Tecnologías

Kotlin 1.9 y Jetpack Compose con Material 3; `ViewModel`, `StateFlow` y corrutinas con dispatchers inyectados; Navigation Compose; Retrofit, OkHttp y Gson para la red; Room para la caché local del catálogo; Coil para las imágenes; JUnit 4, MockWebServer, Compose UI Test y Espresso para las pruebas. `minSdk` 23 y `targetSdk` 34; las versiones están en `gradle/libs.versions.toml`.

### Conexión con el backend

La app consume [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils). En el Sprint 3 agrega `POST /albums/{id}/tracks`, `POST /albums/{id}/comments`, `POST /musicians/{id}/albums/{albumId}` y `POST /bands/{id}/albums/{albumId}` a los recursos de los sprints anteriores (`/collectors`, `/albums`, `/musicians`, `/bands`, `/prizes` y los favoritos de `/collectors/{id}`). La URL base se define al compilar con la propiedad `baseUrl`: por defecto `http://10.0.2.2:3000/` (el computador visto desde el emulador), y el APK de la versión publicada se compila con el backend del profesor. La puesta en marcha del backend local y la conexión de un dispositivo físico están en el [README](https://github.com/dnunezd/IngSoftAppMobile#readme).

### Decisiones de diseño del Sprint 3

| Tema | Lo que hace el backend | Decisión de la app |
|---|---|---|
| Agregar track (HU08) | `POST /albums/{id}/tracks` responde 200 con el track; 404 si el álbum no existe; 400 si falta el nombre o la duración. La duración es texto libre | La app exige nombre y duración con formato `mm:ss` (regla de la pantalla). Al guardar, recarga el detalle del álbum |
| Comentar (HU09) | `POST /albums/{id}/comments` recibe `description`, `rating` y `collector.id`; 404 si no existe el álbum o el coleccionista; 400 si los datos son inválidos. Acepta calificaciones de 0 a 5, incluso decimales | La app limita la calificación a enteros de 1 a 5 y exige el texto. El `collector.id` sale de la sesión. El mismo coleccionista puede comentar varias veces |
| Asociar a un músico (HU15) | `POST /musicians/{id}/albums/{albumId}` agrega el músico a los artistas del álbum. No evita duplicados | La app deshabilita los álbumes que el artista ya tiene, que conoce con `GET /musicians/{id}` |
| Asociar a una banda (HU15) | `POST /bands/{id}/albums/{albumId}` **reemplaza** a todos los artistas del álbum por la banda (defecto del backend) | Para las bandas, la app deshabilita los álbumes que ya tienen otros artistas, para no borrarlos. Se registra como issue del backend |
| Caché del catálogo | El artista que muestra cada tarjeta del catálogo sale de los artistas del álbum | Al asociar un álbum, el repositorio refresca la caché del catálogo; los tracks y comentarios no la afectan |
| Quién puede hacerlo | El backend no distingue roles | Las tres acciones se muestran solo si la sesión es de Coleccionista (`collectorActionsEnabled`) |

### Capas y responsabilidades

| Capa | Paquete | Responsabilidad | Qué NO hace |
|---|---|---|---|
| **Vista** (Compose) | `ui`, `navigation` | Dibuja el `UiState` que recibe y avisa los eventos del usuario por callbacks. Las pantallas son sin estado y exponen `testTag` para las pruebas. Las acciones del Coleccionista aparecen solo si la sesión lo permite. | No llama a la API ni contiene reglas de negocio. |
| **ViewModel** | `viewmodel` | Mantiene el estado de la pantalla como un estado sellado, valida los formularios, pide los datos al repositorio con corrutinas en `viewModelScope` y sobrevive a la rotación. | No conoce componentes de Compose. |
| **Repository** | `data.repository` | Interfaz con el contrato que usan los `ViewModel`, y su implementación `*Impl`. Pide los datos al `ServiceAdapter` (y, en el catálogo, a Room), convierte los DTO en modelos, descarta los elementos incompletos y traduce el 404 a su excepción. Ejecuta su trabajo en el dispatcher inyectado. Devuelve `Result<T>`. | No crea clientes de red, no importa Retrofit y no bloquea el hilo principal. |
| **Datos locales** (Room) | `data.local` | Guarda el catálogo de álbumes en el dispositivo para verlo sin conexión. | No decide cuándo actualizarse: lo decide el repositorio. |
| **Service Adapter** | `data.remote` | Construye una sola vez Retrofit y OkHttp, entrega la interfaz Retrofit de cada entidad y envuelve cada llamada con `call { }`, que traduce los fallos de red, del servidor y de lectura del JSON a `LoadError`, y el 404 a `ResourceNotFound`. | No conoce los modelos de la app ni cómo se muestran los errores. |
| **Modelo** | `data.model` | Clases de datos inmutables y funciones puras que usan las demás capas (`Collector`, `Album`, `Artist`, `Session`, el formato de la fecha). | No depende de ninguna otra capa. |

### Diagrama de componentes

Se mantiene la agrupación por **entidad del dominio**, no por historia: HU08 y HU09 se agregan a la entidad de álbumes y HU15 a la de artistas. La hoja de HU15 necesita el listado de álbumes, por eso el `ViewModel` de artistas también usa `AlbumRepository`. Las convenciones UML son las del [Sprint 1](Sprint-1#convenciones-uml-de-los-diagramas).

```mermaid
flowchart TB
    subgraph APP["«component» Vinilos App"]
        direction TB
        subgraph V["«layer» View"]
            NAV["«component»<br/>Navigation"]
            V_COL["«component»<br/>Collector screens<br/>HU00"]
            V_ALB["«component»<br/>Album screens<br/>HU01 · HU02 · HU07 · HU08 · HU09"]
            V_ART["«component»<br/>Artist screens<br/>HU03 · HU04 · HU10 · HU15"]
        end
        subgraph VMS["«layer» ViewModel"]
            SES["«component»<br/>Session"]
            VM_COL["«component»<br/>Collector ViewModels<br/>HU00 · HU10"]
            VM_ALB["«component»<br/>Album ViewModels"]
            VM_ART["«component»<br/>Artist ViewModels"]
        end
        subgraph M["«layer» Model"]
            R_COL["«component»<br/>CollectorRepository"]
            R_FAV["«component»<br/>FavoriteRepository"]
            R_ALB["«component»<br/>AlbumRepository"]
            R_ART["«component»<br/>ArtistRepository"]
            LOC["«component»<br/>Local cache (Room)"]
            I_SA(("Backend access"))
            SA["«component»<br/>ServiceAdapter"]
        end
        NAV -.->|«use»| SES
        V_COL -.->|«use»| VM_COL
        V_ALB -.->|«use»| VM_ALB
        V_ART -.->|«use»| VM_ART
        V_ART -.->|«use»| VM_COL
        VM_COL -.->|«use»| R_COL
        VM_COL -.->|«use»| R_FAV
        VM_ALB -.->|«use»| R_ALB
        VM_ART -.->|«use»| R_ART
        VM_ART -.->|«use»| R_ALB
        R_ALB -.->|«use»| LOC
        R_COL -.->|/collectors| I_SA
        R_FAV -.->|/collectors · favorites| I_SA
        R_ALB -.->|/albums · tracks · comments| I_SA
        R_ART -.->|/musicians · /bands · /prizes| I_SA
        I_SA --- SA
    end
    I_REST(("REST API"))
    subgraph BACK["«subsystem» BackVynils"]
        direction TB
        API["«component»<br/>Vinilos services"]
        DB[("«database»<br/>Database")]
        API -.->|«use»| DB
    end
    SA -.->|«use»| I_REST
    I_REST --- API
```

| Entidad | Historias | View | ViewModel | Model | Estado |
|---|---|---|---|---|---|
| Coleccionistas | HU00 | `EntryScreen`, `CollectorsScreen`, `HomeScreen` | `CollectorsViewModel` | `CollectorRepository` → `GET /collectors` | En `develop` |
| Coleccionistas | HU10 | Botón de favorito en `ArtistDetailScreen` | `FavoriteViewModel` | `FavoriteRepository` → `GET /collectors/{id}/performers`, `POST /collectors/{id}/musicians/{musicianId}` y `/bands/{bandId}` | En `develop` |
| Álbumes | HU01, HU02 | `CatalogScreen`, `AlbumDetailScreen` | `AlbumsViewModel`, `AlbumViewModel` | `AlbumRepository` → `GET /albums` (con caché local), `GET /albums/{id}` | En `develop` |
| Álbumes | HU07 | `CreateAlbumScreen` | `CreateAlbumViewModel` | `AlbumRepository` → `POST /albums` | En `develop` |
| Álbumes | HU08 | `AddTrackSheet` en `AlbumDetailScreen` | `AddTrackViewModel` | `AlbumRepository` → `POST /albums/{id}/tracks` | Por implementar |
| Álbumes | HU09 | Formulario de comentario en `AlbumDetailScreen` | `AddCommentViewModel` | `AlbumRepository` → `POST /albums/{id}/comments` | Por implementar |
| Artistas | HU03, HU04 | `ArtistsScreen`, `ArtistDetailScreen` | `ArtistsViewModel`, `ArtistViewModel` | `ArtistRepository` → `GET /musicians`, `/bands`, `/musicians/{id}`, `/bands/{id}`, `/prizes` | En `develop` |
| Artistas | HU15 | `AssociateAlbumSheet` en `ArtistDetailScreen` | `AssociateAlbumViewModel` | `ArtistRepository` → `POST /musicians/{id}/albums/{albumId}` o `/bands/{id}/albums/{albumId}`; `AlbumRepository` → `GET /albums` | Por implementar |
| Compartidos | — | Navegación: `MainActivity`, `VinilosNavHost`, `Routes` | Sesión: `SessionViewModel` | `ServiceAdapter` | En `develop` |

### Diagrama de paquetes

El paquete `data.local` es nuevo (Room). Las dependencias `«import»` siguen yendo hacia abajo, sin ciclos.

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
| `ui` | `AddTrackSheet` y el formulario de comentario (subpaquete `detail`) y `AssociateAlbumSheet` (subpaquete `artists`). |
| `viewmodel` | `AddTrackViewModel`, `AddCommentViewModel` y `AssociateAlbumViewModel`, con su `UiState`, y las funciones de validación de los formularios. |
| `data.repository` | Métodos nuevos en `AlbumRepository` (`addTrack` y `addComment`) y en `ArtistRepository` (`associateAlbum`), con su implementación. |
| `data.remote` | Métodos nuevos en `AlbumApi` y `ArtistApi` y los DTO de las peticiones. |
| `data.model` | `NewTrack`, `NewComment` y las opciones de álbum de la hoja de HU15. |

### Diagramas de clases

#### Capa de datos tras el refactor

Muestra `AlbumRepository` como ejemplo; `ArtistRepository`, `CollectorRepository` y `FavoriteRepository` siguen la misma estructura. La interfaz declara el contrato, la implementación recibe el adaptador, la API Retrofit, el DAO de Room y el dispatcher, y las excepciones del contrato viven junto a su interfaz.

```mermaid
classDiagram
    direction TB
    class Exception["kotlin.Exception"]
    class LoadError {
        +LoadError(cause: Throwable?)
    }
    class ResourceNotFound
    class AlbumNotAvailable
    class AlbumRepository {
        <<interface>>
        +getAlbums() Result~List~AlbumSummary~~
        +getCachedAlbums() List~AlbumSummary~
        +getAlbum(id: Int) Result~Album~
        +createAlbum(album: NewAlbum) Result~AlbumSummary~
        +addTrack(albumId: Int, track: NewTrack) Result~Track~
        +addComment(albumId: Int, collectorId: Int, comment: NewComment) Result~Comment~
    }
    class AlbumRepositoryImpl {
        -dispatcher: CoroutineDispatcher
    }
    class ServiceAdapter {
        +call(block: suspend → T) Result~T~
    }
    class AlbumApi {
        <<interface>>
    }
    class AlbumDao {
        <<interface>>
    }

    Exception <|-- LoadError
    LoadError <|-- ResourceNotFound
    Exception <|-- AlbumNotAvailable
    AlbumRepository <|.. AlbumRepositoryImpl
    AlbumRepositoryImpl --> "1" ServiceAdapter : -adapter
    AlbumRepositoryImpl --> "1" AlbumApi : -api
    AlbumRepositoryImpl --> "1" AlbumDao : -dao
    ServiceAdapter ..> LoadError : «create»
    ServiceAdapter ..> ResourceNotFound : «create»
    AlbumRepositoryImpl ..> AlbumNotAvailable : «create»
```

#### Agregar un track y comentar un álbum (HU08 y HU09)

Cada acción tiene su `ViewModel`, que guarda el formulario, valida los campos antes de enviarlos y conserva lo escrito si el servidor falla. Ambas se muestran dentro del detalle del álbum; al terminar con éxito, el detalle se recarga desde el backend.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class AddTrackViewModel {
        +uiState: StateFlow~AddTrackUiState~
        +edit(track: NewTrack) Unit
        +save() Unit
    }
    class AddTrackUiState {
        <<interface>>
    }
    class TrEditing["AddTrackUiState.Editing"] {
        <<dataclass>>
        +/fieldsWithError: List~Field~
    }
    class AddCommentViewModel {
        +uiState: StateFlow~AddCommentUiState~
        +edit(comment: NewComment) Unit
        +post() Unit
    }
    class AddCommentUiState {
        <<interface>>
    }
    class CmEditing["AddCommentUiState.Editing"] {
        <<dataclass>>
        +/canPost: Boolean
    }
    class NewTrack {
        <<dataclass>>
        +name: String
        +duration: String
    }
    class NewComment {
        <<dataclass>>
        +rating: Int
        +text: String
    }
    class AlbumRepository {
        <<interface>>
        +addTrack(albumId: Int, track: NewTrack) Result~Track~
        +addComment(albumId: Int, collectorId: Int, comment: NewComment) Result~Comment~
    }
    class AlbumApi {
        <<interface>>
        +addTrack(id: Int, body: TrackRequestDto) TrackDto
        +addComment(id: Int, body: CommentRequestDto) CommentDto
    }
    class Collector {
        <<dataclass>>
    }

    ViewModel <|-- AddTrackViewModel
    ViewModel <|-- AddCommentViewModel
    AddTrackViewModel ..> AddTrackUiState : «create»
    AddCommentViewModel ..> AddCommentUiState : «create»
    AddTrackUiState <|.. TrEditing
    AddCommentUiState <|.. CmEditing
    TrEditing --> "1" NewTrack : +track
    CmEditing --> "1" NewComment : +comment
    AddTrackViewModel --> "1" AlbumRepository : -repository
    AddCommentViewModel --> "1" AlbumRepository : -repository
    AddCommentViewModel --> "1" Collector : -collector
    AlbumRepository ..> AlbumApi : «use»
    note for AddTrackUiState "States: Editing, Saving, Saved, NotAvailable (404) and Error (keeps the input)"
    note for AddCommentUiState "States: Editing, Posting, Posted, NotAvailable (album or collector not found) and Error (keeps the input)"
```

#### Asociar un álbum a un artista (HU15)

El `ViewModel` combina el listado de álbumes (`AlbumRepository`) con los álbumes que el artista ya tiene (`ArtistRepository`) y marca cada opción como disponible o bloqueada. "Asociar" solo se habilita con un álbum disponible seleccionado.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class AssociateAlbumViewModel {
        +uiState: StateFlow~AssociateUiState~
        +search(text: String) Unit
        +select(albumId: Int) Unit
        +associate() Unit
        +retry() Unit
    }
    class AssociateUiState {
        <<interface>>
    }
    class AsReady["AssociateUiState.Ready"] {
        <<dataclass>>
        +query: String
        +selectedId: Int?
        +/visible: List~AlbumOption~
        +/canAssociate: Boolean
    }
    class AlbumOption {
        <<dataclass>>
        +status: OptionStatus
    }
    class OptionStatus {
        <<enumeration>>
        Available
        AlreadyAssociated
        HasOtherArtists
    }
    class ArtistRepository {
        <<interface>>
        +getArtist(id: Int, type: ArtistType) Result~ArtistDetail~
        +associateAlbum(artist: Artist, albumId: Int) Result~Unit~
    }
    class AlbumRepository {
        <<interface>>
        +getAlbums() Result~List~AlbumSummary~~
    }
    class ArtistApi {
        <<interface>>
        +associateAlbumToMusician(musicianId: Int, albumId: Int) AlbumDto
        +associateAlbumToBand(bandId: Int, albumId: Int) AlbumDto
    }
    class Artist {
        <<dataclass>>
        +id: Int
        +name: String
        +type: ArtistType
    }
    class AlbumSummary

    ViewModel <|-- AssociateAlbumViewModel
    AssociateAlbumViewModel ..> AssociateUiState : «create»
    AssociateUiState <|.. AsReady
    AsReady --> "1..*" AlbumOption : +options
    AlbumOption --> "1" AlbumSummary : +album
    AlbumOption --> "1" OptionStatus : +status
    AssociateAlbumViewModel --> "1" ArtistRepository : -artists
    AssociateAlbumViewModel --> "1" AlbumRepository : -albums
    AssociateAlbumViewModel --> "1" Artist : -artist
    ArtistRepository ..> ArtistApi : «use»
    note for AssociateUiState "States: Loading, Ready, NoAlbums, Associating, Associated, NotAvailable (artist or album not found) and Error (keeps the selection)"
```

### Diagrama de secuencia

Muestra cómo se publica un comentario (HU09), la escritura con más validaciones del sprint. Agregar un track (HU08) y asociar un álbum (HU15) siguen la misma secuencia con su `ViewModel`, su método de repositorio y su endpoint. Las flechas continuas con punta llena son llamadas síncronas, las de punta abierta son asíncronas (cada estado que publica el `ViewModel` y que la pantalla observa) y las punteadas son respuestas.

```mermaid
sequenceDiagram
    autonumber
    actor U as Collector
    participant P as :AlbumDetailScreen
    participant VM as :AddCommentViewModel
    participant R as :AlbumRepositoryImpl
    participant SA as :ServiceAdapter
    participant B as :BackVynils

    U->>P: tap "Publicar comentario"
    P->>VM: post()
    activate VM
    alt rating or text missing
        VM-)P: uiState = Editing (button disabled)
    else form complete
        VM-)P: uiState = Posting
        VM->>R: addComment(albumId, collectorId, comment)
        activate R
        Note over R: withContext(dispatcher)
        R->>SA: call { api.addComment(albumId, body) }
        activate SA
        SA->>B: POST /albums/{id}/comments
        alt response 200
            B-->>SA: CommentDto with the collector
            SA-->>R: Result.success(dto)
            R-->>VM: Result.success(comment)
            VM-)P: uiState = Posted
            Note over P: reloads the detail and shows the success message
        else 404 (album or collector not found)
            B--xSA: 404
            SA-->>R: Result.failure(ResourceNotFound)
            R-->>VM: Result.failure(AlbumNotAvailable)
            VM-)P: uiState = NotAvailable
        else 400, no connection or server error
            B--xSA: failure
            SA-->>R: Result.failure(LoadError)
            R-->>VM: Result.failure(LoadError)
            VM-)P: uiState = Error (keeps the input)
        end
        deactivate SA
        deactivate R
    end
    deactivate VM
```

## Retrospectiva Sprint 3

| Qué salió bien | Qué se puede mejorar | Acciones para el siguiente sprint |
|---|---|---|
| *Por completar al cierre del sprint* | *Por completar al cierre del sprint* | *Por completar al cierre del sprint* |
