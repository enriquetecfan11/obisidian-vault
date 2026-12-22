---
title: "Configuración de HomeLab entero"
type: nota
tags:
  - homelab
  - infraestructura
  - proxmox
  - red
  - tailscale
  - ia-local
  - hermes
  - docker
status: active
project: personal
date_created: 2026-12-22
date_modified: 2026-12-22
---
# Configuración de HomeLab entero

**Propietario:** Enrique Rodríguez (Quique)  
**Actualizado:** 22 de diciembre de 2026  
**Estado:** migración de red completada y configuración vigente.

> Migración de red completada el 22 de diciembre de 2026 con IPs estáticas definitivas en `192.168.1.0/24` (ZimaBoard `.98`, PVE `.99`, LXC `.210–.214`). Se han resuelto los problemas de DNS y autenticación de Hermes, y se han actualizado Sirius, ZenNotes MCP y Personal Dashboard. No se incluyen claves, contraseñas ni tokens.

## 1. Objetivo y arquitectura

Homelab personal orientado a inteligencia artificial local, agentes persistentes, automatización, desarrollo de software, almacenamiento y servicios privados. La infraestructura principal se reparte entre Proxmox y ZimaBoard 2; el CHUWI queda disponible para futuros usos.

```mermaid
flowchart TD
    U[Quique: LAN y Tailscale] --> PVE[Proxmox VE]
    U --> ZIMA[ZimaBoard 2 / OpenMediaVault]
    PVE --> MC[Minecraft]
    PVE --> LL[llama.cpp / RTX 3050]
    PVE --> OW[OpenWebUI]
    PVE --> OL[Ollama / apagado habitualmente]
    PVE --> H[Hermes Agent]
    H --> S[Sirius / IA local]
    H --> O[Orion / modelos cloud]
    S --> LL
    OW --> LL
    S -->|MCP| ZN[ZenNotes / Obsidian]
    ZIMA --> ZN
    ZIMA --> APP[Dashboard / AgentDesk / Gitea / Vaultwarden / n8n]
    ZIMA --> SSD[NVMe / datos activos]
    ZIMA --> HDD[HDD / archivos y backups]
    U --> PI[Raspberry Pi 5 / visualización]
```

## 2. Equipos físicos

| Equipo | Hardware | SO / plataforma | Uso | Disponibilidad | IP estática |
|---|---|---|---|---|---|
| Servidor principal | Intel Core i5-13400F, 32 GB RAM, NVIDIA RTX 3050 OEM 8 GB | Proxmox VE | IA local, Hermes, Minecraft | 24/7 | 192.168.1.99 |
| ZimaBoard 2 | Intel N100, 16 GB RAM, eMMC 64 GB nominal, NVMe 1 TB, HDD 1 TB | OpenMediaVault 8 | NAS y aplicaciones Docker | 24/7 | 192.168.1.98 |
| CHUWI HeroBox | Intel Celeron, 8 GB RAM | Ubuntu Server | Nodo auxiliar; Hermes se ha trasladado a PVE | Previsto 24/7, uso por definir | 192.168.1.97 (propuesta) |
| Raspberry Pi 5 | 4 GB RAM, caja Pironman Pro Max | Raspberry Pi OS | Visualización de agentes y paneles | Uso presencial | Por asignar |
| Raspberry Pi 4 | RAM no especificada | Raspberry Pi OS | Periféricos y experimentación | Uso presencial | Por asignar |

La RTX 3060 pertenece al equipo de juegos, no al servidor PVE.

## 3. Red local y direccionamiento

| Parámetro | Valor |
|---|---|
| Subred | 192.168.1.0/24 |
| Máscara | 255.255.255.0 |
| Puerta de enlace | 192.168.1.1 |
| DNS propuesto | 192.168.1.1 |
| Bridge de Proxmox | vmbr0 |

### Bloques de direcciones propuestos

| Rango | Uso |
|---|---|
| 192.168.1.90–99 | Servidores físicos |
| 192.168.1.210–214 | Contenedores LXC de Proxmox (migración completada; originalmente previstos en `.110–.114`) |
| 192.168.1.150–179 | Máquinas virtuales |
| 192.168.1.180–199 | Laboratorio |
| 192.168.1.200–254 | DHCP dinámico (excluyendo `.210–.214`, asignadas estáticamente a los LXC de Proxmox) |

