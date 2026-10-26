## Listado de Historias de usuario 

En la siguiente tabla encontrará el listado de historias de usuario seleccionadas para el desarrollo del proyecto, junto con los enlaces a los detalles y actividades correspondientes a cada una.

| Identificador | Nombre | Descripción |
|---------------|--------|-------------|
| [HU00](HU00) | Ingreso a la plataforma | Como usuario de Vinilos quiero elegir si ingreso como visitante o como coleccionista (seleccionando mi perfil) para acceder a las funcionalidades que corresponden a mi rol. Esta HU es necesaria pues habilita el acceso a todas las funcionalidades del visitante y del coleccionista. |
| [HU01](HU01) | Consultar catálogo de álbumes | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. |
| [HU02](HU02) | Consultar la información detallada de un álbum | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. |
| [HU03](HU03) | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. |
| [HU04](HU04) | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. |
| [HU07](HU07) | Crear un álbum | Como coleccionista quiero agregar un álbum al listado. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. |
| [HU08](HU08) | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. |
| [HU09](HU09) | Comentar un álbum | Como coleccionista quiero comentar un álbum para dar a conocer mi opinión. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. |
| [HU10](HU10) | Agregar artistas favoritos | Como coleccionista quiero agregar mis artistas favoritos para que los demás usuarios conozcan mis gustos musicales. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. |
| [HU15](HU15) | Agregar un álbum a un artista | Como coleccionista quiero agregar un álbum a un artista para actualizar su información. Esta HU es necesaria pues hace parte de las funcionalidades más importantes del sistema. |

## Producto Backlog

El backlog reúne las historias de usuario del alcance de este entregable, ordenadas por prioridad. La historia de ingreso (HU00) va primero porque es la puerta de entrada a la aplicación y de ella dependen las demás. Le siguen las historias del visitante (HU01 a HU04) porque permiten consultar la información del catálogo, no dependen de otras funcionalidades y dan valor desde el inicio. Después van las historias del coleccionista (HU10, HU07, HU08, HU09 y HU15), que permiten aportar información al catálogo.

Cada historia tiene una estimación en **puntos de historia** con la escala de Fibonacci (3 y 5), según su complejidad relativa: las de 3 corresponden a una pantalla o formulario sencillo y las de 5 involucran varias pantallas, estados o llamadas a la API. El total estimado es de **40 puntos**.

Al hacer clic en el identificador de cada historia se accede a su descripción detallada, con criterios de aceptación, mockups y actividades de las HUs.

| Prioridad | Identificador | Nombre | Sprint | Puntos |
|-----------|---------------|--------|--------|--------|
| 1 | [HU00](HU00) | Ingreso a la plataforma | Sprint 1 | 3 |
| 2 | [HU01](HU01) | Consultar catálogo de álbumes | Sprint 1 | 5 |
| 3 | [HU02](HU02) | Consultar la información detallada de un álbum | Sprint 1 | 5 |
| 4 | [HU03](HU03) | Consultar el listado de artistas | Sprint 1 | 3 |
| 5 | [HU04](HU04) | Consultar la información detallada de un artista | Sprint 2 | 3 |
| 6 | [HU10](HU10) | Agregar artistas favoritos | Sprint 2 | 5 |
| 7 | [HU07](HU07) | Crear un álbum | Sprint 2 | 5 |
| 8 | [HU08](HU08) | Asociar tracks con un álbum | Sprint 3 | 3 |
| 9 | [HU09](HU09) | Comentar un álbum | Sprint 3 | 3 |
| 10 | [HU15](HU15) | Agregar un álbum a un artista | Sprint 3 | 5 |
| | | **Total** | | **40** |

## Wireframe prototipo

Se desarrolló un único wireframe navegable de media fidelidad en Figma que contiene todas las pantallas a implementar para cada historia de usuario, tanto del visitante como del coleccionista (ingreso, catálogo y detalle de álbumes, listado y detalle de artistas, y las acciones del coleccionista: crear álbum, agregar tracks, comentar, artistas favoritos y asociar un álbum a un artista).

