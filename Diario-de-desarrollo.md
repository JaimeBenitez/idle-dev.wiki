# 02/04

* Cambiado el sistema de registro para que ahora utilice el backend definitivo y cree una nueva partida en el momento
## Problemas

* 01: Cors bloqueaba cualquier petición a la api en local SOLUCIÓN: Autorizar la web desde el servidor

# 03/04

* Cambiado el sistema de login para que ahora use el backend definitivo
* Ahora la pagina de contacto envia un email real a mi correo
* Modificada la carga de todas las partidas del juego principal para que use el backend definitivo
* Modificado el uso del localStorage, ahora usa el id de la partida en lugar del nombre de usuario

## Problemas
* 02: Dificultad a la hora de recuperar los datos de partida al usar el nombre de usuario. SOLUCIÓN: Usar el id de partida para vincular con las demás tablas, para ello fue necesario modificar el backend para que ahora devolviese también la id de partida en la llamada a la api del login



## Nuevas librerias

* emailJS para el envio de correos en la zona de contactos

# 04/04

* Modificada la carga de datos de partida y lenguajes para que usen el nuevo backend

## Problemas

* 03: A la hora de recuperar los datos de los lenguajes de una partida, a pesar de que dentro de la función devuelve los datos bien, cuando se quieren usar dichos datos resulta que son una promesa SOLUCIÓN: En proceso

# 05/04

* Solución al problema 03: unificarlo todo en una misma función

# 06/04

* Adaptado el sistema de guardar partida para el nuevo backend
* Añadidos logos desde el front

## Problemas

* 04: A la hora de cargar los datos guardados no cargaba el precio actual ni el beneficio de cada tecnología, debido a que la función asíncrona no había terminado de cargar cuando se pedían los datos para cargar. SOLUCIÓN: Usar await para decirle al programa que espere a que la función que carga los datos de la api haya terminado antes de continuar

# 10/04

* Añadida navbar con las tabs que nos permitiran navegar entre los menús de juego

# 12/04

* Añadido cambio de tab
* Añadido scroll al tab de tecnologias

# 13/04

* Añadida primera carga de empresas

# 15/04

* Añadido el contenido del tab de listado de empresas
* Componente de detalle de empresas construido y recibe los datos correctamente, faltan los estilos

# 17/04

* Añadidos estilos al detalle de empresa, faltan algunos estilos por retocar de aqui

# 18/04

* Comienzo de función para la creación de trabajadores
* Utilidad generación aleatoria de nombres, falta revisar nombres de hombre

# 19/04

* Terminada la utilidad de generación aleatoria de nombres e implementada la generación aleatoria del primer trabajador con su lenguaje
* Carga de datos de trabajadores y sus lenguajes

# 21/04

* Refactorizada obtención de datos de usuario y Lenguajes

## Problemas

* 05: Código de la pantalla de juego absurdamente extenso SOLUCIÓN: Separar el código de obtención de datos en diferentes servicios y utilidades

# 22/04

* Refactorizadas la mayoria de funciones de la pantalla de juego. Añadido el sexo a los trabajadores para en un futuro escoger su logo

# 24/04

* Refactorización de la función de guardado. Listado final de trabajadores funcionando

# 27/04

## Problemas

* 06: El post de trabajadores no funciona al ser multipart

# 28/04

* Terminada lista de trabajadores y componente base de detalle de trabajador creado, faltan los estilos

## Soluciones

* 06: Se ha procedido a cambiar la elección de avatar del trabajador y toda su lógica del front al back

# 02/05

* Refactor en nombres de archivos, añadidos algunos estilos al detalle de trabajador y nuevo componente de listado de tecnologias para pantallas de detalle

# 03/05

* Modificados los logos de tecnologías para que ahora vengan desde el backend. Añadidos estilos a la vista de detalle del trabajador

# 05/05

* Añadido campo de mejoras al detalle del trabajador. Creado servicio de mejoras y modificado el listado final de trabajadores

# 07/05

* Lógica de desbloqueo y subida de nivel de empresas así como poder guardarlas al guardar partida implementadas y funcionando

# 08/05

* Arreglado problema con el scroll de las tecnologías en el que las primeras no se veían

# 09/05

