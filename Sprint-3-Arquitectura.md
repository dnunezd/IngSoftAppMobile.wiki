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