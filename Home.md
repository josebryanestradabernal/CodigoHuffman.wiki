# Algoritmo de Huffman

## Descripción
 Es un algoritmo de compresión de datos basado en el conteo de caracteres de un archivo para de esta forma asignarle un código mas corto a ese carácter tomando en cuenta la frecuencia con la que aparece dicho código binario.

El programa debe ser capas de leer un archivo de texto, y comprimir lo en uno nuevo. Una de las características del nuevo archivo comprimido es que no se puede leer con un editor ya que no es una codificación conocida si no que es una propia. De hecho dentro del archivo se debe guardar la tabla de equivalencias, o una estructura que permita encontrar el código de cada letra.

## Algoritmo

1. Contar cuantas veces aparece cada carácter en el fichero a comprimir. Y crear una lista enlazada con la información de caracteres y frecuencias.
2. Ordenar la lista de menor a mayor en función de la frecuencia.
3. Convertir cada elemento de la lista en un árbol.
4. Fusionar todos estos árboles en uno único, para hacerlo se sigue el siguiente proceso, mientras la lista de árboles contenga más de un elemento:
* Con los dos primeros árboles formar un nuevo árbol, cada uno de los árboles originales en una rama.
* Sumar las frecuencias de cada rama en el nuevo elemento árbol.
* Insertar el nuevo árbol en el lugar adecuado de la lista según la suma de frecuencias obtenida.
7. Para asignar el nuevo código binario de cada carácter sólo hay que seguir el camino adecuado a través del árbol. Si se toma una rama cero, se añade un cero al código, si se toma una rama uno, se añade un uno.
8. Se recodifica el fichero según los nuevos códigos.

## Programa
El programa pretende atender el algoritmo desde un árbol binario ya que es la solución mas optima ademas permite reconstruir la tabla de equivalencias para descomprimir el archivo.

La estructura del árbol binario permite fácilmente atender la definición del algoritmo, creando el  nuevo código de manera eficiente ya que las frecuencias se ordenan tal cual un árbol binario y poniendo a las ramas 0 a la izquierda y 1 a la derecha, va formado de manera automática el código para cada letra.  

* Entrada del programa: cadena de texto
* Salida del programa: codificación de cada caracter
