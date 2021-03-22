Para instalarlo, simplemente clonar la rama **`latest`** del repositorio en la carpeta en la que se quiera alojar. Para instalar todas las dependencias necesarias ejecutar los siguientes comandos:

```bash
cd carpeta-del-repo
npm install
npm run tailwind
```

## Instalación de la base de datos

Para instalar la base de datos, lo primero será crear una base de datos, un usuario asociada a esta (se puede usar uno existente) y ejecutar el archivo `db/create.sql`. Esto creará toda la estructura de la base de datos y un usuario por defecto (`admin`). Este usuario será necesario para crear y modificar usuarios. Su contraseña por defecto será `admin`, por lo que lo recomendable será cambiarla. Esto se podrá hacer desde la propia aplicación. Una vez creada introduciremos los datos de esta en el archivo `config.js` en el objeto credencialesdb.

## Instalación del servidor

Una vez instaladas todas las dependencias de NPM, cargar como servicio el servidor:

```bash
nano /etc/systemd/system/gestion-inventario.service
```

```bash
[Unit]
Description=Gestión del inventario
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/node index.js
Restart=always
User=/Cambiar por usuario que tenga acceso a la carpeta/
WorkingDirectory=/Cambiar por carpeta donde se ha clonado el repo/

[Install]
WantedBy=multi-user.target
```

**¡¡¡Recuerda cambiar el usuario y el directorio de trabajo!!!**

```bash
systemctl daemon-reload
systemctl start gestion-inventario
systemctl enable gestion-inventario
```

El servidor estará funcionando en el puerto `3000`, si se quiere cambiar se podrá hacer en la línea `6` del archivo `index.js`.