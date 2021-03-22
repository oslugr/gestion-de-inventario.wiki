La API tiene métodos para crear, modificar y eliminar cada uno de los elementos que componen la base de datos. Está implementada de la siguiente forma:

En los archivos de la carpeta `routes` están almacenadas las rutas de la api. Todas estas se cargan sobre `/api/` seguido del elemento que modifican. Por ejemplo, `/api/localizacion/` tendrá todos los métodos relacionados con las localizaciones, definidos en el archivo `routes/localizacion.js`. La implementación de estas rutas se realiza en la carpeta `controllers`, en sus respectivos archivos.

Todos los métodos de la API se pueden probar con el programa [Insomnia](https://insomnia.rest/download), importando el archivo `doc/insomnia_api_test.json`