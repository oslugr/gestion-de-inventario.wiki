Para instalarlo, simplemente clonar el repositorio en la carpeta de webs de apache, nginx, etc. Para instalar todas las dependencias necesarias ejecutar los siguientes comandos:

```bash
cd carpeta-del-repo
npm install
npm run tailwind
npm run build
```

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
