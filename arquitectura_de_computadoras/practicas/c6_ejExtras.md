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
 
![alt text](../images/rec1p6.png)
 
### Idea clave:
 
```text
          col0 col1 col2 ...
fila 0  →   0    1    2
fila 1  →   8    9   10
fila 2  →  16   17   18
...         ↓
fila 9  →  72   73   74
          --------------
res[0] =  360     .....
```
###  Código: 
![alt text](../images/porro1.png)
 
### Apartado 2: Patrón de accesos
Indica las **12 primeras direcciones** de memoria de datos a las que accede el programa, señalando si cada acceso es de lectura o escritura y a qué posición corresponde.
 
| Nº | Tipo | Posición | Dirección |
|---:|---|---|---|
| 1 | Lectura | M[0][0] | 0x10000000 |
| 2 | Lectura | M[1][0] | 0x10000020 |
| 3 | Lectura | M[2][0] | 0x10000040 |
| 4 | Lectura | M[3][0] | 0x10000060 |
| 5 | Lectura | M[4][0] | 0x10000080 |
| 6 | Lectura | M[5][0] | 0x100000A0 |
| 7 | Lectura | M[6][0] | 0x100000C0 |
| 8 | Lectura | M[7][0] | 0x100000E0 |
| 9 | Lectura | M[8][0] | 0x10000100 |
| 10 | Lectura | M[9][0] | 0x10000120 |
| 11 | Escritura | res[0] | 0x11000000 |
| 12 | Lectura | M[0][1] | 0x10000004 |
 
### Apartado 3: Configuraciones de caché
Ejecuta el programa con las siguientes cachés de datos de **256 bytes** y completa la tabla.
| Organización | Palabras/línea | Líneas | Vías | Reemplazo | Escritura en acierto | Escritura en fallo | Aciertos | Fallos | Write-backs | Tiempo (ciclos) |
|---|---|---|---|---|---|---|---|---|---|---|
| Directa | 8 | 8 | 1 | LRU | Write-back | Write allocate | 42 | 46 | 7 | 4734 |
| Directa | 8 | 8 | 1 | LRU | Write-through | Write allocate | 42 | 46 | 8 | 4734 |
| 2 vías | 8 | 4 | 2 | LRU | Write-back | Write allocate | 28 | 60 | 7 | 6148 |
| Totalmente asociativa | 8 | 1 | 8 | LRU | Write-back | Write allocate | 0 | 88 | 7 | 8976 |
| Totalmente asociativa | 8 | 1 | 8 | Random* | Write-back | Write allocate | 38 | 50 | 4 | 5138 |
| Directa | 4 | 16 | 1 | LRU | Write-back | Write allocate | 36 | 52 | 6 | 5340 |
| **Totalmente asociativa** | **4** | **1** | **16** | **LRU** | **Write-back** | **Write allocate** | **66** | **22** | **0** | **2310** |
| Totalmente asociativa | 4 | 1 | 16 | LRU | Write-through | No write allocate | 60 | 28 | 8 | 2916 |
| Directa | 16 | 4 | 1 | LRU | Write-back | Write allocate | 61 | 27 | 7 | 2815 |
 
 
 
### Apartado 4: Análisis
1. ¿Qué configuración obtiene mejor resultado? Justifica por qué.
 
> La totalmente asociativa de 4 palabras y 16 vías con write-back: 66 aciertos, 22 fallos, 2310 ciclos. Una columna toca 10 bloques y caben 16, así que al pasar a las 3 columnas siguientes los datos siguen en caché. Los 22 fallos son inevitables (primera carga de 20 bloques de M y 2 de res).
 
2. ¿Por qué la peor configuración tiene tantos fallos?
 
> La totalmente asociativa de 8 palabras y 8 vías: 0 aciertos, 88 fallos. Cada columna necesita 10 bloques y solo caben 8. LRU expulsa el más antiguo, que es justo el que pronto hará falta.
 
3. ¿Interesa escribir los resultados directamente en memoria principal? Razona la respuesta.
 
> Cada res[j] se escribe una vez y no se vuelve a leer, así que parece buena idea. Pero con write-through y no write allocate salen 28 fallos y 2916 ciclos, peor que 22 y 2310. Las 8 escrituras fallan, mientras que con write allocate los resultados vecinos aciertan porque comparten bloque. En este caso no interesa, según la fórmula de tiempo de clase.
 
4. Identifica la **localidad temporal** y la **localidad espacial** del programa.
 
