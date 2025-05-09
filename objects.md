# Objects
Los objectos en escrity son una estructura para almacenar valores de todo tipo sean entreros, strings, flotantes o funciones. La gran diferencia de que estos valores declarados son CONSTANTES y no se pueden modificar en tiempo de interpretación.
## Sinatxis
```
object nombre_del_objeto then
     clave : 'valor',
     funcion : fn _ () then
     end
end
```
Las funciones aqui se declaran de forma muy distinta a lo convecional pero funcionan exactamente igual a las funcines normales.
## Uso
El uso es con el operador `.` seguido de la clave o nombre de funcion a llamar.
```
//Declaracion
object objeto then
     PI : 3.14
     saludo : fn _ () then
          sendText("Hola, mundo\n")
     end
end
//Uso
objeto.saludo()
sendText(objeto.PI)
```
## Detalles
* Las propiedas o claves deben ir siempre declaradas antes de las funciones y no despues de una.
* Las propiedas o claves no son mutables en tiempo de interpretacion.
* No se pueden declarar claves sin inicializarlas.