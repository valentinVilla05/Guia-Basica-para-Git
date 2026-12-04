# Ejercicios de la Práctica 6

## Ejercicio 6.1
Tenemos en un programa un vector con 40 elementos, como el del listado mostrado al margen, y espacio en otros dos bloques de memoria separados 4 096 bytes (0x1000) entre ellos. Escribe un programa que copie en v2 los elementos de v1 multiplicados por 2 y, de manera análoga, en v3 esos valores multiplicados por 3. Usar la vista Memory de Ripes para verificar que el resultado que produce el programa es correcto. A continuación, completa los siguientes pasos:

```asm
.data
v: .word 1,2,3,4,5,6,7,8,9,10
.word 11,12,13,14,15,16,17,18,19,20
.word 21,22,23,24,25,26,27,28,29,30
.word 31,32,33,34,35,36,37,38,39,40
v2: .word v+0x1000
v3: .word v+0x2000
```

> La expresión .word v+0x1000 hace que la etiqueta v2 esté asociada a la dirección que corresponde a v más un desplazamiento de 0x1000 (4 096) bytes. Lo mismo sería aplicable para v3.

![alt text](../images/P6R1.png)

a) Establece las opciones de escritura en caché en sus valores por defecto.

Las opciones de escritura y reemplazo por defecto en Ripes se mantienen en:
* **Estrategia de reemplazo (*Repl. policy*):** `LRU`
* **Modo de escritura en acierto (*Wr. hit*):** `Write-back`
* **Modo de escritura en fallo (*Wr. miss*):** `Write allocate`

----
b) Configura una memoria caché de 256 bytes con estrategia de sustitución por correspondencia directa, ejecuta el programa y toma los datos resultantes

* **Configuración en Ripes:**
  * `2^N Lines`: **3** ($2^3 = 8$ líneas)
  * `2^N Ways`: **0** ($2^0 = 1$ vía por línea)
  * `2^N Words/Line`: **3** ($2^3 = 8$ palabras = 32 bytes)
* **Resultados obtenidos:**
  * **Hits (Aciertos):** `1`
  * **Misses (Fallos):** `121`
  * **Hit rate (Ratio de aciertos):** `0.0082` (0.82 %)
  * **Writebacks:** `75`
* **Explicación:** Solo se produce 1 acierto al inicio al leer `v3` (que comparte línea de caché con `v2`). Dentro del bucle se producen **120 fallos seguidos (0 % de aciertos)** porque las direcciones de `v`, `v2` y `v3` caen exactamente en la misma fila de caché y se expulsan continuamente unas a otras.

---
c) Mantén el tamaño y configura la caché como completamente asociativa,
ejecuta el programa y guarda los resultados.

* **Configuración en Ripes:**
  * `2^N Lines`: **0** ($2^0 = 1$ única fila)
  * `2^N Ways`: **3** ($2^3 = 8$ vías)
  * `2^N Words/Line`: **3** ($2^3 = 8$ palabras = 32 bytes)
* **Resultados obtenidos:**
  * **Hits (Aciertos):** `106`
  * **Misses (Fallos):** `16`
  * **Hit rate (Ratio de aciertos):** `0.8689` (86.89 %)
  * **Writebacks:** `4`
* **Explicación:** Al poder colocarse cualquier bloque en cualquiera de las 8 vías sin restricciones de fila, los tres vectores (`v`, `v2` y `v3`) conviven simultáneamente sin expulsarse. Únicamente ocurren los **16 fallos obligatorios** de carga inicial (1 bloque para los punteros `v2`/`v3` + 5 bloques de `v` + 5 bloques de `v2` + 5 bloques de `v3`).

----
d) Configura ahora el mismo tamaño de memoria como asociativa por conjuntos, ejecuta y anota los resultados. Puedes probar distintos números de vías y de líneas.

#### 1. Asociativa por conjuntos de 2 vías
* **Configuración en Ripes:** `2^N Lines = 2` ($2^2 = 4$ líneas), `2^N Ways = 1` ($2^1 = 2$ vías), `2^N Words/Line = 3`.
* **Resultados obtenidos:**
  * **Hits:** `1` | **Misses:** `121` | **Hit rate:** `0.0082` (0.82 %) | **Writebacks:** `79`

