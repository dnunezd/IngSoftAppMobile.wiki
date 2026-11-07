## Información Sprint 2

| Campo | Detalle |
|---|---|
| Fechas | 2026-11-02 a 2026-11-15 (milestone [Sprint 2](https://github.com/dnunezd/IngSoftAppMobile/milestones)) |
| Objetivo | Completar la consulta del detalle de un artista y habilitar las primeras acciones del coleccionista: marcar artistas favoritos y crear álbumes. |
| Puntos de historia | 13 |
| Tablero | [GitHub Projects](https://github.com/users/dnunezd/projects/1/views/1) |

## Retrospectiva Sprint 1

Haciendo [click aquí](https://github.com/dnunezd/IngSoftAppMobile/wiki/Sprint-1#retrospectiva-sprint-1), podrán consultar la retrospectiva del Sprint 1, en la que recopilamos los principales puntos conversados durante la reunión, las situaciones que identificamos como equipo y las oportunidades de mejora que propusimos para seguir fortaleciendo nuestra forma de trabajo en los próximos sprints.

## Burndown Cart Sprint 1 

Para consultar el análisis del Burndown Chart del Sprint 1, donde se revisan los resultados obtenidos, las situaciones que afectaron su comportamiento y las oportunidades de mejora identificadas para el siguiente sprint, pueden hacer [click aquí](<img width="aunto" height="auto" alt="image" src="https://github.com/user-attachments/assets/480c8478-07f1-402a-822b-ef60596cc11d" />)

## Historias de usuario del sprint

| Historia | Nombre | Puntos |
|---|---|---|
| [HU04](HU04) | Consultar la información detallada de un artista | 3 |
| [HU10](HU10) | Agregar artistas favoritos | 5 |
| [HU07](HU07) | Crear un álbum | 5 |

## Tareas del sprint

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
| T10-6 | Pruebas de regresión visual y funcional de HU10 | Prueba | Michael Mora | [#34](https://github.com/dnunezd/IngSoftAppMobile/issues/34) |
| T10-7 | Actualizar la wiki y los mockups de HU10 | Documentación | Lorena Nossa | [#35](https://github.com/dnunezd/IngSoftAppMobile/issues/35) |
| T07-2 | Implementar consumo de `POST /albums` | Desarrollo | Jeffrey Díaz | [#36](https://github.com/dnunezd/IngSoftAppMobile/issues/36) |
| T07-3 | Implementar el formulario de crear álbum y su lógica | Desarrollo | Jeffrey Díaz | [#37](https://github.com/dnunezd/IngSoftAppMobile/issues/37) |
| T07-4 | Integrar el acceso al formulario solo para el Coleccionista | Desarrollo | Jeffrey Díaz | [#38](https://github.com/dnunezd/IngSoftAppMobile/issues/38) |
| T07-5 | Pruebas E2E de crear álbum | Prueba | Michael Mora | [#39](https://github.com/dnunezd/IngSoftAppMobile/issues/39) |
| T07-6 | Pruebas de regresión visual y funcional de HU07 | Prueba | Michael Mora | [#40](https://github.com/dnunezd/IngSoftAppMobile/issues/40) |
| T07-7 | Actualizar la wiki y los mockups de HU07 | Documentación | Jeffrey Díaz | [#41](https://github.com/dnunezd/IngSoftAppMobile/issues/41) |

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

## Retrospectiva Sprint 2

| Qué salió bien | Qué se puede mejorar | Acciones para el siguiente sprint |
|---|---|---|
| *Por completar al cierre del sprint* | *Por completar al cierre del sprint* | *Por completar al cierre del sprint* |
