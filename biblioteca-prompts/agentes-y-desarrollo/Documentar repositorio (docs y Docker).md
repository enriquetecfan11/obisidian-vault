---
title: "Documentar repositorio (docs y Docker)"
type: prompt
tags:
  - prompt
  - agentes-y-desarrollo
uso: "Prompt para documentar un único repositorio: carpeta /docs (arquitectura, setup, referencia y despliegue con Docker) y README.md."
fecha: 2026-12-14
date_created: 2026-12-14
date_modified: 2026-12-14
---

## Prompt

````text
Actúa como un Arquitecto de Software Senior y Technical Writer. 

Tu objetivo es analizar todo este repositorio y generar documentación técnica precisa, clara y lista para producción.

Sigue estos pasos estrictamente:

1. ANÁLISIS PREVIO: Explora la estructura de directorios, los archivos de configuración (dependencias, Docker, variables de entorno) y el código fuente principal para entender cómo funciona realmente el proyecto. No inventes ni asumas nada que no esté en el código.

2. CREACIÓN DE DOCUMENTACIÓN: Crea una carpeta `/docs` en la raíz y genera dentro los siguientes archivos en formato Markdown:

- `docs/ARCHITECTURE.md`: Explica el stack tecnológico, un diagrama de flujo de datos en texto (Mermaid) y la responsabilidad de cada carpeta/módulo principal.
- `docs/SETUP.md`: Guía paso a paso para clonar, instalar dependencias, configurar variables de entorno (basado en archivos .env o config) y levantar el entorno local.
- `docs/REFERENCE.md`: Documenta los endpoints principales de la API, modelos de datos o componentes clave (según aplique a este proyecto), incluyendo parámetros y ejemplos de uso.

- `docs/DEPLOY.md`: Documenta paso a paso todo lo necesario para desplegar esta infraestructura en producción usando Docker:
  - Revisa si ya existen archivos `Dockerfile` y `docker-compose.yml` en el proyecto.
  - Si no existen, créalos en la raíz configurando todos los servicios necesarios (app, base de datos, caché, redes y volúmenes) basándote en las dependencias y variables de entorno que usa el código.
  - Incluye en `docs/DEPLOY.md` los comandos exactos para levantar, actualizar y revisar los logs de los contenedores, así como las variables de entorno críticas para producción.
  - Importante tu solo genera los documentos no despliegues nada



3. PORTADA DEL PROYECTO: Crea o actualiza el `README.md` en la raíz con:
- Título y descripción breve de qué hace el proyecto.
- Requisitos previos y arranque rápido (Quickstart).
- Un índice con enlaces relativos hacia los archivos creados en `/docs`.

Reglas:
- Sé directo, técnico y evita texto de relleno.
- Si encuentras configuraciones incompletas o dudas en el código, añade una nota de `[REVISAR]` en ese punto.
````

## Variables

- No tiene marcadores que haya que rellenar antes de usarlo.
- `[REVISAR]` — no es una variable a rellenar: es la marca que el prompt pide añadir donde haya configuraciones incompletas o dudas en el código.

## Notas

- Este prompt documenta un solo repositorio. [[Documentar proyectos (workspace multi-repo)]] consolida después varios repositorios en un único «segundo cerebro» central, normalmente después de ejecutar este prompt en cada repo.
- Paso 3 de la serie: [[AGENTS.md por repositorio (living documentation)]] crea un `AGENTS.md` en cada repo para que mantenga el segundo cerebro actualizado.
- Ver [[MOC Prompts]].