* Arreglado parseador, ahora llega a decillones
* Arreglada visualización y desbloqueo de empresas. Ahora se muestran todos los logos

# 10/05

* Ahora los slots de trabajadores disponibles son el compendio de todos los slots que brindan las empresas desbloqueadas
* Añadido botón de Contratar al listado de trabajadores que dispara un modal

# 12/05

* Añadidas funciones a los servicios para contratar trabajadores, aun por testar.

* La pantalla de contratación ya recibe info de 3 trabajadores generados de manera aleatoria. Falta diseñar la pantalla en condiciones, ver como calcular el precio de contratación y testear si funcionan bien las funciones de los servicios

* Ahora solo se permite contratar mas trabajadores si tienes slots suficientes

# 13/05

* Creado modal de contratación de trabajadores e implementada lógica de contratación 

# 14/05

* Arreglados estilos de lista de trabajadores y vista de detalle. Arreglado bug en el que la generación de dinero por segundo aumentaba al contratar un trabajador en lugar de disminuir

# 15/05

* Añadidos modales de trabajadores y lenguajes a la pestaña de entrenamiento

# 16/05

* Se ha añadido lógica para crear el listado de entrenamiento, se ha probado rápidamente pero da un error de CORS, revisarlo

# 17/05

* Arreglado problema de CORS, aunque ahora da problemas al sacar las variables de la función

# 19/05

* Arreglado el problema con las variables y añadida la vista de info del entrenamiento, falta que al terminar el temporizador dispare la subida de nivel

# 20/05

## PROBLEMAS

* 06: La subida de nivel se dispara correctamente y el elemento desaparece, pero si cambias de pestaña a mitad se rompe

# 21/05

* Terminada sección entrenamiento
* Ahora empresas recibe una lista de tecnologías a la que afecta, todo listo para aplicar los bonos

## SOLUCIÓN

* 06: Se ha pasado toda la lógica al game

# 22/05

* Añadidos efectos de empresas a la generación de recursos

# 24/05

* Implementado sistema de desbloqueo de mejoras

# 26/05

* Modificada la pantalla de detalle del trabajador de manera que ahora esta preparada para recibir múltiples tecnologías y mejoras con respectivos scrolleables
* Refactorizados muchos de los switches a objetos literales
* Añadida la limitación de numero de niveles al entrenamiento

# 27/05

* Corregido un error que no creaba correctamente un usuario al registrarte
* Corregido un error que no creaba los datos correctamente al cargar la partida de un jugador por primera vez
* Añadido efecto de mejoras en recursos y bonos intermedios
* Ahora las mejoras y las empresas realizan su efecto sin necesidad de recargar página
* Añadido modal de subida de nivel de empresas

# 29/05

* Corregido error visual con los temporizadores de entrenamiento
* Función de guardado modificada para que se ejecute cada 2 min en lugar de al pulsar un botón. También se lanza al subir de nivel una empresa
* Creada pantalla de edición de usuario, faltan algunas funcionalidades

# 30/05

* Añadida pantalla de edición de usuario
* Añadido campo avatar con preview a la edición de usuario y al registro y restringido para que solo se puedan subir imagenes

# 31/05

* Añadida subida de avatar a registro y edición de usuario

## PROBLEMAS

* 07: La subida de avatares no se edectuaba desde el cliente por un error que no detectaba los boundry del multipart

# 01/06

* Subida de avatares funcionando 

## SOLUCION 07
* Usar blob para convertir la parte JSON en un archivo y realizar la subida con Formdata obviando los headers. 

# 03/06

* Ahora el avatar del usuario se muestra en la esquina superior izquierda

# 09/06

* Seguridad con JWT completamente funcional
* Redirecciones validando JWT
* Modificada la pantalla de edición de usuario, ahora el nombre de usuario esta deshabilitado y la antigua contraseña ya no debe ponerse

# 10/06

* Añadido diseño responsivo mobile, probado en iphone 12 pro y iphone 14 pro
* Corregido el texto del boton de edición de usuario, ahora dice Guardar
* Corregido bug que impedía que los trabajadores subieran de nivel en un nivel avanzado que no desbloquea mejora

# 11/06

* La función de registro se ha pasado a los servicios
* Tras numerosas pruebas con el despliegue ya se ha preparado la app para funcionar en PROD

# MVP TERMINADO