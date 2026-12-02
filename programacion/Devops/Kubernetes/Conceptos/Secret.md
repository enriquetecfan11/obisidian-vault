---
title: Secret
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
# Secret

## Qué es

Un **Secret** guarda datos sensibles (contraseñas, tokens, claves TLS) como clave-valor, parecido a un [[ConfigMap]], pero pensado para credenciales. Por defecto los valores van en Base64 (no es cifrado). En muchos clústeres el Secret solo está cifrado en reposo si lo activas expresamente.

En este vault, que es un repositorio público, los ejemplos son **ficticios y evidentes**. Nunca pegues un secreto real.

## Para qué sirve

Para inyectar credenciales en el Pod como variable de entorno o fichero, sin meterlas en la imagen ni en el YAML de la aplicación. Un [[Ingress]] también puede usar un Secret de tipo TLS para el certificado.

## Ejemplo YAML

`stringData` admite texto en claro en el manifiesto (Kubernetes lo codifica al guardarlo). Los valores de abajo son de mentira:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: credenciales-ejemplo
type: Opaque
stringData:
  usuario: "usuario-ficticio"
  password: "password-ficticio-no-usar"
```

Equivalente con `data` (Base64 de esos mismos valores ficticios):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: credenciales-ejemplo
type: Opaque
data:
  usuario: dXN1YXJpby1maWN0aWNpbw==
  password: cGFzc3dvcmQtZmljdGljaW8tbm8tdXNhcg==
```

Para generar el Base64 de un valor de prueba, en local: `echo -n 'password-ficticio-no-usar' | base64`.

## Comandos kubectl

```bash
kubectl apply -f secret.yaml
kubectl create secret generic credenciales-ejemplo \
  --from-literal=usuario=usuario-ficticio \
  --from-literal=password=password-ficticio-no-usar
kubectl get secrets
kubectl describe secret credenciales-ejemplo
kubectl get secret credenciales-ejemplo -o yaml
kubectl delete secret credenciales-ejemplo
```

`describe` no imprime los valores. Evita `kubectl get secret -o yaml` en terminales o tickets compartidos si el Secret fuera real.

## Relacionado
- [[MOC Kubernetes]] — índice
- [[ConfigMap]] — misma idea, para datos que no son secretos
- [[Pod]] — quién monta o inyecta el Secret
- [[Ingress]] — el certificado TLS suele ir en un Secret
- [[Chuleta de kubectl]]