Configurar el router para que las IP estáticas queden fuera del pool DHCP o con reserva exclusiva por MAC. No asignar una IP hasta comprobar que está libre.

### Inventario de LXC de Proxmox

| CTID | Hostname | IP estática | Última IP DHCP anterior | MAC | Estado |
|---|---|---|---|---|---|
| 100 | minecraft | 192.168.1.210 | 192.168.1.207 | BC:24:11:EA:17:25 | Activo |
| 101 | debian-llama | 192.168.1.211 | 192.168.1.203 | BC:24:11:AE:DA:32 | Activo |
| 102 | openwebui | 192.168.1.212 | 192.168.1.204 | BC:24:11:69:C4:5E | Activo |
| 103 | ollama | 192.168.1.213 | No observada | BC:24:11:C5:0A:BA | Apagado |
| 104 | hermesagent | 192.168.1.214 | 192.168.1.206 | BC:24:11:7B:3F:DA | Activo |

Todos los LXC utilizan eth0 y vmbr0. CT 101 tenía IPv6 automático; debe conservarse. La IP del propio PVE (192.168.1.99) no cambia.

La migración de red se ha completado con las IPs definitivas en `192.168.1.0/24` (ZimaBoard `.98`, PVE `.99`, LXC `.210–.214`) y los problemas de resolución DNS surgidos durante el cambio quedaron resueltos. Scripts empleados: `/root/configurar-ip-lxc.sh` en PVE y `/root/configurar-ip-omv.sh` en OMV.

## 4. Proxmox VE

### Servicios

| CTID | Servicio | Acceso | Función |
|---|---|---|---|
| Host | Proxmox VE | https://192.168.1.99:8006 | Gestión del hipervisor (puerto estándar) |
| 100 | Minecraft / Paper + Crafty + Playit | 192.168.1.210:25565 | Servidor de juego |
| 101 | llama.cpp | http://192.168.1.211:8080/v1 | API de inferencia compatible con OpenAI |
| 102 | OpenWebUI | 192.168.1.212 (puerto por confirmar) | Interfaz para modelos locales |
| 103 | Ollama | 192.168.1.213 (habitualmente apagado) | Motor alternativo |
| 104 | Hermes Agent | 192.168.1.214 / https://hermes.bombay-pomano.ts.net | Agentes Orion y Sirius |

Minecraft fue migrado a PVE con Paper, Crafty Controller y Playit. Directorio del servidor: /opt/minecraft-server. Verificar que cualquier configuración Playit que dependa de la IP anterior se actualice.

### llama.cpp y GPU

- GPU: NVIDIA GeForce RTX 3050 OEM, 8 GB VRAM.
- Modelo activo: Huihui-Qwen3-8B-abliterated-v2.Q4_K_M.gguf.
- Ruta del modelo: /root/models/Huihui-Qwen3-8B-abliterated-v2.Q4_K_M.gguf.
- Alias API: qwen-abliterated.
- Otro modelo disponible: Qwen3.5-9B-Q5_K_S.gguf.
- Contexto observado por /props: 65.536 tokens.
- Slots simultáneos: 1.
- Puerto: 8080.
- Autenticación: Bearer, clave existente en /root/llama-api-key.txt (no copiar su contenido).
- Servicio systemd: /etc/systemd/system/llama.service.
- Selector de modelos: /root/cambiar-modelo.sh.
- Flash Attention y offload GPU activados; parámetros KV/YaRN definitivos deben cotejarse con la unidad systemd.
- En la configuración inicial de 16K con KV q8_0/q8_0, se observaron unos 5.914 MiB de VRAM para el proceso. No extrapolar ese consumo a la configuración 65K sin medirlo.
- Function Calling reparado sustituyendo la plantilla ChatML simplificada del GGUF por la plantilla oficial de Qwen3-8B: /root/templates/qwen3-8b.jinja. Funcionamiento en Hermes confirmado por Quique.
- Script de reparación: /root/fix-qwen-tools.sh.

La plantilla Jinja debe ser específica del modelo. Si se cambia de GGUF, comprobar capacidades de herramientas y no reutilizar automáticamente la plantilla de Qwen3-8B con otra familia.

## 5. ZimaBoard 2 / OpenMediaVault

### Almacenamiento

