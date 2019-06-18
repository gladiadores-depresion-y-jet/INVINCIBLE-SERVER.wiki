# Huffman Encoding

Se utiliza el algoritmo para comprimir dos aspectos del programa: la metadata y las imagenes que se suben.

Por parte de la metadata cada vez que la base de datos es apagada, toma todas las tablas (galerías) y las comprime, de modo que cuando no se utiliza la información, esta se comprime y toma menos espacio en el disco. Al iniciar otra vez, esta se descomprime, lista para su uso.

Dentro del raid la operación de compresión ocurre cada vez que se inserta una imagen, no una vez este se apaga. Y cada vez que se requiere obtener una imagen ya guardada, se descomprime en memoria y se envia, pero en disco permanece comprimida.

# Bubble Sort

Se utiliza en conjunto con Huffman Encoding para tener una cola de nodos a insertar ordenada. Ya que al comprimir se requiere unir los nodos con menor cantidad de frecuencia, estos nodos menores cambia a como se ejecuta el algoritmo y la cola requiere estar ordenada para garantizar para que los menores se encuentren de primero en la cola.