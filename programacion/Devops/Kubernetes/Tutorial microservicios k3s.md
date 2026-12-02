---
title: Tutorial microservicios k3s
tags:
  - kubernetes
  - k3s
  - tutorial
---

# Tutorial: Microservicios (web, back, db) en Kubernetes con k3s

Guía práctica para desplegar tres servicios separados en un clúster k3s de un solo nodo, usando solo comandos `kubectl` y imágenes públicas (sin código propio).

## 1. Requisitos y estado inicial

- Una máquina con **k3s** instalado y `kubectl` funcionando.
- Acceso a internet (o imágenes cargadas a mano) para descargar imágenes.

Comprobar el clúster:

```bash
kubectl get nodes
kubectl get pods -A
```

Resultado esperado:

- Un nodo con rol `control-plane` en estado `Ready`. En k3s el mismo nodo ejecuta también los pods de usuario.
- Pods de `kube-system` en `Running` o `Completed`:

| Componente | Función |
|---|---|
| CoreDNS | DNS interno del clúster |
| Traefik + svclb-traefik | Ingress controller y balanceador |
| local-path-provisioner | Volúmenes persistentes en disco local |
| metrics-server | Métricas (`kubectl top`) |
| helm-install-* (Completed) | Jobs que instalaron Traefik y Gateway API |

> No borres nada de `kube-system`: son componentes de k3s.

## 2. Primer pod y logs

```bash
kubectl run web --image=nginx
kubectl get pods -o wide
kubectl describe pod web
kubectl logs -f web          # equivalente a docker logs -f
```

### Solución de problemas: ImagePullBackOff

Revisa la sección **Events** de `kubectl describe pod <pod>`. Causas habituales:

| Mensaje | Causa |
|---|---|
| `lookup ... no such host` / `i/o timeout` | Sin DNS o sin salida a internet |
| Proxy corporativo | Faltan `HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY` en el entorno de k3s |
| `toomanyrequests` | Límite de Docker Hub para descargas anónimas |
| `not found` / `manifest unknown` | Nombre o etiqueta de imagen incorrectos |
| `unauthorized` | Imagen privada, falta `imagePullSecret` |

Sin internet, cargar la imagen manualmente:

```bash
docker pull nginx && docker save nginx -o nginx.tar   # en otra máquina
k3s ctr images import nginx.tar                        # en el nodo
```

Limpiar el pod de prueba:

```bash
kubectl delete pod web
```

## 3. Arquitectura del demo

```
Internet/curl
     |
  [Ingress Traefik]
     |
  [Service web] -> Deployment web (nginx)
                        |
                  [Service back] -> Deployment back (2 réplicas, traefik/whoami)

  [Service db] -> Deployment db (postgres:16) + Secret
```

- **web**: nginx (frontend).
- **back**: `traefik/whoami`, API que devuelve el nombre del pod que responde.
- **db**: PostgreSQL con contraseña en un Secret.

Cada servicio es un **Deployment** (mantiene los pods) más un **Service** (nombre DNS estable y balanceo).

## 4. Despliegue con comandos

### 4.1 Namespace

```bash
kubectl create namespace demo
kubectl config set-context --current --namespace=demo
```

### 4.2 Base de datos

```bash
kubectl create secret generic db-secret \
  --from-literal=POSTGRES_PASSWORD=cambiame \
  --from-literal=POSTGRES_DB=app

kubectl create deployment db --image=postgres:16
kubectl set env deployment/db --from=secret/db-secret
kubectl expose deployment db --port=5432

kubectl get pods -w
kubectl logs -f deploy/db
```

> Sin PVC, los datos se pierden al reiniciar el pod. `kubectl` no crea PVC por comando; hace falta un YAML mínimo (ver sección 7).

### 4.3 Back

```bash
kubectl create deployment back --image=traefik/whoami --replicas=2
kubectl expose deployment back --port=80
kubectl get pods -o wide
```

