## Variables de Entorno y Configuración

### Archivo .env
Para ejecutar correctamente el sistema, crea un archivo .env en la raíz del proyecto con las siguientes variables:

<pre>
#name container
NEO4J_URI=bolt://[ip]:[port]
NEO4J_USER=[user]
NEO4J_PASSWORD=[password]

# Neo4j connection
#NEO4J_URI=bolt://[ip]:[port]

# Flask API
FLASK_APP=main.py
FLASK_ENV=development
API_HOST=[ip]
API_PORT=[port]

# CLI settings
CLI_DATA_DIR=/app/data/pathways

# React / Web
REACT_APP_API_URL=http:/[ip]:[port]/api

NETWORK_NAME=drugvi-network

# Other configs
LOG_LEVEL=DEBUG
</pre>

Asegúrate de no dejar valores vacíos en producción. 

### Despliegue y Dockerización

Para facilitar la instalación se ha utilizado docker compose. En el fichero **docker-compose.yml** levanta la aplicación web, los servicios web, la base de datos, monta los volúmenes para persistencia de datos y código y gestiona redes internas.

<pre>
#version: '3.9'

services:
  neo4j:
    image: neo4j:5.7
    container_name: neo4j
    ports:
      - "7474:7474"  # HTTP
      - "7687:7687"  # Bolt
    environment:
      NEO4J_AUTH: "${NEO4J_USER}/${NEO4J_PASSWORD}"
    volumes:
      - ./neo4j_data:/data
    networks:
      - drugvi-network

  api:
    build:
      context: ./api
    #dockerfile: Dockerfile.api
    container_name: drugvi-api
    environment:
      - FLASK_APP=main.py
      - FLASK_ENV=development
      - NEO4J_URI=${NEO4J_URI}
      - NEO4J_USER=${NEO4J_USER}
      - NEO4J_PASSWORD=${NEO4J_PASSWORD}
      - LOG_LEVEL=${LOG_LEVEL}
    volumes:
      - ./api:/app
    ports:
      - "${API_PORT}:5000"
    depends_on:
      - neo4j
    networks:
      - drugvi-network

  cli:
    build:
      context: ./cli
    #dockerfile: Dockerfile.cli
    container_name: drugvi-cli
    environment:
      - NEO4J_URI=${NEO4J_URI}
      - NEO4J_USER=${NEO4J_USER}
      - NEO4J_PASSWORD=${NEO4J_PASSWORD}
      - CLI_DATA_DIR=${CLI_DATA_DIR}
      - LOG_LEVEL=${LOG_LEVEL}
    volumes:
      - ./cli/data:/app/data
    depends_on:
      - neo4j
    networks:
      - drugvi-network
    entrypoint: ["python", "main.py"]

  web:
    build:
      context: ./web
    #dockerfile: Dockerfile.web
    container_name: drugvi-web
    environment:
      - REACT_APP_API_URL=${REACT_APP_API_URL}
    ports:
      - "3000:3000"
    volumes:
      - ./web:/app
      - /app/node_modules      
    depends_on:
      - api
    networks:
      - drugvi-network

volumes:
  neo4j_data:

networks:
  drugvi-network:
    driver: bridge
</pre>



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



