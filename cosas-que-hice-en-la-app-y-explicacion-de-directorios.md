Welcome to the frontend-andromeda wiki!


cosas que hice en esta app:

  1-** hice un sistema de autenticacion, con login y registro**
     en el frontend, en el **directorio pages-auth**
hay dos componentes, el de login y el de registro, ambos componentes capturan la informacion a traves de formularios reactivos
tambien, aplican validacion y mensajes condicionales en caso de errores y de exito.
detalles del formulario de registro:
 como detalle en el componente detalle escucho de manera reactiva uno de los inputs, el del email, dodne a traves del pipe debounce 
hago una espera para recibir el valor ingresado por el usuario y cuando pasa cierto tiempo capturo el valor y hago un request 
al servidor para saber si ese mail esta disponible o no, luego semuestran en la vista los mensajes correspondientes.
Ademas el componente resgistro importa el servicio user.service el cual tiene metodos para crear un usuario en la api rest, 
chequear si un email esta disponible para la creacion de un usuario, y obtener la lista de todos los usuarios.
en el componente de login envio los datos capturados en el formulario de login, al servidor a traves de un servicio, si la respeusta es satisfactoria cuando el perfil del urusrio que me llega como respuesta, y tambien el token, y redirigo a la pagina homre, guardo en el localstorage
uso los servicios LoginService y HanldeTokens
en este componente tambien muestro dirferentes mensajes en caso de error de logueo, o de tiempo de espera hasta que llege larespeusta del servidor, tambien como detalle programe la escucha del ultimo input de texto, q uba vezingresa escucho si el usuario apriete la tecla enter, de esta manera tambien se envia el formulario al igual que si le da click al boton enviar.