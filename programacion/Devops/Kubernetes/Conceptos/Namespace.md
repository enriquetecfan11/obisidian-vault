---
title: Namespace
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
# Namespace

## Qué es

Un **Namespace** es un espacio de nombres lógico dentro del clúster. Agrupa recursos (Pods, Services, ConfigMaps…) bajo un mismo ámbito, como si fueran carpetas. Algunos objetos de clúster, como nodos o PersistentVolumes, no viven en un namespace.

Kubernetes trae varios de serie: `default`, `kube-system` y `kube-public`.

## Para qué sirve

Sirve para separar entornos o equipos en un mismo clúster (`dev`, `prod`, un proyecto…) sin montar un clúster por cada uno. Los nombres de los recursos solo tienen que ser únicos *dentro* del namespace. También puedes aplicar cuotas y políticas de red por namespace.

## Ejemplo YAML

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo
```

## Comandos kubectl

```bash
kubectl get namespaces
kubectl create namespace demo
kubectl apply -f namespace.yaml
kubectl config set-context --current --namespace=demo
kubectl get pods -n demo
kubectl get all -A
kubectl delete namespace demo
```

`-n` (o `--namespace`) indica el namespace. `-A` lista recursos de todos.

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Pod]] — el recurso más básico, casi siempre dentro de un namespace
- [[Service]] — también pertenece a un namespace
- [[Chuleta de kubectl]]
