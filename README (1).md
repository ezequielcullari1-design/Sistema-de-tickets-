# Guía de Despliegue: osTicket 1.18 sobre Ubuntu Server (LAMP)

Documentación técnica paso a paso del despliegue de un sistema de tickets **osTicket 1.18** en un entorno de laboratorio sobre **Ubuntu Server**, incluyendo la configuración del stack LAMP, aseguramiento básico (*hardening*), localización al español y resolución de incidencias reales durante la implementación.

---

## 📋 Especificaciones del Entorno

* **Sistema Operativo:** Ubuntu Server (Host: `ezeserver`)
* **Red / IP Local:** `192.168.1.15`
* **Usuario de Administración OS:** `ezec`
* **Stack Web:** Apache 2.4 + MariaDB + PHP 8.5.4
* **Aplicación:** osTicket v1.18 (clonado desde repositorio oficial)

---

## 🚀 Fase 1: Conexión Remota por SSH

Para administrar el servidor cómodamente y evitar limitaciones del portapapeles en la consola directa de la máquina virtual (TTY), me conecté vía SSH desde Windows PowerShell:

```bash
ssh ezec@192.168.1.15
```

> **🔧 Troubleshooting #1: `Permission denied` al conectar por SSH**
> * **Causa:** Intento de conexión utilizando un usuario genérico (`usuario`) inexistente en el servidor.
> * **Solución:** Verificación del usuario activo en la consola local con `whoami` (`ezec`) y conexión con el usuario real.

---

## 🛠️ Fase 2: Instalación del Stack LAMP

Actualización de paquetes e instalación de Apache, MariaDB, PHP y extensiones requeridas por osTicket:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install apache2 mariadb-server php libapache2-mod-php php-mysql php-gd php-xml php-mbstring php-intl php-apcu php-curl php-zip unzip wget git -y
```

> **🔧 Troubleshooting #2: Paquete `php-imap` no disponible y `a2enmod: command not found`**
> * **Causa:** En Ubuntu con PHP 8.5+, `php-imap` fue removido de los repositorios oficiales, abortando la instalación inicial de `apache2` (por lo que `a2enmod` aún no existía). Asimismo, repositorios externos (`ppa:ondrej/php`) no contaban aún con compilaciones para esa versión de Ubuntu.
> * **Solución:** Se removió el PPA externo (`sudo add-apt-repository --remove ppa:ondrej/php -y`) y se instaló el PHP 8.5 nativo de Ubuntu excluyendo `php-imap` (osTicket 1.18 opera normalmente sin dicha extensión y admite métodos modernos como OAuth2 para correo).

---

## 🗄️ Fase 3: Creación de la Base de Datos en MariaDB

Ingreso al motor MariaDB y creación de la base de datos con soporte completo UTF-8 (`utf8mb4`):

```bash
sudo mysql -u root
```

```sql
CREATE DATABASE osticket_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'osticket_user'@'localhost' IDENTIFIED BY '************'; (Una contraseña)
GRANT ALL PRIVILEGES ON osticket_db.* TO 'osticket_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## 📦 Fase 4: Descarga y Preparación de osTicket

Clonación del repositorio oficial, preparación del archivo de configuración y asignación de permisos al usuario del servidor web (`www-data`):

```bash
# Clonar repositorio oficial
sudo git clone --depth 1 https://github.com/osTicket/osTicket.git /var/www/html/osticket-repo

# Estructurar carpeta web
sudo mkdir -p /var/www/html/osticket
sudo mv /var/www/html/osticket-repo /var/www/html/osticket/upload

# Generar archivo de configuración a partir de la plantilla
sudo cp /var/www/html/osticket/upload/include/ost-sampleconfig.php /var/www/html/osticket/upload/include/ost-config.php

# Asignar propietario y permisos temporales para el instalador
sudo chown -R www-data:www-data /var/www/html/osticket
sudo chmod 0666 /var/www/html/osticket/upload/include/ost-config.php
```

