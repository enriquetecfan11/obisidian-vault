---
title: DaemonSet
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
# DaemonSet

## Qué es

Un **DaemonSet** asegura que en cada nodo (o en los que coincidan con un selector) corre una copia de un Pod. Si entra un nodo nuevo en el clúster, el DaemonSet coloca un Pod ahí; si el nodo sale, el Pod desaparece con él.

## Para qué sirve

Para agentes que tienen que estar en todos los nodos: recolectores de logs, monitores, plugins de red o de almacenamiento. No es el controlador para escalar una API web: eso es un [[Deployment]].

## Ejemplo YAML

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: agente-nodo
spec:
  selector:
    matchLabels:
      app: agente-nodo
  template:
    metadata:
      labels:
        app: agente-nodo
    spec:
      containers:
        - name: agente
          image: busybox:1.36
          command: ["sh", "-c", "while true; do sleep 3600; done"]
```

Este ejemplo no instala ningún agente real: solo deja un Pod de muestra en cada nodo, para ver el controlador. En un caso real usarías la imagen y la configuración del agente concreto.

## Comandos kubectl

```bash
kubectl apply -f daemonset.yaml
kubectl get daemonset
kubectl get pods -l app=agente-nodo -o wide
kubectl describe daemonset agente-nodo
kubectl delete daemonset agente-nodo
```

`-o wide` enseña en qué nodo está cada Pod.

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Pod]] — una instancia por nodo
- [[Deployment]] — réplicas según el número que tú pides, no por nodo
- [[StatefulSet]] — réplicas con identidad y disco propios
- [[Chuleta de kubectl]]
