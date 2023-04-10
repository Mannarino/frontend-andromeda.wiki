**directorio pages-auth** (sistema de logeo, registro, y seguridad con token)


cosas de este directorio:

#  hice un sistema de autenticacion, con login y registro
     en el frontend, en el **directorio pages-auth**

hay dos componentes, el de login y el de registro, ambos componentes capturan la informacion a traves de formularios reactivos
tambien, aplican validacion y mensajes condicionales en caso de errores y de exito.

**detalles del componente  de registro:**

 como detalle en el componente de registro escucho de manera reactiva uno de los inputs, **el del email** , donde a traves del pipe debounce 
hago una espera para recibir el valor ingresado por el usuario y cuando pasa cierto tiempo capturo el valor y hago un request 
al servidor para saber si ese mail esta disponible o no, luego se muestran en la vista los mensajes correspondientes. 

Ademas el componente resgistro importa el servicio user.service el cual tiene metodos para crear un usuario en la api rest, 
chequear si un email esta disponible para la creacion de un usuario, y obtener la lista de todos los usuarios.

en el **componente de login** envio los datos capturados en el formulario de login, al servidor a traves de un servicio, si la respeusta es satisfactoria cuando el perfil del uruario que me llega como respuesta, y tambien el token, **guardo en el localstorage**, y redirigo a la pagina home, 
uso los servicios LoginService y HanldeTokens
en este componente tambien muestro diferentes mensajes en caso de error de logueo, o de tiempo de espera hasta que llege la respeusta del servidor, tambien como detalle programe la escucha del ultimo input de texto, q uba vezingresa escucho si el usuario apriete la tecla enter, de esta manera tambien se envia el formulario al igual que si le da click al boton enviar.

esta seccion usara estos servicios:
1. _user.service_  tiene la funcionalidad para comunciarse con la api rest para crear un usuario , obtener toda la lista de usuarios, chequear que un email este disponible para los usuariso cuando se registren
2. _login.service _ tiene la funcionaldiad para enviar lso datos del formulario a laapi rest para realizar un logueo, tambien tiene funcionaldiad para guardar en el localstorage la respuesta en el localstorage que llega del servidor en caso de logueo exitoso, esto seria el perfil del usuario, y tiene metodos para tambien borrar este perfil, y tambien para obtenerlo.
3. _handle-tokens_ tiene la funcionaldiad para guardar , obtener y remover el token en el localstorage