#### 2. Asociativa por conjuntos de 4 vías
* **Configuración en Ripes:** `2^N Lines = 1` ($2^1 = 2$ líneas), `2^N Ways = 2` ($2^2 = 4$ vías), `2^N Words/Line = 3`.
* **Resultados obtenidos:**
  * **Hits:** `106` | **Misses:** `16` | **Hit rate:** `0.8689` (86.89 %) | **Writebacks:** `5`

---
e) Analiza los resultados obtenidos y justifica de manera razonada cuál sería
la mejor configuración de caché.

| Configuración (256 Bytes) | `Lines` | `Ways` | `Words/Line` | Hits | Misses | Hit Rate | Writebacks |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **b) Correspondencia Directa** | 3 | 0 | 3 | 1 | 121 | 0.0082 | 79 |
| **d1) Asoc. Conjuntos (2 vías)** | 2 | 1 | 3 | 1 | 121 | 0.0082 | 79 |
| **d2) Asoc. Conjuntos (4 vías)** | 1 | 2 | 3 | **106** | **16** | **0.8689** | **5** |
| **c) Completamente Asociativa** | 0 | 3 | 3 | **106** | **16** | **0.8689** | **5** |

* **Por qué ocurren los fallos por conflicto (*thrashing*):** Una caché de 256 bytes (`0x100` bytes) repite su índice de línea cada 256 bytes de memoria principal. Como los vectores `v`, `v2` y `v3` están separados exactamente `0x1000` bytes (4096 bytes, que es múltiplo exacto de 256: $4096 = 16 \times 256$), los elementos `v[i]`, `v2[i]` y `v3[i]` tienen exactamente los **mismos bits de índice de línea** y compiten por la misma fila en cada iteración del bucle.
* **Por qué fracasan Correspondencia Directa (1 vía) y AC de 2 vías:** En cada iteración se accede a **3 bloques distintos** que mapean en la misma fila (`v`, `v2` y `v3`). Al tener solo 1 o 2 huecos (vías) disponibles en esa fila, el tercer acceso siempre expulsa a uno de los anteriores, provocando que en la siguiente iteración vuelva a fallar y anulando por completo la localidad espacial.
* **Justificación de la mejor configuración:** Tanto la **Asociativa por Conjuntos de 4 vías (`Lines=1, Ways=2`)** como la **Completamente Asociativa (`Lines=0, Ways=3`)** disponen de al menos 3 vías por fila, permitiendo que los tres bloques convivan a la vez y alcanzando el rendimiento máximo (**86.89 % de aciertos**). Entre ambas, la **mejor configuración es la Asociativa por Conjuntos de 4 vías**, ya que obtiene exactamente los mismos aciertos pero con menor complejidad, coste y latencia hardware (solo necesita comparar 4 etiquetas en paralelo en lugar de 8).

----
f) Cambia la configuración de escritura en caché, prueba las diferentes combinaciones posibles y, para cada una de ellas, repite los pasos b a d. ¿Qué configuración de escritura funciona mejor y por qué razón?

| Configuración Caché | `Wr. hit` | `Wr. miss` | Hits | Misses | Hit Rate | Writebacks / Accesos RAM |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **CD / AC 2 vías** | Write-back | Write allocate | 1 | 121 | 0.0082 | 79 writebacks |
| **CD / AC 2 vías** | Write-back | **No write allocate** | **36** | **86** | **0.2951** | 0 writebacks (+80 escrituras RAM) |
| **CD / AC 2 vías** | Write-through | Write allocate | 1 | 121 | 0.0082 | 80 escrituras directas RAM |
| **CD / AC 2 vías** | Write-through | **No write allocate** | **36** | **86** | **0.2951** | 80 escrituras directas RAM |
| **AC 4 vías / CA** | **Write-back** | **Write allocate** | **106** | **16** | **0.8689** | **5 writebacks** *(Óptimo)* |
| **AC 4 vías / CA** | Write-back | No write allocate | 36 | 86 | 0.2951 | 0 writebacks (+80 escrituras RAM) |
| **AC 4 vías / CA** | Write-through | Write allocate | 106 | 16 | 0.8689 | 80 escrituras directas RAM |
| **AC 4 vías / CA** | Write-through | No write allocate | 36 | 86 | 0.2951 | 80 escrituras directas RAM |

