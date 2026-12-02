---
title: MOC Kubernetes
type: moc
tags:
  - devops
  - kubernetes
  - documentacion
  - pkm
project: none
date_created: 2026-12-02
date_modified: 2026-12-02
status: active
---

# MOC Kubernetes

Índice para aprender Kubernetes en este vault: conceptos, chuletas de `kubectl` y Helm, y recursos. Vive en `programacion/Devops/Kubernetes/`. El índice padre es [[MOC DevOps]].

Kubernetes orquesta contenedores en un clúster: tú declaras el estado deseado (cuántas réplicas, qué imagen, cómo se publica) y el plano de control se encarga de acercarse a ese estado. Si ya conoces [[Docker]], este es el siguiente paso habitual.

## Conceptos (orden de aprendizaje sugerido)

Empieza por el espacio de nombres y el Pod; luego los controladores, la red y la configuración; deja persistencia y cargas con estado para el final.

1. [[Namespace]] — cómo se agrupan los recursos en el clúster
2. [[Pod]] — la unidad mínima que se despliega
3. [[ReplicaSet]] — mantiene un número de Pods idénticos
4. [[Deployment]] — la forma habitual de desplegar una app sin estado
5. [[Service]] — nombre e IP estables delante de los Pods
6. [[Ingress]] — entrada HTTP/HTTPS hacia los Services
7. [[ConfigMap]] — configuración que no es secreta
8. [[Secret]] — credenciales y material sensible (ejemplos ficticios)
9. [[Volúmenes]] — discos, PersistentVolume y PersistentVolumeClaim
10. [[StatefulSet]] — réplicas con identidad y disco estables
11. [[DaemonSet]] — un Pod en cada nodo

## Chuletas

- [[Chuleta de kubectl]] — comandos de día a día, agrupados por tarea
- [[Chuleta de helm]] — repositorios, installs, upgrades y charts

## Tutoriales

- [[Tutorial microservicios k3s]] — desplegar web, back y db en un clúster k3s con kubectl

## Recursos

- [[Recursos]] — documentación oficial, cursos, vídeos y bookmarks de X

## Relacionado
- [[MOC DevOps]] — índice DevOps padre
- [[MOC Programacion]] — índice de la carpeta `programacion/`
- [[Docker]] — contenedores, el paso anterior habitual
