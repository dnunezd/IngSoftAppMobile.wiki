## Evidencias de pruebas unitarias en GitHub Actions por PR

Como en los sprints anteriores, cada historia se desarrolla en una rama `feature/*` que sale de `develop` y vuelve a ella por Pull Request (GitFlow). Cada PR ejecuta el flujo de integración continua ([`ci.yml`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/.github/workflows/ci.yml)), con Android Lint y las pruebas unitarias. Solo se integra con *squash and merge*, el flujo en verde y la revisión de dos integrantes. El mismo flujo vuelve a correr en `develop` después de cada integración y publica los informes de Lint y de las pruebas (artefacto `informes-calidad`).

Cada release pasa por una rama `release/*` que lleva la versión a `main`, donde se etiqueta: `release/3.0.0` en la semana 7 y `release/3.1.0` al cierre del sprint.

### Resultado de la CI en la versión final (v3.1.0)

Ejecución del 28/11 sobre `main` (`7e8b75c`, al integrar el release [#125](https://github.com/dnunezd/IngSoftAppMobile/pull/125)), que es el código de la v3.1.0: ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/46190447990). La última ejecución en `develop` (al integrar [#124](https://github.com/dnunezd/IngSoftAppMobile/pull/124), [ejecución](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/46186607707)) da el mismo resultado.

| Indicador | Resultado |
|---|---|
| Pruebas unitarias (`testDebugUnitTest`) | **540 pruebas en 43 clases: 540 pasan, 0 fallan y 0 se omiten** |
| Android Lint | **0 errores** y 8 avisos |

Informe de las pruebas unitarias de esa ejecución (artefacto `informes-calidad`):

**Dónde encontrar el artefacto `informes-calidad`:**

- **Qué es:** un archivo que GitHub Actions guarda en cada ejecución del flujo de CI ([`ci.yml`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/.github/workflows/ci.yml), paso "Publicar informes"), tanto en los PR como en `develop`. No está en el repositorio ni en la wiki.
- **Cómo descargarlo:** en el repositorio, pestaña **Actions** → flujo **CI** → la ejecución que se quiere revisar (la de esta página es [esta](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/46190447990)) → al final de la página, sección **Artifacts** → **informes-calidad**. Se descarga como un zip de unos 99 KB.
- **Qué contiene:**
  - `tests/testDebugUnitTest/index.html`: el informe de las pruebas unitarias, por clase y por prueba (de ahí sale la captura);
  - `lint-results-debug.html` y `lint-results-debug.xml`: el informe de Android Lint.
- **Cuánto dura:** el flujo lo conserva 14 días (`retention-days: 14`). El de esta ejecución vence el 12/12/2026; después, la ejecución sigue visible, pero el zip ya no se puede descargar. La captura de abajo deja el resultado en la wiki.

![Informe de pruebas unitarias de la CI en main (v3.1.0): 540 pruebas, 0 fallos y 0 omitidas](images/pruebas-unitarias-informe-ci.png)

### Evolución de las pruebas automatizadas

Número de pruebas (`@Test`) en cada release, hasta la v3.1.0 del cierre del Sprint 3. El conteo de la v3.1.0, tomado de `main`, coincide con las 540 pruebas que ejecuta la CI.

| Versión | Fecha | Sprint | Pruebas unitarias | Clases unitarias | Pruebas instrumentadas |
|---|---|---|---:|---:|---:|
| [v1.1.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v1.1.0) | 01/11 | 1 | 152 | 19 | 128 |
| [v2.0.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v2.0.0) | 08/11 | 2 | 220 | 23 | 131 |
| [v2.1.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v2.1.0) | 14/11 | 2 | 341 | 32 | 212 |
| [v2.2.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v2.2.0) | 15/11 | 2 | 404 | 33 | 224 |
| [v3.0.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.0.0) | 22/11 | 3 | 507 | 39 | 265 |
| [v3.1.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.1.0) (release final, `main` en `7e8b75c`) | 28/11 | 3 | **540** | **43** | **307** |

![Evolución de las pruebas unitarias e instrumentadas por versión](images/pruebas-evolucion-por-version.png)

En el Sprint 3 se sumaron 136 pruebas unitarias (de 404 a 540) y 83 instrumentadas (de 224 a 307).

### PR del Sprint 3

Estado al cierre del sprint (28/11), con fechas en hora de Colombia.

| PR | Alcance | Autor | Estado | CI del PR | CI en `develop` al integrar |
|---|---|---|---|---|---|
| [#112](https://github.com/dnunezd/IngSoftAppMobile/pull/112) feat(HU09): comentar un álbum | HU09 | Michael Mora | Integrado el 19/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/44447311209) | — |
| [#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113) feat(accesibilidad): hallazgos del Accessibility Scanner, fuente ampliada y TalkBack | Accesibilidad | Daniel Nuñez | Integrado el 20/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/44649792255) | ✅ [Ejecución](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/44719968669) |
| [#114](https://github.com/dnunezd/IngSoftAppMobile/pull/114) feat(HU15): agregar un álbum a un artista | HU15 | Jeffrey Díaz | Integrado el 20/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/44668871272) | ✅ [Ejecución](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/44720949912) |
| [#118](https://github.com/dnunezd/IngSoftAppMobile/pull/118) chore(release): versión 3.0.0 (Sprint 3) | Release v3.0.0 hacia `main` | Jeffrey Díaz | Integrado el 22/11 con *merge commit* | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45085947042) | ✅ [Ejecución en `main`](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45090455402) |
| [#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115) Feature/hu08 asociar tracks con álbum | HU08 | Lorena Nossa | Integrado el 24/11, con las mejoras pedidas en la revisión | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45531260435) | ✅ [Ejecución](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45534389969) |
| [#120](https://github.com/dnunezd/IngSoftAppMobile/pull/120) feat(accesibilidad): cobertura total con HU08, HU09 y HU15, e inglés | Accesibilidad e inglés | Daniel Nuñez | Integrado el 25/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45666496625) | ✅ [Ejecución](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45714118395) |
| [#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116) test(HU08, HU09, HU15): pruebas E2E | HU08, HU09 y HU15 | Daniel Nuñez | Integrado el 25/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45720910722) | ❌ [Ejecución](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45721501539): falla de infraestructura (ver la nota) |
| [#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121) test(regresion): regresión entre v1.1.0, v2.2.0 y develop | Regresión entre versiones | Daniel Nuñez | Integrado el 25/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45742018995) | ✅ [Ejecución](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45742621136) |
| [#122](https://github.com/dnunezd/IngSoftAppMobile/pull/122) refactor(naming): código fuente en inglés | Todo el código | Lorena Nossa | Integrado el 26/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45918261669) | ✅ [Ejecución](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45931850934) |
| [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123) perf(lint): micro-optimizaciones del linter de Android (SyntheticAccessor y WebP) | Desempeño | Daniel Nuñez | Integrado el 27/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/46082047416) | ✅ [Ejecución](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/46088992565) |
| [#124](https://github.com/dnunezd/IngSoftAppMobile/pull/124) docs(pruebas): prueba de cada criterio de aceptación (HU00, HU03, HU04, HU08 y HU09) y nombres actualizados | Documentación de pruebas | Jeffrey Díaz | Integrado el 28/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/46179755134) | ✅ [Ejecución](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/46186607707) |
| [#125](https://github.com/dnunezd/IngSoftAppMobile/pull/125) chore(release): versión 3.1.0 (Sprint 3) | Release v3.1.0 hacia `main` | Jeffrey Díaz | Integrado el 28/11 con *merge commit* | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/46181775909) | ✅ [Ejecución en `main`](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/46190447990) |
| [#119](https://github.com/dnunezd/IngSoftAppMobile/pull/119) chore(backport): llevar `main` (release v3.0.0) a `develop` | Backport | Jeffrey Díaz | Cerrado sin integrar el 28/11 | ✅ [Lint y pruebas unitarias](https://github.com/dnunezd/IngSoftAppMobile/actions/runs/45932360593) | — |

**Nota sobre la ejecución fallida en `develop` (25/11):** al integrar #116, el flujo falló a los 8 segundos, antes de compilar, porque Gradle no pudo descargar el plugin de Kotlin (`org.jetbrains.kotlin.android` no estaba disponible en los repositorios). No falló ninguna prueba: el mismo código pasó en el PR, y la siguiente ejecución en `develop` (la de #121) pasó con todas las pruebas.

### Pruebas unitarias nuevas del Sprint 3

Cada historia se desarrolló con TDD: las pruebas se escribieron antes del código.

| Historia | Clases de prueba propias | Pruebas | Qué cubren |
|---|---|:---:|---|
| HU08 · Agregar canción | `AddTrackViewModelTest`, `TrackValidationTest`, `AlbumRepositoryTracksTest` | 19 | Campos obligatorios, formato `m:ss`, un solo envío, error con reintento, álbum que ya no existe, y el `POST` con sus respuestas 404, 500 y sin conexión |
| HU09 · Comentar álbum | `AddCommentViewModelTest`, `AddCommentUiStateTest`, `CommentRepositoryTest` | 39 | Calificación y opinión, botón habilitado, límite de 400 caracteres, un solo envío, error con lo escrito conservado, descartar al salir, y el `POST` con sus respuestas 404, 400, 500 y sin conexión |
| HU15 · Álbum a un artista | `AssociateAlbumViewModelTest`, `ArtistRepositoryAsociarTest` | 47 | Búsqueda, "Ya asociado", un solo álbum a la vez, "Asociar" deshabilitado, error con la selección conservada, cancelar, y la asociación con `POST` para los músicos y `GET` + `PUT` para las bandas |

Además, las tres historias sumaron pruebas en clases compartidas (`AlbumViewModelTest`, `ArtistDetailViewModelTest`, `RepositoriosDispatcherTest` y `AppContainerTest`). La accesibilidad y el inglés agregaron `ContrasteDePaletaTest` (7) y `ParidadDeTraduccionesTest` (3).

### Prueba de cada criterio de aceptación

Cada historia tiene en `docs/pruebas/` una matriz con la prueba unitaria, de interfaz y E2E de cada criterio de aceptación (OBJ01):

| Sprint | Historia | Matriz |
|---|---|---|
| 1 | HU00 · Ingreso | [`sprint-1/HU00/README.md`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-1/HU00/README.md) |
| 1 | HU01 · Catálogo de álbumes | [`sprint-1/HU01/README.md`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-1/HU01/README.md) |
| 1 | HU02 · Detalle de álbum | [`sprint-1/HU02/README.md`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-1/HU02/README.md) |
| 1 | HU03 · Listado de artistas | [`sprint-1/HU03/README.md`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-1/HU03/README.md) |
| 2 | HU04 · Detalle de artista | [`sprint-2/HU04/resultados.md`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-2/HU04/resultados.md) |
| 2 | HU07 · Crear álbum | [`sprint-2/HU07/README.md`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-2/HU07/README.md) |
| 2 | HU10 · Artistas favoritos | [`sprint-2/HU10/README.md`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-2/HU10/README.md) |
| 3 | HU08 · Agregar canción | [`sprint-3/HU08/resultados.md`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-3/HU08/resultados.md) |
| 3 | HU09 · Comentar álbum | [`sprint-3/HU09/resultados.md`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-3/HU09/resultados.md) (el criterio del Visitante no tiene prueba automatizada) |
| 3 | HU15 · Álbum a un artista | [`sprint-3/HU15/resultados.md`](https://github.com/dnunezd/IngSoftAppMobile/blob/develop/docs/pruebas/sprint-3/HU15/resultados.md) |

**Nota:** las pruebas instrumentadas y E2E no corren en la CI porque necesitan un dispositivo. Sus resultados están en la [estrategia de pruebas](Sprint-3-Estrategia-Pruebas) y en [`docs/pruebas/sprint-3/`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/docs/pruebas/sprint-3) del repositorio.