#### ¿Qué configuración de escritura funciona mejor y por qué?
1. **`Write-back` funciona mucho mejor que `Write-through` (`Wr. hit`):** Aunque ambas obtienen el mismo número de aciertos y fallos en caché, `Write-through` escribe simultáneamente en memoria principal en **todas y cada una de las 80 instrucciones `sw`** (generando 80 penalizaciones de acceso a RAM). En cambio, `Write-back` escribe solo en la caché marcando el bit *Dirty* (`D=1`) y únicamente vuelca el bloque completo a RAM cuando es sustituido (solo **5 writebacks** en las configuraciones de 4 vías o CA), reduciendo drásticamente los ciclos de espera.
2. **`Write allocate` funciona mucho mejor que `No write allocate` (`Wr. miss`) en la caché óptima:** Al producirse el primer fallo de escritura en `v2[0]` y `v3[0]`, `Write allocate` trae el bloque completo de 32 bytes (8 enteros) a la caché; gracias a ello, las 7 escrituras consecutivas siguientes de cada bloque son **aciertos directos en caché** (subiendo de 36 a **106 aciertos**). Con `No write allocate`, los vectores `v2` y `v3` nunca se cargan en caché y todas sus escrituras penalizan accediendo directamente a RAM.
   *(Nota: Únicamente en las configuraciones con conflictos graves —CD y AC de 2 vías— `No write allocate` obtiene más aciertos [36 vs. 1] porque evita que las escrituras en `v2` y `v3` expulsen al vector `v` de la caché, permitiendo aprovechar la localidad espacial de lectura de `v`).*

**Conclusión final:** La mejor combinación global es **`Write-back` + `Write allocate`** junto con la caché **Asociativa por Conjuntos de 4 vías (`Lines=1, Ways=2, Words/Line=3`)**, ya que aprovecha al máximo la localidad espacial tanto en lectura como en escritura y minimiza los accesos lentos a la memoria principal.

----

## Ejercicio 6.2
Toma el mismo vector v1 del ejercicio anterior y escribe un programa que lea cada valor, lo duplique y lo vuelva a escribir en la misma posición. A continuación, reproduce los pasos del ejercicio 6.1 para analizar cómo afectan a ese código distintas configuraciones de caché, siempre con un tamaño de 256 bytes. Explica de manera razonada a qué se debe el comportamiento observado.

![alt text](../images/P6EJ2.png)

### a) Configuración de escritura por defecto

Mantenemos el tamaño total de caché en 256 bytes con bloques de 32 bytes (2^N Words/Line = 3, es decir, $2^3 = 8$ palabras por bloque $\rightarrow 8$ bloques en total) y las políticas por defecto:

* Estrategia de reemplazo (Repl. policy): LRU

* Modo de escritura en acierto (Wr. hit): Write-back

* Modo de escritura en fallo (Wr. miss): Write allocate

### b) Caché de 256 bytes con Correspondencia Directa

* **Configuración en Ripes:**
  * `2^N Lines`: **3** ($2^3 = 8$ líneas)
  * `2^N Ways`: **0** ($2^0 = 1$ vía por línea)
  * `2^N Words/Line`: **3** ($2^3 = 8$ palabras = 32 bytes)

* **Resultados obtenidos:**
  * **Hits (Aciertos):** `75`
  * **Misses (Fallos):** `5`
  * **Hit rate (Ratio de aciertos):** `0.9375` (93.75 %)
  * **Writebacks:** `0`

