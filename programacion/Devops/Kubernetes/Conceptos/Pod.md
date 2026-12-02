---
title: Pod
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
# Pod

## Qué es

El **Pod** es la unidad más pequeña que puedes desplegar en Kubernetes. Encapsula uno o varios contenedores que comparten red (la misma IP interna del Pod y puertos) y, si hace falta, volúmenes. En la práctica, lo habitual es un contenedor por Pod.

Un Pod es efímero: si muere, no «se repara» solo. Quien lo mantiene vivo es un controlador como un [[ReplicaSet]] o un [[Deployment]].

## Para qué sirve

Es el sitio donde corre tu aplicación. Lo usas para agrupar contenedores que tienen que estar juntos (por ejemplo, la app y un contenedor que le deja logs en un volumen compartido). Casi nunca creas Pods sueltos en producción: dejas que un Deployment los gestione.

## Ejemplo YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hola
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
kubectl apply -f pod.yaml
kubectl get pods
kubectl get pod hola -o wide
kubectl describe pod hola
kubectl logs hola
kubectl exec -it hola -- /bin/sh
kubectl port-forward pod/hola 8080:80
kubectl delete pod hola
```

`port-forward` abre el puerto en tu máquina local (`localhost:8080`); no hace falta una IP del clúster.

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Namespace]] — dónde vive el Pod
- [[ReplicaSet]] — mantiene un número de réplicas de un Pod
- [[Deployment]] — forma habitual de gestionar Pods
- [[Volúmenes]] — datos que el Pod puede montar
- [[Chuleta de kubectl]]
