# Flask Live CRUD API

A lightweight, containerized REST API built with **Python Flask** and **PostgreSQL**, orchestrated with **Docker Compose** for consistent local development and persistent data storage.

---

## How It Works (Plain English)

Instead of installing Python libraries and PostgreSQL directly onto your machine, this project packages the application and the database into two separate Docker containers that talk to each other over an internal network:

* **Flask API Container (`web`):** Runs `app.py` and listens for incoming HTTP requests on port `4000` (`http://localhost:4000`). When you create, read, update, or delete records, Flask translates those requests into SQL queries using `psycopg2-binary`.
* **PostgreSQL Container (`db`):** Stores your application data inside a named Docker volume (`pgdata`). Because the volume lives outside the container's temporary filesystem, your records remain intact even if you stop, rebuild, or restart the containers.

---

## Tech Stack

* **Backend:** Python, Flask
* **Database:** PostgreSQL (`psycopg2-binary` driver)
* **Infrastructure:** Docker & Docker Compose
* **API Testing:** Postman

---

## Project Structure

```text
flask-live-crud/
├── app.py               # Flask application and CRUD route handlers
├── Dockerfile           # Instructions to build the Flask container image
├── docker-compose.yml   # Multi-container setup (Flask + PostgreSQL + pgdata volume)
├── requirements.txt     # Python dependencies
└── README.md            # Project documentation
