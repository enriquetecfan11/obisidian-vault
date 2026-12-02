---
title: ConfigMap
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
# ConfigMap

## Qué es

Un **ConfigMap** guarda configuración no secreta en clave-valor: ficheros, URLs, flags, niveles de log… El Pod la consume como variables de entorno, argumentos o un fichero montado en un volumen.

No es el sitio para contraseñas ni tokens: eso va en un [[Secret]].

## Para qué sirve

Separa la configuración de la imagen. Así reutilizas la misma imagen en `dev` y `prod` y solo cambias el ConfigMap (o el que inyectas en cada [[Namespace]]).

## Ejemplo YAML

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: hola-config
data:
  NIVEL_LOG: "debug"
  mensaje.txt: |
    hola desde el configmap
---
apiVersion: v1
kind: Pod
metadata:
  name: hola-config
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      env:
        - name: NIVEL_LOG
          valueFrom:
            configMapKeyRef:
              name: hola-config
              key: NIVEL_LOG
      volumeMounts:
        - name: config
          mountPath: /etc/hola
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: hola-config
```

## Comandos kubectl

```bash
kubectl apply -f configmap.yaml
kubectl create configmap hola-config --from-literal=NIVEL_LOG=debug
kubectl get configmaps
kubectl describe configmap hola-config
kubectl get configmap hola-config -o yaml
kubectl delete configmap hola-config
```

Un cambio en el ConfigMap no siempre reinicia el Pod: las variables de entorno se leen al arrancar; un fichero montado sí puede actualizarse más tarde.

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Secret]] — el equivalente para datos sensibles
- [[Pod]] — quién consume el ConfigMap
- [[Volúmenes]] — el ConfigMap se puede montar como volumen
- [[Chuleta de kubectl]]
