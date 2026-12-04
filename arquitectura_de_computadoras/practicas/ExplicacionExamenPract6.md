# Explicación tal cual del Examen según Gaitan

> Se va a ceñir bastante a estos tipos de ejercicio por lo que ha comentado en clase. El **6.3 es muy parecido al examen**.

## Ideas clave

1. **Recorrer una matriz por columnas** y hacer una operación en cada columna (puede ser cualquiera: sumar, contar, comparar…).
2. **Dos bucles:** el externo avanza por **columnas (j)** y el interno por **filas (i)**.
3. **Identificar la configuración** de caché que estamos usando.
4. **Justificar** por qué una configuración va mejor que otra.
5. **Desglosar los accesos:** número de acceso, posición y dirección. Ir copiándolos en un bloc de notas.
6. Pensar si **renta escribir directamente en RAM** un dato que no vamos a volver a modificar.
7. Cae **principio de localidad**: hay que saber identificarlo.
8. **Mejorar el programa:** recorrer por filas y obtener el mismo resultado.


## 1. El programa por columnas (ejemplo exacto que ha explicado )
 
Ejemplo: matriz de **10 filas × 8 columnas** (enteros de 4 bytes). Para cada columna, se **cuentan los valores mayores que 50** y el total se guarda en `res[j]`.
 
```asm
.data
M:   .word  0, 1, 2, 3, 4, 5, 6, 7
     .word  8, 9,10,11,12,13,14,15
     .word 16,17,18,19,20,21,22,23
     .word 24,25,26,27,28,29,30,31
     .word 32,33,34,35,36,37,38,39
     .word 40,41,42,43,44,45,46,47
     .word 48,49,50,51,52,53,54,55
     .word 56,57,58,59,60,61,62,63
     .word 64,65,66,67,68,69,70,71
     .word 72,73,74,75,76,77,78,79
 
.bss
res: .zero 32              # 8 resultados x 4 bytes
 
.text
    la   s0, M
    la   s1, res
    li   s2, 50
    li   t0, 0             # j = columna
    li   t5, 8
    li   t6, 10
externo:                   # recorre columnas
    li   t1, 0             # i = fila
    li   t2, 0             # contador de la columna
    slli t3, t0, 2
    add  t3, s0, t3        # dirección de M[0][j]
interno:                   # recorre filas
    lw   t4, 0(t3)
    ble  t4, s2, sigue
    addi t2, t2, 1         # uno más mayor que 50
sigue:
    addi t3, t3, 32        # bajar una fila = 8 columnas x 4 bytes
    addi t1, t1, 1
    blt  t1, t6, interno
    slli t4, t0, 2
    add  t4, s1, t4
    sw   t2, 0(t4)         # una sola escritura por columna
    addi t0, t0, 1
    blt  t0, t5, externo
    li   a7, 10
    ecall
```
 
## 2. Desglose de accesos
 
`dirección = base + (i × 8 + j) × 4`, con base de `M` = `0x10000000` y `res` en `0x11000000`.
 
| Acceso | Tipo | Posición | Dirección |
|---|---|---|---|
| 1 | lectura | M[0][0] | `0x10000000` |
| 2 | lectura | M[1][0] | `0x10000020` |
| 3 | lectura | M[2][0] | `0x10000040` |
| 4 | lectura | M[3][0] | `0x10000060` |
| 5 | lectura | M[4][0] | `0x10000080` |
| 6 | lectura | M[5][0] | `0x100000A0` |
| 7 | lectura | M[6][0] | `0x100000C0` |
| 8 | lectura | M[7][0] | `0x100000E0` |
| 9 | lectura | M[8][0] | `0x10000100` |
| 10 | lectura | M[9][0] | `0x10000120` |
| 11 | **escritura** | res[0] | `0x11000000` |
| 12 | lectura | M[0][1] | `0x10000004` |
| 13 | lectura | M[1][1] | `0x10000024` |
 
- Bajar una **fila** (misma columna): **+32 bytes** (`0x20`).
- Pasar a la **columna** siguiente (misma fila): **+4 bytes**.
- En Ripes la traza se saca mirando **Access address**.
- Total: 80 lecturas + 8 escrituras = **88 accesos**.
 
## 3. Configurar la caché en Ripes
 
**Tamaño en bytes = 2^(lines + log₂(vías) + words + 2)**
 
| Término | Qué es |
|---|---|
| `lines` | exponente de líneas (3 → 2³ = 8 líneas) |
| `log₂(vías)` | 1 vía → 0, 2 → 1, 4 → 2, 8 → 3, 16 → 4 |
| `words` | exponente de palabras por línea (3 → 8 palabras) |
| `+2` | porque cada palabra son 4 bytes (2²) |
 
La suma de exponentes da el tamaño: **8 → 256 B**, **9 → 512 B**, **10 → 1024 B**.
 
| 256 bytes | Lines | Ways | Words | Suma |
|---|---|---|---|---|
| Directa | 3 | 1 (2⁰) | 3 | 3+0+3+2 = 8 |
| 2 vías | 2 | 2 (2¹) | 3 | 2+1+3+2 = 8 |
| 4 vías | 1 | 4 (2²) | 3 | 1+2+3+2 = 8 |
| Totalmente asociativa | 0 | 8 (2³) | 3 | 0+3+3+2 = 8 |
| Directa, línea de 4 | 4 | 1 (2⁰) | 2 | 4+0+2+2 = 8 |
 
