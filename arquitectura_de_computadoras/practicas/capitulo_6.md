# Práctica 6 Memoria Caché

## 1. Fundamentos y Cálculo de Rendimiento

* **El problema del cuello de botella**: La CPU es varios órdenes de magnitud más rápida que la memoria principal (RAM). Reducir los viajes a la RAM usando la memoria caché es clave para el rendimiento

* **Tiempos de referencia (en ciclos de reloj)**

    * **Acceso en caché (HIT)**: `1 ciclo`. El procesador no se detiene
    * **Acceso a memoria principal**: `100 ciclos`. Detiene el cauce de ejecución
    * **Fallo en caché (miss)**: `102 ciclos` en total (1 comprobación inicial en caché + 100 ciclos de lectura / escritura en RAM + 1 ciclo de actualización de la caché)
    * **Fórmula rápida de penalización**: Cada fallo añade 100 **ciclos extra** respecto a un acierto

> $$\text{Ciclos de penalización} = \text{Número de fallos} \times 100$$

## 2. Arquitectura y Terminología en Ripes

> Para acceder a la vista de la caché debemos mirar en el lado izquierdo y darle a donde pone caché

![alt text](../images/cac.png)
En el simulador Ripes, todos los parámetros estructurales se expresan como exponentes de **potencias en base 2 ($2^x$)**

| Parámetro en Ripes | Significado | Cálculo real |
|---|---|---|
| Words/Line ($W$) | Tamaño del bloque (en palabras de 32 bits / 4 bytes). | $2^W$ palabras $\rightarrow 2^{W+2}$ bytes |
| Lines ($L$) | Número de filas o conjuntos de la caché. | $2^L$ líneas |
| Ways ($V$) | Vías o planos (nivel de asociatividad). | $2^V$ vías |


### Tipos de correspondencia según Ways y Lines
* **Correspondencia Directa (CD)**: `Ways = 0` ($2^0 = 1$ vía por línea). Cada bloque de RAM solo puede ir a una fila concreta

* **Asociativa por Conjuntos (AC)**: `Ways > 0` y `Lines > 0`. Varias vías por cada fila.

* **Completamente Asociativa (CA)**: `Lines = 0` ($2^0 = 1$ única fila con $2^V$ vías). Cualquier bloque puede ir a cualquier hueco.

### Fórmula del tamaño total de la caché

$$\text{Tamaño en bytes} = 2^{\text{Words/Line} + \text{Lines} + \text{Ways} + 2}$$

(Ejemplo: $2^3$ palabras $\times 2^3$ líneas $\times 2^1$ vías $\times 4$ bytes = $2^{3+3+1+2} = 2^9 = 512$ bytes).

## 3. Políticas de Configuración (Caché de Datos)
Si nos metemos a caché podemos ver dos páginas: **L1 Data Caché** y **L1 Instr Cache**. Aunque solo utilizaremos `L1 Data caché`. Tenemos que fijar su tamaño en los apartados **Lines Ways y Words/Line** y elegir que estrategia emplearán para la sustitución de bloques y la realización de escrituras en memoria

![alt text](../images/confi.png)

**1. Estrategia de reemplazo (qué bloque expulsar cuando la caché está llena):**

* **LRU (Least Recently Used)**: Expulsa el bloque que lleva más tiempo sin usarse. Es la opción por defecto y la mejor si el código respeta el principio de localidad

* **Random:** Expulsa un bloque al azar. Rinde mejor que LRU en cachés muy pequeñas cuando el programa tiene muy mala localidad espacial

**2. Modo de escritura en acierto (Write Hit):**

* **Write-back:** Escribe solo en la caché y marca la línea como modificada (`D = 1`). Solo vuelca a la RAM cuando ese bloque vaya a ser reemplazado. (Por defecto)

* **Write-through**: Escribe simultáneamente en la caché y en la RAM

**3. Modo de escritura en fallo (Write Miss):**

* **Write allocate**: Trae el bloque desde la RAM a la caché y luego escribe en él

* **No write allocate**: Escribe directamente en la RAM sin cargar el bloque en la caché