| Dispositivo | Modelo / tipo | Capacidad | FS | Función |
|---|---|---|---|---|
| /dev/mmcblk0 | eMMC | 58,3 GiB detectados | Sistema ext4 + EFI + swap | OMV y sistema operativo |
| /dev/nvme0n1p1 | Micron 2450 MTFDKBA1T0TFK | 953,9 GiB brutos | ext4 | Docker, datos activos, workspace y vault |
| /dev/sda1 | WD WD10EZEX-60ZF5A0 | 931,5 GiB brutos | ext4 | Backups, archivos y multimedia |

Montajes administrados por OMV:

- NVMe: /srv/dev-disk-by-uuid-29645723-d6d5-41f9-a950-9d2991f4538c
- HDD (COLD_STORAGE): /srv/dev-disk-by-uuid-6adbdbb2-2054-44bb-9dea-a80a01c6c23e
- Rutas cortas de trabajo: /srv/nvme (observada en consola) y /srv/hdd (prevista; verificar con readlink/findmnt).
- Mantener los montajes UUID administrados por OMV; no renombrarlos directamente.

Carpetas compartidas creadas:

| NVMe (acceso rápido) | HDD (archivo) |
|---|---|
| appdata/ | archives/ |
| docker/ | backups/ |
| vault/ | multimedia/ |
| workspace/ | |

Docker usa el NVMe como data-root:
```
/srv/dev-disk-by-uuid-29645723-d6d5-41f9-a950-9d2991f4538c/docker/engine
```
Driver: overlay2. Directorio de stacks previsto: docker/stacks/. Confirmar las rutas reales de cada proyecto a través de sus etiquetas Compose.

### Aplicaciones Docker

Direcciones LAN vigentes tras completar la migración de red (IP estática del NAS confirmada en `192.168.1.98`; Personal Dashboard actualizado a los nuevos destinos LAN).

| Aplicación | Puerto / acceso |
|---|---|
| OpenMediaVault | http://192.168.1.98 |
| Personal Dashboard | http://192.168.1.98:8081 |
| AgentDesk | http://192.168.1.98:3000 |
| Gitea | http://192.168.1.98:3001 |
| Gitea SSH | TCP 2222 |
| ZenNotes | http://192.168.1.98:7878 |
| Vaultwarden | https://openmediavault.bombay-pomano.ts.net:8443 |
| n8n | https://openmediavault.bombay-pomano.ts.net:9443 |

Último inventario Docker registrado:

| Contenedor | Imagen observada | Función |
|---|---|---|
| personal-dashboard | personal-dashboard-dashboard | SPA personal y panel Homelab |
| docker-api | node:22-alpine | API interna de monitorización |
| agentdesk-app-1 | agentdesk:latest | Gestión de agentes y tareas |
| agentdesk-db-1 | postgres:16-alpine | Base de datos AgentDesk |
| caddy-agentdesk | caddy:2-alpine | Reverse proxy interno, publicado solo en 127.0.0.1:8080 |
| gitea | gitea/gitea:1.27.3 | Repositorios Git |
| zennotes | adibhanna/zennotes:2.100.0 | Obsidian y MCP de notas |
| vaultwarden | vaultwarden/server:1.37.5 | Gestor de contraseñas |
| n8n | n8nio/n8n:3.6.8 | Automatizaciones |
| vw-test | vaultwarden/server:1.37.5 | Contenedor de prueba; comprobar si sigue activo y si se puede retirar |

Los puertos internos de PostgreSQL y docker-api no estaban publicados. Vaultwarden (8082) y n8n (5678) sí aparecían publicados en 0.0.0.0; revisar si pueden limitarse a loopback. Personal Dashboard, AgentDesk, ZenNotes y Gitea estaban accesibles por LAN. Hindsight no se incluyó en la migración final seleccionada.

AgentDesk conserva los volúmenes agentdesk_uploads (/app/uploads) y agentdesk_pgdata (/var/lib/postgresql/data).
Copia de migración: /root/copia-agent-servios.tar.gz y su fichero .sha256; checksum comprobado durante la restauración.

### Consumo observado anteriormente

- RAM total: 15 GiB, 2,4 GiB usados, 12 GiB disponibles; swap sin uso.
- NVMe: 4,1 GiB usados, 934 GiB disponibles.
- HDD: prácticamente vacío, unos 916 GiB disponibles.
- n8n era el contenedor con mayor consumo de RAM (~420 MiB).
- Imágenes Docker: ~2,58 GB. Estos datos son históricos y no métricas en tiempo real.

