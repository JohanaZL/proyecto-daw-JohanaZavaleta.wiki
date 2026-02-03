Arquitectura del sistema
El sistema está compuesto por tres elementos principales:

1. Servicio de Directorio (OpenLDAP)
   * Gestiona usuarios y grupos
   * Permite autenticación centralizada
   * Estructura basada en OUs y usuarios LDIF

2. Aplicación Web en PHP
   * Ubicada en /var/www/html/repositorio-GIT/proyecto-daw-JohanaZavaleta
   * Conexión a base de datos mediante clase ConexionBD
   * Documentación generada con PHPDocumentor

3. Integración LDAP + Web
   * La aplicación puede validar usuarios contra LDAP
   * Permite separar roles (developers, designers, managers)
   * Facilita autenticación segura