* **Explicación:** Al leer `v1[0]` se produce un fallo obligatorio que carga el primer bloque de 32 bytes (8 enteros) en la Línea 0. Inmediatamente después, la escritura `sw` sobre `v1[0]` es un **acierto**, y tanto las lecturas como las escrituras de `v1[1]` a `v1[7]` son todas **aciertos**. Como el vector completo ocupa 160 bytes (5 bloques) y la caché tiene 8 líneas seguidas (256 bytes), **ningún bloque expulsa a otro**. Solo ocurren los 5 fallos obligatorios (uno por cada bloque de 32 bytes).

---

### Apartado c) Caché de 256 bytes Completamente Asociativa
* **Configuración en Ripes:**
  * `2^N Lines`: **0** ($2^0 = 1$ única fila)
  * `2^N Ways`: **3** ($2^3 = 8$ vías)
  * `2^N Words/Line`: **3** ($2^3 = 8$ palabras = 32 bytes)
* **Resultados obtenidos:**
  * **Hits (Aciertos):** `75`
  * **Misses (Fallos):** `5`
  * **Hit rate (Ratio de aciertos):** `0.9375` (93.75 %)
  * **Writebacks:** `0`
* **Explicación:** Los 5 bloques del vector caben sobradamente en las 8 vías disponibles. Se producen exactamente los mismos **5 fallos forzosos** y **75 aciertos**.

---

### Apartado d) Caché de 256 bytes Asociativa por Conjuntos
Probamos las dos configuraciones posibles para repartir los 8 bloques de 32 bytes:

#### 1. Asociativa por conjuntos de 2 vías
* **Configuración en Ripes:** `2^N Lines = 2` ($2^2 = 4$ líneas), `2^N Ways = 1` ($2^1 = 2$ vías), `2^N Words/Line = 3`.
* **Resultados obtenidos:**
  * **Hits:** `75` | **Misses:** `5` | **Hit rate:** `0.9375` (93.75 %) | **Writebacks:** `0`

#### 2. Asociativa por conjuntos de 4 vías
* **Configuración en Ripes:** `2^N Lines = 1` ($2^1 = 2$ líneas), `2^N Ways = 2` ($2^2 = 4$ vías), `2^N Words/Line = 3`.
* **Resultados obtenidos:**
  * **Hits:** `75` | **Misses:** `5` | **Hit rate:** `0.9375` (93.75 %) | **Writebacks:** `0`

---

### Apartado e) Análisis de resultados y justificación razonada

| Configuración (256 Bytes) | `Lines` | `Ways` | `Words/Line` | Hits | Misses | Hit Rate | Writebacks |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **b) Correspondencia Directa** | 3 | 0 | 3 | **75** | **5** | **0.9375** | **0** |
| **d1) Asoc. Conjuntos (2 vías)** | 2 | 1 | 3 | **75** | **5** | **0.9375** | **0** |
| **d2) Asoc. Conjuntos (4 vías)** | 1 | 2 | 3 | **75** | **5** | **0.9375** | **0** |
| **c) Completamente Asociativa** | 0 | 3 | 3 | **75** | **5** | **0.9375** | **0** |

* **A qué se debe este comportamiento (diferencia clave con el Ejercicio 6.1):**
  1. **Ausencia total de fallos por conflicto:** A diferencia del ejercicio anterior (donde 3 vectores separados `0x1000` bytes competían por la misma línea), aquí solo existe **un único vector contiguo de 160 bytes**. Como la caché tiene capacidad para **256 bytes** (8 bloques), el vector entero cabe dentro de la caché sin que ningún bloque se solape ni expulse a otro, independientemente del nivel de asociatividad.
  2. **Máxima localidad espacial y temporal:** Cada lectura `lw` trae un bloque de 32 bytes (8 palabras) provocando 1 fallo inicial; inmediatamente después, la escritura `sw` sobre esa misma palabra aprovecha la **localidad temporal** (acierto garantizado) y las siguientes 7 parejas de lectura/escritura aprovechan la **localidad espacial** dentro del mismo bloque (15 aciertos por cada 1 fallo).
