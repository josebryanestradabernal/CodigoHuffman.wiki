# Algoritmo de Huffman

## Descripción
 Es un algoritmo de compresión de datos basado en el conteo de caracteres de un archivo para de esta forma asignarle un código mas corto a ese carácter tomando en cuenta la frecuencia con la que aparece dicho código binario.



## Algoritmo

1. Contar cuantas veces aparece cada carácter. Y crear una lista enlazada con la información de caracteres y frecuencias.
2. Ordenar la lista de menor a mayor en función de la frecuencia.
3. Convertir cada elemento de la lista en un árbol.
4. Fusionar todos estos árboles en uno único, para hacerlo se sigue el siguiente proceso, mientras la lista de árboles contenga más de un elemento:
* Con los dos primeros árboles formar un nuevo árbol, cada uno de los árboles originales en una rama.
* Sumar las frecuencias de cada rama en el nuevo elemento árbol.
* Insertar el nuevo árbol en el lugar adecuado de la lista según la suma de frecuencias obtenida.
7. Para asignar el nuevo código binario de cada carácter sólo hay que seguir el camino adecuado a través del árbol. Si se toma una rama cero, se añade un cero al código, si se toma una rama uno, se añade un uno.

## Programa
El programa pretende atender el algoritmo desde un árbol binario ya que es la solución mas optima ademas permite reconstruir la tabla de equivalencias para descomprimir el archivo.

La estructura del árbol binario permite fácilmente atender la definición del algoritmo, creando el  nuevo código de manera eficiente ya que las frecuencias se ordenan tal cual un árbol binario y poniendo a las ramas 0 a la izquierda y 1 a la derecha, va formado de manera automática el código para cada letra.  

* Entrada del programa: cadena de texto
* Salida del programa: codificación de cada carácter y la codificación final de la cadena de texto
## Estructuras de datos usadas
### Lista Simplemente Ligada
Se ocupo una lista simplemente enlazada la cual sirve para guardar los nodos de un árbol apuntando Izq y Der
### Árbol Binario de Búsqueda
El algoritmo de Huffman tiene muchas formas de ser implementado, desde arboles AVL hasta simplemente Listas, pero la descripción más formal prácticamente obliga a quien lo implemente a usar un arbol ABB aunque, tampoco especifica como nombrar los nodos a la izquierda y a la derecha aunque es algo muy común usar 0 para la izquierda y 1 a la derecha, ese mismo criterio fue usado para crear la implementación del Algoritmo de  Huffman presente.
### Por que usar un Lista Ligada Simple y un Árbol BB ??
La lista nos permite trabajar de manera cómoda los datos que contiene los cuales son punteros a un nodo de árbol además de ser la que mejor cubre la definición del Álgoritmo de Huffman, puede accesar a sus valores internos e incrementas su frecuencia, así como insertar en orden,o buscar, extraer el valor mínimo en la lista, etc...

Y el árbol permite a la perfección la creación de los nuevos códigos almacena las frecuencias ordenándolas conforme entran y a diferencia de otras implementaciones con AVL o Lista Contigua la nueva asignación de códigos suele ser más pequeño es decir en aplicaciones hechas para comprimir y descomprimir muestra una mayor eficiencia.