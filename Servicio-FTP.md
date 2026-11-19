**Instalación y respaldo inicial del servidor FTP (vsftpd):**

Desde la terminal en MobaXterm, instala el paquete `vsftpd`, habilita el servicio en el sistema y crea una copia de seguridad del archivo de configuración original:

- `sudo dnf install -y vsftpd`
- `sudo systemctl status vsftpd`
- `sudo systemctl start vsftpd`
- `sudo systemctl enable vsftpd`
- `sudo systemctl status vsftpd`
- `ls /etc/vsftpd/`
- `sudo cp /etc/vsftpd/vsftpd.conf /etc/vsftpd/vsftpd.conf.backup`
- `ls /etc/vsftpd/`

**Configuración de jaula Chroot y validación local:**

Abre el archivo principal de configuración con permisos de superusuario:

- `sudo nano /etc/vsftpd/vsftpd.conf`

Ubica la línea `#chroot_local_user=YES` y elimina el símbolo `#` para activar el aislamiento de directorios. Guarda los cambios y sal del editor.

A continuación, realiza una prueba de acceso local en la terminal de CentOS ejecutando `ftp localhost` (si el cliente FTP no está instalado, acepta la instalación con `y` y vuelve a ejecutar el comando). Ingresa tu usuario y contraseña para confirmar el mensaje `230 Login successful`.

**Reglas de acceso en el cortafuegos (Firewalld):**

Ejecuta los siguientes comandos para permitir el tráfico del servicio FTP y verificar que la regla quede aplicada:

1.  `sudo firewall-cmd --list-all`
2.  `sudo firewall-cmd --permanent --add-service=ftp`
3.  `sudo firewall-cmd --reload`
4.  `sudo firewall-cmd --list-all`

**Creación de usuario exclusivo para FTP (sin acceso a terminal):**

Genera una cuenta dedicada para la transferencia de archivos, asígnale una contraseña y bloquea su acceso a consola interactiva:

- `tail /etc/passwd`
- `sudo adduser ftp_estudiante`
- `sudo passwd ftp_estudiante`
- `sudo usermod -s /sbin/nologin ftp_estudiante`

Para que el sistema permita autenticar por FTP a usuarios sin shell interactivo, revisa y edita el listado de intérpretes válidos:

- `sudo cat /etc/shells`
- `sudo nano /etc/shells`

Agrega al final del archivo la ruta `/sbin/nologin`, guarda los cambios y comprueba el contenido:

- `sudo cat /etc/shells`
- `ftp localhost`

Inicia sesión con el usuario `ftp_estudiante` y su contraseña; si la configuración es correcta, aparecerá `230 Login successful`.

**Ajuste de permisos de escritura en Chroot (Troubleshooting):**

Si al iniciar sesión con el nuevo usuario ocurre un error de acceso por permisos de escritura en su carpeta raíz, edita nuevamente la configuración:

- `sudo nano /etc/vsftpd/vsftpd.conf`

Al final del documento, añade la directiva `allow_writeable_chroot=YES`, guarda presionando `Ctrl + O`, luego `Enter` y sal con `Ctrl + X`. Reinicia el servicio y valida nuevamente:

1. `sudo systemctl restart vsftpd`
2. `sudo systemctl status vsftpd`
3. `ftp localhost`

**Conexión desde el cliente MobaXterm:**

Abre **MobaXterm** en Windows, haz clic en **Session** y elige la opción **FTP**. Completa los campos de conexión:
- **Remote host:** `192.168.1.53`
- **Username:** `ftp_estudiante`
- **Port:** `21`

Resultado de conexión exitosa:
<img width="1024" height="596" alt="image" src="https://github.com/user-attachments/assets/3297488f-302c-4d60-b3d1-13727d1a80a3" />