* **Mejor configuración:** Dado que todas empatan con el máximo rendimiento teórico posible (**93.75 % de aciertos**, solo 5 fallos obligatorios de arranque en frío), la elección óptima desde el punto de vista hardware es la de **Correspondencia Directa (`Lines=3, Ways=0, Words/Line=3`)**, por ser la más sencilla, rápida y económica al no necesitar comparadores múltiples ni lógica de reemplazo LRU.

---

### Apartado f) Análisis de las configuraciones de escritura en caché

Al probar las cuatro combinaciones de `Wr. hit` y `Wr. miss` sobre **cualquiera** de las configuraciones de 256 bytes anteriores, se obtienen exactamente los mismos resultados:

| `Wr. hit` | `Wr. miss` | Hits | Misses | Hit Rate | Writebacks / Accesos a RAM |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Write-back** | **Write allocate** | **75** | **5** | **0.9375** | **0 writebacks** *(Óptimo)* |
| **Write-back** | **No write allocate** | **75** | **5** | **0.9375** | **0 writebacks** |
| **Write-through** | **Write allocate** | **75** | **5** | **0.9375** | **40 escrituras directas a RAM** |
| **Write-through** | **No write allocate** | **75** | **5** | **0.9375** | **40 escrituras directas a RAM** |

* **¿Por qué `Write allocate` y `No write allocate` dan exactamente el mismo resultado?**
  Porque en este programa **nunca se produce un fallo en escritura (`Wr. miss`)**. Antes de cada instrucción de escritura `sw s0, 0(t0)`, se acaba de ejecutar una instrucción de lectura `lw s0, 0(t0)` sobre esa **misma dirección**. Por tanto, si el bloque no estaba en caché, ya fue traído por la lectura previa, garantizando que el 100 % de las escrituras sean siempre **aciertos en caché (`Wr. hit`)**.
* **¿Qué configuración de escritura funciona mejor y por qué?**
  Funciona mucho mejor **`Write-back`** (acompañado indiferentemente de `Write allocate` o `No write allocate`):
  * Con **`Write-through`**, cada una de las 40 escrituras `sw` fuerza un acceso inmediato a la memoria principal (40 esperas de 100 ciclos = **4.000 ciclos de penalización**).
  * Con **`Write-back`**, las 40 escrituras se resuelven en 1 ciclo dentro de la caché activando el bit *Dirty* (`D=1`). Como ningún bloque llega a ser expulsado antes de que termine el programa, el contador de **Writebacks es 0**, ahorrando todos los accesos de escritura a la RAM.


## Ejercicio 6.3
Tenemos en el segmento de datos una matriz de 10 filas por 8 columnas con los valores mostrados en el listado del margen derecho. Escribir un programa que calcule la suma de cada columna de la matriz y la almacene en posiciones consecutivas a partir del identificador sumcols. Usar la vista Memory de Ripes para verificar que el resultado que produce el programa es correcto, las sumas deberían ser 460 para la primera columna, 470 para la siguiente y así sucesivamente hasta 530 para la octava. A continuación, completa los siguientes pasos:

![alt text](../images/mat.png)
### Apartado a) Configuración de escritura por defecto
Se configura la caché de datos (`L1 Data Cache`) con tamaño fijo de **256 bytes** y bloques de **32 bytes** (`2^N Words/Line = 3`, es decir, $2^3 = 8$ palabras por bloque $\rightarrow 8$ bloques en total) con las opciones por defecto:
* **Estrategia de reemplazo (*Repl. policy*):** `LRU`
* **Modo de escritura en acierto (*Wr. hit*):** `Write-back`
* **Modo de escritura en fallo (*Wr. miss*):** `Write allocate`

---

### Apartado b) Caché de 256 bytes con Correspondencia Directa
* **Configuración en Ripes:**
  * `2^N Lines`: **3** ($2^3 = 8$ líneas)
  * `2^N Ways`: **0** ($2^0 = 1$ vía por línea)
  * `2^N Words/Line`: **3** ($2^3 = 8$ palabras = 32 bytes)
