 Modificación del puerto SSH:

Abre el archivo de configuración del servicio con permisos de administrador desde la consola de CentOS:

* sudo nano /etc/ssh/sshd_config`

Busca la línea `#Port 22`, borra el símbolo `#` para habilitarla y cambia el `22` por el puerto personalizado que elijas (por ejemplo, `2222`). Guarda el archivo y sal del editor.

Luego, ejecuta uno por uno los siguientes comandos para autorizar el nuevo puerto en el sistema y aplicar los cambios:

1. - sudo semanage port -a -t ssh_port_t -p tcp 2222`
2. - sudo firewall-cmd --permanent --add-port=2222/tcp`
3. - sudo firewall-cmd --reload`
4. - sudo systemctl restart sshd`
5. - sudo ss -tlnp | grep 2222`

INSTALACIÓN Y CONEXIÓN REMOTA POR SSH

Ejecuta estos comandos en tu servidor CentOS para instalar, activar y comprobar el estado del servicio:

* sudo dnf update -y`
* sudo dnf install -y openssh-server`
* sudo systemctl enable --now sshd`
* sudo systemctl status sshd`

Después, abre **MobaXterm** en Windows, haz clic en **Session** (arriba a la izquierda) y selecciona **SSH**. Completa los datos de tu máquina virtual:
1. Remote host: `192.168.1.53`
2. Specify username: `acarmona`
3. Port: `22` (o `2222` si configuraste el puerto personalizado)

Resultado de conexión:
- `ssh -p 2222 acarmona@192.168.1.53`
<img width="626" height="299" alt="Screenshot 2026-11-15 104629" src="https://github.com/user-attachments/assets/c54aeb53-73b8-4447-a778-3855c7f5157c" />

