## Información Sprint 1

| Campo | Detalle |
|---|---|
| Fechas | 2026-10-19 a 2026-11-01 (semanas 3 y 4, milestone [Sprint 1](https://github.com/dnunezd/IngSoftAppMobile/milestone/2)) |
| Objetivo | Entregar el ingreso a la plataforma y la consulta del catálogo de álbumes y del listado de artistas, con el detalle de cada álbum, de modo que visitantes y coleccionistas puedan explorar la información de Vinilos. |
| Puntos de historia | 16 |
| Tablero e issues | [GitHub Projects](https://github.com/users/dnunezd/projects/1/views/1) · [issues del Sprint 1](https://github.com/dnunezd/IngSoftAppMobile/milestone/2) (tareas T00 a T03) |
| Versión entregada | [`v1.0.0`](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v1.0.0) en `main`, con el APK `vinilos-v1.0.0.apk` adjunto al release (Android 6.0 o superior). Se compila con `-PbaseUrl=http://localhost:3000/` para usarse en un dispositivo físico con BackVynils en el computador y `adb reverse tcp:3000 tcp:3000` |
| Retrospectiva del Inception | [Inception → Retrospectiva](Inception#retrospectiva) |

## Historias de usuario del sprint

| Historia | Nombre | Puntos | Responsable | Estado | Pull Request |
|---|---|---|---|---|---|
| [HU00](HU00) | Ingreso a la plataforma | 3 | Daniel Nuñez | Integrada en `develop` | [#64](https://github.com/dnunezd/IngSoftAppMobile/pull/64), [#75](https://github.com/dnunezd/IngSoftAppMobile/pull/75) (evidencia E2E) |
| [HU01](HU01) | Consultar catálogo de álbumes | 5 | Jeffrey Díaz | Integrada en `develop` | [#72](https://github.com/dnunezd/IngSoftAppMobile/pull/72), [#78](https://github.com/dnunezd/IngSoftAppMobile/pull/78) (evidencia E2E, en revisión) |
| [HU02](HU02) | Consultar la información detallada de un álbum | 5 | Lorena Nossa | Integrada en `develop` | [#71](https://github.com/dnunezd/IngSoftAppMobile/pull/71), [#77](https://github.com/dnunezd/IngSoftAppMobile/pull/77) (pruebas E2E, en revisión) |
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

## Estrategia de pruebas

### Objetivo

Verificar que las historias HU00 a HU03 cumplen sus criterios de aceptación en dispositivos Android reales y emulados, que la app no se cierra ante fallos del backend y que conserva su estado al rotar, combinando **pruebas E2E manuales** y **pruebas E2E automatizadas con Espresso** (Compose UI Test), apoyadas en pruebas unitarias e instrumentadas de componentes.

### Alcance

| Incluido | Excluido |
|---|---|
| HU00, HU01, HU02 y HU03 con sus criterios de aceptación. | Historias de los sprints 2 y 3 (HU04, HU07, HU08, HU09, HU10, HU15). |
| Estados de carga, éxito, vacío y error, "Reintentar", navegación "Atrás" y rotación. | Pruebas de rendimiento, seguridad y accesibilidad (se planean para los sprints siguientes). |
| Consumo de `GET /collectors`, `GET /albums`, `GET /albums/{id}`, `GET /musicians` y `GET /bands`. | Pruebas del backend BackVynils, que es un sistema externo y tiene sus propias colecciones de Postman (`collections/`). Solo se verifica que el ambiente responde con los datos de ejemplo. |

### Niveles y tipos de prueba

| Nivel | Qué verifica | Herramientas | Dónde corre | Ubicación |
|---|---|---|---|---|
| Unitarias | `ViewModel` (transiciones de estado, búsqueda, reintento), `Repository` (conversión de DTO, descarte de incompletos), `ServiceAdapter` (traducción de errores) y funciones de presentación. | JUnit 4, `kotlinx-coroutines-test` (`MainDispatcherRule`), MockWebServer | JVM, en cada PR por CI | `app/src/test` |
| Componentes de UI | Cada pantalla en todos sus estados, textos de las HU y callbacks. | Compose UI Test (sobre Espresso) con estados construidos a mano | Emulador o dispositivo | `app/src/androidTest/.../ui` |
| Integración y navegación | Grafo de navegación, sesión, rotación y recuperación ante fallos del servidor sin depender del backend. | Compose UI Test, `RepositorioFalso`, MockWebServer | Emulador o dispositivo | `VinilosNavHostTest`, `RotacionTest`, `RecuperacionTest` |
| **E2E automatizadas** | Flujo completo de cada HU contra **BackVynils real**, desde abrir la app hasta ver los datos. | Espresso y Compose UI Test (`ActivityScenario`, `testTag`) | Emulador o dispositivo con el backend en Docker | `IngresoE2ETest` y una clase `*E2ETest` por HU |
| **E2E manuales** | Criterios difíciles de automatizar o visuales (fidelidad con el mockup, imágenes por defecto, desplazamiento con muchos elementos, fecha según la zona horaria) en varios dispositivos y versiones de Android. | Guion de casos manuales | Dispositivos físicos y emuladores | [Casos manuales](Sprint-1-Casos-manuales) |
| Análisis estático | Errores de lint (0 errores permitidos). | Android Lint | CI en cada PR | — |

Cada responsable de la HU escribe y ejecuta sus pruebas (tareas T0x-5); los dos revisores del PR ejecutan los casos manuales de la HU antes de aprobar.

Los fallos del backend (sin conexión, error del servidor) no se pueden provocar de forma confiable contra BackVynils dentro de una prueba automatizada, así que las E2E automatizadas los simulan con MockWebServer y se verifican contra el backend real, deteniéndolo, en los casos manuales M-00-04, M-01-07, M-02-06 y M-03-06.

### Técnicas

TDD en `ViewModel`, repositorios y `ServiceAdapter`; partición de equivalencia por respuesta del backend (datos, lista vacía, 404, 5xx, sin conexión, JSON ilegible); transición de estados de cada `UiState`; y al menos un caso por criterio de aceptación de cada HU.

### Criterios de entrada y salida

| Criterio de entrada | Criterio de salida |
|---|---|
| La HU tiene sus criterios de aceptación revisados y sus casos en el inventario. | Todos los casos automatizados de la HU pasan (unitarias en CI, instrumentadas y E2E en dispositivo). |
| El código de la HU compila y el PR está abierto contra `develop`. | Los casos manuales de la HU están ejecutados en al menos dos versiones de Android y registrados. |
| BackVynils está arriba con los datos de ejemplo. | No quedan defectos abiertos de severidad alta o crítica asociados a la HU. |

### Ambiente de pruebas

| Elemento | Configuración |
|---|---|
| Backend | BackVynils en Docker (`docker compose up -d --build`, puerto 3000) con los datos de ejemplo (ver [Datos de prueba](#datos-de-prueba)). |
| Emulador | Pixel 8, API 34, con `baseUrl` por defecto (`http://10.0.2.2:3000/`). |
| Dispositivo físico | Android 6.0 (API 23) o superior, con `adb reverse tcp:3000 tcp:3000` y `-PbaseUrl=http://localhost:3000/`. |
| Matriz de versiones (manuales) | API 23 (versión mínima), API 29 y API 34. |
| Integración continua | GitHub Actions ([`ci.yml`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/.github/workflows/ci.yml)): lint y pruebas unitarias con JDK 17 en cada PR y push a `develop` y `main`. Las instrumentadas y E2E se corren a mano antes de aprobar cada PR porque requieren dispositivo y backend. |

Los comandos para ejecutar cada nivel están en el [README](https://github.com/dnunezd/IngSoftAppMobile#readme).

### Datos de prueba

Las pruebas E2E y los casos manuales usan los datos de ejemplo de BackVynils, que se cargan al arrancar el backend:

| Entidad | Datos |
|---|---|
| Coleccionistas | 100 Manolo Bellon (`manollo@caracol.com.co`) y 101 Jaime Monsalve (`jmonsalve@rtvc.com.co`) |
| Álbumes | 100 Buscando América (Salsa, Elektra, 1984-08-01), 101 Poeta del pueblo (Salsa, 1984-08-01), 102 A Night at the Opera (Rock, 1975-11-21), 103 A Day at the Races (Rock, 1976-12-10) |
| Canciones | Solo el álbum 100: Decisiones (5:05) y Desapariciones (6:29) |
| Comentarios | Álbum 100 (calificación 5, de Manolo Bellon) y álbum 102 (calificación 5, de Jaime Monsalve) |
| Artistas | Músico 100 Rubén Blades Bellido de Luna (álbumes 100 y 101) y banda 101 Queen (álbumes 102 y 103) |

Cubren las particiones de la HU02: un álbum con canciones y comentarios (100), uno sin canciones ni comentarios (101) y uno con comentarios pero sin canciones (102). Los casos que modifican los datos los restauran al terminar con `sql/data.sql`.

### Inventario de pruebas

Resumen por nivel (*):

| Nivel | HU00 | HU01 | HU02 | HU03 | Total en `develop` |
|---|---|---|---|---|---|
| Unitarias | 48 | (*) | (*) | 27 (PR #66) | 48 |
| Componentes de UI | 26 | (*) | (*) | 14 (PR #66) | 26 |
| Integración y navegación | 22 | (*) | (*) | — | 22 |
| E2E automatizadas | 6 (4 contra BackVynils, 2 con MockWebServer o rotación) | (*) | (*) | (*) | 6 |
| E2E manuales | 8 | 8 | 8 | 8 | 32 |

#### Casos E2E automatizados (Espresso)

Cada tarea de pruebas E2E de las HU queda cubierta así: T00-5 → E2E-00-01 a 00-06; T01-5 → E2E-01-01 a 01-04; T02-5 → E2E-02-01 a 02-04; T03-5 → E2E-03-01 a 03-04.

| Id | HU | Caso | Clase de prueba | Estado |
|---|---|---|---|---|
| E2E-00-01 | HU00 | Ingresar como Visitante lleva al inicio con el saludo "¡Hola, melómano!" y de ahí al catálogo con el rol Visitante. | `IngresoE2ETest` | Pasa |
| E2E-00-02 | HU00 | Ingresar como Coleccionista muestra los coleccionistas reales (nombre y correo) y al elegir uno entra al inicio con su nombre. | `IngresoE2ETest` | Pasa |
| E2E-00-03 | HU00 | El buscador filtra los coleccionistas reales. | `IngresoE2ETest` | Pasa |
| E2E-00-04 | HU00 | "Atrás" recorre ingreso, inicio, catálogo y artistas sin dejar sesión al volver al ingreso. | `IngresoE2ETest` | Pasa |
| E2E-00-05 | HU00 | Con el servidor caído o respondiendo 500 se ve "No pudimos cargar los coleccionistas" y "Reintentar" recupera la lista; "Ingresar como Visitante" sigue disponible. | `RecuperacionTest` (MockWebServer) | Pasa |
| E2E-00-06 | HU00 | Al girar la pantalla el selector conserva la lista y la búsqueda sin volver a consultar, y el inicio conserva la sesión. | `RotacionTest` | Pasa |
| E2E-01-01 | HU01 | Entrar como Visitante y como Coleccionista y ver los 4 álbumes reales con portada, nombre y género, en orden alfabético (A Day at the Races, A Night at the Opera, Buscando América, Poeta del pueblo). | `CatalogoE2ETest` | Pendiente (T01-5) |
| E2E-01-02 | HU01 | Recorrer el catálogo hasta el final y actualizarlo deslizando hacia abajo. | `CatalogoE2ETest` | Pendiente (T01-5) |
| E2E-01-03 | HU01 | Con el backend caído, ver "No pudimos cargar el catálogo" y recuperarse con "Reintentar". | `CatalogoE2ETest` | Pendiente (T01-5) |
| E2E-01-04 | HU01 | Al girar, el catálogo conserva su posición y no se vuelve a cargar. | `CatalogoE2ETest` | Pendiente (T01-5) |
| E2E-02-01 | HU02 | Desde el catálogo abrir Buscando América y ver nombre, descripción, género Salsa, disquera Elektra, fecha "1 de agosto de 1984", las canciones Decisiones y Desapariciones, el artista Rubén Blades Bellido de Luna, el comentario y el promedio 5. | `DetalleAlbumE2ETest` | Pendiente (T02-5) |
| E2E-02-02 | HU02 | Abrir Poeta del pueblo muestra "Este álbum aún no tiene canciones registradas", "Aún no hay comentarios para este álbum" y "Sin calificaciones". | `DetalleAlbumE2ETest` | Pendiente (T02-5) |
| E2E-02-03 | HU02 | Un álbum inexistente (el backend responde `404`) muestra "El álbum ya no está disponible" y permite regresar al catálogo. | `DetalleAlbumE2ETest` | Pendiente (T02-5) |
| E2E-02-04 | HU02 | Con el backend caído, ver "No pudimos cargar el álbum" y recuperarse con "Reintentar". | `DetalleAlbumE2ETest` | Pendiente (T02-5) |
| E2E-03-01 | HU03 | Desde el inicio abrir el listado y ver, en orden alfabético, Queen con la etiqueta "Banda" y Rubén Blades Bellido de Luna con la etiqueta "Músico". | `ArtistasE2ETest` | Pendiente (T03-5) |
| E2E-03-02 | HU03 | Buscar "rub" deja solo a Rubén Blades Bellido de Luna; buscar "zzz" muestra "No se encontraron artistas". | `ArtistasE2ETest` | Pendiente (T03-5) |
| E2E-03-03 | HU03 | Seleccionar un artista navega a su detalle y "Atrás" vuelve al listado. | `ArtistasE2ETest` | Pendiente (T03-5) |
| E2E-03-04 | HU03 | Con el backend caído, ver "No se pudo cargar el listado de artistas" y recuperarse con "Reintentar". | `ArtistasE2ETest` | Pendiente (T03-5) |

Los 32 casos E2E manuales (8 por historia), con sus pasos, el resultado esperado y el resultado en API 23 y API 34, están en [Sprint 1 Casos manuales](Sprint-1-Casos-manuales).

### Reporte de defectos

Todo defecto encontrado en las pruebas manuales, automatizadas o en la revisión de un PR se registra como **issue** en GitHub con:

* Etiquetas `bug` y la de la historia (`HU00` a `HU03`), milestone **Sprint 1** y responsable.
* Título `[BUG][HUxx] descripción breve` y cuerpo con: caso de prueba (Id del inventario), pasos para reproducir, resultado esperado, resultado obtenido, dispositivo y versión de Android, severidad (crítica, alta, media, baja) y evidencia (captura o log).
* El PR que lo corrige lo cierra con `Closes #n` y agrega una prueba automatizada que lo cubre.

| Issue | HU | Defecto | Severidad | Estado |
|---|---|---|---|---|
| (*) | HU03 | El `ServiceAdapter` dejaba pasar la `IllegalStateException` de Gson cuando el backend responde un objeto donde se espera una lista, lo que cerraría la app. | Alta | Corregido en el PR [#66](https://github.com/dnunezd/IngSoftAppMobile/pull/66) con prueba en `ServiceAdapterTest` |
| (*) | HU03 | Las imágenes de los artistas de ejemplo de BackVynils no cargan: la de Queen apunta a `pm1.narvii.com`, dominio que ya no existe, y Wikimedia rechaza con `403` la de Rubén Blades. Es un defecto de los datos del backend, no de la app, que muestra la imagen por defecto. | Baja | No se corrige (externo) |

### Resultados de la ejecución

| Fecha | Versión | Unitarias | Instrumentadas y E2E | Lint | Evidencia |
|---|---|---|---|---|---|
| 2026-10-25 | `develop` (ae7ae08) | 48 pasan | 52 pasan | 0 errores | [CI](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/40152209739) |
| 2026-10-25 | PR #66 (HU03) | 75 pasan | 66 pasan (Pixel 8, API 34) | 0 errores | [CI](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/40197199234) |
| (*) | `v1.0.0` | (*) | (*) | (*) | Release |

## Gitflow y gestión del repositorio

Ramas `main`, `develop` y `feature/*`; cada historia se integra a `develop` por Pull Request (*squash and merge*, dos revisores y CI en verde) y al cierre del sprint `develop` se integra a `main` con el tag `v1.0.0`. Commits con Conventional Commits; issues con etiquetas por tipo y por historia, milestone por sprint y [tablero](https://github.com/users/dnunezd/projects/1/views/1).

## Reuniones del sprint

Planeación del sprint el 2026-10-19 (semana 3) y de la estrategia de pruebas el 2026-10-26 (semana 4), más las reuniones de seguimiento acordadas. Las actas están en [Actas de reunión](Actas-de-reunión).

## Retrospectiva

La retrospectiva del Sprint 1 se entrega al inicio del Sprint 2, como pide el curso. La del Inception está en [Inception → Retrospectiva](Inception#retrospectiva).

| # | Qué salió bien | Qué se puede mejorar | Acciones para el siguiente sprint |
|---|---|---|---|
| 1 | *Por completar al cierre del sprint* | *Por completar al cierre del sprint* | *Por completar al cierre del sprint* |
