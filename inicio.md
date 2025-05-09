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
## Operadores
Los operadores aqui son:
```
//Asignacion '='
variable = 45
//Comparación '=='
1 == 1
//Distindo de '!='
2 != 3
//Mayor que '>'
5 > 6
//Menor que '<'
12 < 23
//Menor igual que '<='
12 <= 12
//Mayor igual que '>='
89 >= 100
//Incremento '++', '+='
variable++
variable+=4
//Decremento '--', '-='
variable--
variable-=6
//Multiplicación '*'
5 * 5
variable *= 5
//Division '/'
18 / 2
variable /= 5
//Fecha '=>'
//Este crea una nueva variable apartir de una ya existente.
a = 12
a => b // a crea b y obtine su valor
sendText(b)//output: 12
```
Aun faltan agregar soporte a los operadores logicos: `||`, `&&` y entre otros.