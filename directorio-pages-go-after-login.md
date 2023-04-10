este directorio tiene como ponente padre un componente llamado **home.component**, que es el componente que se desplegara despesu de que el usuario haya logueado, o sea cuando entra al sitio, ya sea como invitado o despues de logueo

este componente en su vista tiene primero un menu superior donde tiene enlaces, al panel de administracion cms y para ver los detalles del perfil del usuario donde puede hacer el log out

luego tiene unos mensajes condicionales que se mostraran dependiendo de como ingreso el usuario, si de manera gratis, si como usuario platino o como usuario gold
Para mostrar esos condicionales el componente debe recuperar el perfil guardado en el localstorage, para ello se usa el servicio de Logiservice que tiene los metodos para obtener el perfil.

y luego un router outlet para desplegar las vistas

-------------------------------- hasta aqui el componente home.component-------------------------------

, por defecto cuando se abre la pagina home se carga la vista del compomente show-people (este componente tambien Para mostrar esos condicionales el componente debe recuperar el perfil guardado en el localstorage, para ello se usa el servicio de Logiservice que tiene los metodos para obtener el perfil.se encuentra en este directorio)