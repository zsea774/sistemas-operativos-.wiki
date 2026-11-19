**Instalación y activación del servidor web (Apache / httpd):**

Desde la terminal en CentOS Stream, instala el paquete `httpd`, verifica su versión, inicia el servicio y comprueba que esté activo:

1. sudo dnf install -y httpd`
2. httpd -v`
3. sudo systemctl status httpd`
4. sudo systemctl start httpd`
5. sudo systemctl enable httpd`
6. sudo systemctl status httpd`

**Reglas de acceso en el cortafuegos (Firewalld):**

Ejecuta los siguientes comandos para permitir el tráfico web HTTP y verificar que la regla quede aplicada:

- `sudo firewall-cmd --list-all`
- `sudo firewall-cmd --permanent --add-service=http`
- `sudo firewall-cmd --reload`
- `sudo firewall-cmd --list-all`

**Respaldo y personalización de la página web:**

Antes de editar el sitio, genera una copia de seguridad del archivo HTML predeterminado y ábrelo con permisos de superusuario:

- `sudo cp /usr/share/httpd/noindex/index.html /usr/share/httpd/noindex/index.html.backup`
- `sudo nano /usr/share/httpd/noindex/index.html`

Dentro del editor, ubica la línea del encabezado principal (`<h1>`) y modifica el texto para incluir tus datos personales. Para guardar y salir, presiona `Ctrl + O`, luego `Enter` y finalmente `Ctrl + X`.

**Carga del logo UCUENCA TEC y configuración de SELinux:**

Descarga la imagen deseada (sin fondo) en tu carpeta de descargas y cópiala hacia el directorio público del servidor web (`/var/www/html/`):

- `sudo cp ~/Descargas/"LOGO.UCUENCATEC.png" /var/www/html/ucuenca_tec.jpg`

Luego, asigna permisos de lectura, cambia el propietario al usuario del servidor web (`apache`) y restaura el contexto de seguridad de SELinux para que la imagen cargue sin errores:

- `sudo chmod 644 /var/www/html/ucuenca_tec.jpg`
- `sudo chown apache:apache /var/www/html/ucuenca_tec.jpg`
- `sudo restorecon -v /var/www/html/ucuenca_tec.jpg`
- `ls -la /var/www/html/ucuenca_tec.jpg`

**Inserción del logo en el código HTML:**

Abre nuevamente el archivo HTML (`sudo nano /usr/share/httpd/noindex/index.html`), busca la etiqueta de apertura del cuerpo (`<body>`) o la línea debajo de tu encabezado (`<h1>`) y agrega la siguiente etiqueta:

- `<img src="/ucuenca_tec.jpg" alt="Logo UCUENCA TEC" width="250">`

Guarda los cambios (`Ctrl + O`, `Enter`, `Ctrl + X`), reinicia Apache con `sudo systemctl restart httpd` y comprueba el resultado ingresando a `http://192.168.1.53` en tu navegador.

*Resultado de visualización en el navegador:*
<img width="1024" height="518" alt="image" src="https://github.com/user-attachments/assets/fdf681cc-41d6-4099-9bef-b77839e4af89" />