**Tiempo = aciertos + 102 × fallos** · **Tasa de aciertos = aciertos / accesos** · \*Random cambia en cada ejecución.

## 5. Por qué una configuración va mejor que otra

- **TA, 4 palabras, 16 vías (la mejor):** los 10 bloques de una columna caben a la vez, así que las 3 columnas siguientes aciertan. Solo hay **22 fallos, los inevitables** (primera vez de cada bloque: 20 de `M` + 2 de `res`).
- **TA, 8 palabras, 8 vías, LRU (la peor):** cada columna toca 10 bloques y solo caben 8. LRU expulsa justo el que se va a necesitar → **0 aciertos**.
- **Random:** a veces conserva bloques que LRU habría expulsado, por eso mejora.
- **Directa, 8 palabras:** varios bloques compiten por la misma línea (fallos de conflicto): filas 0 y 8, filas 1 y 9, y además `res`.
- **2 vías:** las filas 0, 4 y 8 van al mismo conjunto y solo caben 2.
- **Directa, 4 palabras:** con este paso de 32 bytes solo se aprovechan las líneas pares.
- **Directa, 16 palabras:** cada fallo trae 64 bytes (más localidad espacial), aunque quedan conflictos al haber solo 4 líneas.

## 6. ¿Renta escribir directamente en RAM?

`res[j]` se escribe una vez y **no se vuelve a leer ni modificar**.

- **Write-through:** escribe en caché y en RAM a la vez.
- **Write-back:** escribe en caché y pasa a RAM al expulsar la línea.
- **No write allocate:** si la escritura falla, va a RAM **sin traer el bloque** a caché.

La idea de ir directo a RAM tiene sentido porque no reutilizamos `res[j]`. **Pero ojo:** los resultados están seguidos (`res[0]`, `res[1]`…). Con *write allocate*, tras traer el bloque las siguientes escrituras aciertan. Con *no write allocate* las 8 fallan: **28 fallos frente a 22** (2916 frente a 2310 ciclos). Hay que mirar los números, no decidirlo de memoria.

## 7. Principio de localidad

| Tipo | Significado | En el programa |
|---|---|---|
| **Temporal** | volver a usar pronto **la misma** dirección | instrucciones de los bucles; escribir varias veces en `res[j]` en la versión por filas |
| **Espacial** | usar pronto direcciones **cercanas** | recorrer `M[0][0]`, `M[0][1]`, `M[0][2]`… |

Leer cada elemento de `M` una sola vez **no** es localidad temporal sobre ese dato.

## 8. Versión mejorada: por filas

Recorremos toda la fila 0, columna a columna. Si el valor es mayor que 40, escribimos `1` en `res[j]` (en `.bss`). Luego fila 1, etc.

Sustituye el bloque `.text` (los datos son los mismos):

```asm
.text
    la   s0, M             # puntero que avanza por M
    la   s1, res
    li   s2, 40
    li   s3, 1
    li   t0, 0             # i = fila
    li   t5, 8
    li   t6, 10
externo:                   # recorre filas
    li   t1, 0             # j = columna
interno:                   # recorre columnas
    lw   t4, 0(s0)
    ble  t4, s2, sigue
    slli t3, t1, 2
    add  t3, s1, t3
    sw   s3, 0(t3)         # res[j] = 1
sigue:
    addi s0, s0, 4         # siguiente elemento
    addi t1, t1, 1
    blt  t1, t5, interno
    addi t0, t0, 1
    blt  t0, t6, externo
    li   a7, 10
    ecall
```

Accesos: `0x10000000` → `0x10000004` → `0x10000008`… (**localidad espacial**).

| Configuración (256 B, LRU, WB, WA) | Por columnas: aciertos / fallos / ciclos | Por filas: aciertos / fallos / ciclos | Ganancia |
|---|---|---|---|
| Directa, 8 palabras | 42 / 46 / 4734 | 93 / 26 / 2745 | 1,72 |
| TA, 8 palabras, 8 vías | 0 / 88 / 8976 | 108 / 11 / 1230 | 7,30 |
| TA, 4 palabras, 16 vías | 66 / 22 / 2310 | 97 / 22 / 2341 | 0,99 |

**Ganancia = T antes / T después.** La versión por filas hace 119 accesos (80 lecturas + 39 escrituras). En la última configuración no mejora porque ya solo tenía los fallos inevitables.

## Lo que hay que saber hacer (Tal cual la rúbrica que va a usar)

**Programa**
- [ ] Resultados en `.bss` (`.zero`)
- [ ] Ver el resultado en la vista **Memory**
- [ ] Comprobar los valores esperados (aquí: las 8 posiciones de `res` a `1`)
- [ ] Usar solo los registros imprescindibles

**Configuraciones**
- [ ] Comparar siempre el mismo tamaño
- [ ] `Ways`: número entero
- [ ] Aciertos, fallos, tasa y tiempo
- [ ] Explicar el porqué de cada fila

**Patrón y localidad**
- [ ] Traza con **Access address**
- [ ] Localidad temporal y espacial
- [ ] Nueva versión con el mismo resultado
- [ ] Ganancia = T antes / T después
