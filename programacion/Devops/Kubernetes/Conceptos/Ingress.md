---
title: Ingress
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
# Ingress

## Qué es

Un **Ingress** define reglas HTTP y HTTPS para entrar al clúster: de qué host o ruta va cada petición a qué [[Service]]. No es un proxy por sí mismo: hace falta un *Ingress controller* (por ejemplo, Ingress NGINX) instalado en el clúster que lea esas reglas y abra el tráfico.

## Para qué sirve

Para publicar varias aplicaciones con nombres de host o caminos distintos (`app.ejemplo.com`, `/api`) sin crear un LoadBalancer por cada una. Ahí también configuras TLS, redirecciones y, según el controlador, reescrituras de ruta.

## Ejemplo YAML

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hola
spec:
  ingressClassName: nginx
  rules:
    - host: hola.ejemplo.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: hola
                port:
                  number: 80
```

`hola.ejemplo.com` es un nombre de ejemplo; cámbialo por el tuyo. Este manifiesto no arranca el controlador: solo declara las reglas.

## Comandos kubectl

```bash
kubectl apply -f ingress.yaml
kubectl get ingress
kubectl describe ingress hola
kubectl delete ingress hola
```

Si el Ingress no recibe dirección, suele faltar el Ingress controller o su Service de entrada.

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Service]] — destino de las reglas del Ingress
- [[Deployment]] — la aplicación detrás del Service
- [[Secret]] — aquí se suele guardar el certificado TLS
- [[Chuleta de kubectl]]
