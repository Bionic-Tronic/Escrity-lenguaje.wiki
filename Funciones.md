# Funciones
En esta sección veremo como son las funciones en **Escrity**.
## Creación
Las funciones se crean con las parabras: `function`, `func` o `fn`
Este estas no hay ninguna direncia todas son, sirven y hacen lo mismo. Otro detalle es que en Escrity no existen las llaves.
Ejemplo:
```
function funcion1 () then
end
func funcion2 () then
end
fn funcion3 () then
end
```
Entre el `then` y `end` es el cuerpo de la función.
## Parametros
Para que una función pida paramtero es igual que otros lenguajes de programación pero con en detalle de que aqui hay que especificar el tipo de dato.
Ejemplo:
```
fn funcion (a:int,b:string) then
end
```
Aunque las funciones pueden devolver cualquier valor.
## Devolver un valor
Como se menciono arriba las funciones pueden devolver cualquier valor y para esto se una la paralbra `return` o ` ret`.
Ejemplo:
```
fn suma (a:int, b:int) then
   ret a+b
end
fn nombre (nombre:string) then
   ret nombre
end
```
## Llamadas a una funcion
Para llamar a una función(que debe estar declarada antes) es igual a otros lenguajes de programación.
Ejemplo:
```
fn suma (a:int, b:int) then
   ret a+b
end
c = suma(5,5)
sendText(c)
```