* [Prototipo](https://www.figma.com/proto/CmEthhbfqWLLyhBRU9YLYm/Vinilos-App?timeline=keyframe&node-id=1-3&p=f&t=fXy7Rfa2i1z7ylcy-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A3)

* [Diseño UX](https://www.figma.com/design/CmEthhbfqWLLyhBRU9YLYm/Vinilos-App?node-id=0-1&t=Ro9uo2TgXGdJk5bJ-1)

## Retrospectiva

[Ver mejor aquí](https://uniandes-my.sharepoint.com/:i:/g/personal/i_nossa_uniandes_edu_co/IQAXv1oB0dkcQKfNm1gfVyLHAewQmg8HNfbWgXqcjMMqcFo)
<img width="auto" height="auto" alt="tablero_retrospectiva_espanol" src="https://github.com/user-attachments/assets/8cba1984-959d-4b24-9027-482066ee797c" />

Balance del equipo al cierre del Inception: qué funcionó, qué se debe mejorar y qué acciones se toman a partir del Sprint 1. Las filas están ordenadas por prioridad.

| # | Qué salió bien | Qué se puede mejorar | Acciones para el siguiente sprint |
|---|---|---|---|
| 1 | Los acuerdos de equipo (reuniones, comunicación, uso de IA, Gitflow) se definieron entre todos en la semana 1 y quedaron documentados con grabación. | Los acuerdos son extensos y no todos se aplican aún (por ejemplo, Gitflow sin rama `develop`). | Crear la rama `develop`, proteger `main` y repasar los acuerdos en la reunión de planeación de cada semana. |
| 2 | Se seleccionaron y priorizaron 10 historias de usuario, con estimación en puntos (40 en total) repartidas en tres sprints. | La estimación se hizo por complejidad relativa, sin datos reales de velocidad del equipo. | Reestimar al cierre del Sprint 1 con la velocidad real y ajustar la carga de los Sprint 2 y 3. |
| 3 | Cada historia tiene criterios de aceptación detallados (carga, vacío, error, rotación) que guían el desarrollo y las pruebas. | Algunos criterios pueden interpretarse de más de una forma y no todos son fácilmente verificables. | Revisar los criterios de cada historia al iniciar su sprint y convertirlos en casos de prueba. |
| 4 | El backlog se convirtió en 63 issues con etiquetas, milestone, responsable, prioridad, tamaño, estimación y fechas, enlazados a la wiki. | El conteo de issues cambió al agregar la HU00 y el acta quedó desactualizada hasta que se revisó. | Contrastar wiki, issues y actas al cierre de cada semana para que las cifras coincidan. |
| 5 | Se creó un único wireframe navegable en Figma con todas las pantallas de las historias del visitante y del coleccionista, con acceso restringido a integrantes y tutores. | El diseño se completó tarde; parte de los issues de diseño siguió abierta cerca de la fecha de cierre. | Cerrar los issues de diseño pendientes y fijar una fecha interna de revisión del wireframe antes de cada sprint. |
| 6 | El tablero Kanban tiene las columnas acordadas (TO-DO, Diseño, Implementación, Integración, Pruebas, Done) y todas las tareas están asignadas. | El estado del tablero y el de los issues no siempre coincidió (tareas en Done con el issue abierto). | Cerrar el issue al mover la tarea a Done y revisar el tablero en la reunión de seguimiento del miércoles. |
| 7 | Las reuniones semanales de planeación se registraron en actas con asistentes, temas, acuerdos, tareas y evidencia. | Falta evidencia en video de algunas reuniones y las actas se redactan al final de la semana. | Redactar el acta durante o inmediatamente después de la reunión y adjuntar siempre captura de asistencia o grabación. |
| 8 | La wiki tiene una estructura clara: Home, Inception, una página por historia, páginas de sprint y actas. | Las páginas de sprint estuvieron vacías al inicio y hubo contenido duplicado y nombres inconsistentes (Sprint 0 frente a Inception). | Mantener un solo nombre por etapa, evitar duplicados y actualizar la wiki al terminar cada tarea. |
| 9 | La entrega recibió retroalimentación del equipo docente que permitió detectar a tiempo los faltantes del diseño UX y de la documentación. | Los comentarios del equipo docente aún no estaban incorporados en la versión entregada. | Registrar los comentarios recibidos, asignar responsables y verificar en la reunión del lunes que se atiendan antes de la siguiente entrega. |
| 10 | El trabajo se distribuyó entre los cuatro integrantes, con responsable general por historia y actividades en conjunto. | La carga no está equilibrada entre roles (por ejemplo, las pruebas E2E se concentran en pocas personas) y aún no hay código ni integración continua. | Equilibrar responsables en la planeación del Sprint 1 y configurar compilación, lint y pruebas automáticas desde el primer Pull Request. |

## Reuniones del equipo

Las actas de las reuniones semanales de esta etapa están en [Actas de reunión](Actas-de-reunión).
