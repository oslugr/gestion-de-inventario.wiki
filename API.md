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

### Transformadores

* __`GET`__ `/api/transformador`: Obtiene todos los transformadores del sistema.
* __`POST`__ `/api/transformador/`: Introduce un transformador en el sistema. El body tendrá que tener el siguiente formato:
    ```json
    {
	"voltaje": ,     // Número con el voltaje del transformador
        "amperaje": ,    // Número con el amperaje del transformador
        "corresponde": { // OPCIONAL: Portátil o componente al que el transformador corresponde
            "tipo": "Componente", // "Portatil" o "Componente"
            "id":                 // Id del portátil o componente
        }
    }
    ```
* __`PUT`__ `/api/transformador/:id`: Modifica la información del transformador. En body será el mismo que en el anterior método
* __`DELETE`__ `/api/transformador/:id/`: Elimina el transformador identificado por su id.

### Componentes

* __`GET`__ `/api/componente`: Obtiene todos los componentes del sistema.
* __`POST`__ `/api/componente`: Introduce una componente en el sistema. El body tendrá que tener el siguiente formato:
    ```json
    {
	"tipo": "",          // String con el tipo de componente
	"estado": "",        // String con el estado del componente. Solo valores válidos: 'Desconocido', 'Bueno', 'Regular', 'Por revisar', 'No aprovechable', 'Roto'
	"observaciones": "", // OPCIONAL: String con las observaciones del componente
 	"caracteristicas": [ // OPCIONAL: Array con las características del componente
		{"nombre": "", "valor": ""}, // Cada una tendrá el siguiente formato
		{"nombre": "", "valor": ""}
	]
    }
    ```
* __`POST`__ `/api/componente/:id/característica`: Introduce una característica a una componente identificada con el id especificado. El body tendrá que tener el siguiente formato:
    ```json
    {
	"nombre": "",    // String con el nombre
	"valor": ""      // String con el valor
    }
    ```
* __`PUT`__ `/api/componente/:id`: Modifica una componente en el sistema. El body tendrá que tener el siguiente formato:
    ```json
    {
	"tipo": "",          // String con el tipo de componente
	"estado": "",        // String con el estado del componente. Solo valores válidos: 'Desconocido', 'Bueno', 'Regular', 'Por revisar', 'No aprovechable', 'Roto'
	"observaciones": "", // OPCIONAL: String con las observaciones del componente
 	"caracteristicas": [ // OPCIONAL: Array con las características del componente
		{"nombre": "", "valor": ""}, // Cada una tendrá el siguiente formato
		{"nombre": "", "valor": ""}
	]
    }
    ```
* __`PUT`__ `/api/componente/característica/:id`: Modifica una característica especifica, identificada por su id. El body tendrá que tener el siguiente formato:
    ```json
    {
	"nombre": "",    // String con el nombre
	"valor": ""      // String con el valor
    }
    ```
* __`PUT`__ `/api/componente/:id/estado/:estado`: Modifica el estado de un componente. El estado solo podrá ser alguno de los siguientes valores: 'Desconocido', 'Bueno', 'Regular', 'Por revisar', 'No aprovechable', 'Roto'.
* __`DELETE`__ `/api/componente/:id/`: Elimina una componente en el sistema identificada por su id. Elimina también todas sus características
* __`DELETE`__ `/api/componente/caracteristica/:id/`: Elimina una característica del sistema identificada por su id.

### Ordenadores

* __`GET`__ `/api/ordenador`: Obtiene todos los ordenadores del sistema.
* __`GET`__ `/api/ordenador/portatil`: Obtiene todos los portátiles del sistema.
* __`GET`__ `/api/ordenador/sobremesa`: Obtiene todos los sobremesa del sistema.
* __`GET`__ `/api/ordenador/info/:id`: Obtiene toda la información de un ordenador junto con sus componentes asociados
* __`POST`__ `/api/ordenador/portatil`: Introduce un portatil en el sistema. El body tendrá que tener el siguiente formato:
    ```json
    {
	"localizacion_taller": "",   // OPCIONAL: String con el identificador de localización en el taller
	"estado": "",                // String con el estado del ordenador. Solo valores válidos: 'Desconocido', 'Bueno', 'Regular', 'Por revisar', 'No aprovechable', 'Roto'
	"observaciones": ""          // OPCIONAL: String con las observaciones del componente
    }
    ```
