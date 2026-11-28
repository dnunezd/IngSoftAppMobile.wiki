## Revisión de calidad con Lint e Inspect Code

### Qué se hizo

Igual que en el Sprint 2, se ejecutó **Inspect Code** de Android Studio (perfil *Project Default*) sobre todo el proyecto y **Lint** de Android (`lintDebug`) como verificación. Lint también corre en la CI en cada Pull Request.

A diferencia del Sprint 2, en el perfil se activaron los checks de Lint que vienen **apagados por defecto** y que miden rendimiento y tamaño de la app: *Synthetic Accessor*, *Duplicate Strings*, *Convert to WebP* y el de comillas tipográficas. Sin ellos, Inspect Code y la CI solo reportaban versiones nuevas de dependencias. Por consola se hizo lo mismo con `lint { checkAllWarnings = true }`, de forma temporal y sin subirlo al repositorio.

Se compararon dos puntos de `develop`:

- **baseline:** `d7c6034` (PR [#122](https://github.com/dnunezd/IngSoftAppMobile/pull/122)), antes de las correcciones.
- **latest:** `278dedc` (PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123)), con las correcciones.

### Qué se detectó

Inspect Code reportó **46.333 ítems** en `baseline`. Igual que en el Sprint 2, la mayoría no son errores del código:

| Categoría | Ítems | Qué es |
|---|---|---|
| Proofreading: ortografía (*typos*) | 45.892 | El diccionario está en inglés y marca el texto en español. No es un error del proyecto. |
| Proofreading: gramática y estilo | 71 + 21 | Redacción de textos y documentación, no del código. |
| Android Lint: Performance | 105 | *Duplicate Strings* (103) y *Synthetic Accessor* (2). |
| Android Lint: Usability | 20 | Comillas tipográficas en los textos en inglés (19) y *Convert to WebP* (1). |
| Android Lint: Correctness | 8 | Versiones más nuevas de AGP y de librerías. |
| Resto (Android, XML, Java, Kotlin, HTML y Markdown) | 18 errores, 134 advertencias y 64 débiles | Sin cambios entre `baseline` y `latest`. |

### Antes y después en Inspect Code

Misma inspección (perfil *Project Default* con los checks activados) sobre `baseline` y sobre `latest`, leída del panel *Inspection Results*:

En Baseline:

![Inspect Code en baseline (d7c6034)](images/sprint3-inspect-code-baseline.webp)

En Latest:

![Inspect Code en latest (278dedc)](images/sprint3-inspect-code-latest.webp)

Resumen comparativo

| Grupo | baseline | latest |
|---|---|---|
| **Total de ítems** | **46.333** | **46.332** |
| **Errores** (Android 8 y XML 10) | **18** | **18** |
| **Advertencias (warnings)** | **267** | **265** |
| · Android Lint: Performance | 105 | 103 |
| &nbsp;&nbsp;· *Synthetic Accessor* | 2 | **0** |
| &nbsp;&nbsp;· *Duplicate Strings* | 103 | 103 |
| · Android Lint: Usability | 20 | 20 |
| &nbsp;&nbsp;· *Convert to WebP* | 1 (`inicio_artistas.png`) | 1 (`ingreso_visitante.jpg`) |
| &nbsp;&nbsp;· Comillas tipográficas | 19 | 19 |
| · Android Lint: Correctness | 8 | 8 |
| · Java | 92 | 92 |
| · Kotlin | 38 | 38 |
| · HTML y Markdown | 4 | 4 |
| **Advertencias débiles (weak)** | **64** | **64** |
| Proofreading: gramática y estilo | 92 | 92 |
| Ortografía (*typos*) | 45.892 | 45.893 |

- Los avisos de *Synthetic Accessor* bajan de 2 a 0; el resto de categorías no cambia.
- *Convert to WebP* es un único aviso para todo el proyecto que señala la imagen más pesada que se puede convertir. Al pasar a WebP las ilustraciones del inicio, el aviso pasó a señalar las fotos JPG de la pantalla de ingreso.
- La ortografía no es un indicador de calidad: el diccionario en inglés marca el texto en español y el conteo cambia entre corridas.
- Lint por consola con todos los checks confirma lo mismo: de 81 a 79 avisos. Inspect Code cuenta *Duplicate Strings* por cada aparición del texto (103) y Lint por valor repetido (42).

### Qué se cambió

En el PR [#123](https://github.com/dnunezd/IngSoftAppMobile/pull/123):

- **Accesores sintéticos (*Synthetic Accessor*):** `filtrar` en `ArtistsUiState.kt` y `CollectorsUiState.kt` pasó de `private` a `internal`. `Success` la llamaba desde otra clase del mismo archivo y el compilador generaba un método puente `access$filtrar` en cada llamada. Se verificó con `javap` que ahora la llamada es directa.
- **Imágenes a WebP (*Convert to WebP*):** las ilustraciones del inicio pasaron de PNG a WebP con calidad 90. Las imágenes son opacas y la pérdida no se nota (PSNR > 42 dB).

| Recurso | Antes (PNG) | Después (WebP) |
|---|---|---|
| `inicio_artistas` | 150 KB | 15 KB |
| `inicio_albumes` | 103 KB | 11 KB |

### Hallazgos que no se corrigieron

| Aviso | Ítems | Por qué |
|---|---|---|
| *Duplicate Strings* | 103 | Son textos iguales en pantallas distintas, como "Reintentar" o "Cancelar". Unificarlos ahorra muy poco y obliga a cambiar el texto en todas las pantallas a la vez. |
| Comillas tipográficas | 19 | Piden apóstrofos tipográficos en los textos en inglés. Es estilo, no rendimiento. |
| *Convert to WebP* | 1 | Señala las fotos JPG de la pantalla de ingreso (`ingreso_visitante` e `ingreso_coleccionista`). Ya vienen comprimidas: en WebP bajarían de 176 KB a 125 KB (29 %), frente al 90 % que se ganó con los PNG, así que se dejan como están. |
| Navigation 2.10 | 1 aviso | Se queda en 2.9.8 a propósito: la 2.10 exige minSdk 24 y la app soporta API 23. |
| Proofreading (ortografía) | 45.893 | El diccionario en inglés marca el texto en español. |

### Resultado después de las microoptimizaciones

- Los avisos de *Synthetic Accessor* bajaron de **2 a 0**.
- Las dos ilustraciones del inicio pesan **26 KB en lugar de 258 KB**.
- Inspect Code pasó de 267 a 265 advertencias; los errores (18) y las advertencias débiles (64) no cambian. Lint con los checks por defecto (los de la CI) sigue sin errores.
- Las pruebas unitarias pasan sin fallos (540).