**Configuración del servidor horario NTP (Chrony) en CentOS Stream:**

Desde la terminal de CentOS, ejecuta el siguiente comando para añadir las directivas de red al final del archivo de configuración `/etc/chrony.conf`:

* sudo tee -a /etc/chrony.conf <<EOF`

Cuando aparezca el indicador de entrada (`>`), escribe las siguientes líneas para permitir peticiones desde tu subred local y establecer el estrato del servidor:

* # Permitir clientes NTP de la red local`
*  `allow 192.168.1.0/24`
*  `local stratum 10`
*  `EOF`

Presiona `Enter` para cerrar el bloque y guardar los cambios. Luego, reinicia el demonio `chronyd`, habilita el servicio en el cortafuegos y verifica su estado:

1. `sudo systemctl enable --now chronyd`
2. `sudo systemctl restart chronyd`
3. `sudo firewall-cmd --permanent --add-service=ntp`
4. `sudo firewall-cmd --reload`
5. `chronyc tracking`

**Sincronización del cliente en Windows (PowerShell como Administrador):**

Abre **Windows PowerShell** con permisos de administrador y configura tu servidor CentOS (`192.168.1.53`) como fuente horaria principal:

- `w32tm /config /manualpeerlist:"192.168.1.53,0x8" /syncfromflags:manual /reliable:YES /update`
- `w32tm /resync /force`
- `w32tm /query /status`

Resultado

<img width="1024" height="796" alt="image" src="https://github.com/user-attachments/assets/af2c7c8b-b7d2-4262-8817-b2f4a9508160" />


 