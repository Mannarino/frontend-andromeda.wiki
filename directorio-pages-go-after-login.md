este directorio tiene como ponente padre un componente llamado home.component, que es el componente que se desplegara despesu de que el usuario haya entrado a la pagina, ya sea como invitado o despues de logueo

este componente en su vista tiene primero un menu superior donde tiene enlaces, al panel de administracion cms y para ver los detalles del perfil del usuario donde puede hacer el log out

luego tiene unos mensajes condicionales que se mostraran dependiendo de como ingreso el usuario, si de manera gratis, si como usuario platino o como usuario gold
y luego un router outlet para desplegar las vistas, por defecto cuando se abre la pagina home se carga la vista del compomente show-people (este componente tambien se encuentra en este directorio)