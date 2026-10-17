## Información Sprint 1

| Campo | Detalle |
|---|---|
| Fechas | 2026-10-19 a 2026-11-01 (milestone [Sprint 1](https://github.com/dnunezd/IngSoftAppMobile/milestones)) |
| Objetivo | Entregar el ingreso a la plataforma y la consulta del catálogo de álbumes y del listado de artistas, con el detalle de cada álbum, de modo que visitantes y coleccionistas puedan explorar la información de Vinilos. |
| Puntos de historia | 16 |
| Tablero | [GitHub Projects](https://github.com/users/dnunezd/projects/1/views/1) |

## Historias de usuario del sprint

| Historia | Nombre | Puntos |
|---|---|---|
| [HU00](HU00) | Ingreso a la plataforma | 3 |
| [HU01](HU01) | Consultar catálogo de álbumes | 5 |
| [HU02](HU02) | Consultar la información detallada de un álbum | 5 |
| [HU03](HU03) | Consultar el listado de artistas | 3 |

## Tareas del sprint

| Id | Tarea | Tipo | Responsable | Issue |
|---|---|---|---|---|
| T00-2 | Implementar la consulta de coleccionistas | Desarrollo | Daniel Nuñez | [#59](https://github.com/dnunezd/IngSoftAppMobile/issues/59) |
| T00-3 | Implementar la pantalla de ingreso y el selector de coleccionista | Desarrollo | Daniel Nuñez | [#60](https://github.com/dnunezd/IngSoftAppMobile/issues/60) |
| T00-4 | Implementar la sesión según el rol | Desarrollo | Daniel Nuñez | [#61](https://github.com/dnunezd/IngSoftAppMobile/issues/61) |
| T00-5 | Pruebas E2E del ingreso a la plataforma | Prueba | Daniel Nuñez | [#62](https://github.com/dnunezd/IngSoftAppMobile/issues/62) |
| T00-6 | Actualizar la wiki y los mockups de HU00 | Documentación | Daniel Nuñez | [#63](https://github.com/dnunezd/IngSoftAppMobile/issues/63) |
| T01-2 | Implementar consumo de `GET /albums` | Desarrollo | Jeffrey Díaz | [#10](https://github.com/dnunezd/IngSoftAppMobile/issues/10) |
| T01-3 | Implementar la pantalla del catálogo y su lógica | Desarrollo | Jeffrey Díaz | [#11](https://github.com/dnunezd/IngSoftAppMobile/issues/11) |
| T01-4 | Integrar el acceso desde la pantalla de ingreso | Desarrollo | Jeffrey Díaz | [#12](https://github.com/dnunezd/IngSoftAppMobile/issues/12) |
| T01-5 | Pruebas E2E del catálogo | Prueba | Jeffrey Díaz | [#13](https://github.com/dnunezd/IngSoftAppMobile/issues/13) |
| T01-6 | Actualizar la wiki y los mockups de HU01 | Documentación | Jeffrey Díaz | [#14](https://github.com/dnunezd/IngSoftAppMobile/issues/14) |
| T02-2 | Implementar consumo de `GET /albums/{id}` | Desarrollo | Lorena Nossa | [#15](https://github.com/dnunezd/IngSoftAppMobile/issues/15) |
| T02-3 | Implementar la pantalla del detalle del álbum y su lógica | Desarrollo | Lorena Nossa | [#16](https://github.com/dnunezd/IngSoftAppMobile/issues/16) |
| T02-4 | Integrar la navegación entre catálogo y detalle | Desarrollo | Lorena Nossa | [#17](https://github.com/dnunezd/IngSoftAppMobile/issues/17) |
| T02-5 | Pruebas E2E del detalle del álbum | Prueba | Lorena Nossa | [#18](https://github.com/dnunezd/IngSoftAppMobile/issues/18) |
| T02-6 | Actualizar la wiki y los mockups de HU02 | Documentación | Lorena Nossa | [#19](https://github.com/dnunezd/IngSoftAppMobile/issues/19) |
| T03-2 | Implementar consumo de `GET /musicians` y `GET /bands` | Desarrollo | Michael Mora | [#20](https://github.com/dnunezd/IngSoftAppMobile/issues/20) |
| T03-3 | Implementar la pantalla del listado de artistas y su lógica | Desarrollo | Michael Mora | [#21](https://github.com/dnunezd/IngSoftAppMobile/issues/21) |
| T03-4 | Integrar el acceso y la navegación al detalle del artista | Desarrollo | Michael Mora | [#22](https://github.com/dnunezd/IngSoftAppMobile/issues/22) |
| T03-5 | Pruebas E2E del listado de artistas | Prueba | Michael Mora | [#23](https://github.com/dnunezd/IngSoftAppMobile/issues/23) |
| T03-6 | Actualizar la wiki y los mockups de HU03 | Documentación | Michael Mora | [#24](https://github.com/dnunezd/IngSoftAppMobile/issues/24) |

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

## Retrospectiva

| Qué salió bien | Qué se puede mejorar | Acciones para el siguiente sprint |
|---|---|---|
| *Por completar al cierre del sprint* | *Por completar al cierre del sprint* | *Por completar al cierre del sprint* |
