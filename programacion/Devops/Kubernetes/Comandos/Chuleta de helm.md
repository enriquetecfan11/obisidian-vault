---
title: Chuleta de helm
type: nota
tags:
  - devops
  - kubernetes
  - documentacion
  - helm
project: none
date_created: 2026-12-02
date_modified: 2026-12-02
status: active
---

# Chuleta de helm

Helm empaqueta aplicaciones de Kubernetes en *charts* e instala *releases* (una instalación concreta de un chart, con sus valores). Comandos agrupados por tarea. Sustituye `<REPO>`, `<CHART>`, `<RELEASE>` y `<VALORES.yaml>` por tus nombres.

Documentación oficial: [Helm](https://helm.sh/docs/) y [inicio rápido](https://helm.sh/docs/intro/quickstart/).

## Repositorios

```bash
helm repo add <REPO> <URL-DEL-REPO>
helm repo update
helm repo list
helm search repo <CHART>
helm repo remove <REPO>
```

Usa solo URLs de repositorios que conozcas. No pegues tokens en la URL del repo.

## Instalar, actualizar y deshacer

```bash
helm install <RELEASE> <REPO>/<CHART>
helm install <RELEASE> <REPO>/<CHART> -n <NAMESPACE> --create-namespace
helm install <RELEASE> <REPO>/<CHART> -f <VALORES.yaml>
helm install <RELEASE> <REPO>/<CHART> --set replicaCount=2
helm upgrade <RELEASE> <REPO>/<CHART> -f <VALORES.yaml>
helm upgrade --install <RELEASE> <REPO>/<CHART> -f <VALORES.yaml>
helm rollback <RELEASE> 1
```

`--set` pisa un valor suelto; `-f` carga un fichero de valores. `upgrade --install` instala si todavía no existe.

## Consultar releases

```bash
helm list
helm list -A
helm status <RELEASE>
helm history <RELEASE>
helm get values <RELEASE>
helm get manifest <RELEASE>
```

## Probar un chart sin instalarlo

```bash
helm template <RELEASE> <REPO>/<CHART> -f <VALORES.yaml>
helm lint <RUTA-DEL-CHART>
helm install <RELEASE> <REPO>/<CHART> --dry-run --debug
```

`template` imprime el YAML que se enviaría al clúster. Revisa que no cuelen secretos reales antes de guardarlo o compartirlo.

## Crear y empaquetar un chart

```bash
helm create <NOMBRE-DEL-CHART>
helm package <RUTA-DEL-CHART>
helm show values <REPO>/<CHART>
helm show chart <REPO>/<CHART>
helm pull <REPO>/<CHART>
```

`helm create` genera la plantilla de un chart nuevo (Deployment, Service, valores…).

## Desinstalar

```bash
helm uninstall <RELEASE>
helm uninstall <RELEASE> -n <NAMESPACE>
```

Algunos charts dejan PVC u otros recursos detrás: compruébalo con `kubectl` después de desinstalar.

## Relacionado
- [[MOC Kubernetes]] — índice
- [[Chuleta de kubectl]] — el clúster sobre el que instala Helm
- [[Deployment]] — lo que la mayoría de charts acaban creando
- [[Secret]] — valores sensibles: mejor un Secret o un mecanismo de cifrado, no un `values.yaml` en claro en el repo
- [[Recursos]] — documentación oficial