> Temporal: las instrucciones de los bucles se repiten muchas veces.
Espacial: res[0], res[1]... están seguidos. En M se aprovecha poco, porque se salta de 32 en 32 bytes.
 
 
### Apartado 5: Mejora
Escribe una nueva versión que obtenga **el mismo resultado** aprovechando mejor la localidad. Compara aciertos, fallos y tiempo, y calcula la **ganancia = T antes / T después**.
 
![alt text](../images/megaporro.png)
 
| Configuración (LRU, WB, WA) | Antes: aciertos / fallos / ciclos | Después: aciertos / fallos / ciclos | Ganancia |
|---|---|---|---:|
| Directa, 8 palabras | 42 / 46 / 4734 | 200 / 40 / 4280 | 1,11 |
| 2 vías, 8 palabras | 28 / 60 / 6148 | 229 / 11 / 1351 | 4,55 |
| TA, 8 palabras | 0 / 88 / 8976 | 229 / 11 / 1351 | 6,64 |
| TA, 4 palabras | 66 / 22 / 2310 | 218 / 22 / 2462 | 0,94 |
| Directa, 16 palabras | 61 / 27 / 2815 | 173 / 67 / 7007 | 0,40 |
 
* **Por qué mejora**: al leer seguido se aprovecha todo el bloque (espacial), y res se reutiliza en cada fila (temporal).
 
* **Por qué a veces empeora**: hay muchos más accesos, y en la directa de 16 palabras M y res compiten por la misma línea.
 
# Ejercicio 2
## Ejercicio tipo examen 2: máximo por columnas
 
Dada la siguiente matriz `M` de **10 filas × 8 columnas** de enteros de 32 bits, almacenada por filas:
 
```asm
.data
M:   .word 12, 45,  7, 63, 28, 90,  3, 51
     .word 34,  8, 72, 19, 55, 41, 66, 14
     .word 81, 23, 39,  4, 97, 16, 58, 30
     .word  5, 67, 92, 48, 11, 73, 25, 86
     .word 49, 98, 15, 77, 32,  6, 84, 21
     .word 60,  1, 53, 26, 89, 44, 10, 95
     .word 18, 76, 31, 99,  2, 62, 47,  9
     .word 93, 29, 64, 13, 71, 35, 52, 40
     .word 22, 54, 80, 37, 46,100, 17, 68
     .word 75, 36, 20, 57, 65, 27, 91, 43
 
.bss
res: .zero 32
```
 
### Apartado 1: Programa
Escribe un programa en ensamblador RISC-V que recorra la matriz **por columnas** y obtenga el **valor máximo de cada columna**, guardándolo en `res`. Usa solo los registros imprescindibles.
 
 
 
### Idea clave:
 
```text
          col0 col1 col2 ...
fila 0  →   12  45    7
fila 1  →   34   8   72
fila 2  →   81  23   39
...         ↓
fila 9  →   75   36   20
          --------------
res    =    93, 98, 92, 99, 97, 100, 91, 95
```
### Codigo
![alt text](../images/porrillo2.png)
 
### Apartado 2: Patrón de accesos
Indica las 12 primeras direcciones de datos accedidas, si son de lectura o escritura y a qué posición corresponden.
 
| Nº | Tipo | Posición | Dirección |
|---|---|---|---|
| 1 | Lectura | M[0][0] | `0x10000000` |
| 2 | Lectura | M[1][0] | `0x10000020` |
| 3 | Lectura | M[2][0] | `0x10000040` |
| 4 | Lectura | M[3][0] | `0x10000060` |
| 5 | Lectura | M[4][0] | `0x10000080` |
| 6 | Lectura | M[5][0] | `0x100000A0` |
| 7 | Lectura | M[6][0] | `0x100000C0` |
| 8 | Lectura | M[7][0] | `0x100000E0` |
| 9 | Lectura | M[8][0] | `0x10000100` |
| 10 | Lectura | M[9][0] | `0x10000120` |
| 11 | Escritura | res[0] | `0x11000000` |
| 12 | Lectura | M[0][1] | `0x10000004` |
 
 
### Apartado 3: Configuraciones de caché
Completa la tabla con cachés de datos de 256 bytes.
 
