# Hash map

Utilizado cuando Huffman Encoding está terminando su ejecución. Huffman Encoding genera una tabla con los valores binario que representan cada caracter, para esto se considero eficiente utilizar un hash map. Un hash map permite enlazar caracteres a sus códigos binarios de una manera indexada O(1), entonces no se tiene que iterar cada vez que se quiere accesar al código de un caracter.

# Listas Enlazada

Se utilizadan listas enlazadas para componer en memoria la base de datos sql. Se crea una lista enlazada que contiene todas las galerias previamente creadas como nodos. Cada nodo lo compone otra lista enlazada. Estas listas anidadas contienen nodos tipo imagen, donde están los atributos que componen la metadata.

# Árboles binarios

Utilizado en la ejecución de huffman encoding. Se crean árboles binarios para unir los nodos con menor frecuencia indicados en la cola. Al finalizar el algoritmo se tiene un árbol de frecuencia que indica el código que cada caracter va a tener asociado para descomprimir el código producido.