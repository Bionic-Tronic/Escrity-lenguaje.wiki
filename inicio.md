# Inicio
Aqui lo más simple del interpreter
## imprimir algo por la terminal
Para imprimir algo en la terminal se usa la función `sendText()`
Ejemplo:
```
//Imprimir una cadena de texto
sendText("Hola, mundo\n")
//Imprimir un número
sendText(56)
//Imprimir un flotante
sendText(3.14)
//Imprimir un caracter
sendText('a')
```
Los comentarios aqui existen y son de una sola linea. Para crearlos se usa: `//` o `#`
## Obtener algo por la terminal
Para obtener datos desde la terminal se usa la función: `getInput()`. Esta función solo requiere un parametro y este es el tipo de dato, bien sea `int`, `string` o `float`.
Ejemplo:
```
//Obtener un string
sendText("Ingresa tu nombre: ")
nombre = getInput(string)
//Obtener un int
sendText("Ingresa tu edad: ")
edad = getInput(int)
//Obtener un float
sendText("Ingresa un flotante: ")
flotante = getInput(float)
```
## Variables y tipo de datos
Escrity es de momento de tipado debil o medio en algunos caso(ya que en ciertas funciones hay que especificar el tipo) pero principalmente de tipado debil. Los que quiere decir que las variables pueden ser cualquier tipo durante la interpretación.
Crear variables y usarlas aqui es igual o similar a los de lenguajes como Ruby.
Ejemplo:
```
//Creación de una variable
a = 12
//Uso de una variable
sendText(a)
```
Para saber el tipo de una variable se creo la función: `gettype()` devuelve el tipo de la variable.
Los tipos de datos admitidos son: `int` o `interger`, `string`, `char`, `float` y `bool`.