| Organización | Palabras/línea | Líneas | Vías | Reemplazo | Escritura en acierto | Escritura en fallo | Aciertos | Fallos | Write-backs | Tiempo (ciclos) |
|---|---|---|---|---|---|---|---|---|---|---|
| Directa | 8 | 8 | 1 | LRU | Write-back | Write allocate | 42 | 46 | 7 | 4734 |
| Directa | 8 | 8 | 1 | LRU | Write-through | Write allocate | 42 | 46 | 8 | 4734 |
| 2 vías | 8 | 4 | 2 | LRU | Write-back | Write allocate | 28 | 60 | 7 | 6148 |
| Totalmente asociativa | 8 | 1 | 8 | LRU | Write-back | Write allocate | 0 | 88 | 7 | 8976 |
| Totalmente asociativa | 8 | 1 | 8 | Random* | Write-back | Write allocate | 38 | 50 | 4 | 5138 |
| Directa | 4 | 16 | 1 | LRU | Write-back | Write allocate | 36 | 52 | 6 | 5340 |
| Totalmente asociativa | 4 | 1 | 16 | LRU | Write-back | Write allocate | 66 | 22 | 0 | 2310 |
| Totalmente asociativa | 4 | 1 | 16 | LRU | Write-through | No write allocate | 60 | 28 | 8 | 2916 |
| Directa | 16 | 4 | 1 | LRU | Write-back | Write allocate | 61 | 27 | 7 | 2815 |
 
Tiempo = aciertos + 102 × fallos. 
*Random cambia en cada ejecución.
 
### Apartado 4: Análisis
1. ¿Cuál es la mejor configuración y por qué?
 
> totalmente asociativa, 4 palabras, 16 vías, write-back (2310 ciclos). Los 10 bloques de una columna caben en la caché y se reutilizan en las 3 columnas siguientes. Solo tiene los 22 fallos inevitables.
 
2. ¿Cuál es la peor y por qué?
 
> totalmente asociativa, 8 palabras, 8 vías, LRU (8976 ciclos, 0 aciertos). Cada columna usa 10 bloques y solo caben 8, así que LRU expulsa cada bloque antes de volver a usarlo.
 
3. ¿Interesa escribir los resultados directamente en memoria principal?
 
> No interesa en este caso. Con write-through y no write allocate hay 28 fallos frente a 22, porque las 8 escrituras fallan.
 
4. Identifica la localidad temporal y la espacial.
 
> **Localidad temporal:** las instrucciones de los bucles se ejecutan repetidamente. **Localidad espacial:** los elementos de `res` son consecutivos; en `M` se aprovecha poco al saltar de 32 en 32 bytes.
 
 
### Apartado 5: Mejora
Escribe una versión que recorra la matriz **por filas** y obtenga el mismo resultado. Compara aciertos, fallos y tiempo y calcula la ganancia.
 
![alt text](../images/mejoraP6.png)
 
 
| Configuración (LRU, WB, WA) | Columnas: aciertos / fallos / ciclos | Filas: aciertos / fallos / ciclos | Ganancia |
|---|---|---|---|
| Directa, 8 palabras | 42 / 46 / 4734 | 145 / 40 / 4225 | 1,12 |
| 2 vías, 8 palabras | 28 / 60 / 6148 | 174 / 11 / 1296 | 4,74 |
| TA, 8 palabras | 0 / 88 / 8976 | 174 / 11 / 1296 | 6,93 |
| Directa, 4 palabras | 36 / 52 / 5340 | 137 / 48 / 5033 | 1,06 |
| TA, 4 palabras | 66 / 22 / 2310 | 163 / 22 / 2407 | 0,96 |
| Directa, 16 palabras | 61 / 27 / 2815 | 118 / 67 / 6952 | 0,40 |
 
 
Ganancia = T antes / T después. 
 
> Mayor que 1 mejora; menor que 1 empeora.
 
**Conclusión:** recorrer por filas accede a posiciones consecutivas de `M` y aprovecha mejor la localidad espacial. La mayor ganancia es con la totalmente asociativa de 8 palabras (6,93). No mejora en todas las cachés, porque también aumenta el número de accesos (185 frente a 88)
 
 
# Ejercicio 3
## Ejercicio tipo examen 3: contar pares por columna
 
Dada la siguiente matriz `M` de **10 filas × 8 columnas** de enteros de 32 bits, almacenada por filas:
 
```asm
.data
M:   .word 12, 45,  7, 63, 28, 90,  3, 51
     .word 34,  8, 72, 19, 55, 41, 66, 14
     .word 81, 23, 39,  4, 97, 16, 58, 30
     .word  5, 67, 92, 48, 11, 73, 25, 86
     .word 49, 98, 15, 77, 32,  6, 84, 21
     .word 60,  1, 53, 26, 89, 44, 10, 95
     .word 18, 76, 31, 99,  2, 62, 47,  9
     .word 93, 29, 64, 13, 71, 35, 52, 40
     .word 22, 54, 80, 37, 46,100, 17, 68
     .word 75, 36, 20, 57, 65, 27, 91, 43
 
.bss
res: .zero 32
```
 
### Apartado 1: Programa
Escribe un programa en ensamblador RISC-V que recorra la matriz **por columnas**, cuente cuántos **números pares** hay en cada columna y guarde el resultado en `res`. Usa solo los registros imprescindibles.
 
