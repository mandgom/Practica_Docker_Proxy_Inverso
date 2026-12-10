# Proxy inverso con Nginx en Docker


## 1. Despliegue de la infraestructura

![docker ps](capturas/01-docker-ps.png)

Los tres contenedores del `docker-compose.yml` estan en marcha dentro de la red `red-daw`. `rundash-proxy` publica el puerto 80, que es la unica entrada, y `rundash-web` no publica ninguno.

## 2. Validacion de la sintaxis (`nginx -t`)

![nginx -t en rundash-web](capturas/02-nginx-t-web.png)

En el backend la configuracion de los virtual hosts `planes.daw` y `puertos.daw` es correcta

![nginx -t en rundash-proxy](capturas/04-nginx-t-proxy.png)

En el proxy la configuracion con `proxy_pass` y las cabeceras `proxy_set_header` es correcta

## 3. Comprobacion del backend antes del proxy

![curl planes.daw en el backend](capturas/03a-curl-backend-planes.png)

![curl puertos.daw en el backend](capturas/03b-curl-backend-puertos.png)

Desde dentro de `rundash-web` al cambiar la cabecera `Host` con `curl` cada dominio devuelve un HTML distinto (RunDash y Puertos Miticos). Esto confirma que el backend funciona por si solo antes de poner el proxy delante

## 4. Funcionamiento a traves del proxy

![curl -I a traves del proxy](capturas/05-curl-proxy.png)

Desde mi equipo las peticiones a `localhost` entran por el proxy y los dos dominios responden `200 OK` con tamaños distintos. El proxy reenvia la cabecera `Host` y el backend sirve la web que corresponde

![planes.daw en el navegador](capturas/06-navegador-planes.png)

![puertos.daw en el navegador](capturas/07-navegador-puertos.png)

Desde Firefox (`localhost:5800`), `http://planes.daw` y `http://puertos.daw` muestran cada uno su aplicacion pasando por el proxy

## 5. Aislamiento del backend

![docker port](capturas/08-docker-port.png)

`docker port rundash-web` no devuelve nada porque no tiene puertos expuestos `docker port rundash-proxy` muestra `80/tcp -> 0.0.0.0:80`

![Acceso directo fallido](capturas/09-acceso-directo-fallido.png)

Obtengo la IP interna del backend (`172.18.0.2`) e intento conectar desde el anfitrion. La conexion falla por timeout asi que el backend no es accesible desde fuera de la red de Docker

## 6. Auditoria cruzada de logs

![IPs de los contenedores](capturas/10-ips-contenedores.png)

IPs internas: el cliente Firefox es `172.18.0.3` y el proxy es `172.18.0.4`.

![Logs proxy vs backend](capturas/11-logs-paralelo.png)

Con los dos `tail -f` en paralelo y para la misma peticion:

- el **proxy** registra `172.18.0.3` la IP del cliente;
- el **backend** registra `172.18.0.4` la IP del proxy

El cliente nunca contacta directamente con el backend: todo el trafico pasa por el proxy
