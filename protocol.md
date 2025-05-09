# Protocol
Protocol es la escructura como lo dice el nombre, es para manejar y/o crear los protocolos. Los cuales son:
* http
* ftp
* smtp
* dns
* tcp
* pop3
* imap
* ssh
* snmp
* web_socket
* mttq
* udp
* sockets(para cualquier cosa)
## detalles
El soporte a todos los protocolos esta muy verde siendo la una que se le esta dando soporte es al protocolo `http` y este en su versión 1.1(pero eso se podra definir mas adelante) siendo actualmente su unico soporte o capacidad agregada la de crear servidores webs.
## Sintaxis
La sintaxis es muy similar a las de las otras estructuras aqui soportadas solo que en esta se define el tipo de protocolo a usar.
```
protocol server::HTTP then
   HTTP::socket(AF_INET,SOCK_STREAM,0)
   HTTP::url = "localhost"
   HTTP::port = 3000
   HTTP::bind
   HTTP::listen = 100
   HTTP::dir = "./www"//directorio de las paginas html y demas archivos
   HTTP::files_accept = ".html,.css,.js,.png,.jpg,.gif,.ico"//aun no funcional pero estan son las extensiones soportadas
   HTTP::mimes_accept = "text/html,text/css,application/javascript,image/png,image/jpeg,image/gif,image/x-icon"
   HTTP::sin_family = AF_INET
end
```
Dependiendo del protocolo siempre antes de ir el tipo de protocolo y despues la instruccion o propiedas a usar.
## Uso
El uso es igual o casi a las de las otras esctructuras pero los metodos a usar dependen del protocolo utilizado(actualmente muy limitado). Aqui se le deja un codigo para crear un servidor web sencillo como ejemplo de uso:
```
//Se crea el servidor con el protocolo HTTP
protocol server::HTTP then
   HTTP::socket(AF_INET,SOCK_STREAM,0)
   HTTP::url = "localhost"
   HTTP::port = 3000
   HTTP::bind
   HTTP::listen = 100
   HTTP::dir = "./www"
   HTTP::files_accept = ".html,.css,.js,.png,.jpg,.gif,.ico"
   HTTP::mimes_accept = "text/html,text/css,application/javascript,image/png,image/jpeg,image/gif,image/x-icon"
   HTTP::sin_family = AF_INET
end

sendText("Servidor web en funcionamiento. . .")

while true then
   server.accept()//acepta las peticiones entrantes
   server.read()//lee las peticiones entrantes
   server.handle_request()//maneja las peticion
   server.show_buffer()//muestra la petición
   server.close()//cierra la peticion
end
```
La idea es que la estructura protocol sirva para manejar los protocolos de una forma más sencilla(o esa es la intención)