## 4. Anatomía del Diagrama y Direccionamiento
Cuando la CPU accede a una dirección de 32 bits (ej. `0x10000320`), Ripes la descompone de derecha a izquierda en cuatro campos:

* **Byte (2 bits)**: Selecciona el byte exacto dentro de la palabra (como 1 palabra = 4 bytes, siempre son $2^2 \rightarrow 2$ bits)

* **Palabra (W bits)**: Selecciona la palabra dentro del bloque (ej. si hay $2^3 = 8$ palabras/línea, ocupa 3 bits)

* **Línea (L bits)**: Selecciona la fila de la caché donde buscar (ej. si hay $2^3 = 8$ líneas, ocupa 3 bits)

* **Etiqueta / Tag (bits restantes)**: Los bits de la izquierda ($32 - 2 - W - L$). Se compara con el campo Tag de la caché para saber si el bloque guardado ahí es realmente el que buscamos

### Bits de estado en el margen izquierdo

* **V (Valid)**: `0` si la línea está vacía (al iniciar), `1` si ya contiene datos válidos traídos de RAM
* **D (Dirty)**: `1` si el dato ha sido modificado en caché (Write-back) y está pendiente de guardarse en RAM
* **LRU:** Indica el historial de uso en cachés asociativas (`0` = usado más recientemente; el valor más alto será el siguiente en ser expulsado). (No aparece en Correspondencia Directa porque no hay nada que elegir)

![alt text](../images/acceso.png)

> Para ver el rendimiento y las estadísticas debemos darle a:

Caché > Plot Configuration > Statics

![alt text](../images/cache.png)

Los datos que nos interesan son los de : **Statics**

* **Hit Rate**: La ratio de aciertos expresadas como un valor en el intervalo [ 0 - 1 ]. EL valor 0.9788 se interpreta como 97.88% de aciertos

* **Hits**: Un contador del número absoluto de accesos que han resutlado en aciertos

* **Writebacks**: Contador con el número de escrituras realizadas en caché

* **Misses**: un contador con el número absoluto de accesos que han resultado fallidos y, por tanto, han implicado traer
desde memoria principal a la caché una nueva línea

## 5. Caso Práctico: Impacto del Código y Hardware


### 5.1. Evolución del código (Optimizaciones Software)

### Versión 1 (Original — Mala localidad espacial):
* **Disposición en memoria:** La variable `filas` está antes de la matriz (`0x10000000`) y columnas está después (`0x10000324`). Aunque se leen en ciclos seguidos (localidad temporal), caen en líneas de caché distintas **(sin localidad espacial)**

* **Recorrido de la matriz**: El bucle interior decrementa `t1` (filas) y el exterior `t2` (columnas), por lo que recorre la matriz por columnas. Como cada fila ocupa 80 bytes ($20 \text{ enteros} \times 4 \text{ bytes}$), cada acceso salta 80 bytes en memoria. Al ser los bloques de 32 bytes, cada lectura cae en una línea distinta y desaprovecha los otros 7 enteros traídos en el bloque

![alt text](../images/programa4.png)

### Versión 2 (Agrupación de variables):

* **Cambio**: Se mueve la etiqueta `filas` justo debajo de columnas en la sección `.data`

* **Efecto**: Ambas variables quedan en direcciones contiguas (`0x10000320` y `0x10000324`), compartiendo la misma línea de caché. Al leer una, la otra ya está cargada (acierto garantizado)

* **Beneficiario**: La caché de **Correspondencia Directa (CD)** es la que más mejora, ya que antes sufría expulsiones continuas cuando los elementos de la matriz coincidían en la misma línea que `filas` o `columnas`

![alt text](../images/v2.png)

### Versión 3 (Recorrido por filas — Máxima localidad espacial):
* **Cambio**: Se intercambian los índices de los bucles (t2 columnas en el bucle interior, t1 filas en el exterior)

* **Efecto**: Ahora se recorren posiciones de memoria consecutivas (de 4 en 4 bytes). Al cargar un bloque de 32 bytes, se aprovechan los 8 enteros seguidos antes de pedir el siguiente bloque

* **Resultado**: La tasa de aciertos sube drásticamente (88.4% en 256B CD y 95.75% en cachés asociativas), haciendo que una caché pequeña de 256 B rinda prácticamente igual que una de 512 B

