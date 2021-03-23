La API tiene métodos para crear, modificar y eliminar cada uno de los elementos que componen la base de datos. Está implementada de la siguiente forma:

En los archivos de la carpeta `routes` están almacenadas las rutas de la api. Todas estas se cargan sobre `/api/` seguido del elemento que modifican. Por ejemplo, `/api/localizacion/` tendrá todos los métodos relacionados con las localizaciones, definidos en el archivo `routes/localizacion.js`. La implementación de estas rutas se realiza en la carpeta `controllers`, en sus respectivos archivos.

Todos los métodos de la API se pueden probar con el programa [Insomnia](https://insomnia.rest/download), importando el archivo `doc/insomnia_api_test.json`

## Métodos

### Autenticación

* __`GET`__ `/api/usuario`: Obtiene todos los usuarios del sistema. Solo la podrá realizar el usuario `admin`
* __`POST`__ `/api/usuario/login`: Ruta para loguearse en el sistema. El cuerpo tendrá que ser de la siguiente forma:
    ```json
    {
	"user": "", // String con el nombre de usuario
	"pass": ""  // String con la contraseña de usuario
    }
    ```
* __`POST`__ `/api/usuario/logout`: Ruta para desloguearse. El sistema enviará una cookie caducada que invalida la actual de sesión.
* __`POST`__ `/api/usuario/signup`: Ruta para registrar usuarios. Solo podrá realizarlo el usuario `admin`. El cuerpo tendrá que tener la siguiente forma:
    ```json
    {
	"user": "", // String con el nombre de usuario
	"pass": ""  // String con la contraseña de usuario
    }
    ```
* __`PUT`__ `/api/usuario/:username`: Ruta para cambiar la contraseña de un usuario. Solo lo puede hacer el `admin`. En la ruta introduciremos el usuario y en el body la contraseña de la siguiente manera:

    ```json
    {
	"pass": ""  // String con la nueva contraseña de usuario
    }
    ```
* __`DELETE`__ `/api/usuario/:username`: Elimina el usuario especificado en la ruta. Solo la puede realizar el `admin`.

### Cables

* __`GET`__ `/api/cable`: Obtiene todos los cables del sistema.
* __`POST`__ `/api/cable/:tipo/:version_tipo`: Introduce un cable con un tipo y con la versión de este tipo. Por ejemplo `/api/cable/USB/2.0`.
* __`PUT`__ `/api/cable/:id/:tipo/:version_tipo`: Modifica el cable identificado con el id especificado
* __`DELETE`__ `/api/cable/:tipo/:version_tipo`: Elimina un cable con un tipo y versión específicos.
* __`DELETE`__ `/api/cable/:id/`: Elimina el cable identificado con la id especificada