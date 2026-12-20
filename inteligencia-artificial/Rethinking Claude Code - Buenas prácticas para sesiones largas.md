---
title: "Rethinking Claude Code - Buenas prácticas para sesiones largas"
type: article
tags:
  - claude-code
  - ia
  - agentes
  - seguridad
  - devops
status: active
source: https://claude.dev/blog/rethinking-claude-code-best-practices/
author: Lydia Hallie
published: 2026-12-16
project: none
date_created: 2026-12-20
date_modified: 2026-12-20
---
# Rethinking Claude Code - Buenas prácticas para sesiones largas

> Resumen práctico del artículo de Lydia Hallie en [claude.dev](https://claude.dev/blog/rethinking-claude-code-best-practices/) (16 dic 2026). La idea central: las buenas prácticas de Claude Code han pasado **del prompt al setup** para que sesiones largas y autónomas produzcan código verificable y operen de forma segura sin tener que aprobar cada paso manualmente.

## TL;DR — Del prompt al setup

Con modelos capaces de trabajar durante horas en paralelo o en la nube, ya no es viable estar *in the loop* en cada paso. Cada responsabilidad que delegamos debe asumirla **el modelo**, **el harness** (Claude Code) o **el entorno** (sandbox, nube, CI):

| Qué hacíamos antes | Quién lo hace ahora |
| --- | --- |
| Dirigir paso a paso (*Steering*) | El modelo |
| Aprobar comandos (*Approving*) | Auto mode |
| Decir que no (*Saying no*) | Reglas `deny` y el entorno (sandbox / cloud) |
| Revisar resultados (*Checking*) | Tests, hooks, CI y un revisor con contexto limpio |
| Lanzar sesiones (*Orchestrating*) | Tú o una sesión coordinadora |

---

## 1. Steering: limpiar instrucciones innecesarias

Los modelos actuales (como Opus 5.5) entienden mejor la intención sin sobre-instrucciones. Mantener reglas antiguas en `CLAUDE.md` puede incluso desviar al modelo y hacer que aplique restricciones donde no corresponde.

### Qué sacar de `CLAUDE.md`

| Qué eliminar | Por qué |
| --- | --- |
| Descripciones del código o estructura de carpetas | Claude lee el código directamente y esas descripciones quedan obsoletas |
| «Think hard» o «be thorough» | Ahora se controla con el nivel de esfuerzo (*effort level*) |
| `IMPORTANT` y `MUST` en mayúsculas | Claude los aplica de forma demasiado amplia; mejor redactar la regla en tono normal |
| Instrucciones paso a paso | Si conoce el objetivo, elige los pasos; los procedimientos reales (ej. releases) van mejor en una *skill* |
| Parches para errores de modelos antiguos | Comprobar si el problema sigue ocurriendo antes de mantener la regla |
| Todo lo que pueda comprobar una herramienta (formato, lint) | Mejor automatizarlo con linter o hook para que se cumpla siempre |

### Qué dejar y cómo mejorar

- Dejar en `CLAUDE.md` solo lo que **no se deduce del código** (ej. un servicio externo que depende de una fuente legacy) y el comando exacto para ejecutar los tests.
- Explicar el **porqué** de cada regla para que el modelo sepa cuándo aplica y cuándo no.
- Ejecutar `/doctor prompt-audit` tras cada cambio de modelo para detectar instrucciones obsoletas, y `/context` para ver cuánto ocupa `CLAUDE.md`.
- Las reglas estrictas (`never`, `always`, `must`) siguen dependiendo del modelo si solo viven en texto: convertir las críticas en **reglas `deny`**, **hooks** o **checks de CI**.

---

## 2. Approving: Auto Mode, Deny Rules, Sandbox y Cloud

### Auto mode (permisos por clasificador)

- Es el modo por defecto desde agosto: un segundo modelo clasificador evalúa cada llamada que no sea lectura/edición básica de archivos del proyecto.
- **Dato clave:** en un estudio con 1.053 testers, solo el **14%** detectó un comando peligroso inyectado manualmente; Auto mode bloqueó el **89%**. Aun así no es 100% determinista (para infraestructura en producción conviene revisión humana).
- **Limpiar `allow` antiguas:** las reglas específicas guardadas con «Yes, and don't ask again» en `.claude/settings.local.json` (como `Bash(git push *)`) se saltan el clasificador. Revisar con `/permissions` o activar `autoMode.classifyAllShell: true`.
- **Configurar confianza en `~/.claude/settings.json`** (conservando `"$defaults"` para no sobreescribir las reglas base de Anthropic):

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: the acme org on GitHub and every repo under it"
    ],
    "allow": [
      "$defaults",
      "Deploying acme/web to staging is fine, it resets nightly"
    ],
    "soft_deny": [
      "$defaults",
      "Deploying acme/web to production needs an explicit request"
    ],
    "hard_deny": [
      "$defaults",
      "Never send our code to third-party review services"
    ]
  }
}
```

- Comandos útiles: `/auto-mode-setup`, `claude auto-mode defaults`, `claude auto-mode critique`, `Shift+Tab` para cambiar de modo y `claude -p --permission-mode auto` en modo headless.
- Para mantener control manual sobre `git push` sin frenar sesiones en la nube, añadir `Bash(git push *)` en `permissions.ask` solo en la configuración local del usuario, nunca en el repo.

### Deny rules (límites deterministas)

Se evalúan en el harness **antes** del clasificador. Criterio: **si Claude se equivoca una vez, ¿puedes deshacerlo?** Si no (perder cambios sin commit, filtrar secretos al transcript, publicar, desplegar o hacer merge), necesita una regla `deny` en `.claude/settings.json` en la raíz del repo:

```json
{
  "permissions": {
    "deny": [
      "Read(/.env)",
      "Read(/.env.local)",
      "Bash(git * --hard*)",
      "Bash(git checkout -- *)",
      "Bash(git stash drop *)",
      "Bash(git clean *)",
      "Bash(git restore *)",
      "Bash(gh pr merge *)",
      "Bash(gh api *merge*)"
    ]
  }
}
```

- **Matices importantes:**
  - Arrancar siempre Claude Code desde la **raíz del repo** (si no, no carga `.claude/settings.json`).
  - Las reglas `Bash(...)` comparan texto literal del comando (no atrapan alias ni `sh -c '...'`).
  - `Read(/.env)` cubre solo la raíz; usar `Read(.env)` para subcarpetas y añadir reglas locales en `~/.claude/settings.json` para `Read(~/.ssh/**)` y `Read(~/.aws/**)`.
  - Listar archivos ignorados candidatos con `git ls-files --others --ignored --exclude-standard --directory`.

### Sandbox local (`/sandbox`)

Las reglas `deny` solo ven el comando, no lo que ejecuta internamente una dependencia comprometida (ej. un script dentro de `npm test` que lee `.env` y lo exfiltra). El sandbox aplica restricciones a nivel de sistema operativo sobre lectura, escritura fuera del proyecto y acceso de red.

Configuración recomendada en `~/.claude/settings.json`:

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": false,
    "allowUnsandboxedCommands": false,
    "failIfUnavailable": true,
    "credentials": {
      "envVars": [{ "name": "YOUR_TOKEN_NAME", "mode": "deny" }]
    }
  }
}
```

- **Matices:**
  - Las claves SSH se bloquean por defecto (Git sobre SSH deja de funcionar dentro del sandbox; mejor hacer push manualmente o usar token acotado al repo).
  - En Linux/WSL2 requiere instalar `bubblewrap` y `socat`. No está disponible en Windows nativo.
  - Revisar siempre `.claude/settings.json` al clonar un repo externo, porque un repo puede aflojar o desactivar el sandbox.
  - Nunca añadir el *test runner* ni comandos amplios como `"docker *"` a `sandbox.excludedCommands`.

### Sesiones largas en la nube (`claude --cloud`)

El sandbox solo cubre comandos de shell; las herramientas de archivo, servidores MCP y hooks siguen corriendo en tu máquina. Para sesiones largas y aisladas, ejecutar en la nube en una máquina Ubuntu desechable con copia limpia del repo (sin `.env`, sin claves SSH y sin necesidad de dejar el portátil encendido):

| Ajuste del entorno | Para qué sirve |
| --- | --- |
| **Network access** | `None`, `Limited` (por defecto: registros de paquetes, GitHub, AWS) o `Full` + *Allowed domains* |
| **Setup script** | Instala herramientas adicionales antes de arrancar Claude (cacheado si tarda < 5 min) |
| **Environment variables** | Configuración y valores de test (Claude puede leerlas: **nunca secretos reales**) |
| **Network secrets** | API keys inyectadas al salir la petición de la máquina; Claude las usa sin verlas |

- Flujo: conectar GitHub e instalar la Claude GitHub App → elegir entorno con `/remote-env` → lanzar con `claude --cloud "tarea"` (hacer push antes para que clone la rama correcta).
- Limitar lo que sale de la máquina: tokens con scope mínimo, rama por defecto protegida y, en repos privados, desmarcar *Allow package managers* y listar solo los dominios exactos.
- `~/.claude/settings.json` no viaja a la nube; si la tarea necesita acceder a otro repo, indicarlo en el prompt.

---

## 3. Checking: Tests, Hooks, CI y Revisión de PRs

### Tests de aceptación primero + skill `verify`

- Antes de modificar código, pedir a Claude que escriba **tests de aceptación** en local y revisarlos tú primero. Priorizar tests difíciles de engañar:
  - **End-to-end:** recorren un flujo real completo.
  - **Property:** generan múltiples entradas para intentar romper invariantes.
  - **Differential:** comparan salida del código viejo frente al nuevo (ideal en migraciones).
- Commitear los tests y añadir `Edit(/tests/acceptance/**)` a `deny` para que Claude no modifique los tests para hacerlos pasar.
- Crear `.claude/skills/verify/SKILL.md` (o usar `/verify`) con los pasos exactos para arrancar la app y probarla como usuario en un clon limpio y sin pantalla.

### Stop hook (verificación obligatoria al terminar)

Una instrucción en el prompt puede perderse tras una compactación. Un **Stop hook** en `.claude/settings.json` obliga a pasar `scripts/check.sh` antes de que Claude pueda dar la tarea por terminada:

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "bash",
        "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]
      }]
    }]
  }
}
```

Códigos de salida del hook:
- `0`: checks superados, Claude puede terminar.
- `2`: checks fallidos; Claude lee `stderr` y vuelve a corregir.
- `1` (u otro): Claude Code interpreta que el hook falló y termina sin reintentar.

Script recomendado `.claude/hooks/on-stop.sh` (solo corre en sesiones cloud porque los hooks se ejecutan fuera del sandbox local, y corta tras 3 intentos para evitar bucles infinitos):

```bash
#!/bin/bash
# .claude/hooks/on-stop.sh

# Only do this in a cloud session
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0
cd "$CLAUDE_PROJECT_DIR" || exit 2

# Your checks pass, so Claude can stop
if bash scripts/check.sh > /tmp/check.log 2>&1 < /dev/null; then
  rm -f /tmp/check.tries; exit 0
fi

# Still failing after three tries, so let Claude stop
echo try >> /tmp/check.tries
if [ "$(wc -l < /tmp/check.tries)" -gt 3 ]; then
  rm -f /tmp/check.tries
  echo '{"systemMessage": "scripts/check.sh is still failing after three tries"}'
  exit 0
fi

# Show Claude what failed, and send it back
echo "scripts/check.sh failed:" >&2
tail -n 80 /tmp/check.log | tail -c 8000 >&2
echo "If a check is wrong or you can't reach something, don't work around it. Say what's blocking you." >&2
echo "Checks failed"
exit 2
```

- Proteger `.claude/hooks/**`, `.claude/settings*.json` y `scripts/check.sh` con reglas `Edit(...)` en `deny`.
- Verificar hooks con `/hooks` y depurar con `claude --debug`. Timeout por defecto de un hook: 10 minutos.

### CI, `CODEOWNERS` y protección de ramas

- La CI ejecuta `scripts/check.sh` + checks lentos en cada PR, sin condiciones (un job omitido cuenta como aprobado) y sin secretos de deploy (mover claves de deploy a un GitHub Environment exclusivo de la rama por defecto).
- Añadir `.github/CODEOWNERS` protegiendo todo lo que decide si algo pasa (`.github/`, `.claude/`, `scripts/check.sh`, `tests/acceptance/`, `package.json`, `tsconfig.json` y rutas críticas).
- Activar reglas de rama (incluso para admins): PR obligatoria, job de CI por nombre, aprobación de code owners, rama actualizada y conversaciones resueltas.
- Activar auto-fix por PR con `/autofix-pr` (evitarlo si un comentario puede disparar un deploy).

### Revisión automatizada de PRs y `REVIEW.md`

Separar la PR en tres roles independientes:
1. Un agente con **contexto fresco** detecta problemas (`/code-review`, `/security-review`, GitHub Action o Code Review).
2. El agente de la PR los corrige (`/ship`, `/steward` o PR Steward).
3. Tus **reglas de rama** deciden el merge.

Definir un `REVIEW.md` breve en la rama por defecto:
- Qué constituye un fallo crítico en el repo (*Important*).
- Exigir archivo y línea como evidencia.
- Saltar lockfiles, código generado y lo que ya valida CI.
- **Limitar nits de estilo/naming a máximo 5** para evitar bucles infinitos de revisión y commits automáticos.

Criterio de revisión humana según riesgo:
- **Cambios menores** (docs, copy): 0 revisores humanos si CI + revisión automática + seguridad están en verde.
- **Cambios ordinarios de producto:** 1 revisor (puede ser quien lanzó el prompt).
- **Cambios de alto riesgo** (listados en `CODEOWNERS`): 2 revisores.

---

## 4. Orchestrating: una sesión que coordina otras

Con **Claude Code Projects** (beta), hablas con una única sesión coordinadora que divide objetivos grandes en *threads* paralelos en la nube, supervisa sus PRs y te devuelve solo los resultados.

### Qué hereda cada tipo de sesión

| Capacidad | Local | Cloud (1 repo) | Project thread en cloud |
| --- | --- | --- | --- |
| `CLAUDE.md` en raíz | Sí | Sí | Sí |
| Auto mode | Por defecto | Habitual (revisar selector) | Por defecto |
| Reglas `deny` y hooks del repo | Sí | Sí | **No** |
| Skills del repo | Sí | Sí | Habitual |
| CI en la PR | Sí | Sí | Sí |

- Como los *cloud threads* **no cargan `.claude/settings.json`**, las *project instructions* deben indicar explícitamente qué significa «hecho» (`scripts/check.sh` + `verify`) y qué archivos no se deben tocar, apoyándose en CI y `CODEOWNERS` como barrera real.
- Para sesiones disparadas por calendario o eventos: `/schedule` (research preview) y **Claude Tag** en Slack (Team/Enterprise).

---

## Comandos de referencia rápida

- `/doctor prompt-audit` — audita `CLAUDE.md` y skills frente al modelo actual.
- `/context` — muestra cuánto espacio ocupan los archivos de contexto.
- `/permissions` — revisa reglas `allow`/`deny` y comandos bloqueados recientemente.
- `/auto-mode-setup`, `claude auto-mode defaults`, `claude auto-mode critique` — configurar y auditar Auto mode.
- `/sandbox` — activa y comprueba el sandbox local.
- `/remote-env` y `claude --cloud "..."` — elegir entorno y lanzar sesión en la nube.
- `/verify`, `/goal`, `/hooks` — verificación de app, objetivo por turno y revisión de hooks.
- `/code-review`, `/security-review`, `/install-github-app` — revisión automática y seguridad en PRs.
- `/autofix-pr`, `/ship`, `/steward` — gestión automática de feedback y checks tras abrir PR.
- `/schedule` — configurar tareas programadas o disparadas por eventos.

---

## Prompt todo-en-uno para configurar un repositorio

Prompt oficial del artículo para pegar en Claude Code desde la raíz de un repositorio (evalúa los 10 puntos, pregunta dudas y aplica los cambios en una rama nueva):

````markdown
# Set up this repo for long-running sessions

I want to hand you a big task in a cloud session, leave it running, and trust the PR that comes back. We're done when the gaps I agree to fix are committed on a new branch, you've shown me the checks working, and I have a list of what's left for me to do.

## What a good setup looks like

Translate this to my stack. Claude Code changes fast, so check each setting against my version and the Claude Code docs. If they disagree with this list, go with the docs and tell me.

1. **Instructions.** CLAUDE.md only has what you can't see from the code, plus the command to run the tests. No folder tours, no all caps, and every rule says why. A rule that can't be broken becomes a deny rule, a hook or a CI check.
2. **Auto mode.** Old allow rules skip the classifier, so the ones I don't need should go. The repos and hosts I trust go in `autoMode.environment` in ~/.claude/settings.json, with "$defaults" kept in. It isn't read from the repo, and it doesn't come along to the cloud.
3. **Deny rules** in .claude/settings.json for what can't be undone: a Read rule for every ignored file with a secret, and Bash rules for commands that throw away uncommitted work, merge, publish, deploy or delete data. Keys in my home folder get a Read rule in my own settings. Bash rules only match the text of a command.
4. **Sandbox** in my own settings: `sandbox.enabled` and `failIfUnavailable` true, `allowUnsandboxedCommands` and `autoAllowBashIfSandboxed` false, and a deny entry in `sandbox.credentials.envVars` for every token in my shell. Tests need their own env file with fake values first. The test runner never goes in `excludedCommands`. Skip this on native Windows.
5. **Cloud environment.** Limited network access with only the domains we need, a setup script under five minutes, test values as environment variables, and real keys only as network secrets with the smallest scope.
6. **Checks.** Acceptance tests for the first task that I review before any code changes, a skill at .claude/skills/verify/SKILL.md for really running the project, and a scripts/check.sh that works on Ubuntu from a fresh clone, starts its own services, stays fast, and exits with an error if anything fails.
7. **Stop hook.** A command hook on Stop in .claude/settings.json, with `"command": "bash"` and `"args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"]`, and the script at the end of this prompt copied as is. Edit deny rules protect the hook folder, the settings files, check.sh and the acceptance tests.
8. **CI.** It runs check.sh on every PR, plus whatever is too slow for the hook. CODEOWNERS lists every file that decides what passes, and the risky paths. The default branch requires a PR, the CI job by name, a code owner review (unless I work alone), resolved conversations and an up-to-date branch, also for admins. Deploy keys live in a GitHub environment that only the default branch can use.
9. **Review.** A Claude reviewer on PRs, and a short REVIEW.md that says what failure means here, asks for a file and line as evidence, skips what CI already checks, and caps nits at five. On Team or Enterprise the reviewer can be Claude Ship, with Approvals in observe mode first, its policy file in CODEOWNERS, and a rule that names Code Review.
10. **Projects.** Cloud threads don't load the repo's deny rules or hooks, so project instructions say what done means and what's off limits, and CI has to catch the rest.

## How to work

**Look first.** Check my Claude Code version, CLAUDE.md files, rules, skills, hooks, .claude/settings.json, how tests and CI run, CODEOWNERS, and the rules on my default branch (use gh, read-only). Some files can have secrets in them, and I don't want those in this transcript. So leave ~/.claude.json and my .env files closed, and for ~/.claude/settings.json and ~/.claude/settings.local.json use jq to list the keys and count the rules. Give me one short table with what I have, what's missing and what doesn't apply for each of the ten points, and tell me which three gaps are the riskiest and why.

**Ask what you can't find,** one question at a time and with your best guess: which plan I'm on, what can't be undone here, which paths are risky, who reviews, if a merge or a comment can start a deploy, and which task I want to hand over first and what done means for it. Then propose what to fix and what to skip. A small setup I understand is better than a complete one.

**Fix it on a new branch,** the riskiest first, after checking that I have no uncommitted changes. For each change, tell me in two sentences what it protects me from, show me the diff, and commit it once I say yes. Add the deny rules last, in one edit, because they apply right away and block your own edits. Leave pushing, GitHub settings and my own settings files to me, and give me the snippet or the steps instead. If something gets blocked, tell me what to do instead of working around it.

**Show me that it works** in a fresh clone in a temp folder, so none of my ignored files are in there. Run on-stop.sh yourself with CLAUDE_CODE_REMOTE=true and CLAUDE_PROJECT_DIR set to that clone: once as is, and once with a test you broke on purpose. Show me the output and the exit codes, which should be 0 and then 2, and remove /tmp/check.tries after. Only use fake secrets, and nothing that really publishes, pushes or deploys. If I'm not on Ubuntu, give me a prompt to test this in a cloud session instead.

**End with what I need next:** the commands I should run myself (like /doctor prompt-audit, /permissions, /auto-mode-setup and /install-github-app), what to set in GitHub and on claude.ai, the values for my cloud environment, a prompt.txt for my first task, and project instructions if I have Projects. And tell me what you couldn't check.
````

---

## Ver también

- [[MOC Inteligencia Artificial]]
- [[Cómo construir una landing premium con Claude Code]]
- [[Agent Harnesses - Guía visual]]
- [[Todo de IA - Comunidad]]
- [[Company brain - El cerebro de tu empresa]]
