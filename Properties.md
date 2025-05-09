# Properties
Las **properties** son muy similares de los objets, pero con la diferencia de que estas las propiedades si se pueden modificar en tiempo de interpretacion y una declaracion muy distinta de las cosas.
## Detalles
* Las propiedades pueden se inicializadas sin valor inicial alguno(si se realiza esto, por defecto su valor es 0).
* Las propiedes pueden se modificados en tiempo de interpretacion. Indentemente de si su valor o declaración en la propretie era una función(esto por ende mas adelante si se intentare de usar como una función daria error).
* Las propertie tienen modificadores de acceso los cuales solo son dos: `priv`(privado) y `pub`(publico), donde si se llega a usar una propiedad declarada como `priv` esto dara error y no, esto no va hacer un interprete orientado a objectos. Sino se le declara el modificador de acceso por defecto es `priv`.
* De momento aun no se pueden usar las propiedades dentro del mismo propertie (se esta agregando)
* La palabra `at` se cambiara por `=>`
* Al igual que los objects las propiedades antes y funciones despues.
## Sintaxis
```
properties nombre_de_propertie then
    priv propiedad_privada,
    pub propiedad_publica,
    pub pi at 3.14,
    pub funcion at () then
    end
end
```
## Uso
El uso es igual a los de los objects.
Si se quiere modificar el valor de una propiedad despues de su creación es muy sencillo:
```
nombre_propertie.propiedad = 'nuevo valor'
```
