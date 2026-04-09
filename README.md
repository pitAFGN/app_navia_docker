# tesloshop-app

<-- ARQUITECTURA -->

Arquitectura del sistema

La aplicación está basada en una arquitectura multicontenedor compuesta por tres servicios: frontend, backend y base de datos. Cada uno se ejecuta en un contenedor independiente y se orquesta mediante Docker Compose.

Flujo de la aplicación

Usuario → Frontend → Backend → Base de datos

El frontend envía peticiones al backend, el backend procesa la lógica y consulta la base de datos, devolviendo la información al frontend.

Componentes

Frontend: Aplicación en (React/Angular) que interactúa con el usuario.
Backend: API REST en (Node.js/NestJS/Express) que maneja la lógica del sistema.
Base de datos: PostgreSQL para el almacenamiento de datos.

Comunicación

Los servicios se comunican mediante una red interna de Docker Compose, usando los nombres de los servicios como host (por ejemplo: backend, db).

<-- Pasos de Ejecucion -->

Clonar el repositorio:
git clone https://github.com/DEV-SENA-TRAINING/tesloshop-app.git
cd tesloshop-app

Crear archivo Dockerfile Teslo-shop (backend):
(codigo dentro de notion)

Crear archvio Dockerfile angular-tesloshop (frontend):
(Codigo dentro de notion)

Crear archivo de configuracion de nginx (frontend):
(Codigo dentro de notion)

Crear el archivo .env:
(codigo dentro de notion)

Editar variables importantes:
POSTGRES_PASSWORD=tu_contraseña
DB_PASSWORD=tu_contraseña
JWT_SECRET=clave_segura

crear archivo docker-compose.yml
(codigo dentro de notion)

Creacion de scripts de arranque y parada (start.sh y stop.sh):
(codigos dentro de notion) (no me funcionaron)

comprobar instalacion de docker y su activacion:
docker --version
docker compose version

dar permisos a los archivos scripts creados anteriormente:
chmod +x start.sh stop.sh (en mi caso no fue necesario)

lanzamiento aplicacion:
docker compose up --build -d

verificacion de servicios en funcionamientos:
docker compose ps

<-- Explicación de servicios -->

En el archivo docker-compose.yml se definen tres servicios principales que trabajan juntos para ejecutar la aplicación.

    Servicio: db (PostgreSQL)

Este servicio corresponde a la base de datos.

Utiliza la imagen oficial de PostgreSQL
Se encarga de almacenar toda la información de la aplicación
Usa variables de entorno:
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_DB
Expone el puerto 5432
Usa un volumen llamado postgres-data para guardar los datos de forma persistente
Tiene un healthcheck, que permite verificar que la base de datos esté lista antes de que el backend intente conectarse


    Servicio: backend (NestJS)

Este servicio corresponde a la API de la aplicación.

Está desarrollado en NestJS
Se construye a partir del Dockerfile ubicado en teslo-shop/
Expone el puerto 3000
Usa variables de entorno para conectarse a la base de datos:
DB_HOST=db
DB_PORT=5432
DB_USERNAME
DB_PASSWORD
DB_NAME
Depende del servicio db, por lo que espera a que la base de datos esté lista
Maneja la lógica del negocio y las rutas /api


    Servicio: frontend (Angular + Nginx)

Este servicio corresponde a la interfaz gráfica del usuario.

Está desarrollado en Angular
Se construye usando un Dockerfile con multi-stage build
Utiliza Nginx para servir la aplicación
Expone el puerto 80
Redirige las peticiones /api hacia el backend


    Red: teslo-network

Es una red interna de Docker
Permite que los servicios se comuniquen entre sí usando nombres como:
db
backend
frontend


    Volumen: postgres-data
Se utiliza para almacenar los datos de PostgreSQL
Permite que la información no se pierda al reiniciar los contenedores

<-- Evidencias -->

![Inicio de docker en terminal](image-5.png)

![Verificacion servicios corriendo](image-6.png)

![Visualizacion status servicios terminal](image-7.png)

![Confirmacion backend exitoso localhost](image-8.png)

![confirmacion frontend corriendo localhost](image-9.png)

<-- URL notion -->
https://educated-show-144.notion.site/Laboratorio-practica-final-Contenerizar-una-aplicaci-n-end-to-end-con-Docker-y-Docker-Compose-32c4671e02a180559167e815aa1ea31c

<-- video sustentacion proyecto -->
https://youtu.be/YFikE_vO9hk




