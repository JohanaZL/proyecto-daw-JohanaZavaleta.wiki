1. Instalación de OpenLDAP
a) Actualiza tu sistema.
   sudo apt update && sudo apt upgrade -y
b) Instala OpenLDAP y las herramientas necesarias.
   sudo apt install slapd ldap-utils -y
   Confirmar la contraseña
c) Reconfigura OpenLDAP para definir el dominio y la contraseña del administrador.
   sudo dpkg-reconfigure slapd

2. Estructura del directorio LDAP
* OU: developers
* OU: designers
* OU: managers
* Usuarios creados mediante archivos LDIF

3. Instalación del proyecto web
El proyecto se ubica en: /var/www/html/repositorio-GIT/proyecto-daw-JohanaZavaleta

4. Generación de documentación PHP
   sudo phpdoc -d php -t docs --template=clean