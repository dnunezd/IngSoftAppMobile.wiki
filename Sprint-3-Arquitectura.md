## Arquitectura

La arquitectura se mantiene: sigue siendo **MVVM** con **Repository** y el **Service Adapter** como único acceso al backend (ver la [arquitectura del Sprint 1](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-1#arquitectura) para las capas, las convenciones UML y la base común, y la del [Sprint 2](Sprint-2-Arquitectura) para la caché con Room y la capa de datos con interfaces). El Sprint 3 agrega tres escrituras sobre el backend, todas exclusivas del Coleccionista: **agregar una canción** a un álbum (HU08), **comentar un álbum** (HU09) y **asociar un álbum a un artista** (HU15). Siguen el patrón de las escrituras del Sprint 2 (crear álbum y agregar favorito): cada una tiene su pantalla, su `ViewModel` y un método de repositorio, y necesita conexión, porque Room solo guarda lecturas.

Los comentarios tienen un repositorio propio, `CommentRepository`, porque su recurso (`/albums/{id}/comments`) no se lee ni se guarda en la caché: solo se publica. La canción se agrega con un método nuevo de `AlbumRepository` y la asociación con uno de `ArtistRepository`, porque cada operación pertenece al recurso del que cuelga. Desde el PR [#122](https://github.com/dnunezd/IngSoftAppMobile/pull/122), las clases, las pantallas y los métodos públicos del código están en inglés (`AddCommentScreen`, `AddCommentViewModel`, `CommentRepository`); algunas propiedades y estados conservan su nombre en español (`envio`, `CargaAlbum.Listo`). Los diagramas de las tres páginas de arquitectura usan los nombres tal como están en el código.

### Tecnologías

Las mismas del [Sprint 2](Sprint-2-Arquitectura): Kotlin 2.4.21 y Jetpack Compose con Material 3; `ViewModel`, `StateFlow` y corrutinas con dispatchers inyectados; Navigation Compose; Retrofit 3.0.0, OkHttp 5.5.1 y Gson para la red; Room 2.8.5 para la caché local; Coil para las imágenes; JUnit 4, MockWebServer, Compose UI Test y Espresso para las pruebas. `minSdk` 23 y `targetSdk` 37; las versiones están en `gradle/libs.versions.toml`.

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
| `viewmodel` | `AddCommentViewModel`, `AssociateAlbumViewModel` y `AddTrackViewModel`, con su `UiState`, y la validación de la duración (`validarTrack`, en `TrackValidation.kt`). |
| `data.repository` | `CommentRepository` y su implementación (`CommentRepositoryImpl`); métodos nuevos en `ArtistRepository` (`associateAlbum`) y en `AlbumRepository` (`addTrack`). |
| `data.remote` | `CommentApi`, `TrackApi` y los métodos nuevos de `ArtistApi` (`associateAlbumWithPerformer` y `replaceBandAlbums`), con los DTO de las peticiones. |
| `data.model` | `NewComment` y `Track` (modelo de la canción de HU08). |

### Diagramas de clases

Los diagramas están en inglés; las clases, los métodos, los atributos y los estados aparecen tal como se llaman en el código, aunque algunos sigan en español.

#### Agregar una canción a un álbum (HU08)

Diseño integrado en `develop` el 24/11 con [#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115), con las mejoras pedidas en la revisión. El formulario valida el nombre y la duración `m:ss` en cada cambio y conserva lo escrito si el guardado falla.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class AddTrackViewModel {
        -albumId: Int
        +uiState: StateFlow~AddTrackUiState~
        +cambiarNombre(valor: String) Unit
        +cambiarDuracion(valor: String) Unit
        +save() Unit
    }
    class AddTrackUiState {
        <<dataclass>>
        +nombre: String
        +duracion: String
        +errores: Map~TrackField, TrackError~
        +envio: TrackSubmission
        +albumInfo: TargetAlbumInfo?
        +/puedeGuardar: Boolean
    }
    class TrackSubmission {
        <<enumeration>>
        Editando
        Guardando
        Agregada
        Fallida
        AlbumNotAvailable
    }
    class AlbumRepository {
        <<interface>>
        +addTrack(albumId: Int, cancion: Track) Result~Unit~
    }
    class TrackApi {
        <<interface>>
        +addTrack(albumId: Int, cancion: CrearTrackDto) Response~Unit~
    }

    ViewModel <|-- AddTrackViewModel
    AddTrackViewModel ..> AddTrackUiState : «create»
    AddTrackUiState --> "1" TrackSubmission : +envio
    AddTrackViewModel --> "1" AlbumRepository : -repositorio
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
        -coleccionistaId: Int
        +uiState: StateFlow~AddCommentUiState~
        +calificar(calificacion: Int) Unit
        +cambiarOpinion(opinion: String) Unit
        +post() Unit
        +retry() Unit
        +pedirSalir() Unit
        +continuarEscribiendo() Unit
        +descartar() Unit
    }
    class AddCommentUiState {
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
    class EnvioComment {
        <<interface>>
    }
    class NewComment {
        <<dataclass>>
        +coleccionistaId: Int
        +calificacion: Int
        +descripcion: String
    }
    class CommentRepository {
        <<interface>>
        +postComment(albumId: Int, comentario: NewComment) Result~Unit~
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
        +call(bloque: suspend → T) Result~T~
    }

    ViewModel <|-- AddCommentViewModel
    AddCommentViewModel ..> AddCommentUiState : «create»
    AddCommentUiState --> "1" CargaAlbum : +album
    AddCommentUiState --> "1" EnvioComment : +envio
    AddCommentViewModel ..> NewComment : «create»
    AddCommentViewModel --> "1" CommentRepository : -comentarioRepository
    AddCommentViewModel --> "1" AlbumRepository : -albumRepository
    CommentRepository <|.. CommentRepositoryImpl
    CommentRepositoryImpl --> "1" ServiceAdapter : -adaptador
    CommentRepositoryImpl --> "1" CommentApi : -api
    note for CargaAlbum "Loading, Listo(album) and Error"
    note for EnvioComment "Editando, Enviando, Fallido (keeps what was written) and Publicado"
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
        -tipo: ArtistType
        -idArtista: Int
        +uiState: StateFlow~AssociateAlbumUiState~
        +abrir(asociados: Set~Int~) Unit
        +search(texto: String) Unit
        +select(id: Int) Unit
        +associate() Unit
        +cancelar() Unit
        +retryLoad() Unit
        +asociadoNotificado() Unit
    }
    class AssociateAlbumUiState {
        <<dataclass>>
        +abierta: Boolean
        +busqueda: String
        +seleccionado: Int?
        +asociando: Boolean
        +errorAlAsociar: Boolean
        +asociados: Set~Int~
        +albumAsociado: AlbumSummary?
        +/visibles: List~AlbumSummary~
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
        +getDetail(tipo: ArtistType, id: Int) Result~ArtistDetail~
        +associateAlbum(tipo: ArtistType, idArtista: Int, idAlbum: Int) Result~Unit~
    }
    class AlbumRepository {
        <<interface>>
        +getAlbums() Result~List~AlbumSummary~~
    }
    class ArtistApi {
        <<interface>>
        +associateAlbumWithPerformer(id: Int, albumId: Int) Response~Unit~
        +replaceBandAlbums(id: Int, albumes: List~IdAlbumDto~) Response~Unit~
    }

    ViewModel <|-- AssociateAlbumViewModel
    AssociateAlbumViewModel ..> AssociateAlbumUiState : «create»
    AssociateAlbumUiState --> "1" ListadoAsociable : +listado
    AssociateAlbumViewModel --> "1" ArtistType : -tipo
    AssociateAlbumViewModel --> "1" ArtistRepository : -artistas
    AssociateAlbumViewModel --> "1" AlbumRepository : -albumes
    ArtistRepository ..> ArtistApi : «use»
    note for ListadoAsociable "Loading, Listo(albumes) and Error"
    note for ArtistApi "Bands: PUT with the full list plus the new one, because POST replaces the album's other performers"
```

### Diagrama de secuencia

Muestra cómo se publica un comentario (HU09). Agregar una canción (HU08) y asociar un álbum (HU15) siguen la misma secuencia con su `ViewModel`, su método de repositorio y su endpoint. Las flechas continuas con punta llena son llamadas síncronas, las de punta abierta son asíncronas (cada estado que publica el `ViewModel` y que la pantalla observa) y las punteadas son respuestas. El diagrama está en inglés; `envio`, `Enviando`, `Publicado`, `Fallido` y `puedePublicar` aparecen tal como se llaman en el código.

```mermaid
sequenceDiagram
    autonumber
    actor U as Collector
    participant P as :AddCommentScreen
    participant VM as :AddCommentViewModel
    participant R as :CommentRepositoryImpl
    participant SA as :ServiceAdapter
    participant B as :BackVynils

    U->>P: taps "Post comment"
    P->>VM: post()
    activate VM
    alt no rating, no opinion or already sending
        Note over VM: puedePublicar = false: does nothing
    else form complete
        VM-)P: uiState.envio = Enviando
        VM->>R: postComment(albumId, comment)
        activate R
        Note over R: withContext(dispatcher)
        R->>SA: call { api.postComment(albumId, dto) }
        activate SA
        SA->>B: POST /albums/{id}/comments
        alt 200 response
            B-->>SA: comment created
            SA-->>R: Result.success
            R-->>VM: Result.success(Unit)
            VM-)P: uiState.envio = Publicado
            Note over P: shows "Comment posted" and the album detail is fetched again
        else 404, 400, no connection or server error
            B--xSA: failure
            SA-->>R: Result.failure(LoadError)
            R-->>VM: Result.failure(LoadError)
            VM-)P: uiState.envio = Fallido (keeps what was written)
        end
        deactivate SA
        deactivate R
    end
    deactivate VM
```