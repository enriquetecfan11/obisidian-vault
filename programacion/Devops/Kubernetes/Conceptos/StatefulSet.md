---
title: StatefulSet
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
# StatefulSet

## Qué es

Un **StatefulSet** gestiona Pods que no son intercambiables: cada uno tiene un nombre estable (`hola-0`, `hola-1`…), un DNS predecible y, si lo pides, su propio disco (una PVC por réplica, vía `volumeClaimTemplates`). Se crean y se actualizan en orden.

Un [[Deployment]] trata las réplicas como iguales y reemplazables; el StatefulSet, no.

## Para qué sirve

Para aplicaciones con estado: bases de datos, colas, o cualquier cosa que necesite identidad de red fija o un volumen que sobreviva a un reinicio del Pod. Es más exigente de operar que un Deployment; úsalo cuando de verdad haga falta esa estabilidad.

## Ejemplo YAML

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: hola
spec:
  serviceName: hola
  replicas: 2
  selector:
    matchLabels:
      app: hola
  template:
    metadata:
      labels:
        app: hola
    spec:
      containers:
        - name: app
          image: nginx:1.27
          ports:
            - containerPort: 80
          volumeMounts:
            - name: datos
              mountPath: /var/lib/hola
  volumeClaimTemplates:
    - metadata:
        name: datos
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

`serviceName` apunta a un [[Service]] *headless* (`clusterIP: None`) que da a cada Pod un DNS del estilo `hola-0.hola.demo.svc.cluster.local`.

## Comandos kubectl

```bash
kubectl apply -f statefulset.yaml
kubectl get statefulset
kubectl get pods -l app=hola
kubectl scale statefulset/hola --replicas=3
kubectl rollout status statefulset/hola
kubectl delete statefulset hola
```

Al borrar el StatefulSet, las PVC no siempre se borran solas: revísalas si no quieres dejar discos huérfanos.

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Deployment]] — el equivalente para aplicaciones sin estado
- [[Volúmenes]] — PVC y PV que usa cada réplica
- [[Service]] — el Service headless que da el DNS estable
- [[Pod]] — `hola-0`, `hola-1`…
- [[Chuleta de kubectl]]
