---
title: ReplicaSet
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
# ReplicaSet

## Qué es

Un **ReplicaSet** se asegura de que haya un número concreto de Pods idénticos en ejecución. Si un Pod desaparece, crea otro; si hay de más, elimina el sobrante. Elige los Pods por un *selector* de etiquetas.

Hoy casi no lo creas a mano: un [[Deployment]] crea y actualiza el ReplicaSet por ti.

## Para qué sirve

Garantiza disponibilidad (varias réplicas) y recuperación automática de Pods caídos. El Deployment lo usa además para hacer actualizaciones: crea un ReplicaSet nuevo y va retirando el antiguo.

## Ejemplo YAML

```yaml
apiVersion: apps/v1
kind: ReplicaSet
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

El `selector` y las etiquetas del `template` tienen que coincidir.

## Comandos kubectl

```bash
kubectl apply -f replicaset.yaml
kubectl get replicaset
kubectl get pods -l app=hola
kubectl scale replicaset hola --replicas=5
kubectl describe replicaset hola
kubectl delete replicaset hola
```

Si el ReplicaSet lo gestiona un Deployment, escala el Deployment, no el ReplicaSet a solas.

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Pod]] — lo que el ReplicaSet replica
- [[Deployment]] — controlador que normalmente usas en su lugar
- [[StatefulSet]] — réplicas con identidad estable, no intercambiables
- [[Chuleta de kubectl]]