* **Resultados obtenidos:**
  * **Hits (Aciertos):** `7`
  * **Misses (Fallos):** `81`
  * **Hit rate (Ratio de aciertos):** `0.0795` (7.95 %)
  * **Writebacks:** `1`
* **Explicación:** Cada fila de la matriz ocupa exactamente **32 bytes** (8 palabras = 1 bloque completo de caché). Como la caché de 256 bytes solo tiene **8 líneas** y la matriz tiene **10 filas**, las filas 8 y 9 colisionan en las Líneas 0 y 1, expulsando a las filas 0 y 1. Al recorrer **por columnas**, en cada pasada se leen las 10 filas seguidas: las 2 últimas filas expulsan a las 2 primeras, provocando que en la siguiente columna vuelvan a fallar todas las lecturas de la matriz (80 fallos de lectura + 1 fallo inicial al escribir en `sumcols` + 7 aciertos en `sumcols`).

---

### Apartado c) Caché de 256 bytes Completamente Asociativa
* **Configuración en Ripes:**
  * `2^N Lines`: **0** ($2^0 = 1$ única fila)
  * `2^N Ways`: **3** ($2^3 = 8$ vías)
  * `2^N Words/Line`: **3** ($2^3 = 8$ palabras = 32 bytes)
* **Resultados obtenidos:**
  * **Hits (Aciertos):** `7`
  * **Misses (Fallos):** `81`
  * **Hit rate (Ratio de aciertos):** `0.0795` (7.95 %)
  * **Writebacks:** `1`
* **Explicación:** Como la caché solo tiene 8 huecos (vías) y la matriz tiene 10 filas (más 1 bloque para `sumcols`), con reemplazo **LRU** siempre se expulsa el bloque más antiguo justo antes de volver a necesitarlo en la siguiente columna. El resultado es idéntico al de Correspondencia Directa (**81 fallos**).

---

### Apartado d) Caché de 256 bytes Asociativa por Conjuntos
Probamos las dos combinaciones posibles para repartir los 8 bloques:

#### 1. Asociativa por conjuntos de 2 vías
* **Configuración en Ripes:** `2^N Lines = 2` ($2^2 = 4$ líneas), `2^N Ways = 1` ($2^1 = 2$ vías), `2^N Words/Line = 3`.
* **Resultados obtenidos:**
  * **Hits:** `7` | **Misses:** `81` | **Hit rate:** `0.0795` (7.95 %) | **Writebacks:** `1`

#### 2. Asociativa por conjuntos de 4 vías
* **Configuración en Ripes:** `2^N Lines = 1` ($2^1 = 2$ líneas), `2^N Ways = 2` ($2^2 = 4$ vías), `2^N Words/Line = 3`.
* **Resultados obtenidos:**
  * **Hits:** `7` | **Misses:** `81` | **Hit rate:** `0.0795` (7.95 %) | **Writebacks:** `1`

---

### Apartado e) Análisis de resultados y justificación de la mejor configuración

| Configuración (256 Bytes) | `Lines` | `Ways` | `Words/Line` | Hits | Misses | Hit Rate | Writebacks |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **b) Correspondencia Directa** | 3 | 0 | 3 | 7 | 81 | 0.0795 | 1 |
| **d1) Asoc. Conjuntos (2 vías)** | 2 | 1 | 3 | 7 | 81 | 0.0795 | 1 |
| **d2) Asoc. Conjuntos (4 vías)** | 1 | 2 | 3 | 7 | 81 | 0.0795 | 1 |
| **c) Completamente Asociativa** | 0 | 3 | 3 | 7 | 81 | 0.0795 | 1 |

* **Motivo del bajo rendimiento idéntico (7.95 %):** La matriz completa ocupa **320 bytes** (10 bloques de 32 bytes), superando la capacidad total de la caché (**256 bytes** = 8 bloques). Al recorrerla **por columnas**, cada salto de fila avanza 32 bytes en memoria, pidiendo un bloque distinto en cada iteración. Con política `LRU`, los 10 bloques van expulsándose en cascada continuamente sin aprovechar ninguna de las otras 7 palabras cargadas en cada bloque.
* **Mejor configuración:** Como las cuatro organizaciones obtienen exactamente las mismas estadísticas (`7 Hits` y `81 Misses`), la mejor elección desde el punto de vista hardware es **Correspondencia Directa (`Lines=3, Ways=0, Words/Line=3`)**, ya que ofrece el mismo rendimiento con el hardware más simple, rápido y económico.

