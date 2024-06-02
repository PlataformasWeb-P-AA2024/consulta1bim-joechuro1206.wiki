## Mongo DB

**¿Qué es mongoDB?**

![imagen](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-joechuro1206/assets/159073776/c6bec9fb-6906-494d-84d6-8f5ee5281164)
Es un sistema de base de datos NoSQL orientado a documentos de código abierto y escrito en C++, que en lugar de guardar los datos en tablas lo hace en estructuras de datos BSON (similar a JSON) con un esquema dinámico. Al ser un proyecto de código abierto, sus binarios están disponibles para los sistemas operativos Windows, GNU/Linux, OS X y Solaris y es usado en múltiples proyectos o implementaciones en empresas como MTV Network, Craigslist, BCI o Foursquare.

**Caracteristas de mongoDB**

* Flexibilidad: A diferencia de las bases de datos tradicionales, MongoDB no te obliga a definir un esquema rígido para tus datos. Esto significa que puedes almacenar cualquier tipo de información, incluso si cambia con el tiempo, sin necesidad de reestructurar toda la base de datos.
* Escalabilidad: MongoDB está diseñada para crecer contigo. Puedes agregar fácilmente más servidores a tu sistema para distribuir la carga de trabajo y manejar grandes volúmenes de datos.
* Alto rendimiento: MongoDB es conocida por su velocidad y eficiencia. Gracias a su arquitectura orientada a documentos y a su uso de índices, puede realizar consultas complejas y recuperar datos rápidamente, incluso con conjuntos de datos muy grandes.

**¿Qué son las colecciones?**

Una colección MongoDB es un conjunto de documentos que comparten características comunes.
* Los documentos son estructuras de datos similares a JSON que almacenan la información individual.
* Las colecciones no tienen un esquema definido, lo que significa que cada documento puede tener campos diferentes y estructuras diferentes.
Puedes crear tantas colecciones como necesites dentro de una base de datos.
![imagen](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-joechuro1206/assets/159073776/01350667-ef93-461a-a546-ef1600122018)

## Proceso de intalación

Crear cuenta en la pagina oficial: https://www.mongodb.com/

![imagen](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-joechuro1206/assets/159073776/69ea1537-4f9b-4910-95ba-a0b35ab1550c)

1. Importar la clave pública utilizada por el sistema de gestión de paquetes
   `sudo apt-get install gnupg curl`
   Importar tecla GPG
   `curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor`
2. Crear un archivo de lista para MongoDB 
`echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list`

3. Recarga de la base de datos de paquetes locales`sudo apt-get update`

4. Instalar los paquetes MongoDB `sudo apt-get install -y mongodb-org` 
![imagen](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-joechuro1206/assets/159073776/3a60c62e-cf5e-44be-8d20-b03f61e2b013)


PROCESO COMPLETADO

![imagen](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-joechuro1206/assets/159073776/811856d8-95c4-43ea-8711-fa94535c9242)


## Instalacion de Interfaz grafica

MongoDB Compass

Muy importante las formas de poder interactuar con las bases de datos tenemos MongoDB ssh y Mongo compass en este caso nos inclinamos por esta opcion ya que nos ofrece como principal ventaja una interfaz grafica amigable.
Lo instalaremos usando la guia de la documentacion oficial de MongoDB https://www.mongodb.com/docs/compass/current/install/

1. Descargar MongoDB Compass `wget https://downloads.mongodb.com/compass/mongodb-compass_1.43.0_amd64.deb`
2. Instalar `sudo dpkg -i mongodb-compass_1.43.0_amd64.deb`
3. Iniciar `mongodb-compass` o buscarlo dentro de nuestras aplicaciones 

PROCESO COMPLETADO
![imagen](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-joechuro1206/assets/159073776/cf59ef6e-8eac-4b95-ab86-284c7ae5f768)
 
## Referecias

MongoDB. (s. f.). MongoDB. Recuperado de https://www.mongodb.com/
MongoDB. (s. f.). MongoDB Documentation. Recuperado de https://www.mongodb.com/docs/
MongoDB. (s. f.). MongoDB Learn. Recuperado de https://learn.mongodb.com/