# Historias de usuario Raid Library

## El usuario quiere almacenar imagenes en un servidor,por medio de la implementacion de RAID 5

- Crear de una estructura de archivos que representen cada disco en el RAID5
- Dividir archivos que se desean ingresar al RAID3 en tres partes y se guardan en sus respectivas carpetas.
- Asignar informaciòn de paridad a imagenes y guardarla en su respectivo lugar del raid.
- Crear habilidad de visualizar las partes separadas de cada imagen dentro de sus carpetas.

## El usuario quiere buscar una imagen particular, para encontrarla entre el almacenamiento

- Crear un id al insertar la metadata de una nueva imagen en la base de datos.
- Obtener id dado por MetadataDB para asignarlo como nombre a cada imagen cuando esta se inserta.
- Crear habilidad de buscar imagen según un id proveido por el sevidor cuando se hace un select dentro del RAID5.

## El usuario quiere accesar las imagenes guardadas en el servidor, para visualizarlas

- Crear habilidad de ingresar script en sintaxis de select sql en la interfaz.
- Crear parser que crea un json a partir de sintaxis select sql.
- Enviar json al servidor.
- Dividir json con la información necesaria para MetadataDB y RAID5.
- Entregar json a base de datos.
- Entregar json a RAID5.
- Devolver información obtenida a interfaz.

## El usuario quiere que el servidor pueda reponerse de daños, para conservar su información

- Hacer algoritmo que siempre checkee si existen todos los discos en ejecución.
- Hacer algoritmo que checkee si todos los discos existen al encender el RIAD5.
- Hacer algoritmo para reconstruir el disco por medio de xor con fracciones y bit de paridad.

## El usuario quiere borrar imagenes almacenadas, para liberar espacio

- Identificar partes en disco de imagen que se quiere borrar.
- Borrar cada partes junto con su bloque de paridad.

## El usuario quiere comprimir las imagenes almacenadas para ahorrar espacio de disco

- Implementar huffman enconding.
- Cada vez que se desea insertar una imagen, aplicar huffman encoding y guardar en disco resultado.

# Historias de usuario MetadataDB

## El usuario quiere almacenar la informacion de sus imagenes en una base de datos no sql, para poder accesarla

--

## El usuario desea que la metadata almacenada esté comprimida, para reducir la cantidad de espacio que consume en disco.

## El usuario quiere que exista un control de versiones, para recuperar información pasada

# Historias de ServerLibrary

## El usuario quiere comunicarse con un servidor para accesar, agregar y modificar información almacenada

# Historias de MyIDE

## El usuario quiere accesar, agregar y modificar imagenes y su metadata por medio de una interfaz

## El usuario quiere agregar imagenes y galerias para ser almacenadas

## El usuario quiere obtener las imagenes almacenadas junto con su metadata para poder visualizarlas