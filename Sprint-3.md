## Información Sprint 3

| Campo | Detalle |
|---|---|
| Fechas | **2026-11-16 a 2026-11-28** · semanas 7 y 8 · milestone [Sprint 3](https://github.com/dnunezd/IngSoftAppMobile/milestone/4) |
| Objetivo | Completar las acciones del coleccionista sobre el catálogo: agregar tracks, comentar álbumes y asociar álbumes a un artista, y cerrar la integración y las pruebas finales. |
| Historias y puntos | **11 puntos**<br>• [HU08](HU08) · Asociar tracks con un álbum · 3 puntos<br>• [HU09](HU09) · Comentar un álbum · 3 puntos<br>• [HU15](HU15) · Agregar un álbum a un artista · 5 puntos |
| Avance al cierre de la semana 7 (22/11) | • **8 de 11 puntos integrados en `develop`:** HU09 ([#112](https://github.com/dnunezd/IngSoftAppMobile/pull/112)) y HU15 ([#114](https://github.com/dnunezd/IngSoftAppMobile/pull/114))<br>• **HU08 en revisión:** [#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115), con mejoras pedidas por los revisores<br>• **Pruebas E2E de HU08, HU09 y HU15 en revisión:** [#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)<br>• **Accesibilidad:** hallazgos del Accessibility Scanner corregidos ([#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113))<br>• **Pruebas de reconocimiento:** ejecutadas en dispositivo físico ([resultados](#pruebas-de-reconocimiento-aleatorias-y-de-exploración-sistemática))<br>• **Release [v3.0.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.0.0)** publicado con su APK ([#118](https://github.com/dnunezd/IngSoftAppMobile/pull/118)) |
| Tablero e issues | • **Tablero:** [GitHub Projects](https://github.com/users/dnunezd/projects/1/views/1)<br>• **Tareas T08, T09 y T15:** [milestone Sprint 3](https://github.com/dnunezd/IngSoftAppMobile/milestone/4) (9 cerrados y 13 abiertos al 22/11)<br>• **Hallazgos del perfilamiento del Sprint 2:** [#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108) a [#111](https://github.com/dnunezd/IngSoftAppMobile/issues/111) |
| Versión entregada | **[v3.0.0 – Sprint 3 (Week 7)](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.0.0)** · `versionName` 3.0.0 · `versionCode` 6 · Android 6.0 o superior<br>• **Publicada** el 22/11/2026 desde `main` ([#118](https://github.com/dnunezd/IngSoftAppMobile/pull/118)), con el APK adjunto.<br>• **Incluye:** HU09 y HU15 completas y las correcciones de accesibilidad. HU08 queda para la versión final.<br>• **Versión final del sprint:** v3.1.0, al cierre (28/11), con HU08, sus mejoras y las pruebas finales. |
| APK de la aplicación | 📦 **[Descargar `vinilos-v3.0.0.apk`](https://github.com/dnunezd/IngSoftAppMobile/releases/download/v3.0.0/vinilos-v3.0.0.apk)** (adjunto al release v3.0.0)<br>• **Backend:** BackVynils local (`http://localhost:3000/`), porque el desplegado de los tutores no responde (verificado el 22/11/2026).<br>• **Para usarlo:** levantar BackVynils con Docker ([README, opción B](https://github.com/dnunezd/IngSoftAppMobile#opción-b-backend-local-con-docker)) y ejecutar `adb reverse tcp:3000 tcp:3000` con el teléfono o el emulador conectado. |
| Arquitectura | [Decisiones de diseño y diagramas](#arquitectura): componentes, paquetes, clases y secuencia |
| Estrategia de pruebas | • [Estrategia de pruebas de los Sprints 1, 2 y 3 (Word)](https://uniandes-my.sharepoint.com/:w:/g/personal/ma_morap1_uniandes_edu_co/IQAiG90_uju1RJnlNqklWpknATpIJX1v4HtSE6_3_biDTrE?e=7iR6ej)<br>• [Resumen del Sprint 3 en esta página](#estrategia-de-pruebas-del-sprint-3): objetivos, técnicas por nivel, trazabilidad por HU, E2E, regresión, [pruebas de reconocimiento](#pruebas-de-reconocimiento-aleatorias-y-de-exploración-sistemática), accesibilidad y [análisis de desempeño](#análisis-de-desempeño) |
| Pruebas E2E del sprint | Un PDF de evidencia por escenario, en [#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116).<br>• **HU08:** `FN08-ESC01` a `ESC07` · **HU09:** `FN09-ESC01` a `ESC03` · **HU15:** `FN15-ESC01` a `ESC03`<br>• **Pruebas unitarias:** [resultado de la CI en cada PR](#evidencias-de-pruebas-unitarias-en-github-actions-por-pr) |
| Pruebas de reconocimiento | • **Exploración sistemática:** DroidBot · **Aleatorias:** Monkey de Android<br>• [Plan, herramientas evaluadas y resultados](#pruebas-de-reconocimiento-aleatorias-y-de-exploración-sistemática): 9 de 9 HU con DroidBot y 27.392 eventos con Monkey el 27/11, sin crashes ni ANR<br>• 📂 **[Evidencias (OneDrive)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgBfLLiZWErdR5fnQxU0xjs3AQ3vRuiBB17hDohT9Cwek1I?e=Mrv8AC)** (se sugiere descargar la carpeta para ver los reportes HTML) |
| Accesibilidad | [Adopción de accesibilidad](Sprint-3-Accesibilidad): Accessibility Scanner, fuente ampliada y TalkBack en todas las pantallas ([#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113) y [#120](https://github.com/dnunezd/IngSoftAppMobile/pull/120)) |
| Regresión | [Regresión entre versiones](Sprint-3-Regresion): v1.1.0 → v2.2.0 → develop (`827d420`) con las E2E de cada versión y un recorrido por adb ([#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)) |
| Perfilamiento | [Análisis general del perfilamiento](Sprint-3-Perfilamiento): nueve HU, incluidas HU08, HU09 y HU15, en cuatro dispositivos, antes y después de las micro-optimizaciones del PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123)<br>• 📂 **[Resultados completos (SharePoint)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgBoAwyi_KDtTJ68WiY9OguZAW42ZlTztJte3KD0j-7LW4w)** |
| Calidad: Lint e Inspect Code | [Revisión de calidad con Lint e Inspect Code](#revisión-de-calidad-con-lint-e-inspect-code): Inspect Code, Lint con todos los checks y microoptimizaciones ([#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123)) |
| Retrospectivas | • **Sprint 2:** [Retrospectiva](Sprint-2#retrospectiva-del-sprint-2), [Burndown Chart](Sprint-2#burndownchart-sprint-2) y [reflexión sobre la estimación](#reflexión-sobre-la-estimación-del-sprint-2)<br>• **Sprint 3:** [Retrospectiva final del proyecto (4 Ls)](#retrospectiva-final-del-proyecto-modelo-4-ls) |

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


### Revisión de accesibilidad

La revisión con el Accessibility Scanner, la fuente ampliada al 200 % y TalkBack cubre todas las pantallas de la app y está en **[Adopción de accesibilidad](Sprint-3-Accesibilidad)**:

- **Primera revisión:** las ocho pantallas de los Sprints 1 y 2 (PR [#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113)).
- **Segunda revisión (24/11):** toda la app, con HU08, HU09 y HU15 (PR [#120](https://github.com/dnunezd/IngSoftAppMobile/pull/120)). Quedan dos avisos en la ventana de HU15: el fondo oscurecido de la hoja de Material y las portadas con texto impreso del backend.

### Análisis de desempeño

El análisis de desempeño mide cuánta memoria, CPU, red e hilos usa la app en el flujo de cada historia, y comprueba que las micro-optimizaciones mejoran lo que deben sin empeorar nada. Tiene dos partes: un análisis estático para encontrar las micro-optimizaciones y un perfilamiento antes y después de aplicarlas.

#### Plan

| Aspecto | Detalle |
|---|---|
| Objetivo | OBJ09: sin ANR, sin ninguna HU que empeore, y con el efecto de cada micro-optimización medido |
| Nivel y tipo | Sistema, caja negra, no funcional (desempeño); el análisis estático es de caja blanca |
| Análisis estático | Lint con todos los checks e Inspect Code de Android Studio ([revisión de calidad](#revisión-de-calidad-con-lint-e-inspect-code)). Las micro-optimizaciones que salen de ahí se aplican en un solo PR ([#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123)), para poder atribuirles cada diferencia |
| Herramientas de perfilamiento | Android Studio Profiler: **View Live Telemetry** (CPU, memoria por capa e hilos), **Network Inspector** (peticiones, códigos de respuesta y tamaños) y **Java/Kotlin Allocations** (objetos y bytes asignados, con la pila de cada asignación) |
| App | Variante `perf` (`com.example.vinilos.perf`) depurable (`assemblePerf -PperfDepurable`), necesaria para las asignaciones de memoria |
| Versiones comparadas | **baseline:** develop antes de las micro-optimizaciones (`d7c6034`) · **latest:** develop con ellas (`278dedc`) |
| Dispositivos | Tres físicos: Samsung Galaxy S25 Ultra (Android 17), Motorola Edge 30 (Android 14) y Samsung Galaxy A35 5G (Android 16). El emulador Pixel 8 (API 34) se usa como referencia adicional |
| Backend | BackVynils local en Docker, con `adb reverse tcp:3000` |
| Recorridos | Un recorrido fijo por cada una de las 9 HU, con una espera de 3 a 5 s después de cada acción ([recorrido de cada historia](#recorrido-de-cada-historia-de-usuario)) |
| Preparación | Antes de cada grabación, la app se reinicia sin datos (`pm clear`) y se deshace en el backend lo que crean HU07, HU08, HU09, HU10 y HU15 |
| Indicadores | Objetos y KB asignados por la app y en total, asignaciones por librería (Compose, Coil, OkHttp, Gson y Retrofit, Room), memoria al abrir y máxima, tiempo de CPU, CPU promedio y pico, hilos, y KB recibidos de la API |
| Criterio de comparación | Un cambio cuenta como mejora o costo real solo si va en la misma dirección en los tres dispositivos comparables, es de al menos 3 % y lo explica un cambio de latest. Si no, se considera variación entre grabaciones |
| Hallazgos | Cada hallazgo que no se corrige en el sprint queda como issue ([#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108) a [#111](https://github.com/dnunezd/IngSoftAppMobile/issues/111)) |
| Cuándo y quién | Semana 8, todos los integrantes, cada uno con su dispositivo |

#### Recorrido de cada historia de usuario

Cada historia se perfila con el mismo recorrido en las dos versiones (baseline y latest) y en todos los dispositivos. Cada paso es una acción seguida de una espera de 3 a 5 s.

| Historia | Recorrido |
|---|---|
| HU01 · Catálogo de álbumes | Entrar como Visitante, **Ver álbumes**, bajar hasta la mitad y hasta el final, y volver al inicio |
| HU02 · Detalle de álbum | Abrir **Buscando América**, bajar hasta el final, volver al catálogo y **abrirlo otra vez** |
| HU03 · Listado de artistas | **Ver artistas**, buscar `Juan` y luego `Rock`, borrar la búsqueda y bajar por la lista |
| HU04 · Detalle de artista | Abrir **Rubén Blades**, bajar a su discografía, abrir **Buscando América** y volver dos veces |
| HU07 · Crear álbum | Entrar como Coleccionista (Manolo Bellon), **Crear álbum**, llenar el formulario (con la URL de la portada) y guardar |
| HU08 · Agregar canción | Entrar como Coleccionista, abrir **Poeta del pueblo**, **Agregar canción**, escribir nombre y duración y **Guardar** |
| HU09 · Comentar álbum | Entrar como Coleccionista, abrir **A Day at the Races**, **Comentar álbum**, cuatro estrellas, escribir la opinión, **Publicar comentario** y **Aceptar** |
| HU10 · Artistas favoritos | Entrar como Coleccionista, abrir **Queen**, **Agregar Favorito**, volver y **abrirlo otra vez** |
| HU15 · Álbum a un artista | Entrar como Coleccionista, abrir **Rubén Blades**, **Agregar álbum**, buscar `Night`, elegir **A Night at the Opera** y **Asociar** |

HU00 (ingreso) no tiene un recorrido propio: todos los recorridos pasan por el ingreso, la pantalla de inicio y, los del Coleccionista, por el selector de coleccionistas. Los resultados de cada historia en cada dispositivo están en el [análisis del perfilamiento](Sprint-3-Perfilamiento).

#### Resultados

El análisis completo, con las cifras por HU y por dispositivo, está en **[Análisis general del perfilamiento](Sprint-3-Perfilamiento)**. En resumen:

- **Las micro-optimizaciones del PR #123 hacen lo que se esperaba:** el método puente `access$filtrar` desaparece de las pilas, y las ilustraciones del inicio pesan 232 KB menos.
- **No hay regresiones:** ningún indicador empeora en los tres dispositivos.
- **No hay riesgo de ANR:** en los teléfonos, la app usa en promedio entre el 0,7 % y el 4,1 % de la CPU.
- **HU15 es la HU con más memoria del sprint**, por las portadas de la ventana para asociar un álbum.
- **Siguen abiertos** los hallazgos de mayor peso: la vista previa de la portada en HU07 ([#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108)), las consultas que se lanzan dos veces ([#109](https://github.com/dnunezd/IngSoftAppMobile/issues/109)) y el tamaño de las portadas ([#110](https://github.com/dnunezd/IngSoftAppMobile/issues/110)).



## Retrospectiva Final del Proyecto (Modelo 4 Ls)

**Metodología:** Las 4 Ls (*Liked, Learned, Lacked, Longed for*)

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/5ad4f15d-6237-4a2c-9040-490aa86169d7" />

| Categoría (4 Ls) | Diagnóstico y Experiencia Global del Proyecto | Compromisos y Lecciones de Futuro |
| :--- | :--- | :--- |
| **Liked** *(Lo que nos gustó)* | • **Open Spec y Arquitectura:** Definir la estructura desde el inicio dio claridad a todo el equipo.<br>• **Metodología TDD:** Desarrollo guiado por pruebas aportó gran calidad al código.<br>• **Clima laboral:** Respeto, autonomía y disposición constante para guiar y pedir ayuda.<br>• **Flexibilidad de acuerdos:** Madurez para cumplir acuerdos y alzar la mano cuando requirieron ajustes.<br>• **Evolución del Tablero:** Mejora continua en el seguimiento y uso del tablero Kanban. | Consolidar la definición temprana de arquitectura, TDD y la cultura de respeto en todos los proyectos futuros. |
| **Learned** *(Lo que aprendimos)* | • **Creación de App End-to-End:** Experiencia real de analizar, diseñar e implementar una aplicación desde cero.<br>• **Calidad sobre "funcionar":** Las pruebas automatizadas y la arquitectura son fundamentales.<br>• **Conciencia de Recursos:** Optimizar el desarrollo considerando los recursos reales de la plataforma.<br>• **Fidelidad a Mockups:** Implementar respetando rigurosamente los diseños e indicaciones iniciales. | Aplicar la optimización de recursos y el enfoque en calidad automatizada desde la fase inicial de cada proyecto. |
| **Lacked** *(Lo que nos faltó)* | • **Alineación de Nomenclatura:** Presencia de "spanglish" en variables, código y documentación.<br>• **Control dedicado de PRs:** Falta de un tablero o visualizador para tiempos y revisión de PRs (dependencia de Slack).<br>• **Evolución Tareas vs PRs:** Dificultad para visibilizar el avance diario cuando el trabajo gira en torno a PRs. | Definir convenciones estrictas de idioma e implementar tableros/flujos automáticos para el seguimiento de PRs. |
| **Longed for** *(Lo que anhelamos)* | • **Código 100% en Inglés:** Escribir código, comentarios y nomenclaturas totalmente en inglés desde el primer día.<br>• **SLA y Control de PRs:** Tableros y límites de tiempo definidos para revisión y aprobación de Pull Requests.<br>• **Replicar Aprendizajes:** Llevar la madurez en TDD, CI/CD, Open Spec y colaboración a futuros desarrollos. | Adoptar el inglés como estándar de código y automatizar el control de PRs en proyectos futuros. |