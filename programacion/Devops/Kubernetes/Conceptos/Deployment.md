---
title: Deployment
type: nota
tags:
  - devops
  - kubernetes
  - documentacion
project: none
date_created: 2026-12-02
date_modified: 2026-12-02
status: active
---
# Deployment

## Qué es

Un **Deployment** describe el estado deseado de una aplicación sin estado: imagen, réplicas, etiquetas y estrategia de actualización. Por debajo crea un [[ReplicaSet]], que a su vez crea los [[Pod|Pods]].

Es el controlador que vas a usar la mayor parte del tiempo para servicios web, APIs y workers que no necesitan un disco ni un nombre fijo por réplica.

## Para qué sirve

Declaras «quiero 3 réplicas de esta imagen» y Kubernetes se ocupa de crearlas, sustituir las que fallen y actualizar de forma controlada (rolling update). También puedes pausar, reanudar o revertir un despliegue.

## Ejemplo YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hola
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hola
  template:
    metadata:
      labels:
        app: hola
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

## Comandos kubectl

```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods -l app=hola
kubectl rollout status deployment/hola
kubectl set image deployment/hola nginx=nginx:1.27-alpine
kubectl rollout history deployment/hola
kubectl rollout undo deployment/hola
kubectl scale deployment/hola --replicas=5
kubectl delete deployment hola
```

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Pod]] — lo que acaba ejecutándose
- [[ReplicaSet]] — lo gestiona el Deployment
- [[Service]] — para exponer los Pods del Deployment
- [[StatefulSet]] — cuando cada réplica necesita identidad y disco propios
- [[Chuleta de kubectl]]
