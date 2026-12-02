---
title: Volúmenes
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
# Volúmenes

## Qué es

Un **volumen** es un directorio que se monta en uno o más contenedores del [[Pod]]. El tipo decide de dónde salen los datos y cuánto duran.

Los más habituales al empezar:

- **emptyDir**: disco temporal del Pod. Se borra cuando el Pod desaparece.
- **PersistentVolume (PV)**: trozo de almacenamiento del clúster (disco, NFS, nube…). Es un recurso de clúster, no de un namespace.
- **PersistentVolumeClaim (PVC)**: petición de un Pod o un controlador («quiero 1 Gi en modo lectura/escritura»). Vive en un namespace y se *enlaza* a un PV que cumpla lo pedido.
- **StorageClass**: receta para que el clúster *provisione* un PV automáticamente cuando aparece un PVC (provisionamiento dinámico).

ConfigMaps y Secrets también se pueden montar como volumen; ver [[ConfigMap]] y [[Secret]].

## Para qué sirve

Para que los datos sobrevivan al reinicio de un contenedor, para compartir ficheros entre contenedores del mismo Pod, o para dar a una base de datos un disco persistente. Un Deployment no es el mejor sitio para discos exclusivos por réplica: ahí encaja un [[StatefulSet]].

## Ejemplo YAML

PVC que pide 1 Gi (el clúster necesita un StorageClass, aquí `standard` como nombre de ejemplo):

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: datos-hola
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: standard
```

PV estático de ejemplo (en muchos clústeres no lo creas a mano porque el StorageClass lo hace por ti). El camino es un placeholder, no una ruta real de un servidor:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-hola
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: standard
  hostPath:
    path: /mnt/datos/hola
```

`hostPath` solo tiene sentido en un nodo de pruebas: el directorio es del propio nodo, no un almacenamiento de verdad.

Pod que monta el PVC:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hola-datos
spec:
  containers:
    - name: app
      image: nginx:1.27
      volumeMounts:
        - name: datos
          mountPath: /var/www/html
  volumes:
    - name: datos
      persistentVolumeClaim:
        claimName: datos-hola
```

Modos de acceso frecuentes: `ReadWriteOnce` (un nodo), `ReadOnlyMany` (varios nodos en lectura), `ReadWriteMany` (varios nodos en escritura, si el almacenamiento lo permite).

## Comandos kubectl

```bash
kubectl apply -f pvc.yaml
kubectl get pv
kubectl get pvc
kubectl describe pvc datos-hola
kubectl delete pvc datos-hola
```

Borrar el PVC puede borrar también los datos, según la política del PV (`Retain`, `Delete` o `Recycle`).

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Pod]] — quién monta el volumen
- [[StatefulSet]] — una PVC por réplica, con identidad estable
- [[ConfigMap]] — se puede montar como volumen de configuración
- [[Secret]] — se puede montar como volumen de credenciales
- [[Chuleta de kubectl]]
