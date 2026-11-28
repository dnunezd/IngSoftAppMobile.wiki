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