---

### Apartado f) Traza de accesos y optimización de la localidad espacial

#### 1. Patrón de accesos observado paso a paso (Versión original)
Al ejecutar paso a paso en la vista `Cache`, se observa la siguiente secuencia de direcciones de lectura en los primeros ciclos:
1. `0x10000000` (`matriz[0][0]`) $\rightarrow$ **Miss** (carga Línea 0)
2. `0x10000020` (`matriz[1][0]`) $\rightarrow$ **Miss** (carga Línea 1)
3. `0x10000040` (`matriz[2][0]`) $\rightarrow$ **Miss** (carga Línea 2)
4. `0x10000060` (`matriz[3][0]`) $\rightarrow$ **Miss** (carga Línea 3)

Cada acceso salta **32 bytes (`0x20`)**, cambiando de línea de caché en cada instrucción y rompiendo por completo la **localidad espacial**.

#### 2. ¿Es posible mejorar la localidad espacial? Código optimizado
![alt text](../images/P6EJ3.png)


## Ejercicio 6.4
Escribe un programa que almacene los números 1 a 1000 en posiciones de
memoria consecutivas a partir de la dirección 0x10000000. Genera los valores
en un bucle, contando en un registro desde 1 hasta 1000, escribiendo en cada
iteración el valor en la posición adecuada. Ejecuta el programa y usa la vista
Memory de Ripes para verificar que el resultado que produce es correcto, como
se aprecia parcialmente a la derecha. A continuación, completa los siguientes
pasos:

![alt text](image.png)
### Apartado a) Configuración inicial de escritura
En la pestaña `L1 Data Cache`, se establecen las opciones:
* **Estrategia de reemplazo (*Repl. policy*):** `LRU`
* **Modo de escritura en acierto (*Wr. hit*):** `Write-back` (por defecto)
* **Modo de escritura en fallo (*Wr. miss*):** `No write allocate`

---

### Apartado b) Pruebas con `No write allocate` (256 y 512 bytes)

Al probar distintas configuraciones de 256 y 512 bytes (Correspondencia Directa, Completamente Asociativa y Asociativa por Conjuntos, con bloques de 32 bytes `Words/Line = 3`), los resultados son idénticos en **todas ellas**:

| Configuración (256 B o 512 B) | `Wr. miss` | Hits | Misses | Hit Rate | Writebacks / Accesos RAM |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Cualquier organización (CD / CA / AC)** | `No write allocate` | **0** | **1000** | **0.0000 (0 %)** | **0 writebacks** (1000 escrituras directas a RAM) |

* **¿Qué ocurre y a qué se debe este comportamiento?**
  La tasa de aciertos es **0 % (`0 Hits` y `1000 Misses`)** en todos los casos. Esto ocurre porque:
  1. El programa **solo realiza operaciones de escritura (`sw`)** sobre direcciones de memoria que nunca se habían leído previamente, por lo que **la caché comienza completamente vacía** (`Valid = 0` en todas las líneas).
  2. Al tener seleccionada la política **`No write allocate`**, cada vez que se produce un fallo de escritura (`sw`), el dato se escribe directamente en la memoria principal (RAM) **sin cargar el bloque en la caché**.
  3. Como ningún bloque llega a alojarse nunca en la caché, todas las líneas permanecen vacías durante toda la ejecución y **las 1000 escrituras fallan sistemáticamente**, anulando por completo la utilidad de la caché (dando igual su tamaño o asociatividad).

---

### Apartado c) Pruebas con `Write allocate` (256 y 512 bytes)

Al cambiar `Wr. miss` a **`Write allocate`** (manteniendo bloques de 32 bytes, `Words/Line = 3`, es decir, 8 palabras por línea) y repetir las pruebas:

