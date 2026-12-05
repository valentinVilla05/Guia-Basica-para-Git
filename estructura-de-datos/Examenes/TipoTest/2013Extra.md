# Extraordinaria 2013

**1. [F]** Una cola con prioridad es siempre una eedd lineal, de acceso secuencial y dinámica.

> **Explicación**: Falso: una cola con prioridad es un Tipo Abstracto de Datos (TAD) que define el comportamiento (extraer el elemento más prioritario), no su implementación interna. Puede implementarse mediante un *heap* (montículo binario), que es una estructura jerárquica (no lineal), y sobre un vector estático (no dinámica).

**2. [V]** Un patrón de clase instanciado para el tipo T=int puede que no compile al instanciarlo para T=MiClase

> **Explicación**: Verdadero: las plantillas (*templates*) en C++ verifican las operaciones sobre el tipo `T` en tiempo de instanciación. Si el código de la plantilla usa operadores como `<`, `==`, `+` o `<<` que sí existen para `int` pero no están sobrecargados en `MiClase`, se producirá un error de compilación.

**3. [F]** Si la clase A tiene como atributo un vector dinámico de objetos tipo B entonces entre ambas clases debe existir una relación de composición.

> **Explicación**: Falso: la composición implica una relación fuerte de propiedad y ciclo de vida (los objetos `B` no existen sin `A` y se destruyen con él). Un vector de objetos (o punteros) también puede implementar una relación de **agregación** o asociación múltiple si los objetos `B` se crean fuera de `A` y se copian o referencian en él.

**4. [V]** Un dato almacenado en un vector dinámico, que no sufre ningún tipo de modificación, puede que cambie su posición de memoria. Sin embargo no ocurre lo mismo si se insertara en una lista enlazada.

> **Explicación**: Verdadero: si se insertan nuevos elementos en el vector dinámico y este supera su capacidad reservada, debe realojar todo su contenido en un nuevo bloque de memoria contigua más grande, cambiando la dirección de todos sus elementos. En una lista enlazada, cada nodo se reserva dinámicamente de forma independiente y nunca se mueve de sitio al añadir o borrar otros nodos.

**5. [F]** Si P y Q son dos conjuntos de bits de tamaños 7 y 15 respectivamente, entonces P.interseccion(Q) puede tener tamaño 10.

> **Explicación**: Falso: el tamaño (cardinalidad) de la intersección de dos conjuntos $P \cap Q$ nunca puede ser mayor que el tamaño del menor de los dos conjuntos ($\min(\vert{}P\vert{}, \vert{}Q\vert{}) = \min(7, 15) = 7$). Por tanto, es imposible que tenga tamaño 10.

**6. [F]** Dado el siguiente árbol B, una inserción de un dato en los subárboles B o C implica una rotación doble, primero a izquierdas y luego a derechas.

```text
      (k1)
      /  \
    [A]  (k3)
         /  \
       (k2) [D]
       /  \
     [B]  [C]
```

> **Explicación**: Falso: en primer lugar, el diagrama muestra un árbol binario de búsqueda / AVL (no un árbol B, que es multicamino y se balancea por división/fusión, no por rotaciones). En segundo lugar, incluso tratándose de un árbol AVL, el desequilibrio está en el hijo izquierdo ($k_2$) del hijo derecho ($k_3$) de $k_1$ (caso **Derecha-Izquierda**), por lo que la rotación doble necesaria sería primero a **derechas** (sobre $k_3$) y luego a **izquierdas** (sobre $k_1$), justo al revés de lo que indica el enunciado.

**7. [V]** En una tabla hash que contiene casillas vacías y disponibles, la búsqueda no para cuando se encuentra una casilla disponible.

> **Explicación**: Verdadero: en direccionamiento abierto con borrado perezoso (*lazy deletion*), una casilla **disponible** (borrada previamente) indica que antes hubo un dato ahí, por lo que una clave buscada pudo haber colisionado en ella y saltado a posiciones posteriores. La búsqueda solo puede detenerse con certeza al encontrar la clave o al llegar a una casilla **vacía** (nunca usada).

**8. [F]** Averiguar los ejes de entrada a un nodo en un grafo dirigido implementado mediante listas invertidas es más eficiente que implementado sobre una matriz de adyacencia.

> **Explicación**: Falso: en una matriz de adyacencia, los arcos entrantes a un nodo $j$ se obtienen recorriendo su columna ($O(|V|)$). En una implementación estándar de listas de adyacencia (que almacena arcos salientes), para hallar los entrantes habría que recorrer todas las listas ($O(|V| + |E|)$). Incluso si "listas invertidas" se refiere a listas de adyacencia de arcos entrantes, su coste en el peor caso sigue siendo $O(|V|)$, no estrictamente más eficiente asintóticamente en el caso peor.

**9. [F]** Si un nodo de un árbol B de orden 21 se queda con 10 elementos, entonces el nodo siempre desaparece reubicando sus datos en los nodos hermanos.

> **Explicación**: Falso: en un árbol B de orden $m = 21$, el número mínimo de claves por nodo (excepto la raíz) es $\lceil m/2 \rceil - 1 = \lceil 21/2 \rceil - 1 = 11 - 1 = 10$ elementos. Al quedarse con 10 elementos, cumple el mínimo permitido y no hay subdesbordamiento (*underflow*). Además, incluso si bajara de 10, primero se intenta redistribuir (pedir prestado a un hermano) antes de fusionar y hacer desaparecer el nodo.

**10. [F]** Para almacenar millones de estrellas se ha optado por utilizar una malla regular. Para implementar la función de búsqueda de una estrella conocida su ascensión y declinación sólo es necesario visitar una casilla de la malla.

> **Explicación**: Falso: debido a problemas de precisión en coma flotante en las coordenadas (ascensión recta y declinación) o a que una estrella caiga justo en el borde/frontera entre celdas de la malla, consultar únicamente la casilla teórica puede fallar al encontrarla, siendo necesario revisar también las casillas adyacentes dentro de un margen de tolerancia ($\epsilon$).