### Idea clave:
 
```text
          col0 col1 col2 ...
fila 0  →   12  45    7
fila 1  →   34   8   72
fila 2  →   81  23   39
...         ↓
fila 9  →   75   36   20
          --------------
res    =    5, 5, 5, 3, 4, 6, 5, 5
```
### Codigo
![alt text](../images/EJ3P6E.png)
 
### Apartado 2: Patrón de accesos
Indica las 12 primeras direcciones de datos accedidas, si son de lectura o escritura y a qué posición corresponden.
 
 
| Nº | Tipo | Posición | Dirección |
|---|---|---|---|
| 1 | Lectura | M[0][0] | `0x10000000` |
| 2 | Lectura | M[1][0] | `0x10000020` |
| 3 | Lectura | M[2][0] | `0x10000040` |
| 4 | Lectura | M[3][0] | `0x10000060` |
| 5 | Lectura | M[4][0] | `0x10000080` |
| 6 | Lectura | M[5][0] | `0x100000A0` |
| 7 | Lectura | M[6][0] | `0x100000C0` |
| 8 | Lectura | M[7][0] | `0x100000E0` |
| 9 | Lectura | M[8][0] | `0x10000100` |
| 10 | Lectura | M[9][0] | `0x10000120` |
| 11 | Escritura | res[0] | `0x11000000` |
| 12 | Lectura | M[0][1] | `0x10000004` |
 
### Apartado 3: Configuraciones de caché de 256 bytes
 
| Organización | Palabras/línea | Líneas | Vías | Reemplazo | Escritura en acierto | Escritura en fallo | Aciertos | Fallos | Write-backs | Tiempo (ciclos) |
|---|---|---|---|---|---|---|---|---|---|---|
| Directa | 8 | 8 | 1 | LRU | Write-back | Write allocate | 42 | 46 | 7 | 4734 |
| Directa | 8 | 8 | 1 | LRU | Write-through | Write allocate | 42 | 46 | 8 | 4734 |
| 2 vías | 8 | 4 | 2 | LRU | Write-back | Write allocate | 28 | 60 | 7 | 6148 |
| Totalmente asociativa | 8 | 1 | 8 | LRU | Write-back | Write allocate | 0 | 88 | 7 | 8976 |
| Totalmente asociativa | 8 | 1 | 8 | Random* | Write-back | Write allocate | 38 | 50 | 4 | 5138 |
| Directa | 4 | 16 | 1 | LRU | Write-back | Write allocate | 36 | 52 | 6 | 5340 |
| Totalmente asociativa | 4 | 1 | 16 | LRU | Write-back | Write allocate | 66 | 22 | 0 | 2310 |
| Totalmente asociativa | 4 | 1 | 16 | LRU | Write-through | No write allocate | 60 | 28 | 8 | 2916 |
| Directa | 16 | 4 | 1 | LRU | Write-back | Write allocate | 61 | 27 | 7 | 2815 |
 
Tiempo = aciertos + 102 × fallos. *Random cambia en cada ejecución.
 
### Apartado 4: Análisis
 
1. La mejor es la totalmente asociativa de 4 palabras y 16 vías con write-back: 22 fallos, solo los inevitables.
2. La peor es la totalmente asociativa de 8 palabras y 8 vías con LRU: cada columna usa 10 bloques y solo caben 8, así que hay 0 aciertos.
3. Localidad temporal: las instrucciones de los bucles se repiten.
4. Localidad espacial: los elementos de res son consecutivos y, al cargar un bloque de M, se traen los vecinos de fila.
 
### Apartado 5: Mejora (recorrido por filas)
 
![alt text](../images/MEJOR.png)
 
 
| Configuración (256 B, LRU, write-back) | Columnas: aciertos / fallos / ciclos | Filas: aciertos / fallos / ciclos | Ganancia |
|---|---|---|---|
| Directa, 8 palabras | 42 / 46 / 4734 | 128 / 28 / 2984 | 1,59 |
| 2 vías | 28 / 60 / 6148 | 145 / 11 / 1267 | 4,85 |
| TA, 8 palabras | 0 / 88 / 8976 | 145 / 11 / 1267 | 7,08 |
| Directa, 4 palabras | 36 / 52 / 5340 | 116 / 40 / 4196 | 1,27 |
| TA, 4 palabras | 66 / 22 / 2310 | 134 / 22 / 2378 | 0,97 |
| Directa, 16 palabras | 61 / 27 / 2815 | 120 / 36 / 3792 | 0,74 |
 
Ganancia = T antes / T después.