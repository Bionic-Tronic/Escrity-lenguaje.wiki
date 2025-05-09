# Enums
Los enums en **Escrity** son iguales a los del lenguaje C y su enumeración de los valores que se declaren en una enum inician desde 0 igual que las de C.
## Un detalle de los enums
En C los valores de los enum se les puede establecer el valor numerico que este almacenara, en escrity no se encuentra esa posibilidad.
## Sintaxis
```
enum dias then
    Lunes,
    Martes,
    Miercoles,
    Jueves,
    Viernes,
    Sabado,
    Domingo
end
```
## Uso
Para usar los enums se lo realiza mediante el operador del `.` seguido de la propiedad o valor declarado en el enum.
Ejemplo:
```
//Declaracion
enum dias then
    Lunes,
    Martes,
    Miercoles,
    Jueves,
    Viernes,
    Sabado,
    Domingo
end
//Uso
sendText(dias.Lunes)//ouput 0
```
## Values
Los values son similares a los enums con la diferencia de que estos se le puede especificar el typo de dato, es decir que si se declara un value como `string` todos sus valores seran tratados como string. Ademas a estos se les debe asignar un identificador.
Sintaxis:
```
values paises:string then
   rusia = "Rusia",
   china = "china",
   brasil = "Brasil",
   chile = "Chile",
   peru = "Perú",
   japon = "Japón"
end
```
# Uso
Para el uso es igual que al de los enums pero en vez de directamente llamar al valor se llama al identificador
Ejemplo:
```
values paises:string then
   rusia = "Rusia",
   china = "china",
   brasil = "Brasil",
   chile = "Chile",
   peru = "Perú",
   japon = "Japón"
end

sendText(paises.rusia)//output: Rusia
```