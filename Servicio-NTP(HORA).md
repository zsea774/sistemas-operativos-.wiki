**Configuración del servidor horario NTP (Chrony) en CentOS Stream:**

Desde la terminal de CentOS, ejecuta el siguiente comando para añadir las directivas de red al final del archivo de configuración `/etc/chrony.conf`:

- `sudo tee -a /etc/chrony.conf <<EOF`

Cuando aparezca el indicador de entrada (`>`), escribe las siguientes líneas para permitir peticiones desde tu subred local y establecer el estrato del servidor:

- `# Permitir clientes NTP de la red local`
- `allow 192.168.1.0/24`
- `local stratum 10`
- `EOF`

Presiona `Enter` para cerrar el bloque y guardar los cambios. Luego, reinicia el demonio `chronyd`, habilita el servicio en el cortafuegos y verifica su estado:

- `sudo systemctl enable --now chronyd`
- `sudo systemctl restart chronyd`
- `sudo firewall-cmd --permanent --add-service=ntp`
- `sudo firewall-cmd --reload`
- `chronyc tracking`

**Sincronización del cliente en Windows (PowerShell como Administrador):**

Abre **Windows PowerShell** con permisos de administrador y configura tu servidor CentOS (`192.168.1.53`) como fuente horaria principal:

- `w32tm /config /manualpeerlist:"192.168.1.53,0x8" /syncfromflags:manual /reliable:YES /update`
- `w32tm /resync /force`
- `w32tm /query /status`

Resultado
<img width="322" height="113" alt="image" src="https://github.com/user-attachments/assets/0c6c2423-9e1a-4e50-904c-107edc5d1395" />
 