> **🔧 Troubleshooting #3: Error `404 Not Found` y archivo `.zip` corrupto (521 KB)**
> * **Causa:** El truncamiento de enlaces largos al copiar/pegar en terminal provocó la descarga de una página HTML en lugar del paquete `.zip`.
> * **Solución:** Se utilizó `git clone --depth 1` directamente desde el repositorio oficial para garantizar la descarga íntegra del código fuente.

---

## 🌐 Fase 5: Configuración del VirtualHost en Apache

Creación de un VirtualHost dedicado para acceder directamente desde la raíz (`http://192.168.1.15/`):

```bash
sudo tee /etc/apache2/sites-available/osticket.conf > /dev/null << 'EOF'
<VirtualHost *:80>
    ServerName 192.168.1.15
    DocumentRoot /var/www/html/osticket/upload

    <Directory /var/www/html/osticket/upload>
        Options FollowSymlinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/osticket_error.log
    CustomLog ${APACHE_LOG_DIR}/osticket_access.log combined
</VirtualHost>
EOF
```

Activación del sitio, módulo `rewrite` y recarga del servicio:

```bash
sudo a2dissite 000-default.conf
sudo a2ensite osticket.conf
sudo a2enmod rewrite
sudo systemctl reload apache2
```

---

## 🔒 Fase 6: Instalación Web y Hardening Post-Instalación

1. Acceso al asistente web desde el navegador en `http://192.168.1.15/setup/`.
2. Configuración de parámetros:
   * **Helpdesk URL:** `http://192.168.1.15/`
   * **MySQL Hostname:** `localhost`
   * **MySQL Database:** `osticket_db`
   * **MySQL Username:** `osticket_user`

> **🔧 Troubleshooting #4: `Access denied for user 'osticket_user'@'localhost'` en el asistente web**
> * **Causa:** Discrepancia entre la clave ingresada en el formulario web y la almacenada en MariaDB.
> * **Solución:** Restablecimiento explícito de credenciales en MariaDB:
> ```bash
> sudo mysql -u root -e "ALTER USER 'osticket_user'@'localhost' IDENTIFIED BY 'TuPasswordSegura'; GRANT ALL PRIVILEGES ON osticket_db.* TO 'osticket_user'@'localhost'; FLUSH PRIVILEGES;"
> ```

3. **Aseguramiento de archivos (Hardening):** Restricción de permisos de escritura sobre `ost-config.php` y eliminación del directorio de instalación:

```bash
sudo chmod 0644 /var/www/html/osticket/upload/include/ost-config.php
sudo rm -rf /var/www/html/osticket/upload/setup
```

---

## 🇦🇷 Fase 7: Rutas de Acceso y Localización al Español

### URLs del Sistema
* **Portal de Clientes (Apertura de tickets):** `http://192.168.1.15/`
* **Panel de Agentes y Administración (SCP):** `http://192.168.1.15/scp/`

> **🔧 Troubleshooting #5: `Access denied` al iniciar sesión como Administrador**
> * **Causa:** Intento de inicio de sesión desde el portal público de clientes (`/login.php`), el cual rechaza cuentas del personal técnico.
> * **Solución:** Ingreso mediante el portal de agentes (`/scp/`).

### Instalación del Paquete de Idioma Español
1. Descarga de `es_ES.phar` (o `es_AR.phar`) desde la web oficial de osTicket (*Language Packs*).
2. Transferencia por `scp` desde Windows y despliegue en el servidor:

```bash
# En Windows PowerShell:
scp $HOME\Downloads\es_ES.phar ezec@192.168.1.15:/tmp/

# En Ubuntu Server (SSH):
sudo mv /tmp/es_*.phar /var/www/html/osticket/upload/include/i18n/
sudo chown -R www-data:www-data /var/www/html/osticket/upload/include/i18n/
```

3. Activación desde **Admin Panel → Settings → System → Primary Language → Español**.