## 6. Hermes Agent

Instancia persistente instalada en CT 104 de Proxmox (`192.168.1.214`). Usuario del servicio: hermes. Problemas de autenticación resueltos tras la migración de red.

### Orion

- Agente generalista para asistencia personal, planificación y tareas complejas.
- Proveedores cloud: Nous como primera opción; otros proveedores según disponibilidad y necesidades.
- OpenAI como posible ampliación, no requisito actual.
- Webapp registrada con OAuth en https://hermes.bombay-pomano.ts.net.
- Backend web observado en http://127.0.0.1:9119.

### Sirius

- Agente especializado en conocimiento personal, tecnología e infraestructura.
- Inferencia totalmente local a través de llama.cpp; no se pretende usar fallback cloud.
- Perfil independiente: /home/hermes/.hermes/profiles/sirius/.
- Configuración: config.yaml; personalidad: SOUL.md.
- Skills reducidas para conservar contexto; se decidió desarrollar las propias más adelante. Obsidian y Codex eran las principales candidatas; comprobar lista final.
- Herramientas reducidas, A2A conservado.
- Contexto de modelo 65.536 tokens; un único slot de inferencia.
- Inferencia local actualizada al nuevo endpoint de llama.cpp (`http://192.168.1.211:8080/v1`).
- ZenNotes MCP configurado en modo lectura con selección reducida de herramientas; actualizado a `192.168.1.98` tras la migración de red.
- Memoria interna ligera; usar conocimiento externo bajo demanda y mantener separados USER.md y MEMORY.md.

SOUL.md acordado:
```markdown
# Sirius

You are Quique's private, persistent AI agent, running locally.

You specialize in personal knowledge, technology and homelab management. You are analytical, proactive and efficient.

Speak Spanish (Spain). Be concise, use tools when necessary, never invent results and ask before modifying systems.

Minimize context usage and retain only useful memories.
```

Integraciones futuras: AgentDesk MCP, comunicación A2A entre Orion y Sirius, skills propias y monitorización de tokens.

## 7. Acceso privado y HTTPS

Tailscale permite acceso remoto sin publicar los servicios deliberadamente en Internet. MagicDNS como solución de subdominios personalizados, AdGuard/Pi-hole y WG-Easy quedan aplazados.

| Endpoint HTTPS registrado | Destino anterior |
|---|---|
| https://openmediavault.bombay-pomano.ts.net:8443 | http://127.0.0.1:8082 (Vaultwarden) |
| https://openmediavault.bombay-pomano.ts.net:9443 | http://127.0.0.1:5678 (n8n) |
| https://hermes.bombay-pomano.ts.net | Webapp Hermes, puerto local 9119 |

Los dos primeros aparecían como tailnet only. Confirmar con tailscale serve status. Evitar Funnel para los servicios privados. Los nombres independientes dashboard.*, agentdesk.*, git.*, n8n.* y vaultwarden.* no están desplegados como subdominios propios; se aplaza la decisión de DNS y proxy central.

## 8. Seguridad y backups

Plan recomendado, no afirmar como ya implantado:

- Mantener OMV, PVE, Docker y los servicios actualizados de manera controlada.
- No exponer bases de datos, Docker API ni puertos de administración a Internet.
- Revisar accesos root por SSH, claves autorizadas, autenticación de Tailscale y permisos de las aplicaciones.
- Conservar la API key de llama.cpp y los tokens MCP en sus ficheros de configuración privados.
- Limitar por firewall el acceso a APIs de administración y al puerto 8080 de llama.cpp.
- Realizar copias consistentes de PostgreSQL, Vaultwarden, Gitea, n8n, Obsidian, proyectos y perfiles Hermes; guardar configuración, datos y manifiestos de despliegue.
- Usar el HDD como destino de backups del NVMe; mantener además una copia externa/independiente. El HDD interno no protege contra pérdida del equipo completo.
- No existe RAID confirmado entre NVMe y HDD; se utilizan para funciones distintas.
- Verificar restauraciones y programar comprobaciones SMART.
- Anteriormente se generó audit-zimaboard.sh para auditar el NAS; revisar resultados y remediaciones sin asumir que todos los hallazgos están cerrados.

