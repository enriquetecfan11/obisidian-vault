---
type: article
tags:
  - agentes-ia
  - ia
  - llm
status: active
pipeline: raw
source: https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses
author: Maarten Grootendorst
title: "Agent Harnesses — guía visual (Pi, OpenCode, Hermes y OpenClaw)"
project: none
date_created: 2026-12-06
date_modified: 2026-12-06
---

# Agent Harnesses — guía visual

> Resumen de [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses), de Maarten Grootendorst (newsletter *Exploring Language Models*, 30/11/2026). Explora en el código, con más de 30 visuales, los harnesses de código abierto Pi, OpenCode, Hermes y OpenClaw, partiendo de `TinyAgent`, el harness educativo del libro *An Illustrated Guide to AI Agents* (con su coautor Jay). No invento cifras ni celdas que el artículo solo muestra en figuras.

Instantáneas que usa el artículo (los frameworks cambian rápido): [TinyAgent v0.1.1](https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents/tree/2fbd07e593), [pi v1.2.0](https://github.com/earendil-works/pi/tree/381a2d8eb62b9f7e4c710cf66aa516f8a92cb9bd), [OpenCode v2.0.29](https://github.com/anomalyco/opencode/tree/34d8ded0c58dd66808c1d60e081e8c66da12a896), [Hermes 0e427d7](https://github.com/NousResearch/hermes-agent/tree/0e427d788d253630d38a3a51cd76849e73cd6925), [OpenClaw v2026.10.3](https://github.com/openclaw/openclaw/tree/a05ccb5b279d513b3248955fb79265d2dbd55c70).

## Resumen ejecutivo

Un LLM, por sí solo, es una máquina de tokens: recibe texto y genera texto. El **agent harness** es todo lo que lo rodea y convierte esos tokens en acciones: crea los prompts, ejecuta herramientas, guarda sesiones y aplica guardrails. El modelo es *stateless*; el harness le da estado. Juntos forman el **agente**. El autor insiste en que el harness influye en la salida tanto o más que el propio modelo: el mismo LLM, en cuatro harnesses distintos, da cuatro agentes distintos.

## TL;DR

- El bucle de todos estos harnesses sigue siendo **ReAct** (2022): razonar → actuar (herramienta) → observar, hasta que el modelo decide que ya puede responder.
- Los cuatro de producción comparten un núcleo de **coding** (leer, editar y ejecutar código). Hermes y OpenClaw añaden una capa de **asistente personal** (conectores de chat, memoria personal, despertar programado).
- Pi es el más minimalista (terminal, cuatro herramientas por defecto, sesiones en JSONL, *steering* a mitad de ejecución). OpenCode desacopla el bucle del terminal con un servidor HTTP y SQLite. Hermes introduce memoria editable por el propio agente, skills que se recargan en la memoria y un agente de revisión que las aprende. OpenClaw es el más grande: más de 30 canales, *heartbeat* cada 30 minutos y memoria persistente con *flush*, RAG híbrido y «sueño» nocturno.
- Elegir uno no es trivial: depende de lo que busques. El artículo cierra con una [tabla de casos de uso y trade-offs](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) que no transcribe en texto.

## Qué es un agent harness

El artículo traza una frontera clara:

- **Pesos del modelo:** el LLM (normalmente un modelo de razonamiento), enchufable y sin memoria propia.
- **Agent harness:** el software alrededor. Aumenta el LLM con **memoria** y **herramientas** para que interactúe con el entorno.

El harness no altera el modelo. Lo convierte de un buen chatbot en algo que actúa en el mundo. La frase con la que resume el cambio de los últimos años: *«From words to actions and from LLMs to agents.»*

Los harnesses de producción son bastante más grandes que el TinyAgent educativo (unas 600 líneas, pensado para caber en el libro): guardrails, estado entre sesiones, sistemas de memoria más complejos. El autor distingue el núcleo de la app de los plugins; OpenClaw, en particular, es voluminoso. Aunque los cuatro son agentes de código, Hermes y OpenClaw se orientan más al caso de uso de asistente personal, y por eso su código crece.

```mermaid
flowchart LR
  Usuario --> Harness
  subgraph Harness["Agent harness"]
    Prompts
    Herramientas
    Memoria
    Sesiones
    Guardrails
  end
  Harness -->|"prompts, tool calls"| LLM["LLM (stateless)"]
  LLM -->|"tokens / llamadas a herramientas"| Harness
  Harness --> Entorno
  Entorno -->|"observaciones"| Harness
```

## El bucle: ReAct, desde TinyAgent

`TinyAgent` convierte un Gemma 4 local en un agente, solo con fines educativos: sin servidor ni conectores de chat. Módulos pequeños (`LLM()`, `Memory()`, `Tools()` y otros) cubren razonamiento, memoria, herramientas, planificación y subagentes.

El bucle central es **ReAct** (*Reason and Act*). En cada iteración el modelo:

1. **Razona** cuál es el siguiente paso.
2. **Llama a una herramienta**, que el harness ejecuta.
3. **Observa** el resultado y lo añade a su memoria.

Se repite hasta que el modelo decide que ya tiene información suficiente. Los LLM de razonamiento modernos están entrenados para este patrón y usan tokens específicos para razonar, llamar a una herramienta o parar. El artículo señala que este mismo bucle sigue siendo el de todos los frameworks de la guía. El núcleo en TinyAgent cabe en menos de veinte líneas de Python: generar con las herramientas, guardar la respuesta, ejecutar si no ha terminado y añadir la observación a la memoria.

## Pi: minimalista, en el terminal

Filosofía que cita el artículo: *«Pi is a minimal, extensible agent harness that you can make your own.»* Es el primer harness de producción de la comparativa (algo más de 100.000 líneas). Corre en el terminal, sin servidor, con cuatro herramientas por defecto: `read`, `write`, `edit` y `bash`. Añade, respecto a TinyAgent, mejor compactación, herramientas más precisas y la posibilidad de dirigirlo mientras corre.

- **Compactación.** Cuando la ventana llega a 184k tokens, resume los turnos antiguos con un LLM y deja intactos los 20k tokens más recientes. TinyAgent, además, no persiste la conversación: al cerrar el terminal se pierde. Pi escribe cada turno en **JSONL** con punteros `id` y `parent`, así que se puede volver a un turno anterior y ramificar, «como con git».
- **Herramientas.** En TinyAgent, editar una línea implica reescribir el archivo entero. El `edit` de Pi cambia una línea concreta. Si un `pytest` genera un log enorme, el harness lo guarda en disco y solo devuelve al modelo las últimas 2.000 líneas más la ruta; el modelo puede buscar el resto en el archivo (*agentic RAG*). El autor distingue herramientas explícitas del modelo (`edit`) y herramientas del propio harness (truncar logs).
- **Steering.** Se puede intervenir en marcha. Hay dos tipos de mensaje: **steer**, que se inyecta en el bucle interno justo antes de devolver al LLM la salida de las herramientas (que pueden ir en paralelo), y **follow-up**, que espera a que el agente fuera a parar. Los cuatro harnesses de producción adoptan, a partir de esta base, compactación, ediciones quirúrgicas y truncado.

## OpenCode: el bucle fuera del terminal

El código de OpenCode es de un tamaño parecido al de Pi, pero pone un **servidor HTTP** delante del agente para que terminal, escritorio y otros clientes compartan una misma sesión en **SQLite** (`opencode.db`). Si cierras el terminal, el bucle de Pi se detiene; en OpenCode puedes continuar desde la web. En cada paso el servidor lee el historial de la base, hace una pasada del modelo y guarda el resultado: el siguiente paso puede ejecutarse desde cualquier cliente.

- **Code Mode.** En vez de una herramienta por turno, el modelo escribe un script corto que encadena varias llamadas y solo ve la salida cuando han terminado todas. El artículo lo sitúa en el patrón [CodeAct](https://arxiv.org/abs/2402.01030): el modelo orquesta (e incluso crea) herramientas escribiendo código ejecutable.
- **Planificación.** No hay una arquitectura de planning compleja. El bucle ReAct no cambia. En **Plan Mode** el harness bloquea la herramienta `edit` para todo excepto `plan.md`, así que el modelo solo puede planificar. En **Build Mode** vuelve a poder editar los archivos elegidos.
- **Subagentes.** La compactación no basta si el agente gasta miles de tokens solo buscando una función. Para tareas de lectura (`read`, `grep`, `glob`), OpenCode lanza un subagente de solo lectura que llena *su* contexto y devuelve un resumen al agente principal; el rastro de la búsqueda se descarta. Una figura del artículo ilustra un subagente que absorbe unos 40k tokens en 25 archivos y devuelve un resumen de ~200 tokens.

Relacionado en el vault: [[OpenCode - Orquestador de agentes]].

## Hermes: capa de asistente personal

Hermes es más grande porque añade una capa de **asistente personal** más allá del código: integración con chats (Slack, WhatsApp), más de 50 herramientas, más de 50 skills, un *gateway* multi-chat, un «juez» de aprobación, workers en paralelo y varios *backends* de sandbox enchufables. Una figura del artículo habla de 58 skills que se autoaprenden y 7 backends.

- **Memoria.** En un harness de coding suele bastar un `AGENTS.md` editado por el humano. Un asistente personal tiene que aprender preferencias. Hermes usa markdown que **el propio agente puede escribir**: `MEMORY.md` (hechos del entorno, estructura de proyectos, rarezas de tooling, lecciones técnicas) y `USER.md` (rol, estilo de comunicación, hábitos y preferencias; el ejemplo del artículo es «usar siempre pytest»). Esa separación evita mezclar proyecto y usuario.
- **Skills.** Vienen de serie, en bloques como productividad (`obsidian`, `notion`, `google-workspace`), software (`github-pr-workflow`, `test-driven-development`, `docker-management`), seguridad (`1password`, `oss-forensics`) y agentes externos (`claude-code`, `codex`). Al arrancar solo carga un índice YAML corto (nombre y descripción). Si necesita el texto completo, usa la herramienta `skill_view("...")`. Una figura contrapone un índice de ~30 tokens en el turno 1 a unas instrucciones de ~1.200 tokens cargadas bajo demanda.
- **Aprendizaje de skills.** Para no ensuciar `MEMORY.md` y `USER.md` con patrones concretos, un **agente de revisión** se dispara al final de una sesión que ha hecho más de 10 llamadas a herramientas, mira el rastro y decide si comprimir ese patrón en un `SKILL.md` nuevo o actualizar uno existente (por ejemplo, bajar de más de 10 llamadas a 3). El usuario recibe la respuesta final enseguida; la revisión va en segundo plano. El artículo lo relaciona con [Voyager](https://arxiv.org/abs/2305.16291) (biblioteca de skills que crece) y [Reflexion](https://arxiv.org/abs/2303.11366) (reflexionar sobre el propio comportamiento). De ahí la idea de que «Hermes hace un bucle de las skills hacia su memoria».
- **Subagentes.** Como OpenCode, puede delegar, pero en **paralelo** y a profundidad 1: cada worker se centra en un archivo o carpeta y devuelve un resumen que el agente padre combina.

Relacionado en el vault: [[HermesAgent]], [[MCP y skills]], [[Post LinkedIn - Agent Skills AAIF - 2026-10-24]].

## OpenClaw: siempre encendido

OpenClaw es el framework más conocido y el más grande de la guía: muchos canales, herramientas y backends. Puede hacer lo de los anteriores, con extras.

- **Gateway multi-canal.** Hermes ya enruta chats al LLM. OpenClaw separa lo personal de lo grupal: una **Main Session** reúne los DM personales (con `MEMORY.md`) y las **Group Sessions** aíslan los chats de equipo, para que no se filtre lo personal.
- **Heartbeat.** Cada 30 minutos despierta al agente para que mire si hay mensajes nuevos y si debe empezar una tarea. Si no hace falta, se queda callado (`NO_REPLY`). Si hay, por ejemplo, un correo importante, avisa por un canal. Las reglas están en `HEARTBEAT.md`. El artículo lo compara con un cron: un trabajo a las 08:00 envía el resumen de correos; los heartbeats de las 08:30 y las 09:00 no hacen nada; a las 09:30 entra un correo importante y avisa.
- **Memoria.** Al estar siempre encendido, las sesiones pueden durar días o semanas y la compactación acabaría borrando lo importante. Justo **antes** de compactar, OpenClaw hace un **memory flush**: un turno silencioso que escribe notas diarias en markdown a disco. Para consultarlas usa **RAG híbrido** (BM25 clásico + embeddings), con una decadencia de recencia a 30 días y *Maximal Marginal Relevance* (MMR) para deduplicar y reordenar. Una figura precisa la mezcla 0,7 vectores / 0,3 BM25.
- **Scheduled dreaming.** Los logs diarios siguen acumulando ruido. Cada noche el agente pasa por tres etapas de «sueño»: **light** (puntúa los logs del día), **deep** (busca y extrae hechos importantes) y **REM** (los guarda en la memoria a largo plazo, `MEMORY.md`). El autor lo justifica así: el usuario está durmiendo; es un buen momento para consolidar el día.

Relacionado en el vault: [[Documentación MCP Linear — ClawdBot]].

```mermaid
flowchart TD
  R[Razonar] --> A[Actuar: el harness ejecuta la herramienta]
  A --> O[Observar y guardar en memoria]
  O -->|sigue| R
  O -->|ya puede responder| F[Respuesta final]
```

## Cómo se comparan

Antes de que escribas una palabra, cada harness ya ocupa parte de la ventana de contexto con instrucciones de sistema, archivos del workspace y esquemas de herramientas. Hermes y OpenClaw gastan casi los mismos tokens al empezar, pero por razones distintas: Hermes se centra en esquemas de herramientas (21 por defecto) y OpenClaw expone solo 7 herramientas núcleo y se centra en archivos del workspace (`SOUL.md`, `MEMORY.md`, reglas).

Con una ventana de ejemplo de 200k, cada uno compacta en un umbral distinto. El texto destaca que Hermes compacta relativamente pronto y que OpenClaw, además, guarda mucho contexto en logs diarios.

La memoria se complica al subir de escala: OpenCode usa una base de datos para las sesiones; OpenClaw, archivos diarios. El artículo también compara, en figuras, el almacén de sesión, los archivos duraderos y el recuerdo entre sesiones. Elegir harness depende de lo que busques; la tabla final de casos de uso y trade-offs está en el artículo, no en el texto corrido.

## Anatomía completa

Grootendorst y Jay unifican la idea de agente y la proyectan sobre el harness, alineada con los capítulos del libro: **Interfaces** (cap. 10), **Multi-agente** (cap. 8), **Memoria** (cap. 4), **Herramientas** (cap. 5) y **Planificación** (cap. 6). El LLM queda en el centro, sin que el harness lo modifique; lo que lo rodea es lo que lo pone a interactuar con el mundo.

## Conclusión

La guía pretende dejar un mapa mental para elegir un harness o diseñar el tuyo. El mensaje de fondo es que, con el mismo modelo, el software alrededor —bucle, herramientas, memoria, planificación, interfaces y multi-agente— cambia por completo al agente. Para construir esos cimientos desde cero, con código y cientos de visuales más, remiten al libro *[An Illustrated Guide to AI Agents](https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents)* ([web](https://ai-agents-book.com/), [Amazon](https://www.amazon.com/Illustrated-Guide-AI-Agents-Concepts/dp/B0GTYL2QSJ), [código](https://github.com/HandsOnLLM/An-Illustrated-Guide-To-AI-Agents)).

## Fuente

- [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) — Maarten Grootendorst, 30/11/2026. Hay [traducción al francés](https://lbourdois.github.io/blog/nlp/Harnais_agents/).

## Relacionado

- [[MOC Inteligencia Artificial]] — índice del área
- [[ejercito-empleados-digitales]] — otra mirada a los harnesses: `agents.md`, memoria, MCP y skills como SOP
- [[OpenCode - Orquestador de agentes]] — OpenCode en el vault
- [[HermesAgent]] — Hermes en el homelab
- [[MCP y skills]] — MCP y skills en Mara OS
- [[Post LinkedIn - MCP es el enchufe - 2026-10-28]] — MCP como capa de herramientas
- [[Post LinkedIn - Agent Skills AAIF - 2026-10-24]] — Agent Skills
- [[Documentación MCP Linear — ClawdBot]] — OpenClaw / ClawdBot
- [[Company brain - El cerebro de tu empresa]] — conocimiento de negocio en markdown para el LLM
- [[Autorización para agentes IA - CIBA, RAR, OBO y OAuth 2.1 en MCP]] — autorización de agentes y MCP