### 4.4 Web e Ingress

```bash
kubectl create deployment web --image=nginx
kubectl expose deployment web --port=80
kubectl create ingress web --rule="/=web:80"
kubectl get ingress
```

## 5. Pruebas

```bash
# Frontend vía Ingress
curl localhost/

# Back por nombre de Service, desde dentro del clúster
kubectl run test --rm -it --image=curlimages/curl --restart=Never -- curl -s http://back

# Base de datos
kubectl exec deploy/db -- psql -U postgres -d app -c "select 1;"

# Logs en vivo
kubectl logs -f deploy/back
```

Qué se demuestra:

- Los servicios se resuelven por nombre (`back`, `db`) gracias a CoreDNS.
- El Service reparte la carga: repite la llamada a `back` y cambia el campo `Hostname`.
- La DB no está expuesta fuera del clúster.

Si el puerto 80 no responde, usa un túnel:

```bash
kubectl port-forward svc/web 8080:80
curl localhost:8080
```

## 6. Experimentos

```bash
kubectl scale deployment back --replicas=5
kubectl set image deployment/back whoami=traefik/whoami:v1.10
kubectl rollout status deployment/back
kubectl rollout undo deployment/back
kubectl delete pod -l app=back      # Kubernetes los recrea solos
kubectl top pod                      # consumo (metrics-server)
```

## 7. De comandos a manifiestos YAML

Exportar lo creado:

```bash
kubectl get deploy,svc,ingress -o yaml > demo-exportado.yaml
```

Generar YAML sin aplicar nada:

```bash
kubectl create deployment web --image=nginx --dry-run=client -o yaml
```

Estructura recomendada, un archivo por servicio:

```
demo/
├── 00-namespace.yaml   # el prefijo 00- asegura que se aplica primero
├── db.yaml             # Secret + PVC + Deployment + Service
├── back.yaml           # Deployment + Service
└── web.yaml            # ConfigMap + Deployment + Service + Ingress
```

```bash
kubectl apply -f demo/             # todo
kubectl apply -f demo/back.yaml    # un servicio
kubectl delete -f demo/back.yaml   # quitar un servicio
```

PVC mínimo para persistir la base de datos (local-path de k3s):

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
  namespace: demo
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 1Gi
```

En el Deployment de la DB se monta en `/var/lib/postgresql/data` y se define `PGDATA=/var/lib/postgresql/data/pgdata`.

## 8. Siguientes pasos

- Conectar `web` con `back` mediante un ConfigMap de nginx (`proxy_pass http://back/;`).
- Añadir `readinessProbe` / `livenessProbe` y límites de recursos.
- Sustituir las imágenes de ejemplo por las propias y leer la contraseña de la DB desde variables de entorno.
- Probar Helm y más de un Ingress.

## 9. Limpieza

```bash
kubectl config set-context --current --namespace=default
kubectl delete ns demo
kubectl get pods -A
kubectl get pvc -A
```

Borrar el namespace elimina todo su contenido, incluido el PVC y los datos de la DB.

## Chuleta de comandos

| Objetivo | Comando |
|---|---|
| Ver nodos | `kubectl get nodes -o wide` |
| Ver recursos | `kubectl get all` |
| Detalle y eventos | `kubectl describe <tipo> <nombre>` |
| Logs en vivo | `kubectl logs -f <pod>` |
| Entrar a un pod | `kubectl exec -it <pod> -- sh` |
| Túnel local | `kubectl port-forward svc/<svc> 8080:80` |
| Eventos recientes | `kubectl get events --sort-by=.lastTimestamp` |
| Borrar | `kubectl delete <tipo> <nombre>` |

## Notas relacionadas

- [[Namespace]]
- [[Pod]]
- [[Deployment]]
- [[Service]]
- [[Ingress]]
- [[Secret]]
- [[Volúmenes]]
- [[Chuleta de kubectl]]
- [[MOC Kubernetes]]