| Tamaño | Configuración | `Lines` | `Ways` | `Words/Line` | Hits | Misses | Hit Rate | Writebacks |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **256 B** | Correspondencia Directa (CD) | 3 | 0 | 3 | **875** | **125** | **0.8750** | **117** |
| **256 B** | Completamente Asociativa (CA) | 0 | 3 | 3 | **875** | **125** | **0.8750** | **117** |
| **256 B** | Asociativa por Conjuntos (2 vías) | 2 | 1 | 3 | **875** | **125** | **0.8750** | **117** |
| **256 B** | Asociativa por Conjuntos (4 vías) | 1 | 2 | 3 | **875** | **125** | **0.8750** | **117** |
| **512 B** | Correspondencia Directa (CD) | 4 | 0 | 3 | **875** | **125** | **0.8750** | **109** |
| **512 B** | Completamente Asociativa (CA) | 0 | 4 | 3 | **875** | **125** | **0.8750** | **109** |
| **512 B** | Asociativa por Conjuntos (2 vías) | 3 | 1 | 3 | **875** | **125** | **0.8750** | **109** |

* **Explicación de resultados:** Con `Write allocate`, al escribir la primera palabra de un bloque (`0x10000000`) se produce 1 fallo que trae el bloque de 32 bytes (8 palabras) a la caché; las siguientes **7 escrituras consecutivas** dentro de ese bloque son **aciertos en caché**. Como hay 1000 palabras y cada bloque aloja 8 palabras, se producen exactamente $1000 / 8 = \mathbf{125\text{ fallos}}$ y $1000 - 125 = \mathbf{875\text{ aciertos}}$ (**87.5 % de Hit Rate**).
* **¿Cuál es la mejor configuración?**
  Dado que el acceso es **estrictamente secuencial** (sin reutilización de bloques antiguos), todas las organizaciones empatan en tasa de aciertos (`87.5 %`). Entre ellas, la **mejor configuración es Correspondencia Directa** (`Lines=3, Ways=0` en 256 B o `Lines=4, Ways=0` en 512 B), ya que logra el mismo rendimiento sin la complejidad ni el coste hardware de la asociatividad. *(Nota: El tamaño de 512 B realiza 8 writebacks menos al final simplemente porque retiene 16 bloques sin expulsar en lugar de 8).*

---

### Apartado d) Mejor configuración posible con límite de 256 bytes

Como este programa presenta una **localidad espacial perfecta** (escritura puramente secuencial de 1000 palabras contiguas sin reutilización posterior), el parámetro que más dispara el rendimiento dentro de un límite fijo de **256 bytes** ($2^6$ palabras = 64 palabras totales) es **maximizar el tamaño de cada línea/bloque (`Words/Line`)** a costa de reducir el número de líneas (`Lines`), manteniendo **Correspondencia Directa (`Ways = 0`)** y **`Write allocate` + `Write-back`**.

* **Configuración óptima en Ripes (256 bytes = $2^8$ bytes):**
  * `2^N Lines`: **0** ($2^0 = 1$ línea)
  * `2^N Ways`: **0** ($2^0 = 1$ vía — Correspondencia Directa)
  * `2^N Words/Line`: **6** ($2^6 = 64$ palabras por línea = **256 bytes por bloque**)
  * `Wr. hit`: **Write-back** | `Wr. miss`: **Write allocate**

* **Resultados obtenidos con esta configuración:**
  * **Hits (Aciertos):** `984`
  * **Misses (Fallos):** `16` ($\lceil 1000 / 64 \rceil = 16$ bloques en total)
  * **Hit rate (Ratio de aciertos):** **`0.9840` (98.40 %)**
  * **Writebacks:** `15`

* **Justificación:** Al concentrar los 256 bytes en **un único bloque gigante de 64 palabras**, cada fallo de escritura trae espacio para 64 enteros consecutivos, logrando **63 aciertos por cada 1 fallo** y elevando la tasa de aciertos desde el 87.5 % hasta el **98.40 %**.