# Integrating Machine Learning Model with CI/CD Pipelines

An end-to-end Machine Learning web application that predicts Iris flower species using Flask, with automated testing and deployment using Jenkins and Docker.

## Project Overview

This project demonstrates how a trained Machine Learning model can be integrated into a CI/CD workflow. Users enter flower measurements, and the application predicts the Iris species along with prediction confidence.

## Features

- Iris flower classification using a trained ML model.
- Predicts Setosa, Versicolor and Virginica.
- Displays prediction confidence.
- Stores prediction history in MySQL.
- Flask-based web interface.
- Docker containerization using Docker Compose.
- Jenkins automation for testing, building and deployment.
- Automated application health check.

## Tech Stack

- **Language:** Python
- **Machine Learning:** Scikit-learn, NumPy, Pandas
- **Backend:** Flask
- **Frontend:** HTML, CSS, JavaScript
- **Database:** MySQL
- **CI/CD:** Jenkins
- **Containerization:** Docker, Docker Compose
- **Testing:** Pytest

## Project Structure

```text
PS-Project/
├── frontend/
├── static/
├── templates/
├── tests/
├── app.py
├── train.py
├── model.pkl
├── init_db.py
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── requirements.txt
└── .env.example
```

## Run Locally with Docker

1. Clone the repository:

```bash
git clone https://github.com/priya19062006/PS-Project.git
cd PS-Project
```

2. Create a `.env` file from `.env.example` and configure `MYSQL_ROOT_PASSWORD`.

3. Build and start the application:

```bash
docker compose up --build -d
```

4. Open the application:

```text
http://localhost:5000
```

## CI/CD Workflow

Jenkins automates the following stages:

1. Install Python dependencies.
2. Train the Machine Learning model.
3. Run application and model tests using Pytest.
4. Build the Docker image.
5. Deploy the application using Docker Compose.
6. Perform an application health check.



**Priya Jha**

B.Tech – Artificial Intelligence and Data Science

GitHub: https://github.com/priya19062006
