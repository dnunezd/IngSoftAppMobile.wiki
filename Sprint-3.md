## Información Sprint 3

| Campo | Detalle |
|---|---|
| Fechas | **2026-11-16 a 2026-11-28** · semanas 7 y 8 · milestone [Sprint 3](https://github.com/dnunezd/IngSoftAppMobile/milestone/4) |
| Objetivo | Completar las acciones del coleccionista sobre el catálogo: agregar tracks, comentar álbumes y asociar álbumes a un artista, y cerrar la integración y las pruebas finales. |
| Historias y puntos | **11 puntos**<br>• [HU08](HU08) · Asociar tracks con un álbum · 3 puntos<br>• [HU09](HU09) · Comentar un álbum · 3 puntos<br>• [HU15](HU15) · Agregar un álbum a un artista · 5 puntos |
| Avance al cierre del sprint (28/11) | • **11 de 11 puntos integrados en `develop`:** HU09 el 19/11 ([#112](https://github.com/dnunezd/IngSoftAppMobile/pull/112)), HU15 el 20/11 ([#114](https://github.com/dnunezd/IngSoftAppMobile/pull/114)) y HU08 el 24/11, con las mejoras pedidas por los revisores ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115))<br>• **Pruebas E2E de las tres historias:** 13 escenarios, integrados el 25/11 ([#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116))<br>• **Accesibilidad e inglés:** todas las pantallas revisadas y la app en español e inglés ([#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113) y [#120](https://github.com/dnunezd/IngSoftAppMobile/pull/120))<br>• **Calidad:** regresión entre versiones ([#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)), código fuente en inglés ([#122](https://github.com/dnunezd/IngSoftAppMobile/pull/122)) y micro-optimizaciones de Lint ([#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123))<br>• **Prueba de cada criterio de aceptación** documentada por historia ([#124](https://github.com/dnunezd/IngSoftAppMobile/pull/124))<br>• **Pruebas de reconocimiento:** dos corridas en dispositivo físico, el 22/11 y el 27/11 ([resultados](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-3-Estrategia-Pruebas#pruebas-de-reconocimiento-aleatorias-y-de-exploraci%C3%B3n-sistem%C3%A1tica))<br>• **Releases:** [v3.0.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.0.0) el 22/11 ([#118](https://github.com/dnunezd/IngSoftAppMobile/pull/118)) y [v3.1.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.1.0), la versión final, el 28/11 ([#125](https://github.com/dnunezd/IngSoftAppMobile/pull/125))<br>• **Al cierre de la semana 7 (22/11)** iban 8 de 11 puntos: HU08 seguía en revisión |
| Tablero e issues | • **Tablero:** [GitHub Projects](https://github.com/users/dnunezd/projects/1/views/1)<br>• **Tareas T08, T09 y T15:** las 16 cerradas al 28/11 ([milestone Sprint 3](https://github.com/dnunezd/IngSoftAppMobile/milestone/4))<br>• **Hallazgos del perfilamiento del Sprint 2:** [#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108) a [#111](https://github.com/dnunezd/IngSoftAppMobile/issues/111), siguen abiertos (ver [hallazgos que siguen abiertos](Sprint-3-Perfilamiento#6-hallazgos-que-siguen-abiertos)) |
| Versión entregada | **[v3.1.0 – Sprint 3 (Week 8)](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.1.0)** · `versionName` 3.1.0 · `versionCode` 7 · Android 6.0 o superior<br>• **Publicada** el 28/11/2026 desde `main` ([#125](https://github.com/dnunezd/IngSoftAppMobile/pull/125)), con el APK adjunto. Es la versión final del proyecto.<br>• **Incluye:** HU08, HU09 y HU15 completas, la app en español e inglés, la accesibilidad en todas las pantallas y las micro-optimizaciones de Lint.<br>• **Versión anterior del sprint:** [v3.0.0 – Sprint 3 (Week 7)](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.0.0), del 22/11 ([#118](https://github.com/dnunezd/IngSoftAppMobile/pull/118)), con HU09 y HU15. |
| APK de la aplicación | 📦 **[Descargar `vinilos-v3.1.0.apk`](https://github.com/dnunezd/IngSoftAppMobile/releases/download/v3.1.0/vinilos-v3.1.0.apk)** (adjunto al release v3.1.0)<br>• **Backend:** BackVynils local (`http://localhost:3000/`), porque el desplegado de los tutores no responde (verificado el 28/11/2026).<br>• **Para usarlo:** levantar BackVynils con Docker ([README, opción B](https://github.com/dnunezd/IngSoftAppMobile#opción-b-backend-local-con-docker)) y ejecutar `adb reverse tcp:3000 tcp:3000` con el teléfono o el emulador conectado. |
| Arquitectura | [Decisiones de diseño y diagramas](Sprint-3-Arquitectura): componentes, paquetes, clases y secuencia |
| Estrategia de pruebas | • [Estrategia de pruebas de los Sprints 1, 2 y 3 (Word)](https://uniandes-my.sharepoint.com/:w:/g/personal/ma_morap1_uniandes_edu_co/IQAiG90_uju1RJnlNqklWpknATpIJX1v4HtSE6_3_biDTrE?e=7iR6ej)<br>• [Resumen del Sprint 3](Sprint-3-Estrategia-Pruebas): objetivos, técnicas por nivel, trazabilidad por HU, E2E, regresión, [pruebas de reconocimiento](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-3-Estrategia-Pruebas#pruebas-de-reconocimiento-aleatorias-y-de-exploraci%C3%B3n-sistem%C3%A1tica), accesibilidad y [análisis de desempeño](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-3-Estrategia-Pruebas#an%C3%A1lisis-de-desempe%C3%B1o) |
| Pruebas automatizadas del sprint | • **E2E:** un PDF de evidencia por escenario, en [`docs/pruebas/sprint-3/`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop/docs/pruebas/sprint-3) ([#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)). **HU08:** `FN08-ESC01` a `ESC07` · **HU09:** `FN09-ESC01` a `ESC03` · **HU15:** `FN15-ESC01` a `ESC03`<br>• **Pruebas unitarias:** 540 en 43 clases, en verde en la CI de la v3.1.0 ([evidencias por PR y evolución por versión](Sprint-3-Evidencias-Pruebas-Unitarias))<br>• **Prueba de cada criterio de aceptación:** unitaria, de interfaz y E2E, por historia en `docs/pruebas/sprint-N/HUxx/` ([#124](https://github.com/dnunezd/IngSoftAppMobile/pull/124)) |
| Pruebas de reconocimiento | • **Exploración sistemática:** DroidBot · **Aleatorias:** Monkey de Android<br>• [Plan, herramientas evaluadas y resultados](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-3-Estrategia-Pruebas#pruebas-de-reconocimiento-aleatorias-y-de-exploraci%C3%B3n-sistem%C3%A1tica): 9 de 9 HU con DroidBot y 27.392 eventos con Monkey el 27/11, sin crashes ni ANR<br>• 📂 **[Evidencias (OneDrive)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgBfLLiZWErdR5fnQxU0xjs3AQ3vRuiBB17hDohT9Cwek1I?e=9nZv0I)** (se sugiere descargar la carpeta para ver los reportes HTML) |
| Accesibilidad | [Adopción de accesibilidad](Sprint-3-Accesibilidad): Accessibility Scanner, fuente ampliada y TalkBack en todas las pantallas ([#113](https://github.com/dnunezd/IngSoftAppMobile/pull/113) y [#120](https://github.com/dnunezd/IngSoftAppMobile/pull/120)) |
| Regresión | [Regresión entre versiones](Sprint-3-Regresion): v1.1.0 → v2.2.0 → develop (`827d420`) con las E2E de cada versión y un recorrido por adb ([#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)) |
| Perfilamiento | [Análisis general del perfilamiento](Sprint-3-Perfilamiento): nueve HU, incluidas HU08, HU09 y HU15, en cuatro dispositivos, antes y después de las micro-optimizaciones del PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123) |
| Calidad: Lint e Inspect Code | [Revisión de calidad con Lint e Inspect Code](Sprint-3-Lint-Inspect-Code): Inspect Code, Lint con todos los checks y microoptimizaciones ([#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123)) |
| Retrospectivas | • **Sprint 2:** [Retrospectiva](Sprint-2#retrospectiva-del-sprint-2), [Burndown Chart](Sprint-2#burndownchart-sprint-2) y [reflexión sobre la estimación](#reflexión-sobre-la-estimación-del-sprint-2) con la [gráfica de velocidad](#gráfica-de-velocidad)<br>• **Sprint 3:** [Burndown Chart](#análisis-del-burndown-chart--sprint-3) y [retrospectiva final del proyecto (4 Ls)](#retrospectiva-sprint-3--final-del-proyecto-modelo-4-ls) |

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

### Gráfica de velocidad

La velocidad es la cantidad de puntos de historia entregados en cada sprint: historias integradas en `develop` con sus pruebas E2E. La **velocidad del Sprint 2 es de 13 puntos**; la del Sprint 3, al cierre del 28/11, de 11.

```mermaid
xychart-beta
    title "Velocidad por sprint (puntos de historia entregados)"
    x-axis ["Sprint 1", "Sprint 2", "Sprint 3"]
    y-axis "Puntos de historia" 0 --> 18
    bar [16, 13, 11]
```

| Sprint | Historias | Puntos planeados | Puntos entregados (velocidad) |
|---|---|:---:|:---:|
| Sprint 1 | HU00, HU01, HU02, HU03 | 16 | **16** |
| Sprint 2 | HU04, HU07, HU10 | 13 | **13** |
| Sprint 3 | HU08, HU09, HU15 | 11 | **11** |

Cada sprint entregó todo lo planeado. La velocidad baja porque así se planeó: después de cada sprint se comprometieron menos puntos para dejar margen al trabajo transversal sin estimar (caché con Room, accesibilidad, pruebas de reconocimiento, perfilamiento y releases), no porque el equipo entregara menos de lo comprometido.

### Qué ajustamos para el Sprint 3

| Aprendizaje | Ajuste |
|---|---|
| Con 13 puntos el sprint se completó, pero con mucho trabajo transversal sin estimar. | El Sprint 3 se planeó con **11 puntos** (HU08, HU09 y HU15). El margen cubre el trabajo transversal ya conocido: accesibilidad, pruebas de reconocimiento, perfilamiento de las historias nuevas y el release final. |
| La documentación de la wiki se cerraba al final. | La wiki de cada historia se actualiza junto con su código: T09-6 se cerró el 20/11, un día después de integrar HU09. |
| Los PR esperaban revisión (retrospectiva del Sprint 2). | Los PR de HU09, accesibilidad y HU15 se revisaron e integraron en un día o menos. |
| Los hallazgos del perfilamiento no tenían seguimiento. | Se registraron como issues ([#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108) a [#111](https://github.com/dnunezd/IngSoftAppMobile/issues/111)). |

## Historias de usuario del sprint

| Historia | Nombre | Puntos | Estado al cierre (28/11) |
|---|---|:---:|---|
| [HU08](HU08) | Asociar tracks con un álbum | 3 | ✅ Integrada en `develop` el 24/11 ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)), con las mejoras pedidas por los revisores |
| [HU09](HU09) | Comentar un álbum | 3 | ✅ Integrada en `develop` el 19/11 ([#112](https://github.com/dnunezd/IngSoftAppMobile/pull/112)) |
| [HU15](HU15) | Agregar un álbum a un artista | 5 | ✅ Integrada en `develop` el 20/11 ([#114](https://github.com/dnunezd/IngSoftAppMobile/pull/114)) |
| **Total** | | **11** | **11 de 11 puntos**, con sus E2E ([#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)), en el release [v3.1.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v3.1.0) |

## Tareas del sprint

| Id | Tarea | Tipo | Responsable | Issue | Estado al cierre (28/11) |
|---|---|---|---|---|---|
| T08-2 | Implementar consumo de `POST /albums/{albumId}/tracks` | Desarrollo | Lorena Nossa | [#42](https://github.com/dnunezd/IngSoftAppMobile/issues/42) | ✅ Cerrada el 25/11 ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)) |
| T08-3 | Implementar el formulario de agregar canción y su lógica | Desarrollo | Lorena Nossa | [#43](https://github.com/dnunezd/IngSoftAppMobile/issues/43) | ✅ Cerrada el 25/11 ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)) |
| T08-4 | Integrar el acceso desde el detalle del álbum | Desarrollo | Lorena Nossa | [#44](https://github.com/dnunezd/IngSoftAppMobile/issues/44) | ✅ Cerrada el 25/11 ([#115](https://github.com/dnunezd/IngSoftAppMobile/pull/115)) |
| T08-5 | Pruebas E2E de agregar canción | Prueba | Daniel Nuñez | [#45](https://github.com/dnunezd/IngSoftAppMobile/issues/45) | ✅ Cerrada el 25/11 ([#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)) |
| T08-6 | Pruebas de regresión visual y funcional de HU08 | Prueba | Daniel Nuñez | [#46](https://github.com/dnunezd/IngSoftAppMobile/issues/46) | ✅ Cerrada el 25/11 ([#121](https://github.com/dnunezd/IngSoftAppMobile/pull/121)) |
| T08-7 | Actualizar la wiki y los mockups de HU08 | Documentación | Lorena Nossa | [#47](https://github.com/dnunezd/IngSoftAppMobile/issues/47) | ✅ Cerrada el 27/11 |
| T09-2 | Implementar consumo de `POST /albums/{id}/comments` | Desarrollo | Michael Mora | [#48](https://github.com/dnunezd/IngSoftAppMobile/issues/48) | ✅ Cerrada el 20/11 |
| T09-3 | Implementar la pantalla de comentar un álbum y su lógica | Desarrollo | Michael Mora | [#49](https://github.com/dnunezd/IngSoftAppMobile/issues/49) | ✅ Cerrada el 20/11 |
| T09-4 | Integrar el acceso y la elección del álbum | Desarrollo | Michael Mora | [#50](https://github.com/dnunezd/IngSoftAppMobile/issues/50) | ✅ Cerrada el 20/11 |
| T09-5 | Pruebas E2E de comentar un álbum | Prueba | Daniel Nuñez | [#51](https://github.com/dnunezd/IngSoftAppMobile/issues/51) | ✅ Cerrada el 25/11 ([#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)) |
| T09-6 | Actualizar la wiki y los mockups de HU09 | Documentación | Michael Mora | [#52](https://github.com/dnunezd/IngSoftAppMobile/issues/52) | ✅ Cerrada el 20/11 |
| T15-2 | Implementar consumo de álbumes y asociación a artista | Desarrollo | Jeffrey Díaz | [#53](https://github.com/dnunezd/IngSoftAppMobile/issues/53) | ✅ Cerrada el 21/11 |
| T15-3 | Implementar la ventana de selección y su lógica | Desarrollo | Jeffrey Díaz | [#54](https://github.com/dnunezd/IngSoftAppMobile/issues/54) | ✅ Cerrada el 21/11 |
| T15-4 | Integrar el acceso y la actualización de la lista de álbumes | Desarrollo | Jeffrey Díaz | [#55](https://github.com/dnunezd/IngSoftAppMobile/issues/55) | ✅ Cerrada el 21/11 |
| T15-5 | Pruebas E2E de asociar un álbum a un artista | Prueba | Daniel Nuñez | [#56](https://github.com/dnunezd/IngSoftAppMobile/issues/56) | ✅ Cerrada el 25/11 ([#116](https://github.com/dnunezd/IngSoftAppMobile/pull/116)) |
| T15-6 | Actualizar la wiki y los mockups de HU15 | Documentación | Jeffrey Díaz | [#57](https://github.com/dnunezd/IngSoftAppMobile/issues/57) | ✅ Cerrada el 27/11 |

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

## Análisis del Burndown Chart – Sprint 3

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/bdf28e17-4fc4-40cf-b632-04c35d62287f" />

Al revisar el Burndown Chart, se evidencia una mejora en la actualización del tablero con respecto a los sprints anteriores, ya que los cierres de actividades se reflejaron de forma más organizada y permiten identificar diferentes momentos de avance durante el sprint.

El comportamiento del gráfico también coincide con la forma en que se organizó el trabajo del equipo, que se desarrolló en tres etapas principales:

- **Finalización de las historias de usuario:** inicialmente, el objetivo fue terminar las HU pendientes, lo que se refleja en los primeros cierres de actividades entre el 20 y el 21 de noviembre.
- **Pruebas E2E y de reconocimiento:** una vez finalizadas las historias de usuario, el equipo se concentró en realizar estas pruebas. Durante este periodo se observa una pausa en el cierre de actividades del tablero.
- **Actualización de la Wiki y documentación:** finalmente, se trabajó en completar la documentación y actualizar la Wiki, lo que se refleja en los últimos cierres registrados entre el 25 y el 28 de noviembre.

Aunque todavía se observan algunos periodos sin actualización, el tablero refleja mejor la organización del trabajo y permite identificar los avances correspondientes a cada etapa.

### Oportunidades de mejora para el siguiente sprint

A partir de esta experiencia, proponemos:

1. Continuar actualizando el tablero conforme se avance en cada actividad.
2. Mantener una mejor organización de las tareas para que los avances de cada etapa queden reflejados oportunamente.
3. Procurar que las pruebas y la documentación también tengan un seguimiento visible dentro del tablero.

### Conclusión

En general, consideramos que hubo una mejora en el seguimiento y actualización del tablero durante el Sprint 3. Además, se logró completar las 16 actividades registradas, sin dejar tareas abiertas al finalizar el sprint. Esto permitió tener una mejor visibilidad del trabajo realizado y de las diferentes etapas que hicieron parte de la entrega.


## Retrospectiva Sprint 3 + Final del Proyecto (Modelo 4 Ls)

**Metodología:** Las 4 Ls (*Liked, Learned, Lacked, Longed for*)

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/5ad4f15d-6237-4a2c-9040-490aa86169d7" />

| Categoría (4 Ls) | Diagnóstico y Experiencia Global del Proyecto | Compromisos y Lecciones de Futuro |
| :--- | :--- | :--- |
| **Liked** *(Lo que nos gustó)* | • **Open Spec y Arquitectura:** Definir la estructura desde el inicio dio claridad a todo el equipo.<br>• **Metodología TDD:** Desarrollo guiado por pruebas aportó gran calidad al código.<br>• **Clima laboral:** Respeto, autonomía y disposición constante para guiar y pedir ayuda.<br>• **Flexibilidad de acuerdos:** Madurez para cumplir acuerdos y alzar la mano cuando requirieron ajustes.<br>• **Evolución del Tablero:** Mejora continua en el seguimiento y uso del tablero Kanban. | Consolidar la definición temprana de arquitectura, TDD y la cultura de respeto en todos los proyectos futuros. |
| **Learned** *(Lo que aprendimos)* | • **Creación de App End-to-End:** Experiencia real de analizar, diseñar e implementar una aplicación desde cero.<br>• **Calidad sobre "funcionar":** Las pruebas automatizadas y la arquitectura son fundamentales.<br>• **Conciencia de Recursos:** Optimizar el desarrollo considerando los recursos reales de la plataforma.<br>• **Fidelidad a Mockups:** Implementar respetando rigurosamente los diseños e indicaciones iniciales. | Aplicar la optimización de recursos y el enfoque en calidad automatizada desde la fase inicial de cada proyecto. |
| **Lacked** *(Lo que nos faltó)* | • **Alineación de Nomenclatura:** Presencia de "spanglish" en variables, código y documentación.<br>• **Control dedicado de PRs:** Falta de un tablero o visualizador para tiempos y revisión de PRs (dependencia de Slack).<br>• **Evolución Tareas vs PRs:** Dificultad para visibilizar el avance diario cuando el trabajo gira en torno a PRs. | Definir convenciones estrictas de idioma e implementar tableros/flujos automáticos para el seguimiento de PRs. |
| **Longed for** *(Lo que anhelamos)* | • **Código 100% en Inglés:** Escribir código, comentarios y nomenclaturas totalmente en inglés desde el primer día.<br>• **SLA y Control de PRs:** Tableros y límites de tiempo definidos para revisión y aprobación de Pull Requests.<br>• **Replicar Aprendizajes:** Llevar la madurez en TDD, CI/CD, Open Spec y colaboración a futuros desarrollos. | Adoptar el inglés como estándar de código y automatizar el control de PRs en proyectos futuros. |