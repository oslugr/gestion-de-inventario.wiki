La autenticación está realizada mediante tokens JWT y cookies. En el archivo `./aux/autorizar.js` se encuentra el middleware de autenticación. Básicamente es una función que se ejecuta antes de cualquier llamada a la API para comprobar que está logueado ya sea por una cookie o por un token proporcionado. Esta función comprueba si el token es correcto. 

## Funcionamiento de la autenticación

1. Primero comprueba que la ruta solicitada no incluya login, para no prohibir el acceso a rutas necesarias para loguearse. Si no incluye login la ruta (es una ruta restringida), realizar la comprobación del token.

```js
if(req.originalUrl.includes('login')){
  next();
}
else{
  ...
}
```

2. Comprueba el token y si la ruta es de gestión de usuarios, solo será posible el acceso a otros usuarios que no sean el `admin`.

```js
const authHeader = req.headers.authorization;
const authCookie = req.cookies.authcookie;

if(authHeader)
  var token = authHeader.split(' ')[1];
else if(authCookie)
  var token = authCookie;

if(authHeader || authCookie && token){

  jwt.verify(token, config.accessTokenSecret, (err, user) => {

    if(err || !user){ //  Comprueba si el token es inválido
      error(req, res);
    }
    else if(user.username != "admin" && req.originalUrl.startsWith('/usuarios')){ // Comprueba si es una ruta de usuarios y no es admin
      error(req, res);
    }
    else{
      next();
    }
        
  })
}
else{
  error(req, res);
}
```
 
3. Si hay error, lanza la función `error` del mismo archivo. Esta lanza un error `403` si la petición se ha hecho a la API, redirige a la página principal si un usuario sin acceso a los usuarios ha intentado acceder aquí o redirige al login si ha intentado acceder a la plataforma sin loguearse. 

```js
function error( req, res ){

  if(req.originalUrl.startsWith('/api/')){
    // No tiene acceso al recurso
    const e = new APIError('Forbidden', '403', 'El token proporcionado no es válido', `Intento de acceso con token inválido`);
    return res.status(e.statusCode).send(e.getJson());
  }
  else if(req.originalUrl.startsWith('/usuarios')){
    res.redirect('/');
  }
  else{
    res.redirect('/login');
  }
  
}
```