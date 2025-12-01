LAB 8 – Reliability (GKE)

Este repositorio contiene la solución del Laboratorio 8 – Reliability de la materia Arquitectura de Software (2025-II).

El objetivo general del laboratorio es desplegar un componente sencillo en un sistema de orquestación de contenedores y analizar aspectos básicos de confiabilidad, como réplicas, balanceo de carga y gestión de nodos.

En el enunciado se proponen varias plataformas (EKS, ECS, GKE, AKS).
En esta implementación se utiliza Google Kubernetes Engine (GKE), aprovechando la capa gratuita de Google Cloud.

1. Objetivos del laboratorio

Crear un cluster Kubernetes gestionado (GKE).

Empaquetar un componente en una imagen Docker.

Desplegar el componente en el clúster mediante un Deployment con múltiples réplicas.

Exponer el servicio usando un Service tipo LoadBalancer.

Gestionar las instancias del clúster (nodos) mediante operaciones de escala.

Verificar el balanceo de carga y la disponibilidad del servicio.

2. Componente de referencia

El componente está implementado con FastAPI y expone un único endpoint GET / que devuelve:

Un mensaje fijo.

El hostname del contenedor (útil para evidenciar el balanceo entre réplicas).

Archivo principal:

# app/main.py
from fastapi import FastAPI
import socket

app = FastAPI()

@app.get("/")
def read_root():
    return {
        "message": "Hello from the multi-cloud container!",
        "host": socket.gethostname()
    }


Dependencias:

# requirements.txt
fastapi
uvicorn

3. Estructura del proyecto
multicloud-app/
├── app/
│   └── main.py             # Lógica de la aplicación FastAPI
├── k8s/
│   ├── eks-deployment.yaml # Deployment de Kubernetes (3 réplicas)
│   └── eks-service.yaml    # Service tipo LoadBalancer
├── Dockerfile              # Construcción de la imagen Docker
└── requirements.txt        # Dependencias de Python


Los archivos en k8s/ se llaman eks-* porque siguen la plantilla original del laboratorio, pero se usan sin cambios en GKE.

4. Docker: construcción de la imagen

Dockerfile:

FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]


Pasos básicos:

Construir la imagen (local):

docker build -t TU_USUARIO_DOCKER/multicloud-app:latest .


Probar localmente (opcional):

docker run -p 8000:8000 TU_USUARIO_DOCKER/multicloud-app:latest
# http://localhost:8000


Subir la imagen a Docker Hub:

docker login
docker push TU_USUARIO_DOCKER/multicloud-app:latest