![alt text](../images/v3.png)

### 5.2. Impacto de la configuración Hardware y Reemplazo
* **Tamaño de caché**: Duplicar el tamaño (de 256 B a 512 B) siempre mejora los aciertos porque caben más bloques simultáneamente sin expulsarse entre sí

* **Asociatividad**

* Con cachés pequeñas (256 B) y mal código, la **Asociativa por Conjuntos** (AC) supera claramente a la de Correspondencia Directa (CD)
* Con cachés grandes (512 B) o código bien optimizado, **AC** y **Completamente Asociativa (CA) empatan** en aciertos. En la práctica se elige **AC** porque requiere un hardware más simple y rápido al buscar etiquetas.

* **Estrategia de reemplazo (LRU vs. Random):**

* **LRU** es mejor por defecto cuando el código respeta el principio de localidad.

* **Excepción:** En cachés muy pequeñas (256 B) con código sin optimizar (Versión 1), **Random** (75%–77% aciertos) supera a **LRU** (~68%), porque LRU confía en una localidad espacial que el programa está rompiendo constantemente.

![alt text](../images/grafica.png)

## 6. La Caché en Accesos de Escritura en Memoria
Para probar las políticas de escritura (`Wr. hit` y `Wr. miss`), se modifica el programa pasando los argumentos a la subrutina `direccion` a través de memoria en lugar de usar registros:

### 6.1. Cambios introducidos en el código

**1. Nuevas variables en `.data` (justo detrás de `columnas` y `filas`):**

```asm
fil: .word 0   # Guarda la fila a consultar
col: .word 0   # Guarda la columna a consultar
dir: .word 0   # Guarda la dirección calculada por la subrutina
```

**2. Modificación del flujo:**

* En cada iteración del bucle se ejecuta `sw` para guardar `t1` en `fil` y `t2` en `col`
* La subrutina `direccion` lee (`lw`) `fil` y `col` de memoria, calcula la dirección del elemento y la escribe (`sw`) en `dir`
* El bucle principal lee (`lw`) `dir` para acceder finalmente al dato de la matriz

* **Entorno fijo de prueba**: Caché de **256 bytes, Asociativa por Conjuntos** y reemplazo **LRU** (la mejor relación rendimiento/coste hardware)

### 6.2. Comparativa de Políticas de Escritura
| Política Wr. hit | Política Wr. miss | Writebacks (accesos a RAM) | Hits | Misses | Hit Rate |
|---|---|---:|---:|---:|---:|
| Write-through | Write allocate | 600 | 1786 | 26 | 0.9857 |
| Write-through | No write allocate | 600 | 1784 | 28 | 0.9845 |
| Write-back | Write allocate | 0 | 1786 | 26 | 0.9857 |
| Write-back | No write allocate | 2 | 1784 | 28 | 0.9845 |

### 6.3. Análisis y Conclusiones de Escritura

**1. Acierto en escritura (`Wr. hit`):**

* **Write-through**: Escribe a la vez en caché y en RAM. Garantiza coherencia inmediata entre ambas memorias (importante en sistemas reales multinúcleo), pero penaliza mucho el rendimiento al provocar 600 escrituras en RAM innecesarias sobre las mismas variables (`fil`, `col`, `dir`)

* **Write-back**: Escribe solo en la caché y activa el bit **D (Dirty)** en la línea modificada (en Ripes se marca con otro color la palabra pendiente). Solo vuelca el bloque a la RAM si esa línea tiene que ser expulsada. Reduce los accesos a RAM de 600 a **0** (o 2)

![alt text](../images/immm.png)
**Fallo en escritura (`Wr. miss`):**

* **Write allocate**: Si el bloque no está en caché, lo trae primero desde RAM y luego escribe en él

* **No write allocate**: Escribe directamente en RAM sin traer el bloque a caché

No hay apenas diferencia ya que las variables `fil`,`col` y `dir` están declaradas justo detrás de la matriz `v`. AL leer los últimos elementos de la matriz, el bloque de 32 bytes ya arrastró consigo esas variables a la caché por lo  que casi todas las escrituras posteriores resultaron ser *aciertos* (`Wr. hit`)