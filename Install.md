## Variables de Entorno y Configuración

### Archivo .env
Para ejecutar correctamente el sistema, crea un archivo .env en la raíz del proyecto con las siguientes variables:


![DRUGVI fichero .env](./images/env.png)


Asegúrate de no dejar valores vacíos en producción. 

### Despliegue y Dockerización

Para facilitar la instalación se ha utilizado docker compose. En el fichero **docker-compose.yml** levanta la aplicación web, los servicios web, la base de datos, monta los volúmenes para persistencia de datos y código y gestiona redes internas.


![DRUGVI fichero docker-compose](./images/docker-compose.png)


### Levantar la Aplicación
Para levantar el sistema completo con Docker, ejecuta el siguiente comando desde la raíz del proyecto:
~~~
# Compile and mount app
docker compose up --build
~~~~
Esto construirá la imagen, instalará las dependencias necesarias y lanzará los servicios de la aplicación y neo4j. Una vez desarrollada por completo la aplicación se puede crear una imagen y publicarla en Docker Hub. 

### Comprobación de que la aplicación funciona correctamente

Una vez desplegada la aplicación, por defecto, la API se configura para recibir peticiones en el puerto 5000, mostrando la interfaz de servicio correspondiente. 

La interfaz web, por su parte, se ejecuta en el puerto 3000, accesible a través del navegador para el usuario final. 

En cuanto a la base de datos Neo4j, su visor web 7474 solo estará disponible de forma local y no será accesible desde el exterior, ya que únicamente se publican hacia el exterior los servicios de la API y la web. Esto garantiza una capa adicional de seguridad, limitando el acceso directo a la base de datos y protegiendo la integridad de la información.

Resumen de enlaces:

* Interfaz Web: [http://[IP_PUBLICA]:3000](http://[IP_PUBLICA]:3000)

![DRUGVI interfaz](././images/ini.png)


* API: [http://[IP_PUBLICA]:5000](http://[IP_PUBLICA]:5000)

![DRUGVI api](./images/api.png)

* Base de datos: [http://[IP_PRIVADA]:7474/browser/](http://[IP_PRIVADA]:7474/browser/)

![DRUGVI base de datos](./images/database.png)

![DRUGVI base de datos](./images/database_2.png)



