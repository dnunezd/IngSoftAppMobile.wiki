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



