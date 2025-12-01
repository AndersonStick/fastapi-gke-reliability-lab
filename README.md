# LAB 8 – Reliability (GKE)

Este repositorio contiene la solución del **Laboratorio 8 – Reliability** de la materia **Arquitectura de Software (2025-II)**.

El objetivo general del laboratorio es desplegar un componente sencillo en un sistema de **orquestación de contenedores** y analizar aspectos básicos de **confiabilidad**, como réplicas, balanceo de carga y gestión de nodos.

En el enunciado se proponen varias plataformas (EKS, ECS, GKE, AKS).
En esta implementación se utiliza **Google Kubernetes Engine (GKE)**, aprovechando la capa gratuita de Google Cloud.

---

## 1. Objetivos del laboratorio

1. Crear un **cluster Kubernetes** gestionado (GKE).
2. Empaquetar un componente en una **imagen Docker**.
3. Desplegar el componente en el clúster mediante un **Deployment** con múltiples réplicas.
4. Exponer el servicio usando un **Service tipo LoadBalancer**.
5. Gestionar las **instancias del clúster (nodos)** mediante operaciones de escala.
6. Verificar el **balanceo de carga** y la disponibilidad del servicio.

---

## 2. Componente de referencia

El componente está implementado con **FastAPI** y expone un único endpoint `GET /` que devuelve:

* Un mensaje fijo.
* El hostname del contenedor (útil para evidenciar el balanceo entre réplicas).

Archivo principal:

```python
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
```

Dependencias:

```txt
# requirements.txt
fastapi
uvicorn
```

---

## 3. Estructura del proyecto

```text
multicloud-app/
├── app/
│   └── main.py             # Lógica de la aplicación FastAPI
├── k8s/
│   ├── eks-deployment.yaml # Deployment de Kubernetes (3 réplicas)
│   └── eks-service.yaml    # Service tipo LoadBalancer
├── Dockerfile              # Construcción de la imagen Docker
└── requirements.txt        # Dependencias de Python
```

> Los archivos en `k8s/` se llaman `eks-*` porque siguen la plantilla original del laboratorio, pero se usan sin cambios en GKE.

---

## 4. Docker: construcción de la imagen

`Dockerfile`:

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Pasos básicos:

1. Construir la imagen (local):

   ```bash
   docker build -t TU_USUARIO_DOCKER/multicloud-app:latest .
   ```

2. Probar localmente (opcional):

   ```bash
   docker run -p 8000:8000 TU_USUARIO_DOCKER/multicloud-app:latest
   # http://localhost:8000
   ```

3. Subir la imagen a Docker Hub:

   ```bash
   docker login
   docker push TU_USUARIO_DOCKER/multicloud-app:latest
   ```

---

## 5. Despliegue en Google Kubernetes Engine (GKE)

### 5.1. Creación del clúster

En **Cloud Shell**:

```bash
gcloud config set project TU_PROJECT_ID
gcloud config set compute/zone us-central1-a

gcloud container clusters create gke-lab-cluster \
  --num-nodes=2 \
  --machine-type=e2-medium \
  --zone us-central1-a

gcloud container clusters get-credentials gke-lab-cluster \
  --zone us-central1-a

kubectl get nodes
```

### 5.2. Deployment

```yaml
# k8s/eks-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: multicloud-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: multicloud
  template:
    metadata:
      labels:
        app: multicloud
    spec:
      containers:
      - name: app
        image: TU_USUARIO_DOCKER/multicloud-app:latest
        ports:
        - containerPort: 8000
```

Aplicar:

```bash
kubectl apply -f k8s/eks-deployment.yaml
kubectl get pods
```

### 5.3. Service (LoadBalancer)

```yaml
# k8s/eks-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: multicloud-service
spec:
  type: LoadBalancer
  selector:
    app: multicloud
  ports:
  - port: 80
    targetPort: 8000
```

Aplicar:

```bash
kubectl apply -f k8s/eks-service.yaml
kubectl get svc multicloud-service
```

Cuando el `EXTERNAL-IP` deje de estar en `<pending>`, se puede acceder al servicio con:

```bash
curl http://EXTERNAL_IP/
```

---

## 6. Verificación de balanceo y confiabilidad

Para comprobar que el tráfico se distribuye entre múltiples réplicas:

```bash
for i in {1..10}; do curl -s http://EXTERNAL_IP/; echo; done
```

En las respuestas, el campo `"host"` cambia entre diferentes pods, evidenciando:

* Múltiples réplicas del componente.
* Balanceo de carga a través del Service tipo LoadBalancer.
* Service discovery mediante etiquetas (`app: multicloud`).

---

## 7. Gestión de nodos (escalado de clúster)

Para ajustar el número de nodos del clúster GKE:

```bash
# Escalar a 3 nodos
gcloud container clusters resize gke-lab-cluster \
  --num-nodes=3 \
  --zone us-central1-a

kubectl get nodes -o wide
```

Este paso demuestra la capacidad de **gestionar las instancias de cómputo** (worker nodes) del clúster.

---

## 8. Limpieza de recursos

Para evitar consumo innecesario de recursos en GCP:

```bash
kubectl delete svc multicloud-service
kubectl delete deployment multicloud-deployment

gcloud container clusters delete gke-lab-cluster \
  --zone us-central1-a
```

---

## 9. Notas

* El proyecto está diseñado con fines **académicos**.
* No se incluyen credenciales, secretos ni archivos de configuración sensibles.
* La imagen Docker utilizada debe ser pública en Docker Hub para que GKE pueda descargarla correctamente.
