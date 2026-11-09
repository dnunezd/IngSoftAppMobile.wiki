Casos E2E manuales de la [estrategia de pruebas del Sprint 1](Sprint-1#estrategia-de-pruebas). Usan los [datos de prueba](Sprint-1#datos-de-prueba) de BackVynils; los casos que los modifican los restauran al terminar con `sql/data.sql`. Los defectos encontrados se reportan como issues según el [reporte de defectos](Sprint-1#estrategia-de-pruebas).

Cada caso se ejecuta en emulador (API 34) y en un dispositivo físico, con BackVynils arriba salvo que el caso diga lo contrario. Se registra el resultado (Pasa / Falla con el número del issue).

| Id | HU | Pasos | Resultado esperado | API 23 | API 34 |
|---|---|---|---|---|---|
| M-00-01 | HU00 | Abrir la app. | Se ve la pantalla de ingreso con "Visitante" y "Coleccionista", igual al mockup. | (*) | (*) |
| M-00-02 | HU00 | Pulsar "Entrar" en Visitante. | Entra al inicio con "¡Hola, melómano!" sin pedir datos. | (*) | (*) |
| M-00-03 | HU00 | Pulsar "Entrar" en Coleccionista y elegir Manolo Bellon. | Se ve el indicador de carga, luego la lista con nombre y correo; al elegir, el inicio dice "¡Hola, Manolo Bellon!". | (*) | (*) |
| M-00-04 | HU00 | Detener el backend y entrar como Coleccionista; luego levantarlo y pulsar "Reintentar". | "No pudimos cargar los coleccionistas" con "Reintentar" e "Ingresar como Visitante"; la app no se cierra y al reintentar carga la lista. | (*) | (*) |
| M-00-05 | HU00 | Borrar los coleccionistas con `psql` (antes `comment`, `collector_album` y `performer_collectors_collector`), entrar como Coleccionista y al final restaurar los datos. | "Aún no hay coleccionistas registrados" con la opción "Volver". | (*) | (*) |
| M-00-06 | HU00 | Desde el selector, pulsar "Atrás". | Vuelve al ingreso sin coleccionista seleccionado. | (*) | (*) |
| M-00-07 | HU00 | En el selector, escribir "jai" en el buscador y girar la pantalla. | Solo aparece Jaime Monsalve y la búsqueda se conserva al girar. | (*) | (*) |
| M-00-08 | HU00 | Activar el modo avión en el selector y pulsar "Reintentar". | Se mantiene el mensaje de error, sin cierre de la app. | (*) | (*) |
| M-01-01 | HU01 | Entrar como Visitante y pulsar "Ver álbumes". | Los 4 álbumes con portada, nombre y género, en orden alfabético: A Day at the Races, A Night at the Opera, Buscando América, Poeta del pueblo. | Pasa | Pasa |
| M-01-02 | HU01 | Cambiar con `PUT /albums/103` la portada por una URL inválida y abrir el catálogo. | A Day at the Races muestra la imagen genérica y la lista sigue funcionando. | Pasa: sin modificar la BD; muestra las 3 portadas reales y la genérica en A Night at the Opera (Android 6 no carga la de Wikimedia). Portada inválida: `PantallaCatalogoTest` | Pasa: sin modificar la BD; las 4 portadas reales. Portada inválida: `PantallaCatalogoTest` |
| M-01-03 | HU01 | Crear 50 álbumes con `POST /albums` (`genre` Classical, Salsa, Rock o Folk; `recordLabel` Sony Music, EMI, Discos Fuentes, Elektra o Fania Records) y recorrer la lista. | El desplazamiento es fluido y la app no se cierra. | Pasa: recorrido de los 4 álbumes; los 50 álbumes, con `CatalogoListaLargaTest` | Pasa: recorrido de los 4 álbumes; los 50 álbumes, con `CatalogoListaLargaTest` |
| M-01-04 | HU01 | Con el catálogo abierto, crear un álbum con `POST /albums` y deslizar hacia abajo. | El álbum nuevo aparece en su posición alfabética sin reiniciar la app. | Pasa: deslizar sin crear álbumes; el álbum nuevo, con `CatalogoActualizarTest` | Pasa: deslizar sin crear álbumes; el álbum nuevo, con `CatalogoActualizarTest` |
| M-01-05 | HU01 | Con los 50 álbumes de M-01-03, desplazarse a la mitad del catálogo y girar la pantalla. | Conserva la posición y no muestra de nuevo el indicador de carga. | Pasa con los 4 álbumes (3 columnas en horizontal); los 50, con `RotacionTest` | Pasa con los 4 álbumes (4 columnas en horizontal); los 50, con `RotacionTest` |
| M-01-06 | HU01 | Borrar los álbumes con `psql` (antes `performer_albums_album`, `collector_album`, `comment` y `track`), abrir el catálogo y al final restaurar los datos. | "Aún no hay álbumes en el catálogo". | No aplica: no se modifica la BD; lo cubren `PantallaCatalogoTest` y `CatalogoActualizarTest` | No aplica: no se modifica la BD; lo cubren `PantallaCatalogoTest` y `CatalogoActualizarTest` |
| M-01-07 | HU01 | Detener el backend y abrir el catálogo; levantarlo y reintentar. | "No pudimos cargar el catálogo" con "Reintentar"; al reintentar se ve la lista. | Pasa | Pasa |
| M-01-08 | HU01 | Entrar como Coleccionista y abrir el catálogo. | Se ve el catálogo con las acciones de coleccionista habilitadas. | Pasa | Pasa |
| M-01-09 | HU01 | Tocar "Buscando América" y volver con "Atrás". | Se abre su detalle; al volver se ve el catálogo en la misma posición, sin indicador de carga. | Pasa | Pasa |
| M-02-01 | HU02 | Abrir Buscando América desde el catálogo. | Portada, nombre, descripción, Salsa, Elektra, "1 de agosto de 1984", canciones Decisiones (5:05) y Desapariciones (6:29), artista Rubén Blades Bellido de Luna, comentario "The most relevant album of Ruben Blades" con calificación 5 y promedio 5. | (*) | (*) |
| M-02-02 | HU02 | Cambiar la zona horaria del teléfono a UTC−5 (Bogotá) y a UTC+9 (Tokio) y repetir M-02-01. | La fecha muestra siempre "1 de agosto de 1984". | (*) | (*) |
| M-02-03 | HU02 | Abrir Poeta del pueblo y luego A Night at the Opera. | Poeta del pueblo: "Este álbum aún no tiene canciones registradas", "Aún no hay comentarios para este álbum" y "Sin calificaciones". A Night at the Opera: sin canciones, con un comentario y promedio 5. | (*) | (*) |
| M-02-04 | HU02 | Con el catálogo abierto, borrar el álbum 103 con `psql` (antes su fila en `performer_albums_album`) y abrir A Day at the Races; al final restaurar los datos. | El backend responde `404` y la app muestra "El álbum ya no está disponible" con opción de regresar al catálogo. | (*) | (*) |
| M-02-05 | HU02 | Repetir M-01-02 y abrir A Day at the Races. | Imagen genérica sin cierre de la app. | (*) | (*) |
| M-02-06 | HU02 | Detener el backend y abrir un álbum; levantarlo y reintentar. | "No pudimos cargar el álbum" con "Reintentar"; al reintentar se ve el detalle. | (*) | (*) |
| M-02-07 | HU02 | Girar la pantalla en el detalle. | Conserva el contenido sin recargar. | (*) | (*) |
| M-02-08 | HU02 | Pulsar "Atrás" en el detalle. | Vuelve al catálogo en la misma posición. | (*) | (*) |
| M-03-01 | HU03 | Desde el inicio pulsar "Ver artistas". | Queen ("Banda") y Rubén Blades Bellido de Luna ("Músico"), en ese orden, con imagen y nombre. | (*) | (*) |
| M-03-02 | HU03 | Escribir "rub" en el buscador, letra por letra. | Filtra a medida que se escribe y deja solo a Rubén Blades Bellido de Luna. | (*) | (*) |
| M-03-03 | HU03 | Escribir "zzz" en el buscador. | "No se encontraron artistas". | (*) | (*) |
| M-03-04 | HU03 | Observar las imágenes de los dos artistas (las URL de los datos de ejemplo están rotas). | Ambos muestran la imagen por defecto y el listado funciona. | (*) | (*) |
| M-03-05 | HU03 | Tocar un artista y volver. | Navega a su detalle y "Atrás" vuelve al listado. | (*) | (*) |
| M-03-06 | HU03 | Detener el backend y abrir el listado; levantarlo y reintentar. | "No se pudo cargar el listado de artistas" con "Reintentar"; al reintentar se ve el listado. | (*) | (*) |
| M-03-07 | HU03 | Buscar un artista y girar la pantalla. | Conserva el listado y la búsqueda. | (*) | (*) |
| M-03-08 | HU03 | Abrir el listado con la red lenta (perfil "EDGE" del emulador). | Se ve el indicador de carga en lugar de una pantalla vacía. | (*) | (*) |
