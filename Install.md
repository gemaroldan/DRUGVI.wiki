## Environment Variables and Configuration

### .env File
To run the system correctly, create a `.env` file in the root of the project with the following variables:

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

Make sure not to leave empty values in production.

### Deployment and Dockerization

To simplify installation, **Docker Compose** has been used.  
The **docker-compose.yml** file launches the web application, web services, and the database, mounts volumes for data and code persistence, and manages internal networks.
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



### Starting the Application
To start the complete system with Docker, run the following command from the root of the project:
~~~
# Compile and mount app
docker compose up --build
~~~
This will build the image, install the necessary dependencies, and launch the application and Neo4j services.  
Once the application is fully developed, you can create an image and publish it on Docker Hub.

### Verifying the Application Works Correctly

Once the application is deployed, by default, the API is configured to receive requests on port **5000**, displaying the corresponding service interface.

The web interface runs on port **3000**, accessible via the browser for the end user.

As for the **Neo4j** database, its **7474 web viewer** will only be available locally and not accessible from outside, since only the API and web services are exposed externally.  
This ensures an additional security layer, limiting direct access to the database and protecting data integrity.

**Summary of links:**

* Web Interface: [http://[IP_PUBLICA]:3000](http://[IP_PUBLICA]:3000)

![DRUGVI interfaz](././images/ini.png)


* API: [http://[IP_PUBLICA]:5000](http://[IP_PUBLICA]:5000)

![DRUGVI api](./images/api.png)

* Database: [http://[IP_PRIVADA]:7474/browser/](http://[IP_PRIVADA]:7474/browser/)

![DRUGVI base de datos](./images/database.png)

![DRUGVI base de datos](./images/database_2.png)