* __`POST`__ `/api/ordenador/sobremesa`: Introduce un sobremesa en el sistema. El body tendrá que tener el siguiente formato:
    ```json
    {
	"localizacion_taller": "",   // OPCIONAL: String con el identificador de localización en el taller
	"estado": "",                // String con el estado del ordenador. Solo valores válidos: 'Desconocido', 'Bueno', 'Regular', 'Por revisar', 'No aprovechable', 'Roto'
	"observaciones": ""          // OPCIONAL: String con las observaciones del componente
        "tamaño": ""                 // OPCIONAL: Tamaño del ordenador (ITX, MicroATX...)
    }
    ```
* __`POST`__ `/api/ordenador/:id_ord/componente/:id_comp`: Asocia el componente con id `id_comp` al ordenador con id `id_ord`.
* __`PUT`__ `/api/ordenador/:id`: Modifica un ordenador en el sistema. El body tendrá que tener el mismo formato que los `POST`.
* __`DELETE`__ `/api/ordenador/:id_ord/componente/:id_comp`: Separa el componente con id `id_comp` del ordenador con id `id_ord`.
* __`DELETE`__ `/api/ordenador/:id/`: Elimina el ordenador identificado con la id especificada sin eliminar sus componentes.
* __`DELETE`__ `/api/ordenador/:id/componente`: Elimina el ordenador identificado con la id especificada junto todas sus componentes.

### Localizaciones

* __`GET`__ `/api/localizacion`: Obtiene todas las localizaciones del sistema.
* __`POST`__ `/api/localizacion/:nombre`: Inserta una localización en el sistema.
* __`PUT`__ `/api/localizacion/:nombre/:nuevo_nombre`: Modifica la localización identificada por `nombre`, modificándola al valor `nuevo_nombre`. 
* __`DELETE`__ `/api/localizacion/:nombre`: Elimina la localización identificada por el nombre.

### Recogidas

Para entender las recogidas, primero es necesario entender como se han implementado. La recogida comprende al acto de entrega o recogida de ordenadores. Las donaciones de equipos se consideran del tipo entregas. Las recogidas de equipos que la gente dona se consideran del tipo recogidas. 

* __`GET`__ `/api/recogida/:tipo`: Obtiene todas las recogidas por tipo del sistema. Los valores válidos serán 'Entrega' o 'Recogida'.
* __`GET`__ `/api/recogida/:tipo/exportar`: Obtiene los datos a exportar de todas las recogidas por tipo del sistema. Los datos comprenderán los datos de cada recogida, junto con el número de elementos de cada tipo que las forman (cables, componentes, ordenadores, transformadores). Los valores válidos del `tipo` serán 'Entrega' o 'Recogida'.
* __`GET`__ `/api/recogida/:id/cable`: Obtiene todos los cables de una recogida.
* __`GET`__ `/api/recogida/:id/componente`: Obtiene todas las componentes de una recogida.
* __`GET`__ `/api/recogida/:id/ordenador`: Obtiene todos los ordenadores de una recogida.
* __`GET`__ `/api/recogida/:id/transformador`: Obtiene todos los transformadores de una recogida.
* __`POST`__ `/api/recogida/`: Inserta una recogida. El body tiene que tener el siguiente formato:
    ```json
    {
	"fecha": "",       // String con el formato YYYY-MM-DD
	"tipo": "",        // String. Solo válido 'Entrega' o 'Recogida'
	"localizacion": "" // String con la localización. Es necesario que esta exista previamente. 
    }
    ```
* __`POST`__ `/api/recogida/:id/cable/:tipo/:version_tipo`: Crea un cable y lo añade a la recogida. 
* __`POST`__ `/api/recogida/:id/transformador`: Crea un transformador y lo añade a la recogida. El body tiene que ser similar al que se utiliza para añadir un transformador en `POST` `/api/transformador`.
* __`POST`__ `/api/recogida/:id/componente`: Crea un componente y lo añade a la recogida. El body tiene que ser similar al que se utiliza para añadir un componente en `POST` `/api/componente`.
* __`POST`__ `/api/recogida/:id/portatil`: Crea un portátil y lo añade a la recogida. El body tiene que ser similar al que se utiliza para añadir un portátil en `POST` `/api/portatil`.
* __`POST`__ `/api/recogida/:id/sobremesa`: Crea un sobremesa y lo añade a la recogida. El body tiene que ser similar al que se utiliza para añadir un sobremesa en `POST` `/api/sobremesa`. 
* __`PUT`__ `/api/recogida/:id`: Modifica una recogida. El body a introducir debe ser como el del método `POST` `/api/recogida/` 
* __`DELETE`__ `/api/recogida/:id`: Elimina una recogida.
