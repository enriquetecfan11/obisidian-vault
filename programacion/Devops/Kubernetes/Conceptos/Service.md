---
title: Service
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
# Service

## Qué es

Un **Service** da un nombre estable y una IP virtual (ClusterIP) a un conjunto de Pods. Los Pods nacen y mueren, y su dirección interna cambia; el Service no. Encaminará el tráfico a los Pods que coincidan con su selector de etiquetas.

Tipos habituales:

- **ClusterIP** (por defecto): solo accesible dentro del clúster.
- **NodePort**: abre un puerto en cada nodo.
- **LoadBalancer**: pide un equilibrador externo al proveedor (en un clúster local suele quedarse pendiente).

## Para qué sirve

Para que otras apps del clúster (o el exterior, si el tipo lo permite) lleguen a tu aplicación sin tener que conocer Pods concretos. También es la base sobre la que trabaja un [[Ingress]].

## Ejemplo YAML

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hola
spec:
  type: ClusterIP
  selector:
    app: hola
  ports:
    - port: 80
      targetPort: 80
```

El `selector` debe coincidir con las etiquetas de los Pods (las que define el [[Deployment]]).

## Comandos kubectl

```bash
kubectl apply -f service.yaml
kubectl get services
kubectl describe service hola
kubectl get endpoints hola
kubectl port-forward service/hola 8080:80
kubectl delete service hola
```

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Pod]] — destinos detrás del Service
- [[Deployment]] — suele crear los Pods que el Service selecciona
- [[Ingress]] — entra HTTP/HTTPS y la reenvía a un Service
- [[Chuleta de kubectl]]
