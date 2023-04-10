este directorio tiene como ponente padre un componente llamado **home.component**, que es el componente que se desplegara despesu de que el usuario haya logueado, o sea cuando entra al sitio, ya sea como invitado o despues de logueo

este componente en su vista tiene primero un menu superior donde tiene enlaces, al panel de administracion cms y para ver los detalles del perfil del usuario donde puede hacer el log out

luego tiene unos mensajes condicionales que se mostraran dependiendo de como ingreso el usuario, si de manera gratis, si como usuario platino o como usuario gold
Para mostrar esos condicionales el componente debe recuperar el perfil guardado en el localstorage, para ello se usa el servicio de Logiservice que tiene los metodos para obtener el perfil.

y luego un router outlet para desplegar las vistas

-------------------------------- hasta aqui el componente home.component-------------------------------

Retomando el router-outlet que esta en este componente, por defecto cuando se abre la pagina home se carga la vista del **compomente show-people** (este componente desplegara una lista de personas) para esto usara estos servicios:
1. _login.service_ = para recuperar el perfil del usuario, mas que nada interesa **la membresia del usuario**
2. handle.service = interesa recuperar el token
3. people.service = para hacer el requeste al componente de people en la api rest
con estos tresserivicio obtengo la data, o sea el token, la membresia para hacer el request para obtener la lista de gente.

Este comoponente show-people tiene como componente hijo un comopoente llamado pagination, q tiene la logica para hacer una paginacion
este componente pagination debe recibir por input del padre, el numero de elementos que tiene la api rest en la categoria people, para asi armar la cantidad adecuada de botones de paginacion.
