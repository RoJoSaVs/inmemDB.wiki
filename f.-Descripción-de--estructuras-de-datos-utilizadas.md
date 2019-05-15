Descripción de las estructuras de datos desarolladas:

**•Arboles AA:**
Los árboles AA son una modificación de los arboles rojo-negro, que, a diferencia de estos últimos, solo pueden agregar nodos rojos como un hijo derecho. Estos arboles intentan mantener su altura tan baja como sea posible automáticamente. Para este proceso, utilizan la torsión, que es una rotación derecha que se realiza cunado una inserción o un borrado genera un enlace rojo izquierdo, y la división, que es una rotación izquierda que ocurre cuando una inserción o borrado crea dos nuevos enlaces negros

**•Arboles AVL:**
Los arboles AVL son arboles donde se cumple un equilibrio en el cual la altura de los subárboles derecho e izquierdo no se diferencian en más de uno. Fue el primer árbol de búsqueda auto balanceable que se creó. Si al realizar una inserción o un borrado se desequilibra, se deben realizar una serie de rotaciones.

**•Árbol B:**
Los arboles b son estructuras de datos jerárquicas son arboles balanceados de búsquedas, pero cada nodo puede poseer mas de dos hijos. Estos árboles deben tener un numero variable de nodos hijo dentro de un rango predefinido, y al realizar inserciones o borrados, la cantidad de nodos hijos cambia dentro un nodo. Estos árboles no necesitan desbalancearse tan frecuentemente como el resto de los balancearles.

**•Arboles binarios de búsqueda:**
Un árbol binario de búsqueda es un tipo de estructuras de datos que cumple que el subárbol izquierdo contiene valores que el subárbol derecho. La altura en el peor de los casos es a lo mucho la cantidad de nodos que existen. La búsqueda suele ser muy eficiente.

**•Lista doblemente enlazada enlazada:**
Una lista es una estructura de datos lineal que almacena nodos que generalmente están relacionados con otros nodos mediante referencias, que apuntan a los nodos anterior y siguiente. Estas listas pueden insertar o borrar nodos.

**•Árbol rojo-negro:**
Un árbol rojo negro es un tipo de estructuras de datos complejo, pero con un buen caso de peor tiempo de ejecución donde cada nodo tiene un atributo de color que puede ser rojo o negro (de ahí el nombre de la estructura). Estos arboles deben cumplir los requisitos de los arboles binarios de búsqueda (ya que son una versión mejorada de estos), además de que
-todos los nodos son rojos o negros
-la raíz es negra
-todas las hojas son negras
-los nodos rojos tuenen dos nodos hijos negros
-cada camino desde un nodo a sus hojas contiene y mismo número de nodos negros

**•Arboles Splay:**
Son arboles binarios de búsqueda con la característica de que los elementos más recientemente añadidos también son también los más rápidos de acceder. Para ciertas secuencias, se puede comportar mejor que otros arboles incluso cuando no se conoce el patrón de la secuencia
