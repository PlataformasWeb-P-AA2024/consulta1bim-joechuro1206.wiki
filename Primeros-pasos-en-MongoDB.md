## Proceso de intalación

Crear cuenta en la pagina oficial: https://www.mongodb.com/

![imagen](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-joechuro1206/assets/159073776/69ea1537-4f9b-4910-95ba-a0b35ab1550c)

1. Importar la clave pública utilizada por el sistema de gestión de paquetes
   `sudo apt-get install gnupg curl`
   Importar tecla GPG
   `curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor`
