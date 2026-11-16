## Información Sprint 2

| Campo | Detalle |
|---|---|
| Fechas | 2026-11-02 a 2026-11-15 (semanas 5 y 6, milestone [Sprint 2](https://github.com/dnunezd/IngSoftAppMobile/milestone/3)) |
| Objetivo | Completar la consulta del detalle de un artista y habilitar las primeras acciones del coleccionista: marcar artistas favoritos y crear álbumes. |
| Puntos de historia | 13 |
| Tablero e issues | [GitHub Projects](https://github.com/users/dnunezd/projects/1/views/1) · [issues del Sprint 2](https://github.com/dnunezd/IngSoftAppMobile/milestone/3) (tareas T04, T07 y T10) |
| Versión entregada | La versión publicada es [v2.0.0 – Sprint 2 (Week 5)](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v2.0.0) (`versionName` 2.0.0, `versionCode` 3), primer release del sprint sobre `main`, con el APK `vinilos-v2.0.0-sprint2-w5.apk` adjunto (requiere Android 6.0 o superior). Incluye HU04 y la parte 1 de HU07. El APK está compilado contra BackVynils local (`http://localhost:3000/`), porque el 8 de noviembre de 2026 el backend desplegado de los tutores respondía `500`. Para usarlo hay que levantar BackVynils con Docker ([README, opción B](https://github.com/dnunezd/IngSoftAppMobile#opción-b-backend-local-con-docker)) y ejecutar `adb reverse tcp:3000 tcp:3000` con el teléfono o el emulador conectado. |
| Retrospectiva y burndown del Sprint 1 | [Retrospectiva](#retrospectiva-sprint-1) y [Burndown Chart](#burndown-chart-sprint-1) |
| Estrategia de pruebas | En construcción para el Sprint 2. |
| Pruebas E2E del sprint | HU04 `FN04-ESC01` a `ESC07` ([#84](https://github.com/dnunezd/IngSoftAppMobile/pull/84)) y HU07 `FN07-ESC01` a `ESC07` ([#85](https://github.com/dnunezd/IngSoftAppMobile/pull/85)), con un PDF de evidencia por escenario. Validadas en un Motorola Edge 30 (Android 14), un emulador Pixel 8 (API 34) y un emulador Nexus 5X (API 23) |
| Evidencias Pruebas E2E | [Inventario Pruebas E2E](https://uniandes-my.sharepoint.com/:x:/g/personal/ma_morap1_uniandes_edu_co/IQCMtBNA2vLmRYdOSdQH-DiyARfhYOd75t1h_caLU00vBlE) |
| APK de la aplicación | [Descargar aquí](https://uniandes-my.sharepoint.com/:u:/g/personal/ma_morap1_uniandes_edu_co/IQCXSbC5z9Z-Rp88nz09hh0vAQVqoCPKdppKI-yZ5mSZiuk?e=KdGPgl) · [Descargar desde el release](https://github.com/dnunezd/IngSoftAppMobile/releases/download/v2.0.0/vinilos-v2.0.0-sprint2-w5.apk) |

## Retrospectiva Sprint 1

Haciendo [click aquí](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-1#retrospectiva-sprint-1), podrán consultar la retrospectiva del Sprint 1, en la que recopilamos los principales puntos conversados durante la reunión, las situaciones que identificamos como equipo y las oportunidades de mejora que propusimos para seguir fortaleciendo nuestra forma de trabajo en los próximos sprints.

## Burndown Chart Sprint 1

Para consultar el análisis del Burndown Chart del Sprint 1, donde se revisan los resultados obtenidos, las situaciones que afectaron su comportamiento y las oportunidades de mejora identificadas para el siguiente sprint, pueden hacer [click aquí](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-1#an%C3%A1lisis-del-burndown-chart--sprint-1)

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

La arquitectura se mantiene: sigue siendo **MVVM** con **Repository** y el **Service Adapter** como único acceso al backend (ver la [arquitectura del Sprint 1](Sprint-1#arquitectura) para las capas, las convenciones UML y la base común). Este sprint agrega tres novedades: **la primera escritura sobre el backend** (crear álbum y agregar favorito, con `POST`), **un detalle que combina varios recursos** (artista con sus álbumes y premios) y **la adopción de Room** como caché local del catálogo de álbumes. Las pantallas siguen sin estado: `Navegación` lee la `Sesión` y les indica si deben mostrar las acciones del Coleccionista.

Room se adopta solo en el catálogo de álbumes: `AlbumRepository` guarda en el dispositivo la última respuesta de `GET /albums` y la muestra cuando el backend no responde. El backend sigue siendo la fuente de verdad: Room solo guarda lo que el backend devuelve, y las demás pantallas y las escrituras siguen dependiendo de la conexión. A las tecnologías del Sprint 1 se suman **Room 2.6.1** y **KSP `1.9.0-1.0.13`**.

### Decisiones de diseño del Sprint 2

| Tema | Lo que hace el backend | Decisión de la app |
|---|---|---|
| Músico o banda (HU04) | Son dos recursos: `GET /musicians/{id}` y `GET /bands/{id}` | El listado (HU03) ya conoce el tipo (`ArtistType`); la navegación pasa el id y el tipo, y el repositorio elige el endpoint |
| Premios (HU04) | Los recursos del artista traen `performerPrizes` solo con id y fecha | El repositorio cruza esos ids con `GET /prizes` para obtener el nombre y la organización del premio |
| Favoritos (HU10) | Se agregan con `POST /collectors/{id}/musicians/{musicianId}` o `/bands/{bandId}`; la lista sale de `GET /collectors/{id}/performers`. No comprueba si ya era favorito | La app consulta primero si el artista ya es favorito y, si lo es, muestra "Ya es favorito" sin ofrecer agregarlo |
| Quitar favorito | `DELETE` responde 204 pero **no elimina** el favorito (defecto del backend) | HU10 solo agrega; no se ofrece quitar. Se registra como issue del backend, no de la app |
| Crear álbum (HU07) | `POST /albums` responde 200 con el álbum; datos inválidos responden 400. Género y disquera son valores fijos | La app valida los campos obligatorios antes de enviar y limita género (Classical, Salsa, Rock, Folk) y disquera (Sony Music, EMI, Discos Fuentes, Elektra, Fania Records) a listas desplegables |
| Catálogo sin conexión (Room) | `GET /albums` es la única fuente del catálogo. El backend desplegado se duerme, y la app corta cada consulta a los 10 s, así que la primera apertura podía terminar en error | `AlbumRepository` guarda en Room la última respuesta válida y la reemplaza completa en cada consulta exitosa, así que un álbum borrado en el backend desaparece. Al abrir el catálogo se muestran los álbumes guardados mientras se consulta; si la consulta falla, se conservan con el aviso "No pudimos actualizar el catálogo". "No pudimos cargar el catálogo" queda solo para cuando no hay nada guardado. El orden se sigue calculando en Kotlin, porque SQLite no ignora tildes. Si la base local falla, el catálogo sigue solo con la red |
| Portadas sin conexión | Las portadas vienen de servidores externos al backend | Room guarda solo la URL de la portada. Las imágenes quedan en la caché de disco de Coil: sin conexión se ven las ya descargadas y las demás muestran la imagen genérica |
| Versión de Room | No aplica | Room 2.6.1 con KSP `1.9.0-1.0.13`, la última versión compatible con Kotlin 1.9.0 (Room 2.8.5 exige Kotlin 2.1). Por fijarla, lint reporta 9 avisos `GradleDependency` que se aceptan hasta que se suba Kotlin |

### Diagrama de componentes

Se mantiene la agrupación por entidad: HU04 y HU10 se agregan a la entidad de artistas y de coleccionistas, y HU07 a la de álbumes. La pantalla de artistas usa el `ViewModel` de favoritos, que pertenece a la entidad de coleccionistas porque el recurso que consulta es `/collectors`. Con Room, la capa Model suma la base local del catálogo: `AlbumRepository` la usa a través de `AlbumDao`, y ningún otro componente la conoce.

```mermaid
flowchart TB
    subgraph APP["«component» App Vinilos"]
        direction TB
        subgraph V["«layer» View"]
            NAV["«component»<br/>Navegación"]
            V_COL["«component»<br/>Pantallas de coleccionistas<br/>HU00"]
            V_ALB["«component»<br/>Pantallas de álbumes<br/>HU01 · HU02 · HU07"]
            V_ART["«component»<br/>Pantallas de artistas<br/>HU03 · HU04 · HU10"]
        end
        subgraph VMS["«layer» ViewModel"]
            SES["«component»<br/>Sesión"]
            VM_COL["«component»<br/>ViewModels de coleccionistas<br/>HU00 · HU10"]
            VM_ALB["«component»<br/>ViewModels de álbumes"]
            VM_ART["«component»<br/>ViewModels de artistas"]
        end
        subgraph M["«layer» Model"]
            R_COL["«component»<br/>CollectorRepository"]
            R_ALB["«component»<br/>AlbumRepository"]
            R_ART["«component»<br/>ArtistRepository"]
            I_SA(("Acceso al backend"))
            SA["«component»<br/>ServiceAdapter"]
            DAO["«component»<br/>AlbumDao"]
            DB_LOCAL[("«database»<br/>VinilosDb (Room)")]
        end
        NAV -.->|«use»| SES
        V_COL -.->|«use»| VM_COL
        V_ALB -.->|«use»| VM_ALB
        V_ART -.->|«use»| VM_ART
        V_ART -.->|«use»| VM_COL
        VM_COL -.->|«use»| R_COL
        VM_ALB -.->|«use»| R_ALB
        VM_ART -.->|«use»| R_ART
        R_COL -.->|/collectors · favoritos| I_SA
        R_ALB -.->|/albums| I_SA
        R_ALB -.->|caché del catálogo| DAO
        DAO -.->|«use»| DB_LOCAL
        R_ART -.->|/musicians · /bands · /prizes| I_SA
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
| Coleccionistas | HU00 | `PantallaIngreso`, `PantallaColeccionistas`, `PantallaInicio` | `CollectorsViewModel` | `CollectorRepository` → `GET /collectors` | En `develop` |
| Coleccionistas | HU10 | Botón de favorito en `PantallaDetalleArtista` | `FavoriteViewModel` | `CollectorRepository` → `GET /collectors/{id}/performers`, `POST /collectors/{id}/musicians/{musicianId}` y `/bands/{bandId}` | Por implementar |
| Álbumes | HU01, HU02 | `PantallaCatalogo`, `PantallaDetalleAlbum` | `AlbumsViewModel`, `AlbumViewModel` | `AlbumRepository` → `GET /albums`, `GET /albums/{id}`; catálogo guardado con `AlbumDao` (Room) | En `develop` |
| Álbumes | HU07 | `PantallaCrearAlbum` | `CreateAlbumViewModel` | `AlbumRepository` → `POST /albums` | Por implementar |
| Artistas | HU03 | `PantallaArtistas` | `ArtistsViewModel` | `ArtistRepository` → `GET /musicians`, `GET /bands` | En `develop` |
| Artistas | HU04 | `PantallaDetalleArtista` | `ArtistViewModel` | `ArtistRepository` → `GET /musicians/{id}`, `GET /bands/{id}`, `GET /prizes` | Por implementar |
| Compartidos | — | Navegación: `MainActivity`, `VinilosNavHost`, `Rutas` | Sesión: `SessionViewModel` | `ServiceAdapter` | En `develop` |

### Diagrama de paquetes

Las nuevas clases de las historias entran en los paquetes existentes. La adopción de Room agrega un paquete, `data.local`, en la capa Model, que solo importa `data.repository`. Las dependencias siguen yendo hacia abajo, sin ciclos.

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

Como en el Sprint 1, se omiten las dependencias que no aportan a la lectura: todos los paquetes usan `data.model`, y la raíz y `navigation` importan los demás para crear las dependencias (la raíz también crea la base local).

| Paquete | Contenido nuevo del sprint |
|---|---|
| `ui` | Subpaquetes `artistas` (ahora también el detalle del artista y el botón de favorito) y `crear` (formulario de álbum nuevo). |
| `viewmodel` | `ArtistViewModel`, `FavoriteViewModel` y `CreateAlbumViewModel`, con su `UiState`. |
| `data.repository` | Se amplían `ArtistRepository`, `CollectorRepository` y `AlbumRepository`; no hay repositorios nuevos. `AlbumRepository` además guarda y lee el catálogo con `AlbumDao`. |
| `data.remote` | `PrizeApi` y los DTO de premios, de creación de álbum y de favoritos. |
| `data.local` (nuevo) | Caché del catálogo con Room: `AlbumEntity` (tabla `albumes`), `AlbumDao` y `VinilosDb`. El esquema se exporta en `app/schemas/`. |
| `data.model` | `ArtistaDetalle`, `Premio`, `FormularioAlbum` y los valores de género y disquera. |

### Diagramas de clases

Los diagramas muestran las clases nuevas de cada historia. La base común (`AppContainer`, `ServiceAdapter`, `Session`) no cambia: el `ServiceAdapter` ya es genérico y sirve igual para las escrituras.

#### Detalle de artista (HU04)

Sigue el patrón del detalle de álbum (HU02): un `UiState` con un estado `NoDisponible` para el 404, que el repositorio señala con una excepción propia en lugar de `ErrorDeCarga`. La novedad es que el repositorio combina el recurso del artista con el de premios.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class Exception["kotlin.Exception"]
    class ArtistViewModel {
        +uiState: StateFlow~ArtistUiState~
        +reintentar() Unit
        -cargar() Unit
    }
    class ArtistUiState {
        <<interface>>
    }
    class AuCargando["ArtistUiState.Cargando"] {
        <<object>>
    }
    class AuExito["ArtistUiState.Exito"] {
        <<dataclass>>
    }
    class AuNoDisponible["ArtistUiState.NoDisponible"] {
        <<object>>
    }
    class AuError["ArtistUiState.Error"] {
        <<object>>
    }
    class ArtistRepository {
        +obtenerArtista(id: Int, tipo: ArtistType) Result~ArtistaDetalle~
        -aModelo(dto, premios) ArtistaDetalle?
    }
    class ArtistaNoDisponible
    class ServiceAdapter
    class ArtistApi {
        <<interface>>
        +getMusician(id: Int) Response~MusicianDto~
        +getBand(id: Int) Response~BandDto~
    }
    class PrizeApi {
        <<interface>>
        +getPrizes() List~PrizeDto~
    }
    class ArtistaDetalle {
        <<dataclass>>
        +id: Int
        +nombre: String
        +imagen: String
        +descripcion: String
        +tipo: ArtistType
        +fecha: String
    }
    class Premio {
        <<dataclass>>
        +nombre: String
        +organizacion: String
        +fecha: String
    }
    class AlbumResumen

    ViewModel <|-- ArtistViewModel
    Exception <|-- ArtistaNoDisponible
    ArtistViewModel ..> ArtistUiState : «create»
    ArtistUiState <|.. AuCargando
    ArtistUiState <|.. AuExito
    ArtistUiState <|.. AuNoDisponible
    ArtistUiState <|.. AuError
    AuExito --> "1" ArtistaDetalle : +artista
    ArtistViewModel --> "1" ArtistRepository : -repositorio
    ArtistRepository --> "1" ServiceAdapter : -adaptador
    ArtistRepository --> "1" ArtistApi : -api
    ArtistRepository --> "1" PrizeApi : -apiPremios
    ArtistRepository ..> ArtistaDetalle : «create»
    ArtistRepository ..> ArtistaNoDisponible : «create»
    ArtistaDetalle *-- "0..*" Premio : +premios
    ArtistaDetalle *-- "0..*" AlbumResumen : +albumes
```

#### Crear álbum (HU07)

Es la primera escritura de la app. El `ViewModel` guarda el formulario, valida los campos obligatorios antes de enviarlo (un atributo derivado calcula los campos con error) y publica el resultado. Si el servidor falla, el formulario se conserva.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class CreateAlbumViewModel {
        +uiState: StateFlow~CreateAlbumUiState~
        +editar(formulario: FormularioAlbum) Unit
        +guardar() Unit
    }
    class CreateAlbumUiState {
        <<interface>>
    }
    class CaEditando["CreateAlbumUiState.Editando"] {
        <<dataclass>>
        +/camposConError: List~Campo~
    }
    class CaGuardando["CreateAlbumUiState.Guardando"] {
        <<object>>
    }
    class CaCreado["CreateAlbumUiState.Creado"] {
        <<dataclass>>
    }
    class CaError["CreateAlbumUiState.Error"] {
        <<dataclass>>
    }
    class FormularioAlbum {
        <<dataclass>>
        +nombre: String
        +portada: String
        +fechaLanzamiento: String
        +descripcion: String
    }
    class Genero {
        <<enumeration>>
        Classical
        Salsa
        Rock
        Folk
    }
    class Disquera {
        <<enumeration>>
        SonyMusic
        Emi
        DiscosFuentes
        Elektra
        FaniaRecords
    }
    class AlbumRepository {
        +crearAlbum(formulario: FormularioAlbum) Result~AlbumResumen~
    }
    class ServiceAdapter
    class AlbumApi {
        <<interface>>
        +crearAlbum(cuerpo: AlbumRequestDto) AlbumDto
    }
    class AlbumRequestDto {
        <<DTO>>
    }
    class AlbumResumen

    ViewModel <|-- CreateAlbumViewModel
    CreateAlbumViewModel ..> CreateAlbumUiState : «create»
    CreateAlbumUiState <|.. CaEditando
    CreateAlbumUiState <|.. CaGuardando
    CreateAlbumUiState <|.. CaCreado
    CreateAlbumUiState <|.. CaError
    CaEditando --> "1" FormularioAlbum : +formulario
    CaError --> "1" FormularioAlbum : +formulario
    CaCreado --> "1" AlbumResumen : +album
    FormularioAlbum --> "1" Genero : +genero
    FormularioAlbum --> "1" Disquera : +disquera
    CreateAlbumViewModel --> "1" AlbumRepository : -repositorio
    AlbumRepository --> "1" ServiceAdapter : -adaptador
    AlbumRepository --> "1" AlbumApi : -api
    AlbumApi ..> AlbumRequestDto : «use»
    AlbumRepository ..> AlbumResumen : «create»
```

#### Agregar artistas favoritos (HU10)

El `FavoriteViewModel` pertenece al detalle del artista y conoce al coleccionista de la sesión. Al abrirlo consulta si el artista ya es favorito, porque el backend no evita duplicados, y después solo permite agregarlo. No existe un estado para quitar, por el defecto del `DELETE` del backend.

```mermaid
classDiagram
    direction TB
    class ViewModel["androidx.lifecycle.ViewModel"] {
        <<abstract>>
    }
    class FavoriteViewModel {
        +uiState: StateFlow~FavoriteUiState~
        +agregar() Unit
        +reintentar() Unit
        -consultar() Unit
    }
    class FavoriteUiState {
        <<interface>>
    }
    class FvConsultando["FavoriteUiState.Consultando"] {
        <<object>>
    }
    class FvNoFavorito["FavoriteUiState.NoFavorito"] {
        <<object>>
    }
    class FvAgregando["FavoriteUiState.Agregando"] {
        <<object>>
    }
    class FvFavorito["FavoriteUiState.Favorito"] {
        <<object>>
    }
    class FvError["FavoriteUiState.Error"] {
        <<object>>
    }
    class CollectorRepository {
        +obtenerFavoritos(idColeccionista: Int) Result~List~Artist~~
        +agregarFavorito(idColeccionista: Int, artista: Artist) Result~Unit~
    }
    class ServiceAdapter
    class CollectorApi {
        <<interface>>
        +getFavoritos(id: Int) List~PerformerDto~
        +agregarMusico(id: Int, musicoId: Int) PerformerDto
        +agregarBanda(id: Int, bandaId: Int) PerformerDto
    }
    class Collector {
        <<dataclass>>
    }
    class Artist {
        <<dataclass>>
    }

    ViewModel <|-- FavoriteViewModel
    FavoriteViewModel ..> FavoriteUiState : «create»
    FavoriteUiState <|.. FvConsultando
    FavoriteUiState <|.. FvNoFavorito
    FavoriteUiState <|.. FvAgregando
    FavoriteUiState <|.. FvFavorito
    FavoriteUiState <|.. FvError
    FavoriteViewModel --> "1" Collector : -coleccionista
    FavoriteViewModel --> "1" Artist : -artista
    FavoriteViewModel --> "1" CollectorRepository : -repositorio
    CollectorRepository --> "1" ServiceAdapter : -adaptador
    CollectorRepository --> "1" CollectorApi : -api
```

#### Catálogo sin conexión (Room)

La adopción de Room no cambia las pantallas ni `AlbumsUiState`: el catálogo guardado se muestra con los mismos estados que ya usaba deslizar para actualizar (`Exito` con `actualizando` o con `errorAlActualizar`). `AlbumsViewModel` solo cambia su carga inicial, que primero pide lo guardado. `AlbumRepository` recibe el `AlbumDao` como dependencia opcional (multiplicidad `0..1`): sin él se comporta como antes. `VinilosApplication` crea la base en `onCreate` y se la entrega a `AppContainer`.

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
        +obtenerAlbumes() Result~List~AlbumResumen~~
        +obtenerAlbumesGuardados() List~AlbumResumen~
        -guardar(albumes: List~AlbumResumen~) Unit
    }
    class AlbumDao {
        <<abstract>>
        +todos() List~AlbumEntity~
        +reemplazar(albumes: List~AlbumEntity~) Unit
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
    class VinilosDb {
        <<abstract>>
        +albumDao() AlbumDao
        +crear(context: Context)$ VinilosDb
    }
    class VinilosApplication
    class AppContainer
    class ServiceAdapter
    class AlbumResumen

    ViewModel <|-- AlbumsViewModel
    RoomDatabase <|-- VinilosDb
    AlbumsViewModel --> "1" AlbumRepository : -repositorio
    AlbumRepository --> "1" ServiceAdapter : -adaptador
    AlbumRepository --> "0..1" AlbumDao : -albumDao
    AlbumRepository ..> AlbumResumen : «create»
    AlbumDao ..> AlbumEntity : «use»
    VinilosDb ..> AlbumDao : «create»
    VinilosApplication ..> VinilosDb : «create»
    VinilosApplication --> "1" AppContainer : +container
    AppContainer --> "1" AlbumRepository : +albumRepository
```

### Diagrama de secuencia

Muestra la primera escritura de la app con el formulario de crear álbum (HU07). Agregar un favorito (HU10) sigue la misma secuencia con `POST /collectors/{id}/musicians/{musicianId}` (o `/bands/{bandId}`), precedida por la consulta de favoritos para saber si el artista ya lo era.

```mermaid
sequenceDiagram
    autonumber
    actor U as Coleccionista
    participant P as :PantallaCrearAlbum
    participant VM as :CreateAlbumViewModel
    participant R as :AlbumRepository
    participant SA as :ServiceAdapter
    participant B as :BackVynils

    U->>P: Guardar álbum
    P->>VM: guardar()
    activate VM
    alt faltan campos obligatorios
        VM-)P: uiState = Editando(campos con error)
    else formulario completo
        VM-)P: uiState = Guardando
        VM->>R: crearAlbum(formulario)
        activate R
        R->>SA: llamar { api.crearAlbum(cuerpo) }
        activate SA
        SA->>B: POST /albums
        alt respuesta 200
            B-->>SA: AlbumDto con id
            SA-->>R: Result.success(dto)
            R-->>VM: Result.success(álbum)
            VM-)P: uiState = Creado(álbum)
            Note over P: navega al detalle (HU02) y avisa "Álbum creado"
        else error 400, sin conexión o error del servidor
            B--xSA: falla
            SA-->>R: Result.failure(ErrorDeCarga)
            R-->>VM: Result.failure(ErrorDeCarga)
            VM-)P: uiState = Error (se conserva el formulario)
        end
        deactivate SA
        deactivate R
    end
    deactivate VM
```

La apertura del catálogo con Room primero lee lo guardado y después consulta el backend. Si la consulta sale bien, su respuesta reemplaza lo guardado. Si falla, el resultado depende de si había algo guardado.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant P as :PantallaCatalogo
    participant VM as :AlbumsViewModel
    participant R as :AlbumRepository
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
    SA->>B: GET /albums
    alt respuesta 200
        B-->>SA: lista de AlbumDto
        SA-->>R: Result.success(álbumes)
        R->>D: reemplazar(álbumes)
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

# Perfilamiento de las HU: cómo se hizo

## Introducción

Esta sección explica cómo se hicieron las pruebas de perfilameinto de las historias de usuario **HU01, HU02, HU03, HU04, HU07 y HU10** de la app Vinilos, y cómo se analizaron los datos de cada reporte. El mismo procedimiento se repite con cada teléfono.

**Qué se compara.** Cada HU se perfila dos veces: `baseline` es la ejecución antes del cambio y `latest` es la ejecución con el cambio ya instalado. Las dos usan el mismo guion de pasos, los mismos tiempos de espera y la app con los datos en el mismo estado inicial, para que la comparación sea justa.

**Antes de grabar.** Se deja listo el backend con datos conocidos, el APK de perfilamiento instalado, el teléfono conectado por ADB y la app abierta desde cero. También se verifica que `latest` realmente incluya el cambio y no sea el APK anterior.

**Qué se graba.** Con Android Studio Profiler se hacen dos grabaciones por ejecución:

1. *Live Telemetry con Network Inspector:* se ejecuta el guion de la HU mientras se registran la CPU, la memoria, los hilos y las peticiones de red.
2. *Allocations (Java/Kotlin):* se repite el mismo guion desde cero y se mide cuántos objetos se crean en cada paso.

De cada grabación se exporta una captura (`.png`) y el archivo de datos (`.asdb`, y `connections.json` para la red). Son 6 archivos por ejecución.

**Cómo se analiza.** Primero se ubica cada paso del guion en el tiempo, usando los toques registrados y los picos de actividad. Luego se comparan `baseline` y `latest` paso a paso: CPU, memoria, peticiones de red (código y bytes) y objetos creados. Antes de concluir se revisan las condiciones de cada grabación (hora, estado inicial de la memoria, versiones de librerías) para no atribuir al cambio una diferencia que viene de otro lado.

**Cómo se organiza por teléfono.** Cada equipo tiene su carpeta `<persona--dispositivo>/HUxx/baseline` y `latest`, con su ficha del dispositivo. Los teléfonos se analizan por separado y solo después se comparan entre sí.

**Cómo leer las tablas.** En cada HU, la columna A es el proceso y la columna B es el resultado: la captura de `baseline` y, debajo, la de `latest` (el espacio está en blanco para pegar las imágenes).


## HU01 — Catálogo de álbumes

**Guion:** 1. Abrir la app y entrar al catálogo → 2. Esperar 5 s → 3. Desplazarse a la mitad de la lista; esperar 3 s → 4. Desplazarse al final y regresar al inicio → 5. Esperar 5 s y detener

| A · Proceso | B · Resultado (baseline y latest) |
|---|---|
| **Grabación 1 · Live Telemetry**<br>Se ejecuta el guion y se mira CPU, memoria e hilos. | **<img width="auto" height="auto" alt="live-telemetry" src="https://github.com/user-attachments/assets/b5260890-4789-44ab-aa3f-5e3e3f0dc1bc" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**<img width="auto" height="auto" alt="live-telemetry" src="https://github.com/user-attachments/assets/afcfbb1d-b083-4ffa-8279-5ee65d953242" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 1 · Network Inspector**<br>En la misma corrida se registran las peticiones de red. | **<img width="auto" height="auto" alt="connections" src="https://github.com/user-attachments/assets/c78d791d-a21b-4b0c-b8af-533b14927fb1" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**<img width="auto" height="auto" alt="connections" src="https://github.com/user-attachments/assets/019bab45-7cba-4543-b26f-0f8bf70cbcac" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 2 · Allocations**<br>Se repite el guion desde cero y se miden los objetos creados. | **<img width="auto" height="auto" alt="track-memory" src="https://github.com/user-attachments/assets/379e0b84-b613-4fc3-958c-8204940620ae" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**<img width="auto" height="auto" alt="track-memory" src="https://github.com/user-attachments/assets/627e36ea-2d6e-4ec0-ba95-0b25187fbc0a" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |

## HU02 — Detalle de álbum

**Guion:** 1. Abrir un álbum desde el catálogo → 2. Esperar 5 s → 3. Desplazarse por el contenido; esperar 3 s → 4. Volver al catálogo y abrir el mismo álbum → 5. Esperar 5 s y detener

| A · Proceso | B · Resultado (baseline y latest) |
|---|---|
| **Grabación 1 · Live Telemetry**<br>Se ejecuta el guion y se mira CPU, memoria e hilos. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 1 · Network Inspector**<br>En la misma corrida se registran las peticiones de red. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 2 · Allocations**<br>Se repite el guion desde cero y se miden los objetos creados. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |

## HU03 — Listado y búsqueda de artistas

**Guion:** 1. Entrar al listado; esperar 5 s → 2. Buscar `Juan`; esperar 3 s → 3. Borrar y buscar `Rock`; esperar 3 s → 4. Borrar y desplazarse por la lista → 5. Esperar 3 s y detener

> No rotar la pantalla en este escenario.

| A · Proceso | B · Resultado (baseline y latest) |
|---|---|
| **Grabación 1 · Live Telemetry**<br>Se ejecuta el guion y se mira CPU, memoria e hilos. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 1 · Network Inspector**<br>En la misma corrida se registran las peticiones de red. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 2 · Allocations**<br>Se repite el guion desde cero y se miden los objetos creados. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |

## HU04 — Detalle de artista

**Guion:** 1. Abrir un artista con discografía; esperar 5 s → 2. Desplazarse por biografía y estadísticas → 3. Abrir un álbum de la discografía; esperar 5 s → 4. Regresar al artista; esperar 3 s → 5. Volver al listado y detener

| A · Proceso | B · Resultado (baseline y latest) |
|---|---|
| **Grabación 1 · Live Telemetry**<br>Se ejecuta el guion y se mira CPU, memoria e hilos. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 1 · Network Inspector**<br>En la misma corrida se registran las peticiones de red. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 2 · Allocations**<br>Se repite el guion desde cero y se miden los objetos creados. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |

## HU07 — Crear un álbum

**Guion:** 1. Entrar como Coleccionista y abrir creación; esperar 3 s → 2. Llenar campos válidos; esperar 2 s → 3. Enviar y observar hasta la respuesta (máx. 10 s) → 4. Verificar resultado y detener

> Usar datos únicos en cada corrida (por ejemplo, otro título de álbum).

| A · Proceso | B · Resultado (baseline y latest) |
|---|---|
| **Grabación 1 · Live Telemetry**<br>Se ejecuta el guion y se mira CPU, memoria e hilos. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 1 · Network Inspector**<br>En la misma corrida se registran las peticiones de red. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 2 · Allocations**<br>Se repite el guion desde cero y se miden los objetos creados. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |

## HU10 — Favoritos de artistas

**Guion:** 1. Entrar como Coleccionista y abrir un artista no favorito → 2. Esperar 3 s y marcar favorito → 3. Esperar 3 s y verificar el estado → 4. Quitar favorito; esperar 3 s → 5. Marcarlo de nuevo, salir y volver a abrir → 6. Comprobar persistencia y detener

| A · Proceso | B · Resultado (baseline y latest) |
|---|---|
| **Grabación 1 · Live Telemetry**<br>Se ejecuta el guion y se mira CPU, memoria e hilos. | **<img width="auto" height="auto" alt="live-telemetry" src="https://github.com/user-attachments/assets/ea5601aa-985b-40de-809e-0c98e8239775" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**<img width="auto" height="auto" alt="live-telemetry" src="https://github.com/user-attachments/assets/f69739ed-5f18-41fd-a824-9fd142a7b4b2" />**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 1 · Network Inspector**<br>En la misma corrida se registran las peticiones de red. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |
| **Grabación 2 · Allocations**<br>Se repite el guion desde cero y se miden los objetos creados. | **baseline**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>**latest**<br>&nbsp;<br>&nbsp;<br>&nbsp;<br>&nbsp; |




## Retrospectiva Sprint 2

| Qué salió bien | Qué se puede mejorar | Acciones para el siguiente sprint |
|---|---|---|
| *Por completar al cierre del sprint* | *Por completar al cierre del sprint* | *Por completar al cierre del sprint* |
