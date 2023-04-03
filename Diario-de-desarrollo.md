# 02/04

* Cambiado el sistema de registro para que ahora utilice el backend definitivo y cree una nueva partida en el momento
## Problemas

* Cors bloqueaba cualquier petición a la api en local SOLUCIÓN: Autorizar la web desde el servidor

# 03/04

* Cambiado el sistema de login para que ahora use el backend definitivo
* Ahora la pagina de contacto envia un email real a mi correo
* Modificada la carga de todas las partidas del juego principal para que use el backend definitivo
* Modificado el uso del localStorage, ahora usa el id de la partida en lugar del nombre de usuario

## Problemas
* Dificultad a la hora de recuperar los datos de partida al usar el nombre de usuario. SOLUCIÓN: Usar el id de partida para vincular con las demás tablas, para ello fue necesario modificar el backend para que ahora devolviese también la id de partida en la llamada a la api del login

## Nuevas librerias

* emailJS para el envio de correos en la zona de contactos