# Ejercicios Tipo para el examen de la práctica 6

> Es altamente recomendable leerse este fichero antes, ya que cuenta con todas las pautas y consideraciones del examen: 

📎 [Todas las consideraciones del examen (práctica 6)](./ExplicacionExamenPract6.md)

## Ejercicio tipo examen: suma de columnas y memoria caché

Dada una matriz `M` de **10 filas × 8 columnas** de enteros de 32 bits, almacenada por filas, con los valores del 0 al 79.

```asm
.data
M:   .word  0,  1,  2,  3,  4,  5,  6,  7
     .word  8,  9, 10, 11, 12, 13, 14, 15
     .word 16, 17, 18, 19, 20, 21, 22, 23
     .word 24, 25, 26, 27, 28, 29, 30, 31
     .word 32, 33, 34, 35, 36, 37, 38, 39
     .word 40, 41, 42, 43, 44, 45, 46, 47
     .word 48, 49, 50, 51, 52, 53, 54, 55
     .word 56, 57, 58, 59, 60, 61, 62, 63
     .word 64, 65, 66, 67, 68, 69, 70, 71
     .word 72, 73, 74, 75, 76, 77, 78, 79

.bss
res: .zero 32
```
### Apartado 1: Programa
Escribe en ensamblador RISC-V (Ripes) un programa que **recorra la matriz por columnas** y calcule la **suma de cada columna**. Los resultados se guardarán en un vector `res` reservado en la sección `.bss`.
- Utiliza un bucle externo para las columnas y un bucle interno para las filas.
- Usa solo los registros imprescindibles.
- Comprueba el resultado en la vista **Memory**.

### Apartado 2: Patrón de accesos
Indica las **12 primeras direcciones** de memoria de datos a las que accede el programa, señalando si cada acceso es de lectura o escritura y a qué posición corresponde.

### Apartado 3: Configuraciones de caché
Ejecuta el programa con las siguientes cachés de datos de **256 bytes** y completa la tabla.

| Organización | Palabras/línea | Líneas | Vías | Reemplazo | Escritura en acierto | Escritura en fallo | Aciertos | Fallos | Write-backs | Tiempo (ciclos) |
|---|---|---|---|---|---|---|---|---|---|---|
| Directa | 8 | 8 | 1 | LRU | Write-back | Write allocate | | | | |
| 2 vías | 8 | 4 | 2 | LRU | Write-back | Write allocate | | | | |
| Totalmente asociativa | 8 | 1 | 8 | LRU | Write-back | Write allocate | | | | |
| Totalmente asociativa | 4 | 1 | 16 | LRU | Write-back | Write allocate | | | | |
| Totalmente asociativa | 4 | 1 | 16 | LRU | Write-through | No write allocate | | | | |
| Directa | 16 | 4 | 1 | LRU | Write-back | Write allocate | | | | |

**Tiempo = aciertos + 102 × fallos**

### Apartado 4: Análisis
1. ¿Qué configuración obtiene mejor resultado? Justifica por qué.
2. ¿Por qué la peor configuración tiene tantos fallos?
3. ¿Interesa escribir los resultados directamente en memoria principal? Razona la respuesta.
4. Identifica la **localidad temporal** y la **localidad espacial** del programa.

### Apartado 5: Mejora
Escribe una nueva versión que obtenga **el mismo resultado** aprovechando mejor la localidad. Compara aciertos, fallos y tiempo, y calcula la **ganancia = T antes / T después**.