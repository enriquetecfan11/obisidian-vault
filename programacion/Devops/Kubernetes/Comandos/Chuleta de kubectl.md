---
title: Chuleta de kubectl
type: nota
tags:
  - devops
  - kubernetes
  - documentacion
  - kubectl
project: none
date_created: 2026-12-02
date_modified: 2026-12-02
status: active
---

# Chuleta de kubectl

Comandos frecuentes de `kubectl`, agrupados por tarea. Sustituye los placeholders (`<POD>`, `<NAMESPACE>`, `<FICHERO.yaml>`) por tus nombres. No uses IPs ni credenciales reales en los ejemplos.

Referencia oficial: [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/).

## Configuración y contexto

```bash
kubectl version --client
kubectl cluster-info
kubectl config view
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <CONTEXTO>
kubectl config set-context --current --namespace=<NAMESPACE>
```

`kubectl config view` puede mostrar datos sensibles del kubeconfig. No lo pegues en un ticket ni en un repo.

## Namespaces

```bash
kubectl get namespaces
kubectl create namespace <NAMESPACE>
kubectl get all -n <NAMESPACE>
kubectl get all -A
```

`-n` elige el namespace; `-A` es la forma corta de `--all-namespaces`.

## Consultar recursos

```bash
kubectl get pods
kubectl get pods -o wide
kubectl get deploy,svc,ing
kubectl get pod <POD> -o yaml
kubectl describe pod <POD>
kubectl get events --sort-by=.lastTimestamp
kubectl explain pod.spec.containers
```

## Crear, aplicar y borrar

```bash
kubectl apply -f <FICHERO.yaml>
kubectl apply -f <DIRECTORIO>/
kubectl apply -f <FICHERO.yaml> --dry-run=client -o yaml
kubectl diff -f <FICHERO.yaml>
kubectl delete -f <FICHERO.yaml>
kubectl delete pod <POD>
kubectl delete deploy <DEPLOYMENT>
```

`apply` es la forma declarativa habitual. `--dry-run=client` enseña el objeto sin crearlo.

## Depurar

```bash
kubectl logs <POD>
kubectl logs <POD> -c <CONTENEDOR>
kubectl logs <POD> --previous
kubectl logs -f <POD>
kubectl exec -it <POD> -- /bin/sh
kubectl port-forward pod/<POD> 8080:80
kubectl port-forward service/<SERVICE> 8080:80
kubectl top pods
kubectl top nodes
```

`port-forward` escucha en `localhost` de tu máquina (aquí el puerto 8080) y lo reenvía al Pod o al Service. No hace falta una IP del clúster.

## Escalado y actualizaciones

```bash
kubectl scale deployment/<DEPLOYMENT> --replicas=3
kubectl rollout status deployment/<DEPLOYMENT>
kubectl rollout history deployment/<DEPLOYMENT>
kubectl rollout undo deployment/<DEPLOYMENT>
kubectl set image deployment/<DEPLOYMENT> <CONTENEDOR>=<IMAGEN>
```

## Etiquetas y selectores

```bash
kubectl get pods --show-labels
kubectl get pods -l app=hola
kubectl label pod <POD> env=dev
kubectl label pod <POD> env-
```

## Copiar ficheros

```bash
kubectl cp <POD>:/ruta/en/el/pod ./local
kubectl cp ./local <POD>:/ruta/en/el/pod
```

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Chuleta de helm]] — paquetes y releases
- [[Pod]]
- [[Deployment]]
- [[Namespace]]
- [[Recursos]] — documentación oficial
