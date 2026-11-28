# Análisis general del perfilamiento · Vinilos (Sprint 3)

Este documento compara dos versiones de la app en nueve historias de usuario (HU01, HU02, HU03, HU04, HU07, HU08, HU09, HU10 y HU15), medidas en cuatro dispositivos Android:

- **baseline:** `develop` en [`d7c6034`](https://github.com/dnunezd/IngSoftAppMobile/commit/d7c6034de5357362e369f52be0c3c004c1c859d9) (PR [#122](https://github.com/dnunezd/IngSoftAppMobile/pull/122)), sin las micro-optimizaciones del Sprint 3.
- **latest:** `develop` en [`278dedc`](https://github.com/dnunezd/IngSoftAppMobile/commit/278dedc), con las micro-optimizaciones del PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123).

HU08, HU09 y HU15 se perfilan por primera vez. Solo se reporta lo que muestran las grabaciones.

> ### 📂 Resultados completos del perfilamiento
>
> **[Abrir la carpeta compartida con los resultados (SharePoint)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgBoAwyi_KDtTJ68WiY9OguZAW42ZlTztJte3KD0j-7LW4w)**
>
> Contiene las capturas originales de los cuatro dispositivos, en **baseline** y **latest**, que respaldan cada cifra de este análisis:
>
> - Los archivos `.asdb` de Live Telemetry y Java/Kotlin Allocations, que se abren en Android Studio.
> - Los `connections.json` del Network Inspector.
> - Los pantallazos de cada grabación.
> - La ficha de cada dispositivo (`dispositivo.txt`).

## Contenido

- [Resumen](#resumen)
- [1. Contexto](#1-contexto)
- [2. Método](#2-método)
- [3. Resultados por recurso](#3-resultados-por-recurso)
- [4. Efecto de cada micro-optimización](#4-efecto-de-cada-micro-optimización)
- [5. Perfil de las HU nuevas: HU08, HU09 y HU15](#5-perfil-de-las-hu-nuevas-hu08-hu09-y-hu15)
- [6. Hallazgos que siguen abiertos](#6-hallazgos-que-siguen-abiertos)
- [7. Conclusión](#7-conclusión)
- [📂 Resultados completos (SharePoint)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgBoAwyi_KDtTJ68WiY9OguZAW42ZlTztJte3KD0j-7LW4w)

## Resumen

**Cifras principales de latest frente a baseline.** Un signo − es una reducción.

| Pilas con el método puente `access$filtrar` | Objetos creados por la app | MB asignados en total | Memoria máxima | Tiempo de CPU de la app | KB descargados de la API |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **De 14–899 a 0** ✅ | **0 %** ➖ | **+1 %** ➖ | **0 %** ➖ | **−10 %** ➖ | **+1 %** ➖ |

**Leyenda:**

- ✅ **mejora:** el cambio va en la misma dirección en los tres dispositivos y es de al menos 3 %.
- ⚠️ **costo o empeoramiento:** igual que el anterior, pero en contra.
- ➖ **sin cambio apreciable:** los dispositivos no coinciden, el cambio es menor al 3 % o no se atribuye a los cambios de latest.

La columna **Cambio** es el promedio de los tres dispositivos con datos comparables: S25 Ultra, Edge 30 y el emulador Pixel 8 (ver [2.3](#23-cómo-se-calculan-las-cifras)).

| Recurso | Indicador | Cambio | S25 Ultra · Edge 30 · emulador | Resultado | Causa |
|---|---|:---:|:---:|:---:|---|
| **CPU: llamadas** | Pilas que pasan por `access$filtrar` | **Desaparecen** | Igual en los cuatro dispositivos | ✅ | `filtrar` deja de ser `private` ([#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123)) |
| **RAM: asignaciones** | Objetos creados por el código de la app | **0 %** | +1 % · 0 % · −1 % | ➖ | Ningún cambio de latest crea o quita objetos |
| | KB asignados por el código de la app | **0 %** | +1 % · 0 % · −2 % | ➖ | Igual |
| | MB asignados en total, incluido el framework | **+1 %** | +5 % · 0 % · −3 % | ➖ | Los dispositivos no coinciden |
| | Recolecciones de basura | **+6 %** | +23 % · +4 % · −9 % | ➖ | Igual |
| **RAM: memoria del proceso** | Memoria al abrir la app | **+3 %** | +1 % · +6 % · +1 % | ➖ | En el Edge 30, dos grabaciones de latest empezaron con la app ya cargada (ver [2.4](#24-limitaciones)) |
| | Memoria máxima del recorrido | **0 %** | +1 % · −2 % · +1 % | ➖ | |
| | Memoria gráfica (máximo) | **0 %** | +1 % · 0 % · no la reporta | ➖ | Las ilustraciones del inicio se decodifican al mismo tamaño en WebP que en PNG |
| **CPU** | Tiempo de CPU de la app en la grabación | **−10 %** | −4 % · −19 % · −8 % | ➖ | Las grabaciones de baseline fueron más largas; el trabajo por paso no cambia |
| | CPU promedio de la app | **+20 %** | +20 % · +21 % · +20 % | ➖ | Mismo trabajo en grabaciones más cortas (ver [3.3](#33-cpu-)) |
| | Pico de CPU de la app | **−3 %** | −3 % · −3 % · −3 % | ➖ | En el umbral; por HU sube en unas y baja en otras |
| **Red** | KB descargados de la API | **+1 %** | +4 % · 0 % · 0 % | ➖ | En el S25 Ultra, el backend respondía listas más grandes en latest |
| | Peticiones | **−1 %** | −3 % · 0 % · +1 % | ➖ | |
| **Hilos** | Hilos de la app | **0 %** | 0 % · 0 % · 0 % | ➖ | |

**En pocas palabras:**

- **Mejora:** el método puente `access$filtrar` que el compilador generaba para filtrar artistas y coleccionistas desaparece de todas las pilas de latest, en los cuatro dispositivos.
- **No cambia:** los objetos, la memoria, la CPU, la red y los hilos. Los dos cambios del PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123) son estáticos:
  - quitar el método puente ahorra una llamada por filtrado, sin objetos;
  - las ilustraciones del inicio pesan 232 KB menos en el APK, pero se decodifican al mismo mapa de bits.
- **Sin regresiones:** ninguna HU empeora en los tres dispositivos.
- **HU nuevas:** HU15 es la HU con más memoria del sprint (hasta 316 MB y 146 MB de memoria gráfica en el S25 Ultra), y, en los teléfonos, HU09 crea más objetos de la app que las demás después de HU07 (ver [5](#5-perfil-de-las-hu-nuevas-hu08-hu09-y-hu15)).
- **Pendiente:** siguen igual en ambas fases las consultas que se lanzan dos veces, ahora también en HU08, HU09 y HU15, y la vista previa de la portada en cada letra de HU07 (ver [6](#6-hallazgos-que-siguen-abiertos)).

## 1. Contexto

### 1.1 Versiones comparadas

| | baseline | latest |
|---|---|---|
| Código | `develop` en [`d7c6034`](https://github.com/dnunezd/IngSoftAppMobile/commit/d7c6034de5357362e369f52be0c3c004c1c859d9) (26/11/2026) | `develop` en [`278dedc`](https://github.com/dnunezd/IngSoftAppMobile/commit/278dedc) (27/11/2026) |
| APK | Compilado por cada integrante con `assemblePerf -PperfDepurable` desde la rama `feature/perfilamiento-automatizado` sobre `d7c6034` | Igual, sobre `278dedc` |
| Variante | `perf` (`com.example.vinilos.perf`), depurable | Igual |
| Toolchain | Kotlin 2.4, AGP 9.5, Compose BOM 2026.09, Retrofit 3 / OkHttp 5, targetSdk 37 | Igual |
| Diferencias | [Comparación `d7c6034...278dedc`](https://github.com/dnunezd/IngSoftAppMobile/compare/d7c6034...278dedc): un solo PR, seis archivos | |

### 1.2 Micro-optimizaciones aplicadas

Salieron de la [revisión de calidad con Lint e Inspect Code](Sprint-3#revisión-de-calidad-con-lint-e-inspect-code) y se aplicaron en el PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123):

| Aviso de Lint | Problema en baseline | Cambio en latest | Recurso |
|---|---|---|---|
| *Synthetic Accessor* | `ArtistsUiState.Success` y `CollectorsUiState.Success` llamaban a `filtrar`, privada del archivo, y el compilador generaba un método puente `access$filtrar` | `filtrar` pasa a `internal` y la llamada es directa | CPU |
| *Convert to WebP* | Las ilustraciones del inicio eran PNG de 150 KB y 103 KB | WebP con calidad 90: 15 KB y 11 KB | Tamaño del APK |

> **Atribución.** latest solo suma el PR #123 a baseline, así que cualquier diferencia que no venga de esos dos cambios es variación entre grabaciones o diferencia de condiciones (ver [2.4](#24-limitaciones)).

### 1.3 HU nuevas en el perfilamiento

HU08, HU09 y HU15 se integraron en el Sprint 3 y se perfilan por primera vez, con las mismas tres capturas que las demás. Como el PR #123 no toca sus pantallas, su comparación sirve también para ver cuánto varía una HU entre dos grabaciones.

### 1.4 Dispositivos

| Dispositivo | Tipo | Android | SoC / RAM | Pantalla | Grabación baseline | Grabación latest |
|---|---|---|---|---|---|---|
| Samsung Galaxy S25 Ultra | Físico, gama alta | 17 (API 37) | Snapdragon 8 Elite / 12 GB | 1080x2340, 120 Hz | 26/11, 11:46 p. m. – 27/11, 12:55 a. m. | 27/11, 8:00–8:48 p. m. |
| Motorola Edge 30 | Físico, gama media alta | 14 (API 34) | Snapdragon 778G+ / 8 GB | 1080x2400, 60 Hz | 27/11, 5:15–6:31 p. m. | 27/11, 8:06–9:24 p. m. |
| Samsung Galaxy A35 5G | Físico, gama media | 16 (API 36) | Exynos 1380 / 8 GB | 1080x2340, 60 Hz | 26/11, 10:25–11:30 p. m. | 27/11, 8:29–9:21 p. m. |
| Pixel 8 (AVD) | **Emulador** sobre un Mac M1 Pro | 14 (API 34) | 4 núcleos virtuales / 2 GB | 1080x2400, 60 Hz | 27/11, 6:00–7:05 p. m. | 27/11, 8:42–9:22 p. m. |

- Se cumple el mínimo de **tres dispositivos físicos**.
- El emulador es una referencia adicional: no reporta la memoria gráfica y su CPU es la del Mac.
- Todos usaron BackVynils local en Docker, conectado con `adb reverse tcp:3000`.

### 1.5 Recorridos por HU

Cada paso es una acción seguida de una espera de 3 a 5 s, según la [guía manual de perfilamiento](https://github.com/dnunezd/IngSoftAppMobile/blob/feature/perfilamiento-automatizado/docs/performance/guia-manual.md):

| HU | Recorrido |
|---|---|
| HU01 · Catálogo de álbumes | Entrar como Visitante, **Ver álbumes**, bajar hasta la mitad y hasta el final, y volver al inicio |
| HU02 · Detalle de álbum | Abrir **Buscando América**, bajar hasta el final, volver al catálogo y **abrirlo otra vez** |
| HU03 · Artistas | **Ver artistas**, buscar `Juan` y luego `Rock`, borrar la búsqueda y bajar por la lista |
| HU04 · Detalle de artista | Abrir **Rubén Blades**, bajar a su discografía, abrir **Buscando América** y volver dos veces |
| HU07 · Crear álbum | Entrar como Coleccionista (Manolo Bellon), **Crear álbum**, llenar el formulario (con la URL de la portada) y guardar |
| HU08 · Agregar canción | Entrar como Coleccionista, abrir **Poeta del pueblo**, **Agregar canción**, escribir nombre y duración y **Guardar** |
| HU09 · Comentar álbum | Entrar como Coleccionista, abrir **A Day at the Races**, **Comentar álbum**, cuatro estrellas, escribir la opinión, **Publicar comentario** (dos toques) y **Aceptar** |
| HU10 · Favoritos | Entrar como Coleccionista, abrir **Queen**, **Agregar Favorito**, volver y **abrirlo otra vez** |
| HU15 · Álbum a artista | Entrar como Coleccionista, abrir **Rubén Blades**, **Agregar álbum**, buscar `Night`, elegir **A Night at the Opera** y **Asociar** |

Todas las HU pasan por la pantalla de inicio, donde se muestran las dos ilustraciones convertidas a WebP. HU03, HU04, HU10 y HU15 pasan por el listado de artistas, y HU07, HU08, HU09, HU10 y HU15 por el selector de coleccionistas: son las pantallas que usan `filtrar`.

## 2. Método

### 2.1 Capturas

Por cada HU y fase se hicieron dos grabaciones del mismo recorrido, con tres capturas en total:

| Captura | Herramienta de Android Studio | Qué mide |
|---|---|---|
| `live-telemetry` | View Live Telemetry | CPU, memoria por capa e hilos |
| `connections` | Network Inspector, en la misma grabación | Peticiones, códigos de respuesta y tamaños |
| `track-memory` | Java/Kotlin Allocations, en una segunda grabación | Objetos y bytes asignados, con la pila de cada asignación |

Antes de cada grabación, la app se reinicia sin datos (`pm clear`) y se deshace en la base del Docker lo que crean HU07, HU08, HU09, HU10 y HU15.

> 📂 **Resultados completos:** las capturas de los cuatro dispositivos, en baseline y latest, están en la **[carpeta compartida del perfilamiento](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgBoAwyi_KDtTJ68WiY9OguZAW42ZlTztJte3KD0j-7LW4w)**, organizadas como `<integrante>--<dispositivo>/HUxx/<fase>/`.

### 2.2 Indicadores

Las cifras salen de leer directamente los 144 `.asdb` y los 72 `connections.json`, con el mismo procedimiento para todos los dispositivos:

| Indicador | Cómo se obtiene |
|---|---|
| Pilas con `access$filtrar` | Asignaciones cuya pila pasa por el método puente generado por el compilador |
| Objetos y KB de la app | Asignaciones de clases del paquete `com.example.vinilos` durante el recorrido |
| Objetos y MB totales | Todas las asignaciones durante el recorrido, incluidas las del framework |
| Asignaciones por origen | Según la librería que aparece en la pila: Compose, Coil, OkHttp, Gson y Retrofit, Room |
| Memoria al abrir la app y máxima | Memoria total del proceso: primera muestra y máximo de la grabación, con sus capas |
| Tiempo de CPU de la app | Milisegundos de CPU de la app en toda la grabación |
| CPU promedio y pico | Uso de la app sobre la capacidad total del equipo, en cada muestra |
| Hilos | Hilos distintos de la app durante la grabación |
| KB de la API | Respuestas de `localhost:3000`; una respuesta 304 cuenta 0 KB |

### 2.3 Cómo se calculan las cifras

- **Cambio:** `(latest − baseline) / baseline`, calculado en cada dispositivo. La columna **Cambio** de las tablas es el promedio de los tres dispositivos con datos comparables (S25 Ultra, Edge 30 y emulador).
- **Celdas por dispositivo:** muestran el porcentaje y, entre paréntesis, el valor baseline → latest.
- **Fila «9 HU»:** suma las nueve HU en conteos, KB y tiempo de CPU, y las promedia en memoria, CPU promedio y pico, e hilos.
- **El A35 no entra en el promedio** (ver [2.4](#24-limitaciones)). Solo se muestran sus asignaciones de la app, como referencia.
- **Mejora o costo real:** el cambio va en la misma dirección en los tres dispositivos, es de al menos 3 % y lo explica un cambio de latest. Si no, se considera variación entre grabaciones (➖).

### 2.4 Limitaciones

1. **Una sola grabación por fase.** No se puede medir cuánto varía una misma HU entre corridas. Por eso se exige que el cambio coincida en los tres dispositivos.
2. **Las grabaciones no duran lo mismo.** En el Edge 30, HU01 duró 371 s en baseline y 125 s en latest, y HU02, 446 s y 106 s. Con el mismo trabajo en menos tiempo, la CPU promedio sube. Por eso se compara también el tiempo total de CPU.
3. **El A35 no reinició la app sin datos antes de cada grabación.**
   - Desde baseline, las primeras consultas responden 304. HU02 tiene 4 peticiones y 1,1 KB, sin el catálogo ni las portadas.
   - La memoria al abrir la app en HU02 es de 169 MB en baseline y 266 MB en latest.
   - En HU08 y HU09 solo quedó registrado el envío y el refresco del detalle, y en HU08 baseline y latest usan álbumes distintos (`/albums/102` y `/albums/103`).
   - Sus datos de memoria, CPU y red no son comparables.
4. **No todas las grabaciones empezaron en el mismo estado.**
   - **Edge 30, HU03 y HU15 de latest:** la app abrió con 151 MB, frente a 113 MB en baseline. La diferencia está en las capas de código (57 a 59 MB frente a 38 a 39) y nativa (28 frente a 18): la app ya estaba cargada.
   - **Emulador, baseline:** de HU01 a HU07 la capa de código mide de 11 a 13 MB; desde HU08, y en todo latest, de 23 a 24 MB. El cambio ocurre entre la grabación de las 6:22 p. m. y la de las 6:44 p. m. de baseline, sin un cambio de la app de por medio.
   - **Emulador, HU01 de baseline:** la consulta del catálogo se lanzó 10 veces (`AlbumRepositoryImpl$getAlbums$2`) frente a 2 en latest, con un solo `GET /albums` en ambas fases, y se armaron 11 estados `AlbumsUiState$Success` frente a 1. Por eso los objetos de la app en HU01 bajan 53 % en el emulador y no en los teléfonos.
5. **Los backends no tenían los mismos datos.**
   - En el S25 Ultra, latest recibió listas más grandes: `GET /albums` de 5.473 a 5.886 B y `GET /musicians` de 1.668 a 2.295 B, por datos que quedaron de grabaciones anteriores. Explica el +4 % de KB de la API en ese dispositivo.
   - El coleccionista 100 tenía favoritos en el S25 Ultra (`GET /collectors/100/performers` de 722 B) y ninguno en el Edge 30 y el emulador (2 B).
6. **Network Inspector enganchado en la grabación de asignaciones del emulador,** en ambas fases y con la misma cantidad (14,4 MB en las nueve HU). Infla los totales del emulador, pero no la comparación.
7. **Conexión del Edge 30:** en latest, HU09, HU10 y HU15 se grabaron por USB y cargando; lo demás, por Wi‑Fi.

### 2.5 Las grabaciones corresponden a cada versión

Las pilas de las asignaciones lo confirman en los cuatro dispositivos:

- Todas las grabaciones son de `com.example.vinilos.perf`.
- **baseline** tiene los nombres en inglés del PR [#122](https://github.com/dnunezd/IngSoftAppMobile/pull/122) (`CatalogScreen`, `ArtistsScreen`) y el método puente `access$filtrar`.
- **latest** no tiene `access$filtrar` en ninguna HU.

## 3. Resultados por recurso

### 3.1 RAM: asignaciones de memoria ➖

**Objetos de clases `com.example.vinilos` creados durante el recorrido**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) | A35 (referencia) |
|---|:---:|---|---|---|---|
| HU01 Catálogo | **−17 %** | +1 % (206 → 208) | 0 % (184 → 184) | −53 % (398 → 186) | 0 % (208 → 208) |
| HU02 Detalle de álbum | **−1 %** | +1 % (573 → 578) | −1 % (470 → 466) | −3 % (481 → 465) | 0 % (260 → 260) |
| HU03 Artistas | **0 %** | 0 % (328 → 328) | 0 % (286 → 286) | +1 % (328 → 330) | 0 % (303 → 303) |
| HU04 Detalle de artista | **+1 %** | +3 % (464 → 476) | 0 % (447 → 447) | −1 % (451 → 447) | −28 % (515 → 369) |
| HU07 Crear álbum | **+6 %** | +1 % (2.808 → 2.844) | 0 % (3.859 → 3.859) | +18 % (1.011 → 1.188) | +4 % (1.493 → 1.557) |
| HU08 Agregar canción | **0 %** | 0 % (700 → 698) | 0 % (681 → 681) | 0 % (678 → 678) | −8 % (319 → 293) |
| HU09 Comentar álbum | **+1 %** | +2 % (1.175 → 1.195) | 0 % (1.152 → 1.152) | 0 % (684 → 684) | −13 % (375 → 326) |
| HU10 Favoritos | **0 %** | 0 % (669 → 666) | 0 % (683 → 684) | 0 % (669 → 668) | −4 % (576 → 554) |
| HU15 Álbum a artista | **0 %** | 0 % (923 → 923) | 0 % (898 → 899) | 0 % (897 → 897) | −24 % (711 → 540) |
| **9 HU** | **0 %** | +1 % (7.846 → 7.916) | 0 % (8.660 → 8.658) | −1 % (5.597 → 5.543) | −7 % (4.760 → 4.410) |

**MB asignados en total, incluido el framework**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| HU01 Catálogo | **+4 %** | +21 % (6,2 → 7,5) | −2 % (9,2 → 9,0) | −8 % (9,3 → 8,6) |
| HU02 Detalle de álbum | **+6 %** | +8 % (11,0 → 11,9) | +1 % (12,2 → 12,3) | +9 % (10,4 → 11,4) |
| HU03 Artistas | **+9 %** | +24 % (8,5 → 10,6) | +1 % (8,5 → 8,6) | +1 % (7,1 → 7,1) |
| HU04 Detalle de artista | **−5 %** | +3 % (10,7 → 11,0) | 0 % (11,9 → 11,8) | −16 % (13,3 → 11,1) |
| HU07 Crear álbum | **−2 %** | 0 % (28,6 → 28,7) | +1 % (34,5 → 34,9) | −6 % (20,4 → 19,2) |
| HU08 Agregar canción | **0 %** | +1 % (16,7 → 16,8) | 0 % (15,4 → 15,4) | −1 % (15,0 → 14,9) |
| HU09 Comentar álbum | **0 %** | +5 % (17,2 → 18,0) | −1 % (17,7 → 17,5) | −3 % (15,0 → 14,5) |
| HU10 Favoritos | **0 %** | −3 % (12,7 → 12,4) | 0 % (12,3 → 12,3) | +4 % (12,5 → 13,0) |
| HU15 Álbum a artista | **+2 %** | +8 % (16,1 → 17,4) | +1 % (16,2 → 16,3) | −2 % (15,6 → 15,3) |
| **9 HU** | **+1 %** | +5 % (127,9 → 134,4) | 0 % (137,9 → 138,2) | −3 % (118,7 → 115,1) |

**Asignaciones por origen, nueve HU (KB)**

| Origen | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| Jetpack Compose (`androidx.compose`) | **−1 %** | +2 % (72.234 → 73.765) | 0 % (82.383 → 82.225) | −4 % (56.674 → 54.593) |
| Coil | **0 %** | +2 % (7.243 → 7.400) | −1 % (5.945 → 5.905) | −1 % (5.731 → 5.662) |
| OkHttp y Okio | **+3 %** | +15 % (14.925 → 17.116) | +1 % (13.059 → 13.226) | −6 % (10.213 → 9.560) |
| Gson y Retrofit | **−1 %** | 0 % (3.750 → 3.755) | 0 % (3.678 → 3.674) | −2 % (3.472 → 3.391) |
| Room y SQLite | **0 %** | 0 % (996 → 1.000) | 0 % (882 → 881) | +1 % (1.049 → 1.059) |
| Bitmaps de recursos | **−6 %** | 0 % (163 → 164) | 0 % (113 → 113) | −18 % (121 → 99) |

**Recolecciones de basura (grabación de asignaciones)**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| HU01 Catálogo | **+33 %** | +100 % (2 → 4) | 0 % (4 → 4) | 0 % (6 → 6) |
| HU02 Detalle de álbum | **0 %** | 0 % (2 → 2) | −33 % (6 → 4) | +33 % (6 → 8) |
| HU03 Artistas | **+33 %** | +100 % (2 → 4) | 0 % (4 → 4) | 0 % (4 → 4) |
| HU04 Detalle de artista | **+17 %** | 0 % (2 → 2) | +50 % (4 → 6) | 0 % (6 → 6) |
| HU07 Crear álbum | **−17 %** | −33 % (6 → 4) | 0 % (6 → 6) | −17 % (12 → 10) |
| HU08 Agregar canción | **0 %** | 0 % (4 → 4) | +33 % (6 → 8) | −33 % (12 → 8) |
| HU09 Comentar álbum | **+33 %** | +100 % (2 → 4) | 0 % (6 → 6) | 0 % (8 → 8) |
| HU10 Favoritos | **0 %** | 0 % (2 → 2) | 0 % (4 → 4) | 0 % (6 → 6) |
| HU15 Álbum a artista | **+10 %** | +50 % (4 → 6) | 0 % (6 → 6) | −20 % (10 → 8) |
| **9 HU** | **+6 %** | +23 % (26 → 32) | +4 % (46 → 48) | −9 % (70 → 64) |

**Hallazgos**

- **El código de la app crea lo mismo en ambas fases.** En el Edge 30, los objetos de la app coinciden en seis de las nueve HU (de 184 en HU01 a 3.859 en HU07) y en las otras tres varían de 1 a 4 objetos. En el S25 Ultra y el emulador, HU08, HU10 y HU15 coinciden con 0 a 3 objetos de diferencia.
- **El filtrado asigna exactamente lo mismo.** En HU03, las asignaciones cuya pila pasa por `filtrar` son 739 objetos y 25 KB en el S25 Ultra, 828 y 26 KB en el Edge 30 y 899 y 29 KB en el emulador, en ambas fases. En baseline todas pasan además por `access$filtrar`; en latest, ninguna (ver [4](#4-efecto-de-cada-micro-optimización)).
- **Las ilustraciones del inicio asignan lo mismo en el heap de Java.** Las pilas de `painterResource` asignan los mismos bytes en ambas fases (50.648 B → 50.656 B en HU01 del Edge 30). La decodificación del mapa de bits se hace fuera del heap de Java.
- **Lo que varía no se atribuye al PR #123:**
  - HU03 del S25 Ultra asigna 24 % más MB, en Compose (de 4.767 a 5.798 KB); el filtrado es idéntico.
  - OkHttp y Okio varían de −59 % a +130 % por HU en el S25 Ultra, sin una dirección común entre dispositivos.
  - El −53 % de HU01 en el emulador sale de la grabación de baseline (ver [2.4](#24-limitaciones)).
- **HU07 sigue siendo la HU que más asigna:** de 1.011 a 3.859 objetos de la app y de 20 a 35 MB por recorrido.

### 3.2 RAM: memoria del proceso ➖

**Memoria total del proceso al abrir la app (MB)**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| HU01 Catálogo | **+2 %** | −2 % (172 → 168) | −2 % (112 → 109) | +9 % (126 → 138) |
| HU02 Detalle de álbum | **0 %** | −8 % (167 → 153) | −1 % (113 → 112) | +9 % (126 → 137) |
| HU03 Artistas | **+15 %** | +5 % (162 → 169) | +33 % (114 → 151) | +8 % (126 → 137) |
| HU04 Detalle de artista | **+4 %** | +5 % (165 → 173) | −2 % (114 → 111) | +9 % (126 → 137) |
| HU07 Crear álbum | **+2 %** | 0 % (167 → 168) | −3 % (114 → 111) | +8 % (126 → 137) |
| HU08 Agregar canción | **+2 %** | +5 % (163 → 172) | −2 % (113 → 111) | +1 % (136 → 137) |
| HU09 Comentar álbum | **+1 %** | +4 % (159 → 166) | −2 % (113 → 111) | −1 % (138 → 137) |
| HU10 Favoritos | **−7 %** | +3 % (166 → 171) | −3 % (114 → 110) | −22 % (176 → 137) |
| HU15 Álbum a artista | **+10 %** | −3 % (172 → 166) | +34 % (113 → 151) | 0 % (137 → 137) |
| **9 HU** | **+3 %** | +1 % (166 → 167) | +6 % (113 → 120) | +1 % (135 → 137) |

**Memoria máxima del recorrido (MB)**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| HU01 Catálogo | **+2 %** | +4 % (263 → 273) | −2 % (201 → 198) | +4 % (154 → 161) |
| HU02 Detalle de álbum | **+3 %** | +2 % (276 → 280) | −2 % (209 → 205) | +9 % (153 → 166) |
| HU03 Artistas | **+3 %** | +1 % (252 → 255) | −2 % (203 → 198) | +9 % (135 → 147) |
| HU04 Detalle de artista | **0 %** | −2 % (282 → 276) | −2 % (206 → 201) | +6 % (152 → 161) |
| HU07 Crear álbum | **+1 %** | 0 % (280 → 280) | −2 % (245 → 240) | +4 % (164 → 170) |
| HU08 Agregar canción | **−1 %** | +1 % (278 → 281) | −1 % (220 → 217) | −2 % (170 → 166) |
| HU09 Comentar álbum | **+2 %** | +4 % (272 → 283) | −1 % (217 → 215) | +2 % (172 → 175) |
| HU10 Favoritos | **−7 %** | 0 % (281 → 280) | −2 % (207 → 204) | −18 % (207 → 170) |
| HU15 Álbum a artista | **+1 %** | +1 % (316 → 319) | −1 % (250 → 247) | +2 % (168 → 171) |
| **9 HU** | **0 %** | +1 % (278 → 281) | −2 % (217 → 214) | +1 % (164 → 165) |

**Por capa de memoria (promedio de los máximos de las nueve HU, MB)**

| Capa | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| Código | **+11 %** | +4 % (67,9 → 70,8) | −6 % (61,9 → 58,1) | +33 % (17,1 → 22,9) |
| Java | **−2 %** | −1 % (25,5 → 25,4) | 0 % (25,0 → 25,0) | −4 % (23,6 → 22,7) |
| Nativa | **−3 %** | +1 % (34,4 → 34,6) | −1 % (35,5 → 35,1) | −10 % (43,4 → 39,3) |
| Gráficos | **0 %** | +1 % (113,8 → 114,8) | 0 % (62,6 → 62,7) | no la reporta |
| Otros | **0 %** | −3 % (32,8 → 31,9) | +3 % (29,2 → 29,9) | +1 % (75,8 → 76,4) |
| Crecimiento durante el recorrido | **−4 %** | +1 % (111,7 → 113,4) | −10 % (104,2 → 94,2) | −2 % (28,7 → 28,0) |

**Hallazgos**

- **La memoria no cambia.** El máximo queda en +1 %, −2 % y +1 %, y la memoria gráfica en +1 % y 0 %.
- **Las ilustraciones en WebP ocupan lo mismo en memoria.** Se decodifican al mismo tamaño que los PNG, así que la capa gráfica no se mueve: 62,6 → 62,7 MB en el Edge 30.
- **El +33 % de la capa de código del emulador** viene de la grabación de baseline, que cambió de estado a mitad de la sesión (ver [2.4](#24-limitaciones)). En el S25 Ultra y el Edge 30 la capa de código va en direcciones opuestas (+4 % y −6 %).
- **La memoria gráfica sigue siendo la capa más grande en los teléfonos:** 41 % del máximo en el S25 Ultra (114 de 278 MB) y 29 % en el Edge 30 (63 de 217 MB).

### 3.3 CPU ➖

**Tiempo de CPU de la app en la grabación (s)**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| HU01 Catálogo | **−18 %** | 0 % (2,9 → 2,9) | −44 % (19,3 → 10,7) | −9 % (3,0 → 2,8) |
| HU02 Detalle de álbum | **−20 %** | −4 % (5,0 → 4,8) | −45 % (25,3 → 13,8) | −12 % (5,1 → 4,5) |
| HU03 Artistas | **−10 %** | +6 % (4,9 → 5,2) | −26 % (16,0 → 11,8) | −10 % (4,0 → 3,6) |
| HU04 Detalle de artista | **−4 %** | −2 % (5,9 → 5,7) | +4 % (14,3 → 14,9) | −14 % (5,3 → 4,5) |
| HU07 Crear álbum | **−3 %** | −7 % (15,0 → 14,0) | −6 % (27,6 → 25,9) | +3 % (8,6 → 8,9) |
| HU08 Agregar canción | **−13 %** | −6 % (8,7 → 8,2) | −11 % (18,8 → 16,8) | −22 % (8,8 → 6,8) |
| HU09 Comentar álbum | **−3 %** | −3 % (9,6 → 9,3) | −7 % (19,9 → 18,6) | +1 % (6,5 → 6,6) |
| HU10 Favoritos | **−4 %** | −3 % (6,1 → 5,9) | −5 % (14,6 → 13,9) | −4 % (5,7 → 5,5) |
| HU15 Álbum a artista | **−12 %** | −8 % (9,2 → 8,5) | −18 % (18,2 → 14,8) | −9 % (8,3 → 7,6) |
| **9 HU** | **−10 %** | −4 % (67,2 → 64,6) | −19 % (174,1 → 141,4) | −8 % (55,3 → 50,8) |

**CPU promedio de la app (%)**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| HU01 Catálogo | **+44 %** | +32 % (1,1 → 1,4) | +65 % (0,7 → 1,1) | +36 % (2,4 → 3,2) |
| HU02 Detalle de álbum | **+63 %** | +42 % (1,3 → 1,9) | +132 % (0,7 → 1,7) | +15 % (3,0 → 3,4) |
| HU03 Artistas | **+12 %** | +28 % (1,2 → 1,5) | +14 % (1,3 → 1,5) | −8 % (2,4 → 2,2) |
| HU04 Detalle de artista | **+14 %** | +16 % (1,5 → 1,7) | +11 % (1,4 → 1,5) | +14 % (2,8 → 3,2) |
| HU07 Crear álbum | **+23 %** | +29 % (1,6 → 2,0) | +29 % (1,9 → 2,4) | +11 % (3,2 → 3,6) |
| HU08 Agregar canción | **+28 %** | +24 % (1,4 → 1,8) | +16 % (1,4 → 1,7) | +45 % (2,7 → 3,9) |
| HU09 Comentar álbum | **+12 %** | +13 % (1,6 → 1,8) | +1 % (1,5 → 1,6) | +22 % (2,8 → 3,4) |
| HU10 Favoritos | **−5 %** | −12 % (1,9 → 1,7) | −2 % (1,6 → 1,6) | 0 % (3,3 → 3,3) |
| HU15 Álbum a artista | **+25 %** | +20 % (1,7 → 2,1) | +5 % (1,5 → 1,6) | +51 % (2,9 → 4,3) |
| **9 HU** | **+20 %** | +20 % (1,5 → 1,8) | +21 % (1,3 → 1,6) | +20 % (2,8 → 3,4) |

**Pico de CPU de la app (%)**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| HU01 Catálogo | **−9 %** | −20 % (23 → 18) | −2 % (30 → 29) | −4 % (54 → 52) |
| HU02 Detalle de álbum | **−4 %** | −4 % (26 → 25) | −13 % (33 → 29) | +5 % (54 → 57) |
| HU03 Artistas | **−7 %** | −16 % (24 → 20) | −1 % (23 → 23) | −5 % (35 → 33) |
| HU04 Detalle de artista | **−1 %** | +1 % (24 → 24) | −5 % (22 → 21) | +1 % (34 → 35) |
| HU07 Crear álbum | **−3 %** | +5 % (25 → 26) | −16 % (31 → 26) | +2 % (54 → 55) |
| HU08 Agregar canción | **+5 %** | +7 % (23 → 24) | +7 % (30 → 32) | +1 % (48 → 49) |
| HU09 Comentar álbum | **−9 %** | −3 % (23 → 23) | −1 % (31 → 31) | −23 % (60 → 46) |
| HU10 Favoritos | **−2 %** | −3 % (22 → 22) | +4 % (24 → 25) | −9 % (42 → 38) |
| HU15 Álbum a artista | **+4 %** | +4 % (23 → 24) | +1 % (25 → 26) | +7 % (42 → 45) |
| **9 HU** | **−3 %** | −3 % (24 → 23) | −3 % (28 → 27) | −3 % (47 → 46) |

**Hallazgos**

- **La app hace el mismo trabajo o menos.** El tiempo total de CPU baja en los tres dispositivos (−4 %, −19 % y −8 %). La baja del Edge 30 se concentra en HU01 y HU02, cuyas grabaciones de baseline duraron 371 s y 446 s.
- **La CPU promedio sube un 20 % porque las grabaciones de latest fueron más cortas:** el mismo trabajo en menos segundos. No indica más trabajo de la app.
- **El pico baja un 3 % en los tres dispositivos,** pero por HU sube en HU08 y HU15 y baja en las demás. Es una sola muestra por grabación y el PR #123 no toca los pasos donde ocurre (abrir pantallas y decodificar portadas), así que no se atribuye.
- **Quitar el método puente no se ve en la CPU,** como se esperaba: es una llamada menos por filtrado, de nanosegundos.
- **No hay riesgo de ANR en ninguna fase.** En los teléfonos, la app usa en promedio entre el 0,7 % y el 4,1 % de la CPU, y su pico más alto es del 37 %.

### 3.4 Red ➖

**KB descargados de la API por HU**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| HU01 Catálogo | **+3 %** | +8 % (5,3 → 5,8) | 0 % (4,6 → 4,6) | 0 % (4,6 → 4,6) |
| HU02 Detalle de álbum | **+2 %** | +6 % (7,0 → 7,4) | 0 % (5,7 → 5,7) | 0 % (5,7 → 5,7) |
| HU03 Artistas | **+6 %** | +18 % (3,5 → 4,1) | 0 % (3,4 → 3,4) | 0 % (3,4 → 3,4) |
| HU04 Detalle de artista | **+5 %** | +16 % (7,5 → 8,7) | 0 % (6,8 → 6,8) | 0 % (6,8 → 6,8) |
| HU07 Crear álbum | **+4 %** | +7 % (12,4 → 13,3) | 0 % (10,8 → 10,8) | +6 % (11,1 → 11,8) |
| HU08 Agregar canción | **−2 %** | 0 % (8,8 → 8,8) | 0 % (7,9 → 7,9) | −5 % (8,3 → 7,9) |
| HU09 Comentar álbum | **−1 %** | 0 % (9,9 → 9,9) | 0 % (8,7 → 8,7) | −4 % (9,1 → 8,7) |
| HU10 Favoritos | **0 %** | 0 % (9,5 → 9,5) | 0 % (8,3 → 8,3) | 0 % (7,7 → 7,7) |
| HU15 Álbum a artista | **0 %** | 0 % (15,4 → 15,4) | 0 % (13,7 → 13,7) | 0 % (13,7 → 13,7) |
| **9 HU** | **+1 %** | +4 % (79,4 → 82,9) | 0 % (69,9 → 69,9) | 0 % (70,4 → 70,3) |

**Peticiones y tráfico total (nueve HU)**

| Indicador | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| Peticiones | **−1 %** | −3 % (112 → 109) | 0 % (148 → 148) | +1 % (109 → 110) |
| Peticiones canceladas | **−7 %** | −29 % (17 → 12) | +2 % (56 → 57) | +7 % (15 → 16) |
| Respuestas 304 | **−6 %** | 0 % (4 → 4) | 0 % (4 → 4) | −17 % (6 → 5) |
| KB totales, incluidas las portadas | **+1 %** | +2 % (3.617 → 3.681) | 0 % (2.875 → 2.875) | 0 % (2.927 → 2.927) |

**Hallazgos**

- **La red no cambia,** como se esperaba: el PR #123 no toca las consultas. En el Edge 30 y el emulador los KB de la API coinciden en casi todas las HU.
- **El +4 % del S25 Ultra** viene de los datos del backend (ver [2.4](#24-limitaciones)).
- **La caché HTTP del Sprint 2 sigue funcionando** en las HU nuevas. Después de guardar, la app vuelve a consultar con `If-None-Match`:
  - en HU08 y HU09 el backend responde 200 con el detalle nuevo, porque el álbum cambió;
  - en HU15, `GET /performerprizes` responde 304 sin cuerpo y `GET /musicians/100` responde 200, porque el músico ahora tiene un álbum más.
- **Escribir en los buscadores no genera peticiones** en HU03 ni en HU15.
- **El segundo toque en «Publicar comentario» no genera otro `POST`** en HU09: hay un solo `POST /albums/103/comments` en los cuatro dispositivos.
- **Las peticiones canceladas siguen igual en ambas fases** (ver [6](#6-hallazgos-que-siguen-abiertos)).

### 3.5 Hilos ➖

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| HU01 Catálogo | **0 %** | 0 % (79 → 79) | 0 % (71 → 71) | +1 % (68 → 69) |
| HU02 Detalle de álbum | **+1 %** | +2 % (80 → 82) | −1 % (80 → 79) | +3 % (71 → 73) |
| HU03 Artistas | **0 %** | −1 % (75 → 74) | +1 % (70 → 71) | 0 % (63 → 63) |
| HU04 Detalle de artista | **−1 %** | −1 % (84 → 83) | −1 % (83 → 82) | 0 % (72 → 72) |
| HU07 Crear álbum | **−2 %** | 0 % (96 → 96) | −5 % (100 → 95) | −2 % (80 → 78) |
| HU08 Agregar canción | **−2 %** | −4 % (94 → 90) | −2 % (88 → 86) | 0 % (77 → 77) |
| HU09 Comentar álbum | **+1 %** | 0 % (94 → 94) | +1 % (85 → 86) | +1 % (75 → 76) |
| HU10 Favoritos | **+3 %** | +2 % (83 → 85) | +4 % (79 → 82) | +1 % (73 → 74) |
| HU15 Álbum a artista | **0 %** | +1 % (93 → 94) | +1 % (85 → 86) | −1 % (81 → 80) |
| **9 HU** | **0 %** | 0 % (86 → 86) | 0 % (82 → 82) | 0 % (73 → 74) |

**Hallazgos**

- **Los hilos no cambian:** 86, 82 y 73 en promedio por HU, en ambas fases.
- **HU07, HU08, HU09 y HU15 son las HU con más hilos** en el S25 Ultra y el Edge 30: de 85 a 100, frente a 70 a 84 en las demás.

## 4. Efecto de cada micro-optimización

| Aviso de Lint | Micro-optimización | Resultado medido en latest | Veredicto |
|---|---|---|:---:|
| *Synthetic Accessor* | `filtrar` pasa a `internal` en `ArtistsUiState` y `CollectorsUiState` | Las pilas que pasan por `access$filtrar` desaparecen en los cuatro dispositivos: en HU03, de 739, 828 y 899 asignaciones en baseline a 0; en las demás HU que filtran, de 14 a 34 a 0. Las asignaciones del filtrado no cambian (mismos objetos y bytes), y la CPU tampoco se mueve: el ahorro es una llamada por filtrado. | ✅ (confirmado en las pilas) |
| *Convert to WebP* | Ilustraciones del inicio de PNG a WebP | Los recursos pesan 232 KB menos (258 → 26 KB). En ejecución no cambia nada: el mapa de bits decodificado mide lo mismo, la memoria gráfica queda igual (+1 % y 0 %) y las asignaciones de `painterResource` coinciden en ambas fases. | Sin efecto en ejecución, como se esperaba |

## 5. Perfil de las HU nuevas: HU08, HU09 y HU15

Cifras de baseline. En latest, los objetos de la app de estas tres HU varían de 0 % a +2 % y los MB asignados de −3 % a +8 %, en los tres dispositivos.

| Indicador | HU08 Agregar canción | HU09 Comentar álbum | HU15 Álbum a artista | Referencia: HU07 Crear álbum |
|---|---|---|---|---|
| Objetos de la app | 678 a 700 | 684 a 1.175 | 897 a 923 | 1.011 a 3.859 |
| MB asignados en total | 15,0 a 16,7 | 15,0 a 17,7 | 15,6 a 16,2 | 20,4 a 34,5 |
| Memoria máxima (MB) | 278 · 220 · 170 | 272 · 217 · 172 | **316 · 250 · 169** | 280 · 245 · 164 |
| Memoria gráfica máxima (MB) | 105 · 58 | 112 · 58 | **146 · 92** | 106 · 87 |
| Peticiones (canceladas) | 12 a 13 (2) | 11 a 12 (2 a 3) | 19 a 21 (3 a 4) | 10 a 53 (1 a 42) |
| Hilos | 77 a 94 | 75 a 94 | 81 a 93 | 80 a 100 |

Las cifras con · son S25 Ultra · Edge 30 · emulador.

**Hallazgos**

- **HU15 es la HU con más memoria del sprint:** 316 MB en el S25 Ultra y 250 MB en el Edge 30, con la memoria gráfica más alta (146 y 92 MB). Coincide con la ventana **Agregar álbum**, que muestra la lista de álbumes con sus portadas sobre el detalle del artista.
- **HU09 crea más objetos de la app que HU08 y HU15** en los teléfonos (1.152 a 1.175). La mayor parte son estados del formulario (`AddCommentUiState`, 104) y lambdas de `AddCommentScreen`; en el emulador se crean 10 estados y 684 objetos.
- **HU08 es la más liviana de las tres** y la más estable entre dispositivos (678 a 700 objetos de la app).
- **Las tres envían un solo `POST`** y luego refrescan el detalle con `If-None-Match`.

## 6. Hallazgos que siguen abiertos

Los cuatro hallazgos del perfilamiento del Sprint 2 se registraron como issues y siguen abiertos. El PR #123 no los toca, así que se ven igual en ambas fases:

| Issue | Hallazgo | Qué se observa en el Sprint 3 |
|---|---|---|
| [#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108) | HU07: vista previa de la portada en cada letra | En el Edge 30, HU07 tiene 53 peticiones y 42 a 43 canceladas, una por cada letra de la URL de la portada. Sigue siendo la HU que más asigna. |
| [#109](https://github.com/dnunezd/IngSoftAppMobile/issues/109) | Consultas que se lanzan dos veces y se cancelan | Ahora también en las HU nuevas, en los tres dispositivos: `GET /albums` se cancela una vez en HU08 y HU09 y una o dos en HU15. Además, `GET /albums/101` y `GET /albums/103` se cancelan una vez en la mayoría de las grabaciones de HU08 y HU09, y `GET /collectors/100/performers` dos veces en HU15 del Edge 30. Siguen las de HU02 (`GET /albums/100`) y HU04 (`GET /albums/100` y `GET /musicians/100`). |
| [#110](https://github.com/dnunezd/IngSoftAppMobile/issues/110) | Portadas al tamaño original | La memoria gráfica sigue siendo la capa más grande en los teléfonos, y HU15, la HU con más portadas en pantalla, es la de más memoria. |
| [#111](https://github.com/dnunezd/IngSoftAppMobile/issues/111) | Imágenes rotas en los datos del backend | Se repiten en ambas fases: en el Edge 30 y el emulador, de 2 a 5 imágenes responden 400 en HU02, HU03, HU04, HU08, HU10 y HU15, y en el S25 Ultra la portada de HU07 responde 404. |

## 7. Conclusión

1. **Las micro-optimizaciones del PR #123 hacen lo que se esperaba, y nada más:**
   - El método puente `access$filtrar` desaparece de todas las pilas de latest, en los cuatro dispositivos.
   - Las ilustraciones del inicio pesan 232 KB menos en el APK.
   - Las dos son mejoras estáticas: el ahorro de una llamada y de tamaño de instalación no se nota en los objetos, la memoria, la CPU ni la red.
2. **No hay regresiones.** Ningún indicador empeora en los tres dispositivos. Las diferencias que aparecen vienen de las condiciones de las grabaciones: duración, estado inicial de la app y datos del backend (ver [2.4](#24-limitaciones)).
3. **Las HU nuevas tienen un costo similar al de las demás,** salvo HU15, la HU con más memoria del sprint por las portadas de la ventana **Agregar álbum**.
4. **No hay riesgo de ANR en ninguna fase:** en los teléfonos, la app usa en promedio entre el 0,7 % y el 4,1 % de la CPU.
5. **Lo que más pesa sigue pendiente:** la vista previa de la portada de HU07 ([#108](https://github.com/dnunezd/IngSoftAppMobile/issues/108)), las consultas que se lanzan dos veces, ahora en más HU ([#109](https://github.com/dnunezd/IngSoftAppMobile/issues/109)), y el tamaño de las portadas ([#110](https://github.com/dnunezd/IngSoftAppMobile/issues/110)).
6. **Para el próximo perfilamiento:**
   - Grabar las dos fases con la misma duración, o comparar el tiempo de CPU en lugar del promedio.
   - Reiniciar la app sin datos en todos los dispositivos, también en el A35, y comprobar la memoria al abrir antes de empezar.
   - Limpiar en el backend lo que dejan HU07 y HU15 antes de cada fase, para que las listas tengan el mismo tamaño.
