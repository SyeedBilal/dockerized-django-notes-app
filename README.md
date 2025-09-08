# Dockerized Django Notes App

This is a simple notes application built with Django, containerized using **Docker Compose**. The goal of this project was to learn how to run a Django app in a production-like setup with **multiple services** working together inside Docker.

---

## What’s inside

The setup uses three containers:

- **Django + Gunicorn** – the main application server
- **MySQL** – the database with persistent storage
- **Nginx** – reverse proxy that forwards traffic to Django

All services are connected through an internal Docker network, and the database data is stored in a Docker volume.

---

## Running the project

Clone the repository:

```bash
git clone https://github.com/<your-username>/dockerized-django-notes-app.git
cd dockerized-django-notes-app
Create an .env file in the project root:
DB_NAME=test_db
DB_USER=root
DB_PASSWORD=root
DB_HOST=db
DB_PORT=3306  

Build and start the containers:
docker compose up --build

##   Now the application will be available at:

http://localhost/
