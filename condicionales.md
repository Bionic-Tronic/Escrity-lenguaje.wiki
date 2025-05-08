# Condicionales
Las condicionales soportadas en la actualizad son las condicionales `if` - `else` y el bloque switch aca llamado where.
## if else
El condicional `if else` funciona igual a los de cualquier otro lenguaje de programación solo que agui no se encierra la condición dentro de un parentesis.
Sintaxis:
```
//Solo condicional if
if condicion then
end
//Con el else
if condicion then
else
end
```
Hasta el momento nose a agregado soporte a condicionales anidadas.
## where
El where funciona practicamente igual al switch de cualquier otro lenguaje solo cambia el nombre y no es una expresion y evalua solamente variables.
Sintaxis:
```
where var then
    when value:
    stop
    default:
end
```
Otro detalle del bloque `where` es que este si halla que se cumple una condición y hay más duplicadas solo se ejecutara hasta el primer encuentro ignorando el resto.