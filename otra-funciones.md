# Otras funciones
La siguente lista de funciones son funciones disponibles hasta el momento y esto se actualizara de acorde se agregen:
```
//Esta función es para tokenizar codigo de otro archivo interpretandose en el archivo donde le llama
add_code("archivo.ty")

//Duerme o espera el tiempo especificado en milisegundo
dream(1000)

//Devuelve la tecla presionada
getchar()

//devuelve un valor
aleatorio entre 0 y el valor especificado(sino lo esta devuelva cantidades aleatorias)
random(100)

//mueve el cursor a una posición especifica
gotoxy(4,5)

//devuelve la longitud de una cadena de texto
strlen("hola")

//devuelve true si dos cadenas son inguales y false sino no lo son
strcmp("a","b")

//crea y escribe sobre un archivo
write_file("archivo.txt","w","co tenido)

//solo crea un archivo
create_file("archivo.txt")

//elimina un archivo
remove("archivo.txt")

//limpia la terminal
clear()

//devuleve el tamaño de un archivo
get_size("archivo.txt")

//crea una carpeta
mkdir("capeta",0755)

//Obtine el valor dado por terminal
getInput(int)

//Devuelve true si una carpeta existe y false sino existe
is_dir("carpeta")

//Cambia el color del texto de la terminal
setColorText(1)
```