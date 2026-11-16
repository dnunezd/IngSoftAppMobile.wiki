# Análisis general del perfilamiento · Vinilos (Sprint 2)

Este documento compara dos versiones de la app en seis historias de usuario (HU01, HU02, HU03, HU04, HU07 y HU10), medidas en cuatro dispositivos Android:

- **baseline:** [release v2.1.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v2.1.0), sin micro-optimizaciones.
- **latest:** `develop` en [`b928042`](https://github.com/dnunezd/IngSoftAppMobile/commit/b928042e7342afb87996eefea510305866b91b5f), con las micro-optimizaciones de los issues [#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97) a [#101](https://github.com/dnunezd/IngSoftAppMobile/issues/101).

> ### 📂 Resultados completos del perfilamiento
>
> **[Abrir la carpeta compartida con los resultados (SharePoint)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgDWd6d1zDehTbhiFewDNDv8Aak9sX0i7pBva4-fLI0ytKQ?e=0ZXPBX)**
>
> Contiene las capturas originales de los cuatro dispositivos, en **baseline** y **latest**, que respaldan cada cifra de este análisis:
>
> - Los archivos `.asdb` de Live Telemetry y Java/Kotlin Allocations, que se abren en Android Studio.
> - Los `connections.json` del Network Inspector.
> - Los pantallazos de cada grabación.

## Contenido

- [Resumen](#resumen)
- [1. Contexto](#1-contexto)
- [2. Método](#2-método)
- [3. Resultados por recurso](#3-resultados-por-recurso)
- [4. Efecto de cada micro-optimización](#4-efecto-de-cada-micro-optimización)
- [5. Oportunidades de mejora e issues sugeridos](#5-oportunidades-de-mejora-e-issues-sugeridos)
- [6. Conclusión](#6-conclusión)
- [📂 Resultados completos (SharePoint)](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgDWd6d1zDehTbhiFewDNDv8Aak9sX0i7pBva4-fLI0ytKQ?e=0ZXPBX)

## Resumen

**Cifras principales de latest frente a baseline.** Un signo − es una reducción.

| Objetos creados por la app | KB asignados por la app | MB asignados en total | KB descargados de la API | Hilos | Memoria al abrir la app |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **−53 %** ✅ | **−60 %** ✅ | **−12 %** ✅ | **−9 %** ✅ | **−4 %** ✅ | **+8 %** ⚠️ |

**Leyenda:**

- ✅ **mejora:** el cambio va en la misma dirección en los tres dispositivos y es de al menos 3 %.
- ⚠️ **costo o empeoramiento:** igual que el anterior, pero en contra.
- ➖ **sin cambio apreciable:** los dispositivos no coinciden, o el cambio es menor al 3 %.

La columna **Cambio** es el promedio de los tres dispositivos con datos comparables: S25 Ultra, Edge 30 y el emulador Pixel 8 (ver [2.3](#23-cómo-se-calculan-las-cifras)).

| Recurso | Indicador | Cambio | S25 Ultra · Edge 30 · emulador | Resultado | Causa |
|---|---|:---:|:---:|:---:|---|
| **RAM: asignaciones** | Objetos creados por el código de la app | **−53 %** | −52 % · −53 % · −54 % | ✅ | Imagen genérica liviana ([#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97)) y compilador de Compose de Kotlin 2 ([#96](https://github.com/dnunezd/IngSoftAppMobile/pull/96)) |
| | KB asignados por el código de la app | **−60 %** | −60 % · −61 % · −59 % | ✅ | Igual |
| | Objetos asignados en total, incluido el framework | **−15 %** | −21 % · −8 % · −17 % | ✅ | Lo que deja de crear la app; la baja se concentra en HU03 y HU07 |
| | MB asignados en total | **−12 %** | −17 % · −11 % · −7 % | ✅ | Igual |
| | KB asignados por Jetpack Compose | **−32 %** | −38 % · −24 % · −34 % | ✅ | Portada como un solo `AsyncImage` ([#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97)) y *strong skipping* ([#96](https://github.com/dnunezd/IngSoftAppMobile/pull/96)) |
| | KB asignados por OkHttp, Okio y Retrofit | **+37 %** | +34 % · +33 % · +43 % | ⚠️ | Caché HTTP ([#99](https://github.com/dnunezd/IngSoftAppMobile/issues/99)) y OkHttp 5: unos 160 a 200 KB más |
| | Recolecciones de basura | **−3 %** | 0 % · +8 % · −17 % | ➖ | |
| **RAM: memoria del proceso** | Memoria al abrir la app | **+8 %** (+6 a +12 MB) | +8 % · +6 % · +9 % | ⚠️ | Más código cargado (capa de código +12 %): librerías nuevas ([#96](https://github.com/dnunezd/IngSoftAppMobile/pull/96)) y Room en cinco pantallas más ([#93](https://github.com/dnunezd/IngSoftAppMobile/pull/93)) |
| | Memoria máxima del recorrido | **+4 %** | +6 % · +3 % · +4 % | ⚠️ | El mismo costo fijo del arranque |
| | Crecimiento durante el recorrido | **−5 %** | +2 % · 0 % · −18 % | ➖ | No hay fuga |
| **CPU** | CPU promedio de la app | **−7 %** (1,8 % → 1,6 %) | +7 % · 0 % · −27 % | ➖ | La app ya usaba menos del 3 % |
| | Pico de CPU de la app | **+24 %** | +13 % · +14 % · +45 % | ⚠️ | Por confirmar: es un solo instante por grabación y sube en unas HU y baja en otras |
| | Trabajo de los repositorios en el hilo principal | **Ya no ocurre** | Igual en los tres | ✅ | `Dispatchers.Default` ([#92](https://github.com/dnunezd/IngSoftAppMobile/pull/92)): prevención de ANR |
| **Red** | KB descargados de la API | **−9 %** | −11 % · −8 % · −8 % | ✅ | Caché HTTP ([#99](https://github.com/dnunezd/IngSoftAppMobile/issues/99)) |
| | KB de la API al volver a abrir un detalle | **−17 %** (HU02) · **−23 %** (HU10) | HU02: −16 % · −17 % · −17 %; HU10: −24 % · −23 % · −23 % | ✅ | Igual: el backend responde 304 sin cuerpo |
| | Peticiones | **−4 %** | −7 % · 0 % · −6 % | ➖ | |
| | KB totales, incluidas las portadas | **−1 %** | −1 % · 0 % · −1 % | ➖ | El 97 % son portadas de hosts externos |
| | Peticiones canceladas | **−6 %** | −18 % · 0 % · 0 % | ➖ | Pendiente (ver [5.1](#51-hu07-vista-previa-de-la-portada-en-cada-letra-prioridad-alta) y [5.2](#52-consultas-que-se-lanzan-dos-veces-prioridad-media)) |
| **Hilos y fluidez** | Hilos | **−4 %** | −3 % · −6 % · −4 % | ✅ | En HU07 bajan entre 9 % y 10 % |
| | Cuadros lentos (solo Edge 30) | **+0,2 puntos** (9,6 % → 9,8 %) | Solo Edge 30 | ➖ | HU07 sigue en 21 % |

**En pocas palabras:**

- **Mejora:**
  - **Asignaciones:** el código de la app crea la mitad de los objetos, y Compose asigna un tercio menos de KB.
  - **Red:** las consultas repetidas responden 304 sin cuerpo.
  - **Hilos:** se usan algunos menos.
  - **ANR:** el trabajo de los repositorios sale del hilo principal.
- **No cambia:** la CPU promedio, que ya era baja; la memoria gráfica; y los cuadros lentos.
- **Costo:**
  - La app arranca con 6 a 12 MB más de memoria, por el código de las librerías nuevas y de Room.
  - La red asigna unos 200 KB más por la caché HTTP.
  - Se acepta a cambio de usar la app sin conexión ([#93](https://github.com/dnunezd/IngSoftAppMobile/pull/93)) y de no volver a descargar lo que no cambió ([#99](https://github.com/dnunezd/IngSoftAppMobile/issues/99)).
- **Pendiente:** HU07 sigue siendo la HU más costosa en red, asignaciones, hilos y cuadros lentos. La vista previa de la portada pide la imagen cada vez que se escribe una letra de la URL (ver [5.1](#51-hu07-vista-previa-de-la-portada-en-cada-letra-prioridad-alta)).

## 1. Contexto

### 1.1 Versiones comparadas

| | baseline | latest |
|---|---|---|
| Código | Tag [`v2.1.0`](https://github.com/dnunezd/IngSoftAppMobile/tree/v2.1.0), commit [`dd34c8f`](https://github.com/dnunezd/IngSoftAppMobile/commit/dd34c8f00559ae140421735626ff4dbce76d5b6f) | Rama [`develop`](https://github.com/dnunezd/IngSoftAppMobile/tree/develop), commit [`b928042`](https://github.com/dnunezd/IngSoftAppMobile/commit/b928042e7342afb87996eefea510305866b91b5f) |
| APK | `vinilos-v2.1.0-perf-depurable.apk`, adjunto al [release v2.1.0](https://github.com/dnunezd/IngSoftAppMobile/releases/tag/v2.1.0) | Compilado por cada integrante con `assemblePerf -PperfDepurable` desde `b928042` |
| Variante | `perf` (`com.example.vinilos.perf`), depurable | Igual |
| Toolchain | Kotlin 1.9, AGP 8.6, Compose BOM 2024.04, Retrofit 2.9 / OkHttp 4, targetSdk 34 | Kotlin 2.4, AGP 9.5, Compose BOM 2026.09, Retrofit 3 / OkHttp 5, targetSdk 37 |
| Diferencias | [Comparación `v2.1.0...b928042`](https://github.com/dnunezd/IngSoftAppMobile/compare/v2.1.0...b928042e7342afb87996eefea510305866b91b5f) | |

### 1.2 Micro-optimizaciones aplicadas

El perfilamiento de baseline mostró cinco costos que se repetían. Se registraron como issues el 15/11/2026 y se resolvieron en el PR [#95](https://github.com/dnunezd/IngSoftAppMobile/pull/95):

| Issue | Problema en baseline | Cambio en latest | Recurso |
|---|---|---|---|
| [#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97) | Cada portada y cada avatar decodificaban una ilustración de 852×480 px como imagen de espera, aunque la imagen real cargara bien | Un ícono vectorial liviano sobre fondo neutro, en un solo `AsyncImage` | RAM |
| [#98](https://github.com/dnunezd/IngSoftAppMobile/issues/98) | Cada consulta exitosa reescribía en Room todo lo guardado, aunque no hubiera cambiado | Se escriben solo las filas nuevas o modificadas; si nada cambió, no se escribe | RAM |
| [#99](https://github.com/dnunezd/IngSoftAppMobile/issues/99) | Sin caché HTTP, cada consulta repetida descargaba el cuerpo completo | Caché HTTP de 10 MiB, revalidada con `ETag` en cada `GET` | Red |
| [#100](https://github.com/dnunezd/IngSoftAppMobile/issues/100) | Después de crear un álbum, el catálogo esperaba un `GET /albums` completo para mostrarlo | El álbum que devuelve el `POST` se muestra de inmediato | Red y fluidez |
| [#101](https://github.com/dnunezd/IngSoftAppMobile/issues/101) | `Conversores` creaba un `TypeToken` de Gson en cada lectura de Room | El `Type` de cada lista se crea una sola vez | RAM |

### 1.3 Otros cambios incluidos en latest

| PR | Cambio | Efecto esperado |
|---|---|---|
| [#92](https://github.com/dnunezd/IngSoftAppMobile/pull/92) | Repositorios como interfaces, con un `CoroutineDispatcher` inyectado (`Dispatchers.Default`) | CPU: conversiones, ordenamientos y validación de fechas fuera del hilo principal (prevención de ANR) |
| [#93](https://github.com/dnunezd/IngSoftAppMobile/pull/93) | Room para coleccionistas, detalle de álbum, artistas, detalle de artista y favoritos | Uso sin conexión. Agrega lecturas y escrituras en la base local |
| [#96](https://github.com/dnunezd/IngSoftAppMobile/pull/96) | Correcciones de Inspect Code y actualización del toolchain y las librerías | Todos los recursos, de forma indirecta |

> **Atribución.** latest suma los cuatro PR, así que ninguna diferencia se puede atribuir a un solo cambio. En particular, el compilador de Compose de Kotlin 2 (#96) recuerda las lambdas automáticamente (*strong skipping*), y eso explica parte de la baja de objetos de la app (ver [3.1](#31-ram-asignaciones-de-memoria-)).

### 1.4 Dispositivos

| Dispositivo | Tipo | Android | SoC / RAM | Pantalla | Grabación baseline | Grabación latest |
|---|---|---|---|---|---|---|
| Samsung Galaxy S25 Ultra | Físico, gama alta | 17 (API 37) | Snapdragon 8 Elite / 12 GB | 1080x2340, 120 Hz | 14/11, 5:06–5:58 p. m. | 15/11, 2:13–2:51 p. m. |
| Motorola Edge 30 | Físico, gama media alta | 14 (API 34) | Snapdragon 778G+ / 8 GB | 1080x2400, 60 Hz | 14/11, 4:40–6:35 p. m. | 15/11, 4:50–5:40 p. m. |
| Samsung Galaxy A35 5G | Físico, gama media | 16 (API 36) | Exynos 1380 / 8 GB | 1080x2340 | 14/11, 8:09–9:41 p. m. | 15/11, 10:16–11:07 a. m. |
| Pixel 8 (AVD) | **Emulador** sobre un Mac M1 Pro | 14 (API 34) | 4 núcleos virtuales / 2 GB | 1080x2400, 60 Hz | 14/11, 6:31–7:13 p. m. | 15/11, 8:13–9:04 a. m. |

- Se cumple el mínimo de **tres dispositivos físicos**.
- El emulador es una referencia adicional: no reporta la memoria gráfica y su CPU es la del Mac.
- Todos usaron BackVynils local en Docker, conectado con `adb reverse tcp:3000`.

### 1.5 Recorridos por HU

Cada paso es una acción seguida de 5 s de espera, según la [guía manual de perfilamiento](https://github.com/dnunezd/IngSoftAppMobile/blob/feature/perfilamiento-automatizado/docs/performance/guia-manual.md):

| HU | Recorrido |
|---|---|
| HU01 · Catálogo de álbumes | Entrar como Visitante, **Ver álbumes**, bajar hasta el final y volver al inicio |
| HU02 · Detalle de álbum | Abrir **Buscando América**, bajar hasta los comentarios, volver al catálogo y **abrirlo otra vez** |
| HU03 · Artistas | **Ver artistas**, buscar `Queen` y luego `Juan` (sin coincidencias), y borrar la búsqueda |
| HU04 · Detalle de artista | Abrir **Rubén Blades**, bajar a su discografía, abrir **Buscando América** y volver dos veces |
| HU07 · Crear álbum | Entrar como Coleccionista (Manolo Bellon), **Crear álbum**, llenar el formulario (con la URL de la portada) y guardar |
| HU10 · Favoritos | Entrar como Coleccionista, abrir **Queen**, **Agregar Favorito**, volver y **abrirlo otra vez** |

HU02 y HU10 vuelven a abrir un detalle ya visto. Por eso son las HU donde se ve la caché HTTP.

## 2. Método

### 2.1 Capturas

Por cada HU y fase se hicieron dos grabaciones del mismo recorrido, con tres capturas en total:

| Captura | Herramienta de Android Studio | Qué mide |
|---|---|---|
| `live-telemetry` | View Live Telemetry | CPU, memoria por capa, hilos y recolecciones de basura |
| `connections` | Network Inspector, en la misma grabación | Peticiones, códigos de respuesta y tamaños |
| `track-memory` | Java/Kotlin Allocations, en una segunda grabación | Objetos y bytes asignados, por clase |

Antes de cada grabación, la app se reinicia sin datos (`pm clear`).

> 📂 **Resultados completos:** las capturas de los cuatro dispositivos, en baseline y latest, están en la **[carpeta compartida del perfilamiento](https://uniandes-my.sharepoint.com/:f:/g/personal/ma_morap1_uniandes_edu_co/IgDWd6d1zDehTbhiFewDNDv8Aak9sX0i7pBva4-fLI0ytKQ?e=0ZXPBX)**, organizadas como `<integrante>--<dispositivo>/HUxx/<fase>/`.

### 2.2 Indicadores

Las cifras salen de leer directamente los 96 `.asdb` y los 48 `connections.json`, con el mismo procedimiento para todos los dispositivos:

| Indicador | Cómo se obtiene |
|---|---|
| Objetos y KB de la app | Asignaciones de clases del paquete `com.example.vinilos` durante el recorrido |
| Objetos y MB totales | Todas las asignaciones durante el recorrido, incluidas las del framework |
| Memoria al abrir la app y máxima | Memoria total del proceso: primera muestra y máximo de la grabación |
| Crecimiento durante el recorrido | Memoria máxima menos memoria al abrir la app |
| CPU promedio y pico | Uso de la app sobre la capacidad total del equipo, en cada muestra |
| Hilos | Hilos distintos de la app durante la grabación |
| KB de la API | Respuestas de `localhost:3000`; una respuesta 304 cuenta 0 KB |
| Cuadros lentos | `dumpsys gfxinfo` al final de la grabación (solo en el Edge 30) |

### 2.3 Cómo se calculan las cifras

- **Cambio:** `(latest − baseline) / baseline`, calculado en cada dispositivo. La columna **Cambio** de las tablas es el promedio de los tres dispositivos con datos comparables (S25 Ultra, Edge 30 y emulador).
- **Celdas por dispositivo:** muestran el porcentaje y, entre paréntesis, el valor baseline → latest.
- **Fila «6 HU»:** suma las seis HU en conteos y KB, y las promedia en memoria, CPU e hilos.
- **El A35 no entra en el promedio** (ver [2.4](#24-limitaciones)). Solo se muestran sus asignaciones, como referencia.
- **Mejora o costo real:** el cambio va en la misma dirección en los tres dispositivos y es de al menos 3 %. Si no, se considera variación entre grabaciones (➖).

### 2.4 Limitaciones

1. **Una sola grabación por fase.** No se puede medir cuánto varía una misma HU entre corridas. Por eso se exige que el cambio coincida en los tres dispositivos.
2. **Las grabaciones no duran lo mismo.** En el Edge 30, por ejemplo, HU01 duró 264 s en baseline y 187 s en latest. Por eso se compara la CPU promedio y el pico, no el tiempo total de CPU.
3. **El A35 no reinició la app sin datos antes de cada grabación.**
   - En latest, las primeras consultas ya responden 304. HU01 tiene una sola petición y HU02 no incluye el catálogo.
   - La memoria al abrir la app en HU10 es de 305 MB en latest, frente a 113 MB en baseline.
   - Sus datos de memoria y red no son comparables.
4. **Los recorridos no fueron idénticos.**
   - **HU07:** en el Edge 30, la URL de la portada se escribió letra por letra con UI Automator; en los demás se escribió a mano o se pegó. Por eso el conteo de objetos de HU07 varía tanto entre dispositivos (de 1.768 a 6.780 en baseline), aunque el porcentaje de cambio es parecido.
   - **HU01 en el emulador:** en baseline se lanzó un `GET /albums` extra, 4 s después del primero y sin volver a descargar las portadas. Coincide con «deslizar para actualizar», que la guía advierte en el paso 4. No es efecto de la app, así que se excluye de las cifras de red.
5. **Los backends no tenían los mismos datos.**
   - La foto de Rubén Blades responde 200 en 500 px en el S25 Ultra y 400 en 800 px en los demás.
   - En HU07, cada integrante usó una URL de portada distinta.
6. **Entregables por completar.**
   - El `dispositivo.txt` del A35 es la salida cruda de adb.
   - El `dispositivo.txt` del S25 Ultra describe solo baseline.

## 3. Resultados por recurso

### 3.1 RAM: asignaciones de memoria ✅

**Objetos de clases `com.example.vinilos` creados durante el recorrido**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) | A35 (referencia) |
|---|:---:|---|---|---|---|
| HU01 Catálogo | **−46 %** | −40 % (290 → 174) | −40 % (290 → 174) | −59 % (420 → 174) | −20 % (294 → 235) |
| HU02 Detalle de álbum | **−51 %** | −51 % (834 → 409) | −51 % (836 → 413) | −51 % (841 → 411) | −39 % (364 → 223) |
| HU03 Artistas | **−54 %** | −42 % (551 → 318) | −42 % (551 → 318) | −78 % (551 → 121) | −43 % (508 → 290) |
| HU04 Detalle de artista | **−56 %** | −55 % (839 → 376) | −55 % (841 → 378) | −59 % (840 → 345) | −57 % (710 → 303) |
| HU07 Crear álbum | **−53 %** | −55 % (4.936 → 2.224) | −56 % (6.780 → 3.017) | −47 % (1.768 → 935) | −49 % (2.393 → 1.220) |
| HU10 Favoritos | **−50 %** | −49 % (1.164 → 592) | −51 % (1.220 → 593) | −51 % (1.180 → 583) | −44 % (908 → 513) |
| **6 HU** | **−53 %** | −52 % (8.614 → 4.093) | −53 % (10.518 → 4.893) | −54 % (5.600 → 2.569) | −46 % (5.177 → 2.784) |

**Asignaciones totales, incluido el framework (objetos · MB)**

| HU | Cambio en objetos | Cambio en MB | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|:---:|---|---|---|
| HU01 | **0 %** | **0 %** | +1 % · −4 % | +24 % · +15 % | −25 % · −12 % |
| HU02 | **−2 %** | **0 %** | −3 % · −2 % | +4 % · −2 % | −7 % · +4 % |
| HU03 | **−45 %** | **−37 %** | −36 % · −28 % | −39 % · −36 % | −60 % · −48 % |
| HU04 | **−6 %** | **−5 %** | −5 % · −12 % | −4 % · −9 % | −9 % · +5 % |
| HU07 | **−18 %** | **−14 %** | −32 % · −26 % | −9 % · −13 % | −12 % · −4 % |
| HU10 | **−2 %** | **−4 %** | −5 % · −4 % | −1 % · −9 % | +1 % · +2 % |
| **6 HU** | **−15 %** | **−12 %** | −21 % · −17 % (2.233 k → 1.754 k · 87 → 72 MB) | −8 % · −11 % (2.519 k → 2.322 k · 95 → 84 MB) | −17 % · −7 % (1.583 k → 1.309 k · 64 → 60 MB) |

**Asignaciones por origen, seis HU (objetos · KB)**

| Origen | Cambio en objetos | Cambio en KB | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|:---:|---|---|---|
| Jetpack Compose (`androidx.compose`) | **−28 %** | **−32 %** | −40 % · −38 % (25,0 → 15,6 MB) | −5 % · −24 % (27,3 → 20,7 MB) | −38 % · −34 % (18,0 → 11,9 MB) |
| Imágenes de espera (`BitmapPainter`) | **−74 %** | | −70 % (305 → 91) | −78 % (326 → 71) | −74 % (266 → 70) |
| Coil | **−8 %** | **−8 %** | −6 % · −6 % | −5 % · −5 % | −13 % · −14 % |
| Gson | **0 %** | **−2 %** | +2 % · −1 % | +2 % · −1 % | −2 % · −5 % |
| OkHttp, Okio y Retrofit | **+27 %** | **+37 %** | +26 % · +34 % (475 → 637 KB) | +23 % · +33 % (610 → 814 KB) | +33 % · +43 % (422 → 603 KB) |
| Room y SQLite | **+486 %** | **+777 %** | +318 % · +477 % (10 → 56 KB) | +318 % · +477 % (10 → 56 KB) | +822 % · +1.378 % (10 → 149 KB) |


**Hallazgos**

- **La mejora es reproducible.** En HU02, HU03, HU04 y HU10, los conteos coinciden casi exactamente entre dispositivos (836, 834 y 841 en HU02). El costo depende del código, no del hardware, así que la baja se debe a la app.
- **Qué desaparece:**
  - Las lambdas de Compose que se creaban por cada tarjeta y en cada recomposición: `TarjetaAlbum`, `FilaArtista`, `FilaAlbum`, y `CampoOpciones`/`CampoTexto` en HU07.
  - Las imágenes de espera de las portadas: `BitmapPainter` baja un 74 %, reemplazado por el ícono vectorial `IconoCentrado` ([#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97)).
- **Compose concentra la mejora.** Es el origen que más asigna, y baja un **32 % en KB**: de 6 a 9 MB menos por dispositivo. Eso explica la mayor parte de la baja del total. Influyen dos cosas:
  - La portada pasa a ser un solo `AsyncImage`, en lugar de un `Box` con un ícono debajo ([#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97)).
  - El compilador de Compose de Kotlin 2 recuerda las lambdas ([#96](https://github.com/dnunezd/IngSoftAppMobile/pull/96)).
- **Qué aparece: más red y Room.**
  - OkHttp, Okio y Retrofit asignan **+37 % en KB** (unos 160 a 200 KB más), por la caché HTTP y OkHttp 5.
  - Room y SQLite multiplican sus objetos, porque guardan cinco pantallas más ([#93](https://github.com/dnunezd/IngSoftAppMobile/pull/93)). En valor absoluto sigue siendo poco: de 10 a 56–149 KB.
  - Por eso, en las consultas simples (HU01, HU02, HU04 y HU10), el total casi no cambia: lo que deja de crear Compose se compensa con lo nuevo.
  - Son objetos de vida corta, así que las recolecciones de basura no aumentan.
- **HU07 es la HU que más asigna:** de 0,5 a 1,1 millones de objetos y de 19 a 37 MB por recorrido.

### 3.2 RAM: memoria del proceso ⚠️ (costo fijo aceptado)

**Memoria total del proceso, al abrir la app · máxima del recorrido (MB)**

| HU | Cambio al abrir | Cambio en el máximo | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|:---:|---|---|---|
| HU01 | **+7 %** | **+2 %** | +6 % (154 → 164) · +2 % (254 → 259) | +6 % (104 → 110) · +4 % (190 → 198) | +9 % (114 → 124) · 0 % (145 → 145) |
| HU02 | **+7 %** | **+5 %** | +8 % (154 → 166) · +6 % (259 → 276) | +5 % (104 → 109) · +2 % (200 → 204) | +9 % (113 → 124) · +7 % (141 → 151) |
| HU03 | **+8 %** | **+4 %** | +9 % (148 → 162) · +5 % (238 → 250) | +6 % (104 → 110) · 0 % (193 → 192) | +9 % (113 → 123) · +8 % (120 → 131) |
| HU04 | **+10 %** | **+6 %** | +14 % (149 → 170) · +8 % (249 → 269) | +7 % (104 → 112) · +4 % (194 → 201) | +10 % (112 → 123) · +6 % (136 → 144) |
| HU07 | **+9 %** | **+5 %** | +10 % (153 → 168) · +6 % (245 → 259) | +7 % (104 → 111) · +8 % (228 → 246) | +9 % (112 → 122) · +2 % (148 → 150) |
| HU10 | **+5 %** | **+4 %** | 0 % (158 → 157) · +7 % (251 → 267) | +5 % (104 → 109) · +2 % (200 → 204) | +10 % (112 → 123) · +3 % (137 → 141) |
| **6 HU** | **+8 %** | **+4 %** | +8 % (153 → 165) · +6 % (249 → 263) | +6 % (104 → 110) · +3 % (201 → 208) | +9 % (113 → 123) · +4 % (138 → 144) |

**Por capa de memoria (promedio de los máximos de las seis HU)**

| Capa | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) | Resultado |
|---|:---:|---|---|---|:---:|
| Código (dex, `.so` y recursos cargados) | **+12 %** | +21 % (53,3 → 64,4 MB) | +9 % (52,5 → 57,3 MB) | +6 % (10,7 → 11,3 MB) | ⚠️ |
| Java | **−4 %** | +1 % (25,6 → 25,9 MB) | −6 % (26,1 → 24,6 MB) | −8 % (22,8 → 21,0 MB) | ➖ |
| Nativa | **−1 %** | +11 % (32,8 → 36,3 MB) | −3 % (37,1 → 36,0 MB) | −11 % (39,1 → 34,9 MB) | ➖ |
| Gráfica | **+1 %** | +1 % (109,3 → 109,9 MB) | +1 % (58,7 → 59,5 MB) | no la reporta | ➖ |
| Otros | **+6 %** | −1 % (32,8 → 32,5 MB) | +4 % (30,4 → 31,5 MB) | +15 % (64,4 → 74,2 MB) | ➖ |
| Crecimiento durante el recorrido | **−5 %** | +2 % (96,5 → 98,8 MB) | 0 % (97,0 → 97,4 MB) | −18 % (25,1 → 20,5 MB) | ➖ |

**Hallazgos**

- **latest arranca con 6 a 12 MB más (+8 %),** y la diferencia está en la capa de **código** (+12 %): latest carga más bibliotecas y más grandes (Compose BOM 2026, OkHttp 5, Room en cinco pantallas más). Las capas Java y nativa no crecen.
- **No es una fuga.** El crecimiento durante el recorrido es el mismo en ambas fases (−5 %, sin una dirección común), así que la diferencia es un costo fijo del arranque.
- **La memoria gráfica es la capa más grande en los teléfonos:** 44 % del máximo en el S25 Ultra (109 de 249 MB) y 29 % en el Edge 30 (59 de 201 MB). Depende de la resolución de la pantalla y de las portadas decodificadas, no del código Kotlin. Por eso las micro-optimizaciones de objetos no bajan la memoria total.
- **El heap Java es pequeño y estable:** de 21 a 26 MB en promedio, en ambas fases.
- **HU07 en el Edge 30 es la HU que más crece:** de 104 a 228–246 MB, más de 120 MB durante el formulario.

### 3.3 CPU ➖

**CPU de la app por HU (promedio · pico)**

| HU | Cambio en el promedio | Cambio en el pico | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|:---:|---|---|---|
| HU01 | **−13 %** | **+24 %** | +18 % (1,2 → 1,5 %) · +5 % (22 → 23 %) | +19 % (0,6 → 0,7 %) · +23 % (28 → 35 %) | −75 % (5,2 → 1,3 %) · +45 % (48 → 70 %) |
| HU02 | **+27 %** | **+7 %** | −4 % (1,8 → 1,8 %) · +12 % (20 → 23 %) | +22 % (0,8 → 0,9 %) · +9 % (28 → 31 %) | +63 % (1,6 → 2,7 %) · +1 % (48 → 48 %) |
| HU03 | **−36 %** | **−6 %** | −9 % (1,6 → 1,4 %) · −8 % (24 → 22 %) | −39 % (1,9 → 1,1 %) · −4 % (25 → 24 %) | −59 % (2,5 → 1,0 %) · −5 % (33 → 32 %) |
| HU04 | **+7 %** | **−1 %** | +23 % (1,3 → 1,5 %) · +17 % (21 → 24 %) | +19 % (0,9 → 1,1 %) · −10 % (28 → 25 %) | −21 % (2,2 → 1,7 %) · −9 % (38 → 35 %) |
| HU07 | **+2 %** | **+8 %** | +1 % (1,9 → 2,0 %) · +15 % (23 → 27 %) | −1 % (1,9 → 1,9 %) · +1 % (30 → 31 %) | +7 % (2,3 → 2,5 %) · +8 % (38 → 41 %) |
| HU10 | **+20 %** | **−1 %** | +35 % (1,2 → 1,6 %) · −2 % (22 → 22 %) | +27 % (1,0 → 1,3 %) · −1 % (25 → 25 %) | −2 % (1,9 → 1,9 %) · +1 % (37 → 37 %) |
| **6 HU** | **−7 %** | **+24 %** | +7 % (1,5 → 1,6 %) · +13 % (24 → 27 %) | 0 % (1,2 → 1,2 %) · +14 % (30 → 35 %) | −27 % (2,6 → 1,9 %) · +45 % (48 → 70 %) |

**Hallazgos**

- **CPU promedio: sin cambio.** La app usa menos del 3 % en promedio, así que una décima de punto ya es un 10 a 30 % relativo. Los cambios van en direcciones distintas según la HU y el dispositivo.
- **Pico: algo más alto en latest, por confirmar.**
  - Sube en los tres dispositivos en el total de las seis HU.
  - Por HU, sube en HU01, HU02 y HU07, y baja en HU03, HU04 y HU10.
  - El pico es una sola muestra por grabación y coincide con abrir pantallas y decodificar portadas, así que hay que confirmarlo repitiendo las grabaciones. No mueve el promedio.
- **No hay riesgo de ANR en ninguna fase.** El hilo principal no se satura en ninguna HU. Con [#92](https://github.com/dnunezd/IngSoftAppMobile/pull/92), el trabajo de los repositorios corre en `Dispatchers.Default`. Es una prevención: con los pocos datos del backend de ejemplo no alcanza a notarse en la CPU.

### 3.4 Red ✅

**KB descargados de la API por HU**

| HU | Cambio | Respuestas 304 | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|:---:|---|---|---|
| HU01 | **0 %** | 0 → 0 | 0 % (4,8 → 4,8) | 0 % (4,6 → 4,6) | 0 % (4,6 → 4,6) (*) |
| HU02 | **−17 %** | **0 → 1** | −16 % (7,1 → 6,0) | −17 % (6,9 → 5,7) | −17 % (6,9 → 5,7) |
| HU03 | **0 %** | 0 → 0 | 0 % (3,5 → 3,5) | 0 % (3,4 → 3,4) | 0 % (3,4 → 3,4) |
| HU04 | **0 %** | 0 → 0 | 0 % (7,0 → 7,0) | 0 % (6,9 → 6,9) | 0 % (6,9 → 6,9) |
| HU07 | **−3 %** | 0 → 0 | −9 % (12,4 → 11,3) | 0 % (11,4 → 11,4) | 0 % (11,2 → 11,2) |
| HU10 | **−23 %** | **0 → 2** | −24 % (10,7 → 8,1) | −23 % (10,8 → 8,3) | −23 % (10,8 → 8,3) |
| **6 HU** | **−9 %** | **0 → 3** | −11 % (45,6 → 40,8) | −8 % (43,9 → 40,3) | −8 % (43,7 → 40,1) (*) |

(*) Sin el `GET /albums` extra del recorrido de baseline en el emulador (ver [2.4](#24-limitaciones)). Con él, HU01 daría −50 % (9,2 → 4,6 KB) y el total −17 %.

**Peticiones y tráfico total (seis HU)**

| Indicador | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| Peticiones | **−4 %** | −7 % (68 → 63) | 0 % (109 → 109) | −6 % (63 → 59) |
| Peticiones canceladas | **−6 %** | −18 % (11 → 9) | 0 % (54 → 54) | 0 % (8 → 8) |
| KB totales, incluidas las portadas | **−1 %** | −1 % (1.927 → 1.905) | 0 % (1.685 → 1.682) | −1 % (1.629 → 1.612) |

**Hallazgos**

- **La caché HTTP funciona** ([#99](https://github.com/dnunezd/IngSoftAppMobile/issues/99)). Al volver a abrir un detalle, la app pregunta con `If-None-Match` y el backend responde **304 sin cuerpo**: `GET /albums/100` en HU02, y `GET /bands/101` y `GET /performerprizes` en HU10. Pasa en los cuatro dispositivos.
- **El ahorro en KB es pequeño en este backend**, porque cada respuesta de la API pesa pocos KB (la de `GET /albums` pesa unos 5 KB). Con más datos, en redes lentas o con el backend desplegado en Render, el ahorro sería mayor.
- **El tráfico total casi no cambia (−1 %).** El 97 % de los bytes son las portadas, que vienen de hosts externos: pinimg, wikimedia, shopify y udiscovermusic. Las micro-optimizaciones no tocan esa parte (ver [5.3](#53-tamaño-de-las-portadas-prioridad-media)).
- **Las peticiones canceladas siguen igual en ambas fases** (aparecen con código −1 en el Network Inspector):
  - En HU07 hay una por cada letra de la URL de la portada (ver [5.1](#51-hu07-vista-previa-de-la-portada-en-cada-letra-prioridad-alta)).
  - `GET /albums/100` en HU02 y `GET /collectors/100/performers` en HU10 se lanzan dos o tres veces (ver [5.2](#52-consultas-que-se-lanzan-dos-veces-prioridad-media)).

### 3.5 Hilos y fluidez ✅ / ➖

**Hilos de la app**

| HU | Cambio | S25 Ultra | Edge 30 | Pixel 8 (emu) |
|---|:---:|---|---|---|
| HU01 | **−3 %** | 0 % (80 → 80) | −5 % (76 → 72) | −4 % (72 → 69) |
| HU02 | **−5 %** | −4 % (84 → 81) | −8 % (87 → 80) | −3 % (73 → 71) |
| HU03 | **−4 %** | −2 % (80 → 78) | −4 % (74 → 71) | −6 % (63 → 59) |
| HU04 | **−3 %** | 0 % (83 → 83) | −5 % (88 → 84) | −3 % (71 → 69) |
| HU07 | **−9 %** | −9 % (106 → 96) | −9 % (112 → 102) | −10 % (84 → 76) |
| HU10 | **−2 %** | −2 % (86 → 84) | −5 % (84 → 80) | 0 % (72 → 72) |
| **6 HU** | **−4 %** | −3 % (86,5 → 83,7) | −6 % (86,8 → 81,5) | −4 % (72,5 → 69,3) |

**Cuadros lentos** (solo en el Edge 30, con `dumpsys gfxinfo`; el cambio está en puntos porcentuales)

| HU | Cambio | baseline → latest |
|---|:---:|---|
| HU01 | **−0,3** | 7,27 % → 6,96 % |
| HU02 | **−1,5** | 6,85 % → 5,39 % |
| HU03 | **+2,1** | 9,44 % → 11,52 % |
| HU04 | **−1,4** | 7,21 % → 5,86 % |
| HU07 | **+0,3** | 21,45 % → 21,79 % |
| HU10 | **+1,8** | 5,12 % → 6,95 % |
| **6 HU** | **+0,2** | 9,6 % → 9,8 % |

**Hallazgos**

- **Hilos:** latest usa un **4 % menos**, con bajas en 15 de las 18 combinaciones de HU y dispositivo y ninguna subida. La baja es mayor en HU07: entre 9 % y 10 %.
- **Cuadros lentos:** sin tendencia. Unas HU suben y otras bajan, y el promedio queda igual. HU07 sigue en **21 %**, la peor de todas.

## 4. Efecto de cada micro-optimización

| Issue | Micro-optimización | Resultado medido en latest | Veredicto |
|---|---|---|:---:|
| [#97](https://github.com/dnunezd/IngSoftAppMobile/issues/97) | Imagen genérica liviana | Las imágenes de espera (`BitmapPainter`) bajan **−74 %** (305 → 91, 326 → 71 y 266 → 70). Contribuye a la baja de **−53 %** en objetos de la app ([3.1](#31-ram-asignaciones-de-memoria-)). La memoria gráfica no cambia, porque la dominan las portadas reales. | ✅ |
| [#98](https://github.com/dnunezd/IngSoftAppMobile/issues/98) | Escribir en Room solo lo que cambió | No se puede aislar en estas capturas. Room asigna más en latest porque guarda cinco pantallas más ([#93](https://github.com/dnunezd/IngSoftAppMobile/pull/93)), y el ahorro de escrituras queda dentro de esa cifra. | Sin medición directa |
| [#99](https://github.com/dnunezd/IngSoftAppMobile/issues/99) | Caché HTTP revalidada | **304 sin cuerpo** al volver a abrir un detalle (0 → 3). **−17 %** de KB de la API en HU02, **−23 %** en HU10 y **−9 %** en total ([3.4](#34-red-)). | ✅ |
| [#100](https://github.com/dnunezd/IngSoftAppMobile/issues/100) | Álbum creado sin esperar `GET /albums` | No se mide en estas capturas: el beneficio es de tiempo percibido. El `GET /albums` posterior sigue ocurriendo, como estaba previsto, para revalidar lo que ya se muestra. | Sin medición directa |
| [#101](https://github.com/dnunezd/IngSoftAppMobile/issues/101) | `TypeToken` de Gson creados una sola vez | Incluido en la baja de objetos. No se puede aislar. | Sin medición directa |

## 5. Oportunidades de mejora e issues sugeridos

Ninguno de estos issues se ha creado todavía. Están ordenados por prioridad.

### 5.1 HU07: vista previa de la portada en cada letra (prioridad alta)

**Recursos afectados:** red, RAM y fluidez.

**Qué pasa, en ambas fases:**

- En el Edge 30, escribir la URL de la portada lanzó **44 peticiones** a `upload.wikimedia.org`, una por cada prefijo (`/w`, `/wi`, `/wik`…). Coil canceló todas menos la de la URL completa, que responde 404.
- En el S25 Ultra pasó lo mismo con httpbin.org: 11 peticiones en baseline y 8 en latest, casi todas 404.
- En latest, el formulario del Edge 30 crea 258 `CrearAlbumUiState` (una copia del estado por letra) y unas 130 instancias de cada una de tres lambdas de `PantallaCrearAlbum`.
- Por eso HU07 tiene, en ambas fases, la mayor cantidad de asignaciones y de hilos, y el 21 % de cuadros lentos.

**Propuestas:**

- Aplicar un *debounce* de 400 a 500 ms a la URL y pedir la vista previa solo si la URL es válida (esquema `http` o `https`).
- Recordar los callbacks del formulario con `remember`, para que no se creen en cada letra.

**Issue sugerido:** `perf(HU07): aplicar debounce a la vista previa de la portada`

### 5.2 Consultas que se lanzan dos veces (prioridad media)

**Recurso afectado:** red.

**Qué pasa, en ambas fases:**

- `GET /albums/100` se cancela una o dos veces en HU02 antes de completarse, en los cuatro dispositivos.
- `GET /collectors/100/performers` se cancela hasta tres veces en HU10, en los cuatro dispositivos.
- `POST /collectors/100/bands/101` aparece cancelado una o dos veces antes del 200, en el S25 Ultra, el Edge 30 y el A35.

**Propuesta:** revisar si se juntan una carga en el `init` del ViewModel y otra en un `LaunchedEffect`, o si el ViewModel se recrea al navegar.

**Issue sugerido:** `fix(red): consultas que se lanzan dos veces y se cancelan en HU02 y HU10`

### 5.3 Tamaño de las portadas (prioridad media)

**Recursos afectados:** RAM y red.

**Qué pasa:** las portadas se descargan y decodifican al tamaño original, desde hosts externos. Son el 97 % del tráfico y la mayor parte de la memoria gráfica.

**Propuesta:** indicar a Coil el tamaño del contenedor (`size`) para decodificar solo lo necesario.

**Issue sugerido:** `perf(imagenes): decodificar las portadas al tamaño del contenedor`

### 5.4 Imágenes rotas en los datos del backend (prioridad baja)

**Recurso afectado:** red.

**Qué pasa:**

- La foto de Rubén Blades responde 400 en 800 px, y la portada de Abbey Road que usa la guía responde 404.
- Coil no guarda los errores, así que vuelve a pedir la imagen cada vez que aparece en pantalla: hasta 3 veces en HU03 y 5 en HU04.

**Propuestas:**

- Corregir las URL en `sql/data.sql` de BackVynils.
- En la app, recordar durante la sesión las URL que fallaron.

**Issue sugerido:** `fix(datos): imágenes rotas en los datos de ejemplo del backend`

## 6. Conclusión

1. **Las micro-optimizaciones cumplen su objetivo en asignaciones y red:**
   - El código de la app crea **la mitad de los objetos (−53 %)** en las seis HU y en los cuatro dispositivos.
   - Compose asigna **−32 %** de KB, y en total se asignan **−12 %** de MB.
   - Las consultas repetidas responden **304 sin cuerpo**, con **−17 % y −23 %** de KB de la API en las HU que vuelven a abrir un detalle.
2. **Ese efecto no baja la memoria total ni la CPU:**
   - La memoria la dominan las imágenes y el framework.
   - La CPU ya era baja (menos del 3 % en promedio).
   - latest arranca con **+8 %** de memoria (6 a 12 MB), por el código de las librerías nuevas y de Room. Es un costo fijo aceptado, porque la memoria crece igual durante el uso y la app funciona sin conexión.
3. **No hay riesgo de ANR en ninguna fase.** El trabajo de los repositorios ya corre fuera del hilo principal ([#92](https://github.com/dnunezd/IngSoftAppMobile/pull/92)).
4. **El siguiente paso con más impacto es HU07.** El *debounce* de la vista previa y los callbacks estables ([5.1](#51-hu07-vista-previa-de-la-portada-en-cada-letra-prioridad-alta)) atacan a la vez la red, las asignaciones y los cuadros lentos.
5. **Para el próximo perfilamiento:**
   - Repetir cada grabación al menos dos veces, para confirmar cambios pequeños como el pico de CPU.
   - Reiniciar la app sin datos en todos los dispositivos.
   - Usar el mismo backend, con los mismos datos, y la misma forma de escribir en HU07.
