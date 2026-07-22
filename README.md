# Docker Basics: Containerizing a Python Application

This repository demonstrates how to containerize a simple Python application using Docker. It covers the complete workflow from creating a Dockerfile to building and running a Docker image.

## Project Structure

```text
resume-matcher/
│── app.py
│── requirements.txt
│── model.pkl
│── vectorizer.pkl
│── templates/
│── static/
│── Dockerfile
```

---

## Prerequisites

Before getting started, make sure you have:

- Docker installed
- Python project ready
- `requirements.txt` file

Check your Docker installation:

```bash
docker --version
```

---

## Step 1: Create `requirements.txt`

If you don't already have one, generate it using:

```bash
pip freeze > requirements.txt
```

Example:

```text
Flask==3.1.0
numpy==2.1.0
pandas==2.2.3
scikit-learn==1.6.0
sentence-transformers==3.0.0
```

---

## Step 2: Create a Dockerfile

Create a file named:

```text
Dockerfile
```

Example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY . .

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 7860

CMD ["python", "app.py"]
```

### For Streamlit Applications

```dockerfile
CMD ["streamlit", "run", "app.py"]
```

### For Gradio Applications

```dockerfile
CMD ["python", "app.py"]
```

---

## Step 3: Build the Docker Image

Navigate to the project directory.

```bash
cd resume-matcher
```

Build the Docker image:

```bash
docker build -t resume-matcher .
```

> **Note:** The `.` tells Docker to use the current directory as the build context.

---

## Step 4: Verify the Image

List available Docker images:

```bash
docker images
```

Example output:

```text
REPOSITORY         TAG       IMAGE ID
resume-matcher     latest    xxxxxxxxx
```

---

## Step 5: Run the Container

```bash
docker run -p 7860:7860 resume-matcher
```

Port mapping:

```text
Host Machine          Docker Container

7860        ───────▶      7860
```

Open your browser:

```
http://localhost:7860
```

Your application should now be running.

---

# How Docker Works

When you run:

```bash
docker build
```

Docker performs the following steps:

```text
Python Base Image
        │
        ▼
Create Working Directory
        │
        ▼
Copy Project Files
        │
        ▼
Install Dependencies
        │
        ▼
Create Docker Image
```

When you run:

```bash
docker run
```

Docker creates a container from the image and starts your application.

```text
Docker Image
      │
docker run
      ▼
Running Container
```

---

# Useful Docker Commands

Check Docker version:

```bash
docker --version
```

List images:

```bash
docker images
```

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

Stop a container:

```bash
docker stop <container_id>
```

Remove a container:

```bash
docker rm <container_id>
```

Remove an image:

```bash
docker rmi resume-matcher
```

---

# Why Use Docker?

Docker helps developers:

- Build applications once and run them anywhere.
- Eliminate dependency and environment issues.
- Simplify deployment.
- Ensure consistent development environments.
- Package applications with all required dependencies.

---

# Learning Outcomes

After completing this example, you will understand:

- Docker Images
- Docker Containers
- Dockerfile
- Port Mapping
- Building Images
- Running Containers
- Managing Docker Images and Containers

---

## Next Steps

After mastering this example, try containerizing:

- Flask applications
- Gradio applications
- Streamlit applications
- Machine Learning projects
- FastAPI services

Happy Learning! 🚀
