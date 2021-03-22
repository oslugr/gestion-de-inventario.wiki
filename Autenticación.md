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

## Funciones de la API dedicadas a la autenticación

### Obtener todos los usuarios del sistema

Devuelve todos los usuarios que hay en el sistema. 

**URL** : `/api/usuario/`

**Method** : `GET`

**Auth required** : SI, solo usuario `admin`

**Data example**

**Success Response**

**Code** : `200 OK`

**Content example**

```json
{
  "cantidad": 1,
  "data": [
    {
      "username": "admin"
    },
    {
      "username": "pablo"
    }
  ]
}
```

---

### Loguearse en el sistema

Un usuario envía sus credenciales para autenticarse

**URL** : `/api/usuario/login/`

**Method** : `POST`

**Auth required** : NO

**Data constraints**

```json
{
    "user": "[usuario]",
    "pass": "[contraseña del usuario]"
}
```

**Success Response**

**Code** : `200 OK`

**Content example**

```json
{
  "estado": "Correcto",
  "token": "eyJhbGciOiJIUfasdfasdzI1NiIsInR5cCewqrXVCJ9.eyJ1c2VybmFtZSI6ImFkbWluIiwiaWF0IjoxNqwe412jE2MDU2MDQ5LCJle4123HAiOjE2MTYwODEyNDl9.8bMFYiMrNfiHyCnwCJ5XjrTyGjlie1my1pp8Wl1QXrc"
}
```

**Error Response**

**Condition** : If 'username' and 'password' combination is wrong.

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
  "error": "Bad Request",
  "codigo": "400",
  "errores": [
    "Contraseña erronea"
  ]
}
```

---

### Logout

El usuario se desloguea. Se envía una cookie caducada y sin token.

**URL** : `/api/usuario/logout/`

**Method** : `POST`

**Auth required** : NO

**Success Response**

**Code** : `200 OK`

**Content example**

```json
{
  "estado": "Correcto"
}
```

---

### Crear un usuario

Un usuario `admin` crea un usuario

**URL** : `/api/usuario/signup/`

**Method** : `POST`

**Auth required** : SI, solo el usuario admin

**Data constraints**

```json
{
    "user": "[usuario]",
    "pass": "[contraseña del usuario]"
}
```

**Success Response**

**Code** : `200 OK`

**Content example**

```json
{
  "estado": "Correcto",
  "descripcion": "Usuario insertado correctamente"
}
```

**Error Response**

**Condition** : Si el nombre de usuario ya existe

**Code** : `400 BAD REQUEST`

**Content** :

```json
{
  "error": "Bad Request",
  "codigo": "400"
}
```

---

### Modificar contraseña de usuario

Un usuario `admin` modifica la contraseña de un usuario

**URL** : `/api/usuario/:username/`

**Method** : `PUT`

**Auth required** : SI, solo el usuario admin

**Data constraints**

```json
{
    "pass": "[nueva contraseña]"
}
```

**Success Response**

**Code** : `200 OK`

**Content example**

```json
{
  "estado": "Correcto",
  "descripcion": "Usuario actualizado correctamente"
}
```

---

### Eliminar un usuario

Un usuario `admin` crea un usuario

**URL** : `/api/usuario/:username/`

**Method** : `DELETE`

**Auth required** : SI, solo el usuario admin

**Success Response**

**Code** : `200 OK`

**Content example**

```json
{
  "estado": "Correcto",
  "descripcion": "Usuario eliminado correctamente"
}
```

---