## 9. Comandos de operación

### PVE (root)
```bash
pct list
qm list
ip -4 route
for id in 100 101 102 103 104; do
    echo "===== LXC $id ====="
    pct config "$id" | grep '^net0:'
    if pct status "$id" | grep -q running; then
        pct exec "$id" -- ip -4 -br addr show eth0
    fi
done
nvidia-smi
```

### CT 101: llama.cpp (root)
```bash
systemctl status llama --no-pager
systemctl cat llama
journalctl -u llama -n 50 --no-pager
curl -fsS -H "Authorization: Bearer $(cat /root/llama-api-key.txt)" \
  http://127.0.0.1:8080/props | python3 -m json.tool
```

### OMV (root)
```bash
ip -br addr
ip route
lsblk -f
df -hT
free -h
uptime
docker ps -a
docker stats --no-stream
docker system df
docker info --format '{{.DockerRootDir}}'
tailscale serve status
tailscale status
smartctl -a /dev/nvme0
smartctl -a /dev/sda
```

### CT 104: Hermes (usuario hermes)
```bash
hermes webapp --status
hermes -p sirius mcp list
hermes -p sirius mcp test zennotes
hermes -p sirius skills list
```

Para cambiar la URL de un MCP sin perder su selección de herramientas, usar el nombre exacto de servidor, mantener la ruta y los headers existentes, y verificar con mcp test. No pegar tokens en conversaciones.

## 10. Migración de red (completada) y checklist

**Estado:** Migración de red completada el 22 de diciembre de 2026.

**Incidencias resueltas durante la migración:**
- Resolución de problemas de DNS en la red local tras el cambio de IPs.
- Resolución de problemas de autenticación en Hermes (`192.168.1.214`).
- Actualización de Sirius al nuevo endpoint de llama.cpp (`http://192.168.1.211:8080/v1`).
- Actualización de ZenNotes MCP a la IP estática de ZimaBoard (`192.168.1.98`).
- Actualización de los accesos en Personal Dashboard a los nuevos destinos LAN.

- [x] Confirmar asignación estática definitiva en `192.168.1.0/24`: ZimaBoard `.98`, PVE `.99` y LXC `.210–.214`.
- [x] Verificar IP estática de cada LXC y OMV, conexión al gateway, resolución DNS y persistencia.
- [x] Resolver problemas de DNS y autenticación de Hermes.
- [x] Actualizar Sirius al nuevo endpoint de llama.cpp (`http://192.168.1.211:8080/v1`), manteniendo el alias y la clave existente.
- [x] Actualizar ZenNotes MCP a la IP `192.168.1.98` conservando la ruta MCP y autenticación registradas.
- [x] Actualizar accesos del Personal Dashboard para los nuevos destinos LAN.
- [ ] Verificar Minecraft, Crafty y Playit.
- [ ] Verificar Gitea (incluido SSH y ROOT_URL), AgentDesk, ZenNotes, n8n, Vaultwarden y Docker tras el cambio.
- [ ] Verificar Tailscale Serve y la Webapp de Hermes.
- [ ] Confirmar consultas reales de notas mediante Sirius, no respuestas simuladas.
- [ ] Revisar vw-test y cerrar puertos innecesarios.
- [ ] Implantar copias periódicas y probar restauración.
- [ ] Definir el futuro papel del CHUWI y las habilidades propias de los agentes.

## 11. Referencias de configuración

- Proxmox: https://pve.proxmox.com/pve-docs/
- OpenMediaVault 8: https://docs.openmediavault.org/en/stable/
- llama.cpp: https://github.com/ggml-org/llama.cpp
- Plantilla Qwen3-8B: https://huggingface.co/Qwen/Qwen3-8B/blob/main/tokenizer_config.json
- Hermes Agent: https://github.com/NousResearch/hermes-agent
- ZenNotes: https://github.com/adibhanna/zennotes
- Tailscale: https://tailscale.com/kb/

Este documento se debe mantener actualizado después de cada cambio de infraestructura.

## Ver también

- [[MOC DevOps]]
- [[05 - Topología de red]]
- [[03 - Red, acceso remoto y pendientes]]
- [[Proxmox]]
- [[MOC IA Local]]
- [[HermesAgent]]
