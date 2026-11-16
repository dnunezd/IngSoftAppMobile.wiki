## Información Sprint 1

| Campo | Detalle |
|---|---|
| Fechas | 2026-10-19 a 2026-11-01 (semanas 3 y 4, milestone [Sprint 1](https://github.com/dnunezd/IngSoftAppMobile/milestone/2)) |
| Objetivo | Entregar el ingreso a la plataforma y la consulta del catálogo de álbumes y del listado de artistas, con el detalle de cada álbum, de modo que visitantes y coleccionistas puedan explorar la información de Vinilos. |
| Puntos de historia | 16 |
| Tablero e issues | [GitHub Projects](https://github.com/users/dnunezd/projects/1/views/1) · [issues del Sprint 1](https://github.com/dnunezd/IngSoftAppMobile/milestone/2) (tareas T00 a T03) |
| Versión entregada | La versión publicada es [v1.1.0](https://github.com/dnunezd/IngSoftAppMobile/releases#release-v1.1.0) sobre main, con el APK  adjunto (requiere Android 6.0 o superior). Viene compilado con el backend real del profesor por defecto (https://backvynils-q6yc.onrender.com/), así que basta con instalar el APK y abrirlo: no necesita BackVynils local ni adb reverse. Si prefieres correrlo en local (compilando tú mismo) contra Docker, compila con -PbaseUrl apuntando a tu backend: http://10.0.2.2:3000/ en emulador, o http://localhost:3000/ + adb reverse tcp:3000 tcp:3000 en dispositivo físico.|
| Retrospectiva del Inception | [Inception → Retrospectiva](Inception#retrospectiva) |
| Estrategia de pruebas| [Contexto](#estrategia-de-pruebas) y [Documento](https://uniandes-my.sharepoint.com/:b:/g/personal/ma_morap1_uniandes_edu_co/IQBh9CK-fDSbS6Rutr7qQ55IAQDHaJjx2SvZIpjoaN9eYno) |
| Evidencias Pruebas E2E| [Inventario Pruebas E2E - Sprint 1](https://uniandes-my.sharepoint.com/:x:/g/personal/ma_morap1_uniandes_edu_co/IQCMtBNA2vLmRYdOSdQH-DiyARfhYOd75t1h_caLU00vBlE) |
|APK de la aplicación|[Descargar Aquí](https://uniandes-my.sharepoint.com/:u:/g/personal/ma_morap1_uniandes_edu_co/IQDv3Ob41NMqRIkr7Lwkzk27Aa7AiHoFE-q2Id6ZL6wJS44?e=qFRuPI)|

## Historias de usuario del sprint

| Historia | Nombre | Puntos | Responsable | Estado | Pull Request |
|---|---|---|---|---|---|
| [HU00](HU00) | Ingreso a la plataforma | 3 | Daniel Nuñez | Integrada en `develop` | [#64](https://github.com/dnunezd/IngSoftAppMobile/pull/64), [#75](https://github.com/dnunezd/IngSoftAppMobile/pull/75) (evidencia E2E) |
| [HU01](HU01) | Consultar catálogo de álbumes | 5 | Jeffrey Díaz | Integrada en `develop` | [#72](https://github.com/dnunezd/IngSoftAppMobile/pull/72), [#78](https://github.com/dnunezd/IngSoftAppMobile/pull/78) (evidencia E2E) |
| [HU02](HU02) | Consultar la información detallada de un álbum | 5 | Lorena Nossa | Integrada en `develop` | [#71](https://github.com/dnunezd/IngSoftAppMobile/pull/71), [#77](https://github.com/dnunezd/IngSoftAppMobile/pull/77) (pruebas E2E), [#80](https://github.com/dnunezd/IngSoftAppMobile/pull/80) |
| [HU03](HU03) | Consultar el listado de artistas | 3 | Michael Mora | Integrada en `develop` | [#66](https://github.com/dnunezd/IngSoftAppMobile/pull/66), [#76](https://github.com/dnunezd/IngSoftAppMobile/pull/76) (pruebas E2E) |

Además se integró una mejora transversal que no corresponde a una historia: el **`ServiceAdapter`** como único punto de acceso al backend y el ajuste de `minSdk` a 23 ([#68](https://github.com/dnunezd/IngSoftAppMobile/pull/68)).

## Definición de terminado

1. Se cumplen todos los criterios de aceptación de la historia.
2. El proyecto compila sin errores, el análisis estático (lint) no reporta errores y las pruebas unitarias pasan en la CI.
3. Las pruebas E2E automatizadas de la historia pasan contra el backend real (los fallos del backend, contra MockWebServer) y sus casos E2E manuales están ejecutados y registrados.
4. La funcionalidad se probó en emulador y en un dispositivo físico, y no rompe las historias ya integradas.
5. Se manejan los estados de carga, vacío y error, la app no se cierra ante fallos de red o del servidor y la rotación de pantalla no pierde datos.
6. Los textos y las pantallas coinciden con los criterios de aceptación y con el wireframe.
7. Cada Pull Request fue revisado por al menos dos miembros del equipo y se integró con *squash and merge* a `develop`.
8. El Pull Request enlaza su issue (`Closes #n`) y explica qué cambia y cómo probarlo.
9. La wiki y los mockups de la historia están actualizados, los defectos encontrados están registrados como issues y los issues están en Done.
10. Al cierre del sprint hay una versión instalable (APK) etiquetada en `main` y la retrospectiva está completa.

## Arquitectura

La aplicación Android se construye con **Kotlin y Jetpack Compose (Material 3)** siguiendo el patrón **MVVM (Model–View–ViewModel)**, con una capa de datos organizada con el patrón **Repository** y un **Service Adapter** como único punto de acceso al backend BackVynils. Se eligió esta arquitectura por tres razones: separa la pantalla de la lógica y del acceso a la API, de modo que cada integrante puede trabajar su historia sin pisar la de los demás; el `ViewModel` conserva los datos cuando se rota la pantalla (criterio de la definición de terminado); y la lógica queda fuera de las pantallas, lo que permite probarla con pruebas unitarias.

### Tecnologías

Kotlin 1.9 y Jetpack Compose con Material 3; `ViewModel`, `StateFlow` y corrutinas; Navigation Compose; Retrofit, OkHttp y Gson para la red; Coil para las imágenes; JUnit 4, MockWebServer, Compose UI Test y Espresso para las pruebas. `minSdk` 23 y `targetSdk` 34; las versiones están en `gradle/libs.versions.toml`.

### Conexión con el backend

La app consume [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils) (`GET /collectors`, `/albums`, `/albums/{id}`, `/musicians` y `/bands`). La URL base se define al compilar con la propiedad `baseUrl` (por defecto `http://10.0.2.2:3000/`, el computador visto desde el emulador); la puesta en marcha del backend y la conexión de un dispositivo físico están en el [README](https://github.com/dnunezd/IngSoftAppMobile#readme).

### Capas y responsabilidades

| Capa | Paquete | Responsabilidad | Qué NO hace |
|---|---|---|---|
| **Vista** (Compose) | `ui`, `navigation` | Dibuja el `UiState` que recibe y avisa los eventos del usuario por callbacks (entrar, buscar, "Reintentar", "Atrás"). Las pantallas son sin estado y exponen `testTag` para las pruebas. | No llama a la API ni contiene reglas de negocio. |
| **ViewModel** | `viewmodel` | Mantiene el estado de la pantalla como un estado sellado (`Cargando`, `Exito`, `Vacio`, `Error`), pide los datos al repositorio con corrutinas en `viewModelScope` y sobrevive a la rotación. | No conoce componentes de Compose. |
| **Repository** | `data.repository` | Única fuente de datos para los `ViewModel`. Pide los datos al `ServiceAdapter`, convierte los DTO (campos anulables) en modelos de la app y descarta los elementos incompletos. Devuelve `Result<T>`. | No crea clientes de red ni captura errores de red por su cuenta. |
| **Service Adapter** | `data.remote` | Construye una sola vez Retrofit y OkHttp (tiempo de espera de 10 s), entrega la interfaz Retrofit de cada entidad y envuelve cada llamada con `llamar { }`, que traduce los fallos de red, del servidor y de lectura del JSON a `ErrorDeCarga`. | No conoce los modelos de la app ni cómo se muestran los errores. |
| **Modelo** | `data.model` | Clases de datos inmutables que usan las demás capas (`Collector`, `Album`, `Artist`, `Session`). | No depende de ninguna otra capa. |

### Convenciones UML de los diagramas

Los diagramas siguen UML 2.5 y se dibujan con [Mermaid](https://mermaid.js.org/), que la wiki muestra directamente (los de componentes y paquetes usan su diagrama de flujo con los símbolos de UML).

| Elemento | Significado |
|---|---|
| `+` `-` `#` | Visibilidad pública, privada y protegida |
| `/atributo` | Atributo derivado (se calcula a partir de otros) |
| <ins>miembro</ins> | Miembro de un `companion object` (estático) |
| `A ───▷ B` | Herencia: A hereda de B |
| `A ┄┄┄▷ B` | Realización: A implementa la interfaz B |
| `A ◆─── B` | Composición: A crea a B y controla su ciclo de vida |
| `A ───> B` | Asociación: A tiene una referencia a B, con nombre de rol y multiplicidad |
| `A ┄┄┄> B` | Dependencia: A crea (`«create»`), usa (`«use»`), invoca (`«call»`) o importa (`«import»`) a B |
| `«layer»` | Capa de MVVM (convención no estándar de UML) |
| `«dataclass»` `«object»` `«utility»` | Data class, objeto único y funciones de nivel superior de Kotlin |

### Diagrama de componentes

Los componentes se ordenan en las tres capas de MVVM y se agrupan por **entidad del dominio** (coleccionistas, álbumes y artistas), no por historia: cada componente indica las historias que implementa. Así el diagrama mantiene su tamaño a medida que se agregan historias en los sprints siguientes; solo cambian las etiquetas. A los componentes de cada entidad se suman dos compartidos en la capa de presentación: **Navegación**, que une las pantallas, y **Sesión**, que guarda el rol del usuario. En la capa **Model**, los repositorios son los únicos que acceden al backend, siempre a través del **ServiceAdapter**; cada dependencia hacia él indica el recurso de BackVynils que consulta. Las interfaces (círculos) se muestran solo en el acceso al backend. El diagrama es lógico: las tecnologías, los puertos y dónde se ejecuta cada componente no forman parte de esta vista.

```mermaid
flowchart TB
    subgraph APP["«component» App Vinilos"]
        direction TB
        subgraph V["«layer» View"]
            NAV["«component»<br/>Navegación"]
            V_COL["«component»<br/>Pantallas de coleccionistas<br/>HU00"]
            V_ALB["«component»<br/>Pantallas de álbumes<br/>HU01 · HU02"]
            V_ART["«component»<br/>Pantallas de artistas<br/>HU03"]
        end
        subgraph VMS["«layer» ViewModel"]
            SES["«component»<br/>Sesión"]
            VM_COL["«component»<br/>ViewModels de coleccionistas"]
            VM_ALB["«component»<br/>ViewModels de álbumes"]
            VM_ART["«component»<br/>ViewModels de artistas"]
        end
        subgraph M["«layer» Model"]
            R_COL["«component»<br/>CollectorRepository"]
            R_ALB["«component»<br/>AlbumRepository"]
            R_ART["«component»<br/>ArtistRepository"]
            I_SA(("Acceso al backend"))
            SA["«component»<br/>ServiceAdapter"]
        end
        NAV -.->|«use»| SES
        V_COL -.->|«use»| VM_COL
        V_ALB -.->|«use»| VM_ALB
        V_ART -.->|«use»| VM_ART
        VM_COL -.->|«use»| R_COL
        VM_ALB -.->|«use»| R_ALB
        VM_ART -.->|«use»| R_ART
        R_COL -.->|/collectors| I_SA
        R_ALB -.->|/albums| I_SA
        R_ART -.->|/musicians · /bands| I_SA
        I_SA --- SA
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
```

| Entidad | Historias | View | ViewModel | Model | Estado |
|---|---|---|---|---|---|
| Coleccionistas | HU00 | `PantallaIngreso`, `PantallaColeccionistas`, `PantallaInicio` | `CollectorsViewModel` | `CollectorRepository` → `GET /collectors` | En `develop` (#64) |
| Álbumes | HU01 | `PantallaCatalogo` | `AlbumsViewModel` | `AlbumRepository` → `GET /albums` | En `develop` (#72) |
| Álbumes | HU02 | `PantallaDetalleAlbum` | `AlbumViewModel` | `AlbumRepository` → `GET /albums/{id}` | En desarrollo |
| Artistas | HU03 | `PantallaArtistas` | `ArtistsViewModel` | `ArtistRepository` → `GET /musicians`, `GET /bands` | En revisión (#66) |
| Compartidos | — | Navegación: `MainActivity`, `VinilosNavHost`, `Rutas` | Sesión: `SessionViewModel` | `ServiceAdapter` (#68) | En `develop` |

En los sprints siguientes, cada historia nueva se agrega como fila de esta tabla y a la etiqueta del componente de su entidad (por ejemplo, HU04 en artistas y HU07 en álbumes). `AppContainer` crea una sola vez el `ServiceAdapter` y los repositorios (ver [Base de la arquitectura](#base-de-la-arquitectura)).

### Diagrama de paquetes

Todos los paquetes están dentro de `com.example.vinilos`; la caja con ese nombre representa las clases que están directamente en él, que arrancan la app y crean las dependencias. Los paquetes se ordenan en las mismas capas de MVVM que el diagrama de componentes y las dependencias `«import»` van siempre hacia abajo, sin ciclos.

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
            MODEL["«package»<br/>model"]
        end
    end
    RAIZ -.->|«import»| NAV
    NAV -.->|«import»| UI
    NAV -.->|«import»| VM
    UI -.->|«import»| VM
    VM -.->|«import»| REPO
    REPO -.->|«import»| REMOTE
    REPO -.->|«import»| MODEL
```

Se omiten las dependencias que no aportan a la lectura de la arquitectura: todos los paquetes usan `data.model`, y la raíz y `navigation` importan los demás para crear las dependencias.

| Paquete | Capa | Contenido |
|---|---|---|
| `com.example.vinilos` | — | `MainActivity`, `VinilosApplication` y `AppContainer` (inyección manual de dependencias). |
| `navigation` | View | `VinilosNavHost` y `Rutas`: grafo de navegación entre las pantallas. |
| `ui` | View | Pantallas Compose sin estado, en un subpaquete por funcionalidad: `ingreso` e `inicio` (coleccionistas), `catalogo` y `detalle` (álbumes), `artistas` (artistas), y `theme` (tema compartido). |
| `viewmodel` | ViewModel | `SessionViewModel` y un `ViewModel` con su `UiState` por pantalla. |
| `data.repository` | Model | Repositorios por entidad: `CollectorRepository`, `AlbumRepository`, `ArtistRepository`. |
| `data.remote` | Model | `ServiceAdapter`, `ErrorDeCarga`, interfaces Retrofit y DTO. |
| `data.model` | Model | Modelos de la app y la `Session`. |

### Diagramas de clases

El modelo de clases se presenta en dos diagramas: la **base de la arquitectura**, que comparten todas las funcionalidades, y el **patrón de una funcionalidad**, que todas repiten capa por capa. Las clases de cada historia se listan en la tabla que sigue al patrón; cada historia nueva de los sprints siguientes agrega una fila.

#### Base de la arquitectura

Arranque de la app, inyección manual de dependencias, sesión del usuario y acceso al backend.

* `VinilosApplication.container` es `var`: las pruebas instrumentadas reemplazan el `AppContainer` antes de abrir la Activity.
* `VinilosNavHost` crea el `ViewModel` de cada destino con `viewModelFactory`, pasándole su repositorio del `AppContainer`.
* `ServiceAdapter.llamar()` devuelve `Result.failure(ErrorDeCarga)` ante `IOException`, `HttpException` o `JsonParseException`, y relanza `CancellationException`.

```mermaid
classDiagram
    direction LR
    class Application["android.app.Application"]
    class ComponentActivity["androidx.activity.ComponentActivity"]
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class Exception["kotlin.Exception"]
    class VinilosApplication
    class AppContainer
    class MainActivity {
        #onCreate(savedInstanceState: Bundle?) Unit
    }
    class VinilosNavHost {
        <<utility>>
        +VinilosNavHost(navController, sessionViewModel, repositorios) Unit$
    }
    class SessionViewModel {
        +enterAsVisitor() Unit
        +enterAsCollector(collector: Collector) Unit
        +clear() Unit
    }
    class Session {
        <<interface>>
        +collectorActionsEnabled: Boolean
    }
    class SessionNone["Session.None"] {
        <<object>>
    }
    class SessionVisitor["Session.Visitor"] {
        <<object>>
    }
    class SessionCollector["Session.Collector"] {
        <<dataclass>>
    }
    class ServiceAdapter {
        +ServiceAdapter(baseUrl: String, cliente: OkHttpClient)
        +api(clase: Class~T~) T
        +llamar(bloque: suspend → T) Result~T~
    }
    class ErrorDeCarga {
        +ErrorDeCarga(causa: Throwable?)
    }
    class Collector
    class CollectorRepository
    class AlbumRepository
    class ArtistRepository

    Application <|-- VinilosApplication
    ComponentActivity <|-- MainActivity
    ViewModel <|-- SessionViewModel
    Exception <|-- ErrorDeCarga
    VinilosApplication "1" *-- "1" AppContainer : +container
    AppContainer "1" *-- "1" ServiceAdapter : +serviceAdapter
    AppContainer "1" *-- "1" CollectorRepository : +collectorRepository
    AppContainer "1" *-- "1" AlbumRepository : +albumRepository
    AppContainer "1" *-- "1" ArtistRepository : +artistRepository
    MainActivity --> "1" SessionViewModel : -sessionViewModel
    MainActivity ..> VinilosNavHost : «call»
    SessionViewModel --> "1" Session : +session
    Session <|.. SessionNone
    Session <|.. SessionVisitor
    Session <|.. SessionCollector
    SessionCollector --> "1" Collector : +collector
    ServiceAdapter ..> ErrorDeCarga : «create»

```

#### Patrón de una funcionalidad

Cada funcionalidad tiene un `ViewModel` que publica un `UiState` sellado, un repositorio que usa el `ServiceAdapter` y una interfaz Retrofit, un DTO que refleja el JSON de BackVynils y un modelo de la app. El diagrama muestra el patrón con el selector de coleccionistas (HU00). Las clases compartidas (`ViewModel`, `ServiceAdapter`) aparecen solo con su nombre; sus miembros están en el diagrama base. Los DTO se muestran sin atributos: tienen todos sus campos anulables y el repositorio descarta los elementos a los que les falta un campo obligatorio. `/visibles` es un atributo derivado: los coleccionistas que coinciden con `consulta`, sin distinguir mayúsculas ni tildes.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class CollectorsViewModel {
        +uiState: StateFlow~CollectorsUiState~
        -carga: Job?
        +reintentar() Unit
        +buscar(texto: String) Unit
        -cargar() Unit
    }
    class CollectorsUiState {
        <<interface>>
    }
    class CuCargando["CollectorsUiState.Cargando"] {
        <<object>>
    }
    class CuExito["CollectorsUiState.Exito"] {
        <<dataclass>>
        +consulta: String
        +/visibles: List~Collector~
    }
    class CuVacio["CollectorsUiState.Vacio"] {
        <<object>>
    }
    class CuError["CollectorsUiState.Error"] {
        <<object>>
    }
    class CollectorRepository {
        +obtenerColeccionistas() Result~List~Collector~~
        -aModelo(dto: CollectorDto) Collector?
    }
    class ServiceAdapter
    class CollectorApi {
        <<interface>>
        +getCollectors() List~CollectorDto~
    }
    class CollectorDto {
        <<DTO>>
    }
    class Collector {
        <<dataclass>>
        +id: Int
        +name: String
        +email: String
    }

    ViewModel <|-- CollectorsViewModel
    CollectorsViewModel ..> CollectorsUiState : «create»
    CollectorsUiState <|.. CuCargando
    CollectorsUiState <|.. CuExito
    CollectorsUiState <|.. CuVacio
    CollectorsUiState <|.. CuError
    CuExito --> "1..*" Collector : +coleccionistas
    CollectorsViewModel --> "1" CollectorRepository : -repositorio
    CollectorRepository --> "1" ServiceAdapter : -adaptador
    CollectorRepository --> "1" CollectorApi : -api
    CollectorApi ..> CollectorDto : «use»
    CollectorRepository ..> Collector : «create»

```

Clases de cada historia del sprint según el patrón:

| Entidad · HU | `ViewModel` | `UiState` | Repositorio | Interfaz Retrofit → DTO | Modelo | Particularidades |
|---|---|---|---|---|---|---|
| Coleccionistas · HU00 | `CollectorsViewModel` | `CollectorsUiState`: `Cargando`, `Exito`, `Vacio`, `Error` | `CollectorRepository.obtenerColeccionistas()` | `CollectorApi.getCollectors()` → `CollectorDto` | `Collector` | Búsqueda por nombre o correo con `buscar(texto)`. |
| Álbumes · HU01 | `AlbumsViewModel` | `AlbumsUiState`: `Cargando`, `Exito(albumes)`, `Vacio`, `Error`; `Exito` y `Vacio` llevan `actualizando` y `errorAlActualizar` | `AlbumRepository.obtenerAlbumes()` | `AlbumApi.obtenerAlbumes()` → `AlbumDto` | `AlbumResumen` (id, nombre, portada, género, artista y año) | El repositorio descarta los álbumes incompletos y los ordena alfabéticamente. Actualización al deslizar con `actualizar()`; si falla, la lista se conserva y se avisa una vez (`avisoMostrado()`). |
| Álbumes · HU02 | `AlbumViewModel` | `AlbumUiState`: `Cargando`, `Exito(album)`, `NoDisponible`, `Error` | `AlbumRepository.obtenerAlbum(id)` | `AlbumApi.obtenerAlbum(id)` → `Response<AlbumDto>` | `Album`, compuesto por `Cancion`, `Artista` y `Comentario` (0..* cada uno) | Si el backend responde 404 el repositorio devuelve `AlbumNoDisponible` (subclase de `Exception`) en lugar de `ErrorDeCarga`. Comparte `AlbumRepository` con HU01. |
| Artistas · HU03 | `ArtistsViewModel` | `ArtistsUiState`: mismos estados que coleccionistas | `ArtistRepository.obtenerArtistas()` | `ArtistApi.getMusicians()` → `MusicianDto` y `ArtistApi.getBands()` → `BandDto` | `Artist` con `type: ArtistType` (`MUSICO`, `BANDA`) | Consulta músicos y bandas en paralelo, los une y los ordena alfabéticamente sin distinguir tildes ni mayúsculas. Búsqueda por nombre. |

### Diagrama de secuencia

Muestra cómo se cargan los datos de una pantalla, con el selector de coleccionistas (HU00) como ejemplo. El catálogo (HU01), el detalle del álbum (HU02) y el listado de artistas (HU03) siguen la misma secuencia con su `ViewModel`, su repositorio y su endpoint. Las flechas continuas con punta llena son llamadas síncronas, las de punta abierta son asíncronas (cada estado que publica el `ViewModel` y que la pantalla observa) y las punteadas son respuestas.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant P as :PantallaColeccionistas
    participant VM as :CollectorsViewModel
    participant R as :CollectorRepository
    participant SA as :ServiceAdapter
    participant B as :BackVynils

    Note over P,VM: Al abrir el selector, VinilosNavHost crea el ViewModel
    activate VM
    VM-)P: uiState = Cargando
    VM->>R: obtenerColeccionistas()
    activate R
    R->>SA: llamar { api.getCollectors() }
    activate SA
    SA->>B: GET /collectors
    alt respuesta 200
        B-->>SA: lista de CollectorDto
        SA-->>R: Result.success(dtos)
        R-->>VM: Result.success(coleccionistas)
        VM-)P: uiState = Exito(coleccionistas) o Vacio
    else sin conexión, error 4xx/5xx o JSON ilegible
        B--xSA: falla
        SA-->>R: Result.failure(ErrorDeCarga)
        R-->>VM: Result.failure(ErrorDeCarga)
        VM-)P: uiState = Error
    end
    deactivate SA
    deactivate R
    deactivate VM
    opt el usuario pulsa "Reintentar"
        U->>P: Reintentar
        P->>VM: reintentar()
        Note over VM: repite desde el paso 1
    end
```

# Estrategia de pruebas

La estrategia de pruebas completa de Vinilos (objetivos, niveles y técnicas, duración, presupuesto y distribución de esfuerzo) está en el documento [Estrategia de pruebas - Iteración 1](https://uniandes-my.sharepoint.com/:b:/g/personal/ma_morap1_uniandes_edu_co/IQBh9CK-fDSbS6Rutr7qQ55IAQDHaJjx2SvZIpjoaN9eYno).

Esta página describe únicamente **en qué ambiente** y **con qué datos** se ejecutaron las pruebas del Sprint 1 (HU00 a HU03).

## Ambiente de pruebas

| Elemento | Configuración |
|---|---|
| Backend | BackVynils en Docker (`docker compose up -d --build`, puerto 3000) con los datos de ejemplo (ver [Datos de prueba](#datos-de-prueba)). La base PostgreSQL queda en el puerto 5432. |
| Entorno de desarrollo | JDK 17 y Android Studio, con la versión de Gradle del wrapper del proyecto. |
| Versión mínima soportada | Android 6.0 (API 23), confirmada por el equipo docente. |
| Integración continua | GitHub Actions ([`ci.yml`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/.github/workflows/ci.yml)): lint y pruebas unitarias con JDK 17 en cada PR y push a `develop` y `main`. Las pruebas instrumentadas y E2E se ejecutan a mano antes de aprobar cada PR, porque requieren dispositivo y backend. |

### Entornos de ejecución

| Entorno | Tipo | Android | API | Se usa para |
|---|---|---|---|---|
| Pixel 8 | Emulador | 14 | 34 | Pruebas instrumentadas y E2E |
| Nexus 5X | Emulador | 6.0 | 23 | Versión mínima: instrumentadas, E2E y casos manuales |
| Motorola Edge 30 | Físico | 14 | 34 | E2E con evidencia y casos manuales |
| Samsung Galaxy A35 5G | Físico | 16 | 36 | Instrumentadas y E2E |

### Conexión con el backend

| Dispositivo | Configuración |
|---|---|
| Emulador | `baseUrl` por defecto (`http://10.0.2.2:3000/`). |
| Dispositivo físico | `adb reverse tcp:3000 tcp:3000` e instalación con `-PbaseUrl=http://localhost:3000/`. |

La `baseUrl` queda fija dentro del APK de pruebas al compilar, así que para cambiarla hay que reinstalar (`installDebug installDebugAndroidTest`). Los comandos para ejecutar cada nivel de pruebas están en el [README](https://github.com/dnunezd/IngSoftAppMobile#readme).

Si PostgreSQL no arranca, o hay que restaurar los datos, siga las instrucciones del README del proyecto.

## Datos de prueba

Las pruebas E2E y los casos manuales usan los datos de ejemplo de BackVynils, que se cargan al arrancar el backend con una base nueva:

| Entidad | Datos |
|---|---|
| Coleccionistas | 100 Manolo Bellon (`manollo@caracol.com.co`) y 101 Jaime Monsalve (`jmonsalve@rtvc.com.co`) |
| Álbumes | 100 Buscando América (Salsa, Elektra, 1984-08-01), 101 Poeta del pueblo (Salsa, Elektra, 1984-08-01), 102 A Night at the Opera (Rock, EMI, 1975-11-21), 103 A Day at the Races (Rock, EMI, 1976-12-10) |
| Canciones | Solo el álbum 100: Decisiones (5:05) y Desapariciones (6:29) |
| Comentarios | Álbum 100 (calificación 5, de Manolo Bellon) y álbum 102 (calificación 5, de Jaime Monsalve) |
| Artistas | Músico 100 Rubén Blades Bellido de Luna (álbumes 100 y 101) y banda 101 Queen (álbumes 102 y 103) |

Cubren las particiones de HU02: un álbum con canciones y comentarios (100), uno sin canciones ni comentarios (101 y 103) y uno con comentarios pero sin canciones (102). Para HU03 cubren un músico y una banda.

### Imágenes externas

Las portadas y fotos de los datos de ejemplo vienen de sitios externos, y algunas no cargan. En esos casos la app muestra la imagen por defecto, que es el comportamiento esperado:

| Imagen | Comportamiento |
|---|---|
| Portada de A Night at the Opera (Wikimedia) | En Android 6 (API 23) no carga y se muestra la imagen por defecto. |
| Foto de Queen | El dominio ya no existe: siempre se muestra la imagen por defecto. |
| Foto de Rubén Blades (Wikimedia) | El servidor externo la rechaza con `403`: se muestra la imagen por defecto. |

### Mantenimiento de los datos

Las pruebas no modifican los datos. Si algún caso los alterara, se restauran con el script `sql/data.sql` de BackVynils, que borra y vuelve a insertar el conjunto de ejemplo.

## Inventario Pruebas E2E - Sprint 1

El inventario completo de las pruebas del Sprint 1 y su evidencia de ejecución está en el archivo [Inventario de pruebas y evidencia - Sprint 1](https://uniandes-my.sharepoint.com/:x:/r/personal/ma_morap1_uniandes_edu_co/_layouts/15/Doc.aspx?sourcedoc=%7B4013B48C-F2DA-45E6-874E-49D407F838B2%7D&file=inventario-pruebas-e2e.xlsx&action=default&mobileredirect=true&wdwpf=t). Es la fuente de trazabilidad entre las historias, las pruebas y los objetivos de esta estrategia.

Cada fila de la tabla corresponde a un escenario de prueba e indica:

- **Id del escenario** y **funcionalidad asociada** (FN00).
- **Técnica, nivel y tipo de prueba (TNT)** utilizados para su clasificación.
- **Descripción del escenario**, incluyendo los pasos realizados por el usuario durante el proceso de ingreso.
- **Resultado esperado**, con las condiciones que debe cumplir la aplicación.
- **Resultado obtenido**, respaldado mediante el informe PDF generado durante la ejecución.
- **Herramienta de ejecución** utilizada (Jetpack Compose UI Test – AndroidX Test).
- **Estado final** de la prueba (éxito o fallo).

## Evidencias pruebas unitarias en GitHubAction por PR

Por cada Pull Request (PR) se ejecutan automáticamente pruebas mediante **GitHub Actions**. Este flujo de integración continua se encarga de ejecutar las pruebas unitarias asociadas a cada Historia de Usuario (HU), con el fin de verificar que los cambios realizados no afecten el funcionamiento del código existente y que la implementación cumpla con las validaciones definidas antes de integrar los cambios a la rama correspondiente.

Cabe aclarar que cada HU se desarrolló aplicando **TDD (Test-Driven Development)**, es decir, primero se definieron y ejecutaron las pruebas y, posteriormente, se implementó el código necesario para hacerlas pasar. De esta manera, las pruebas unitarias acompañaron el desarrollo de cada funcionalidad desde el inicio.

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/cbe3a14a-302c-4e00-ad57-ff571eeadd90" />

Flujo explicado:

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/7b86e979-97ca-4bc3-87a5-5b31d32095f2" />

---

## Reuniones del sprint

Planeación del sprint el 2026-10-19 (semana 3) y de la estrategia de pruebas el 2026-10-26 (semana 4), más las reuniones de seguimiento acordadas. Las actas están en [Actas de reunión](Actas-de-reunión).

---

## Análisis del Burndown Chart – Sprint 1

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/1dec9b44-291a-4602-bfa4-756dd1dd852a" />

Al revisar el Burndown Chart, se observa que durante la mayor parte del sprint las 20 actividades permanecieron en estado abierto y que, hacia el cierre, se registró el paso de 12 actividades a completadas, mientras que 8 quedaron abiertas.

Sin embargo, este comportamiento no refleja completamente el avance real del equipo durante el sprint, debido a algunas situaciones que identificamos:

- **Workflow:** Teníamos una automatización que cerraba las actividades al pasar a *Pruebas* y no a *Done*, por lo que algunas tareas no se marcaron correctamente como completadas. Esta configuración ya fue corregida.
- **Actualización del tablero:** Algunas actividades no se movieron oportunamente conforme avanzaba su desarrollo.
- **Integración del código:** Aunque las actividades se desarrollaron progresivamente, la entrega se consolidó principalmente al final mediante un único Pull Request, haciendo que el avance se reflejara de manera concentrada en el tablero.

### Oportunidades de mejora para el Sprint 2

A partir de esta experiencia, proponemos:

1. Mantener el tablero actualizado de acuerdo con el avance real de cada actividad.
2. Verificar que las automatizaciones y los estados del tablero funcionen correctamente.
3. Procurar realizar las integraciones mediante Pull Requests de manera más progresiva.
4. Mejorar la trazabilidad del trabajo para obtener métricas que representen mejor el avance del equipo.

### Consideraciones adicionales

En general, consideramos que las actividades del Sprint 1 permitieron cubrir las funcionalidades previstas. Las nuevas necesidades identificadas, relacionadas con microoptimizaciones y la implementación del almacenamiento local mediante Room, se registrarán como *Issues* independientes para mantener organizado el tablero y facilitar su priorización en el backlog.

### Conclusión

Aunque el Burndown Chart no representa con total precisión el avance diario del equipo, nos permitió identificar oportunidades de mejora en el seguimiento de las actividades y en el proceso de integración. Para el Sprint 2 buscamos tener un tablero más actualizado y una representación más fiel del progreso del equipo.


## Reflexión sobre la estimación del Sprint 1

En el Inception estimamos las historias en puntos (3 o 5) por complejidad relativa, sin datos de velocidad del equipo. Al cierre del Sprint 1 comparamos esa estimación con lo que pasó.

### Lo planeado frente a lo entregado

| Historia | Puntos | Tareas | Estimación de las tareas (tablero) | Integrada en `develop` |
|---|:---:|:---:|:---:|---|
| [HU00](HU00) Ingreso a la plataforma | 3 | 5 | 10 | 22/10 ([#64](https://github.com/dnunezd/IngSoftAppMobile/pull/64)) |
| [HU03](HU03) Listado de artistas | 3 | 5 | 10 | 27/10 ([#66](https://github.com/dnunezd/IngSoftAppMobile/pull/66)) |
| [HU02](HU02) Detalle de un álbum | 5 | 5 | 15 | 29/10 ([#71](https://github.com/dnunezd/IngSoftAppMobile/pull/71)) |
| [HU01](HU01) Catálogo de álbumes | 5 | 5 | 15 | 31/10 ([#72](https://github.com/dnunezd/IngSoftAppMobile/pull/72)) |
| **Total** | **16** | **20** | **50** | Release [v1.1.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v1.1.0) el 01/11 |

- **Se entregaron los 16 puntos planeados.** Las cuatro historias quedaron integradas, con sus pruebas E2E, dentro del sprint. La **velocidad del Sprint 1 es de 16 puntos**.
- **La escala de puntos fue coherente.** Las historias de 3 puntos sumaron 10 en la estimación de sus tareas y las de 5 sumaron 15. Además, las dos historias de 5 puntos fueron las últimas en integrarse.
- **El trabajo se concentró al final.** HU02 y HU01, que suman 10 de los 16 puntos, se integraron en los últimos tres días, y las pruebas E2E entre el 30 y el 31 de octubre.
- **Hubo trabajo que no estaba estimado.** El `ServiceAdapter` como único acceso al backend (PR [#67](https://github.com/dnunezd/IngSoftAppMobile/pull/67) y [#68](https://github.com/dnunezd/IngSoftAppMobile/pull/68)), los releases v1.0.0 y v1.1.0 y la verificación del backend para el APK: 6 de los 15 PR del sprint no correspondían a una tarea estimada.
- **El tablero no reflejó el avance real.** Al cierre, 12 de las 20 tareas estaban cerradas; las otras 8 se cerraron entre el 4 y el 6 de noviembre, aunque su código ya estaba integrado (ver el [análisis del Burndown Chart](#análisis-del-burndown-chart--sprint-1)).

### Qué ajustamos para el Sprint 2

| Aprendizaje | Ajuste |
|---|---|
| Con 16 puntos el sprint se completó, pero con trabajo extra sin estimar y concentrado al final. | El Sprint 2 se planeó con **13 puntos** (HU04, HU07 y HU10), por debajo de la velocidad del Sprint 1. Ese margen absorbió el trabajo transversal del sprint: Room, micro-optimizaciones y perfilamiento. |
| El trabajo transversal no aparecía en el tablero. | Se registró como issues propios: [#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97) a [#101](https://github.com/dnunezd/IngSoftAppMobile/issues/101) y [#105](https://github.com/dnunezd/IngSoftAppMobile/issues/105) a [#107](https://github.com/dnunezd/IngSoftAppMobile/issues/107). |
| Las integraciones llegaron todas al final. | En el Sprint 2 las tareas se cerraron a lo largo del sprint, entre el 7 y el 15 de noviembre, con PR más pequeños por historia y por tipo de trabajo. |
| El tablero cerraba tareas en *Pruebas*. | Se corrigió el flujo para que una tarea solo se cierre al pasar a *Done*. |

Con una velocidad de 16 puntos, los 11 puntos del Sprint 3 (HU08, HU09 y HU15) dejan margen para atender los hallazgos del perfilamiento ([#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108) a [#111](https://github.com/dnunezd/IngSoftAppMobile/issues/111)) y las pruebas finales.

## Retrospectiva Sprint 1

La retrospectiva del Sprint 1 se entrega al inicio del Sprint 2, como pide el curso. La del Inception está en [Inception → Retrospectiva](Inception#retrospectiva).

<img width="auto" height="auto" alt="image (2)" src="https://github.com/user-attachments/assets/4fbdef63-019a-46ea-9cfd-37fad873a54a" />

| N.º | Qué salió bien | Qué se puede mejorar | Acciones para el siguiente sprint |
| :---: | :--- | :--- | :--- |
| **1** | El uso de **Open Spec** permitió mantener una estructura de solución y arquitectura uniforme en el equipo. | Las dependencias entre historias no se detectaron a tiempo en la planeación, generando bloqueos en el avance. | **Detectar y mapear activamente las dependencias** entre historias desde la reunión de planeación para organizar mejor las actividades. |
| **2** | Se mantuvo la **doble validación de PRs** y la realización de pruebas en los dispositivos de cada integrante para mayor variedad. | Las pruebas se basaron en un solo backend, lo que provocó fallos e inconsistencias al cambiar de entorno. | **Reducir la dependencia de un único backend** y realizar validaciones contra múltiples entornos o mocks de servicios. |
| **3** | El desarrollo se mantuvo guiado por **TDD** con validación automatizada en el pipeline de Integración Continua (CI). | No se estaban utilizando herramientas ni revisiones enfocadas en detectar y aplicar **microoptimizaciones** al código. | Incorporar e implementar **herramientas de análisis** para revisar y aplicar microoptimizaciones en la implementación. |
| **4** | Las reuniones semanales contaron con **asistencia puntual**, compromiso y un ambiente de respeto y valoración de opiniones. | Las reuniones obligatorias en lunes festivos dificultaban la preparación adecuada por compromisos personales/familiares. | **Modificar el acuerdo de equipo** para trasladar la reunión obligatoria del lunes al martes cuando el lunes sea festivo. |
| **5** | Se cumplió con los **criterios de evaluación** para facilitar el desarrollo en paralelo de historias relacionadas. | Se daban por cerradas las actividades en la columna de *Pruebas* en vez de la columna *Done*, restando control al tablero. | Ajustar los workflows del tablero para que el cierre oficial de cualquier actividad ocurra **únicamente al mover a la columna Done**. |
| **6** | El equipo mantuvo una **colaboración fluida** y constante durante la ejecución del sprint. | El movimiento extemporáneo de tareas en el tablero distorsionó el **Burndown Chart**, no reflejando el trabajo real de la semana. | **Mover y actualizar las tareas a tiempo** en el tablero Kanban para que el Burndown Chart refleje el progreso verdadero. |
| **7** | Se avanzó en la implementación respetando la estructura y estándares acordados desde el inicio. | Se asumían tareas como finalizadas sin verificar la ejecución completa del workflow, provocando errores en el seguimiento. | **Verificar la finalización exitosa** de los workflows y la conclusión real de la tarea antes de darla por completada. |