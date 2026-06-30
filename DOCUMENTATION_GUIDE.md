# 📚 Guía de Documentación — Homelab de IA

> Cómo está organizada, qué debe documentarse y qué plantilla usar cada vez que se añade un servicio, modelo, MCP o cambio de infraestructura a este homelab.

---

## 📑 Tabla de Contenidos

- [🎯 Objetivo](#-objetivo)
- [🗂️ Estructura del Repositorio](#️-estructura-del-repositorio)
- [🔄 Procedimientos de Actualización](#-procedimientos-de-actualización)
- [🔌 Integración de MCPs](#-integración-de-mcps)
- [🧠 Despliegue de Nuevos Modelos](#-despliegue-de-nuevos-modelos)
- [🤖 Automatización con Ansible](#-automatización-con-ansible)
- [🏗️ Migración hacia un Clúster](#️-migración-hacia-un-clúster)
- [📜 Filosofía de la Documentación](#-filosofía-de-la-documentación)
- [🧩 Convenciones de Nomenclatura](#-convenciones-de-nomenclatura)

---

## 🎯 Objetivo

Que cualquier administrador pueda reconstruir el homelab completo —servidor, servicios, modelos, MCPs y agentes— siguiendo únicamente este repositorio. Ninguna configuración debe existir solo "en la cabeza" de quien la hizo.

> 💡 **Si este homelab se gestiona con Claude Code u OpenCode**, el `DevOps Agent` definido en `CLAUDE_CODE_SETUP.md` / `OPENCODE_SETUP.md` ya cubre Ansible, Docker, Helm y Terraform, y el `Documentation Agent` es candidato natural para mantener actualizados los documentos que esta guía describe — son las mismas piezas del framework de gobernanza aplicadas aquí, no algo nuevo que construir desde cero. `docs/agentes/claude.md` y `docs/agentes/opencode.md` son el lugar natural para enlazar esas configuraciones específicas de este homelab.

---

## 🗂️ Estructura del Repositorio

```text
infraestructura-ia/
│
├── README.md                           # Introducción y visión general
├── LICENSE
├── CHANGELOG.md
├── ROADMAP.md
│
├── docs/
│   │
│   ├── 00-introduccion.md
│   ├── 01-arquitectura-general.md
│   ├── 02-hardware.md
│   ├── 03-instalacion-ubuntu.md
│   ├── 04-configuracion-base.md
│   ├── 05-drivers-nvidia.md
│   ├── 06-docker.md
│   ├── 07-redes.md
│   ├── 08-seguridad.md
│   ├── 09-almacenamiento.md
│   ├── 10-backups.md
│   ├── 11-monitorizacion.md
│   ├── 12-ci-cd.md
│   │
│   ├── servicios/
│   │   ├── ollama.md
│   │   ├── litellm.md
│   │   ├── vllm.md
│   │   ├── openwebui.md
│   │   ├── qdrant.md
│   │   ├── postgres.md
│   │   ├── redis.md
│   │   ├── searxng.md
│   │   ├── prometheus.md
│   │   ├── grafana.md
│   │   ├── caddy.md
│   │   └── portainer.md
│   │
│   ├── modelos/
│   │   ├── catalogo.md
│   │   ├── qwen.md
│   │   ├── llama.md
│   │   ├── gemma.md
│   │   ├── deepseek.md
│   │   ├── mistral.md
│   │   └── embeddings.md
│   │
│   ├── mcp/
│   │   ├── introduccion.md
│   │   ├── instalacion.md
│   │   ├── configuracion.md
│   │   ├── desarrollo-mcp.md
│   │   ├── catalogo-mcp.md
│   │   ├── seguridad-mcp.md
│   │   └── troubleshooting.md
│   │
│   ├── agentes/
│   │   ├── arquitectura.md
│   │   ├── opencode.md
│   │   ├── openclaw.md
│   │   ├── claude.md
│   │   ├── workflows.md
│   │   └── memoria-rag.md
│   │
│   ├── rag/
│   │   ├── arquitectura.md
│   │   ├── embeddings.md
│   │   ├── ingestion.md
│   │   ├── qdrant.md
│   │   ├── obsidian.md
│   │   └── mejores-practicas.md
│   │
│   ├── actualizaciones/
│   │   ├── estrategia.md
│   │   ├── ubuntu.md
│   │   ├── docker.md
│   │   ├── nvidia.md
│   │   ├── ollama.md
│   │   ├── litellm.md
│   │   ├── vllm.md
│   │   ├── openwebui.md
│   │   ├── modelos.md
│   │   ├── mcps.md
│   │   └── rollback.md
│   │
│   ├── automatizacion/
│   │   ├── ansible.md
│   │   ├── inventario.md
│   │   ├── playbooks.md
│   │   ├── roles.md
│   │   ├── variables.md
│   │   ├── github-actions.md
│   │   └── despliegue.md
│   │
│   ├── kubernetes/
│   │   ├── roadmap.md
│   │   ├── migracion.md
│   │   ├── k3s.md
│   │   ├── helm.md
│   │   ├── gpu-operator.md
│   │   └── escalabilidad.md
│   │
│   ├── troubleshooting/
│   │   ├── gpu.md
│   │   ├── docker.md
│   │   ├── red.md
│   │   ├── modelos.md
│   │   ├── rendimiento.md
│   │   └── logs.md
│   │
│   └── runbooks/
│       ├── nuevo-servidor.md
│       ├── reemplazar-gpu.md
│       ├── restaurar-backup.md
│       ├── desplegar-modelo.md
│       ├── agregar-mcp.md
│       ├── agregar-agente.md
│       ├── agregar-servidor.md
│       └── migracion-cluster.md
│
├── ansible/
│   ├── inventories/
│   ├── group_vars/
│   ├── host_vars/
│   ├── roles/
│   ├── playbooks/
│   └── collections/
│
├── docker/
│   ├── ollama/
│   ├── litellm/
│   ├── openwebui/
│   ├── postgres/
│   ├── redis/
│   ├── qdrant/
│   ├── grafana/
│   └── prometheus/
│
├── scripts/
│   ├── bootstrap.sh
│   ├── update.sh
│   ├── backup.sh
│   ├── restore.sh
│   ├── deploy-model.sh
│   ├── healthcheck.sh
│   └── benchmark.sh
│
├── configs/
├── backups/
├── benchmarks/
├── assets/
│
└── .github/
    └── workflows/
```

> ✏️ **Ajuste sobre la versión anterior:** se agregaron `actualizaciones/openwebui.md` y `actualizaciones/mcps.md` — la sección de "Procedimientos de Actualización" ya mencionaba "Actualizar Open WebUI" y "Actualizar MCPs" como ejemplos, pero no tenían archivo correspondiente en el árbol. Si prefieres no crear archivos nuevos, documenta esos dos casos dentro de `docker.md` y `mcp/troubleshooting.md` respectivamente, pero decide uno de los dos caminos explícitamente para que no queden huérfanos.

### Qué va en cada carpeta de primer nivel

| Carpeta | Contenido |
|---|---|
| `docs/` | Toda la documentación técnica, organizada por dominio |
| `ansible/` | Automatización de infraestructura: inventories, roles, playbooks |
| `docker/` | Definiciones de servicios: `docker-compose.yml`, Dockerfiles |
| `scripts/` | Scripts operativos: bootstrap, backup, restore, deploy, healthcheck, benchmark |
| `configs/` | Configuraciones versionadas de cada servicio (sin secretos — ver `08-seguridad.md`) |
| `backups/` | Snapshots y respaldos locales; no versionar contenido pesado en Git, usar `.gitignore` + almacenamiento externo |
| `benchmarks/` | Resultados de rendimiento de modelos y hardware, para comparar antes/después de cada cambio |
| `assets/` | Diagramas, capturas y recursos visuales referenciados desde `docs/` |
| `.github/workflows/` | CI/CD de este propio repositorio (lint de Markdown, validación de sintaxis de playbooks, link-checking) |

---

## 🔄 Procedimientos de Actualización

Cada archivo en `docs/actualizaciones/` documenta un proceso de actualización para minimizar riesgos y permitir rollback. Usa siempre esta plantilla:

```markdown
# Actualizar [Componente]

## Objetivo
## Requisitos previos
## Backup obligatorio
## Pasos de actualización
## Validaciones posteriores
## Procedimiento de rollback
## Tiempo estimado de indisponibilidad
```

| Campo | Por qué es obligatorio |
|---|---|
| Objetivo | Evita actualizar "porque sí" sin un motivo claro (seguridad, feature, fin de soporte) |
| Requisitos previos | Versión mínima, espacio en disco, ventana de mantenimiento |
| Backup obligatorio | Sin esto, no hay rollback real — es la condición que habilita el resto |
| Pasos de actualización | Reproducibles, idealmente como comando o referencia a un playbook de Ansible |
| Validaciones posteriores | Healthcheck explícito: ¿cómo sabes que funcionó? |
| Procedimiento de rollback | Probado, no solo descrito — si nunca se ejecutó, no se puede confiar en él |
| Tiempo estimado de indisponibilidad | Permite decidir la ventana de mantenimiento con datos, no a ciegas |

**Cobertura actual** (`docs/actualizaciones/`): Ubuntu Server, Docker Engine (incluye Docker Compose), NVIDIA Driver (incluye CUDA), Ollama, LiteLLM, vLLM, Open WebUI, modelos, MCPs, y la estrategia general de rollback.

---

## 🔌 Integración de MCPs

Toda incorporación de un nuevo MCP (Model Context Protocol) sigue la misma plantilla en `docs/mcp/catalogo-mcp.md` + un archivo dedicado:

```markdown
# MCP: [Nombre]

## Propósito
## Requisitos
## Variables de entorno
## Configuración
## Permisos
## Autenticación
## Docker Compose
## Ejemplos de uso
## Casos de uso
## Riesgos de seguridad
## Procedimiento de actualización
## Procedimiento de eliminación
```

El **catálogo** (`catalogo-mcp.md`) es la vista de una sola página de todos los MCP instalados:

| Nombre | Propósito | Estado | Versión | Riesgo | Última actualización |
|---|---|---|---|---|---|
| `github` | Acceso a repos/PRs | 🟢 Activo | — | Medio | — |
| `filesystem` | Lectura/escritura local | 🟢 Activo | — | Alto | — |
| `...` | | | | | |

> 🔗 **Conexión con el framework de gobernanza:** si los agentes de este homelab (Claude Code, OpenCode) consumen estos mismos MCP, los bloques `mcp` de `opencode.json` y `.mcp.json` (ver `OPENCODE_SETUP.md` / `CLAUDE_CODE_SETUP.md`) deberían apuntar exactamente a lo documentado aquí — evita mantener la configuración real en un repo y la documentación en otro lugar desincronizado.

---

## 🧠 Despliegue de Nuevos Modelos

Plantilla para cada entrada en `docs/modelos/`:

```markdown
# Modelo: [Nombre]

## Proveedor
## Licencia
## Tamaño
## Cuantización
## Contexto máximo
## VRAM requerida
## RAM recomendada
## Casos de uso
## Rendimiento
## Benchmark interno
## Configuración de LiteLLM
## Configuración de Ollama o vLLM
## Prompt recomendado
## Parámetros óptimos
## Fecha de incorporación
## Responsable
```

`catalogo.md` mantiene la tabla resumen (Modelo | Proveedor | VRAM | Contexto | Estado) para comparar de un vistazo sin abrir cada ficha individual.

---

## 🤖 Automatización con Ansible

Toda la infraestructura debe poder reconstruirse desde un servidor Ubuntu limpio usando únicamente Ansible:

```mermaid
flowchart LR
    A["Ubuntu limpio"] --> B["ansible-playbook bootstrap.yml"]
    B --> C["Servidor completamente operativo"]

    style A fill:#f8d7da,stroke:#dc3545
    style C fill:#d4edda,stroke:#28a745
```

### Qué debe estar automatizado

| Categoría | Incluye |
|---|---|
| Sistema base | Usuarios, SSH, firewall |
| Runtime de contenedores | Docker, Docker Compose |
| GPU | NVIDIA Drivers, CUDA, NVIDIA Container Toolkit |
| Redes y almacenamiento | Redes Docker, volúmenes, certificados |
| Configuración | Variables de entorno |
| Servicios | Despliegue, actualizaciones |
| Continuidad | Backups, restauraciones, monitorización |

Si un paso de instalación no está en `ansible/`, no cuenta como "automatizado" para efectos de este repositorio — un script manual en la cabeza de alguien no es reproducible.

---

## 🏗️ Migración hacia un Clúster

```mermaid
flowchart TD
    F1["Fase 1\nServidor único"] --> F2["Fase 2\nMúltiples GPUs"]
    F2 --> F3["Fase 3\nDos servidores"]
    F3 --> F4["Fase 4\nBalanceo vía LiteLLM"]
    F4 --> F5["Fase 5\nMigración a K3s"]
    F5 --> F6["Fase 6\nMigración a Kubernetes"]
    F6 --> F7["Fase 7\nEscalado horizontal"]
    F7 --> F8["Fase 8\nAlta disponibilidad"]

    style F1 fill:#f8d7da,stroke:#dc3545
    style F4 fill:#fff3cd,stroke:#d39e00
    style F8 fill:#d4edda,stroke:#28a745
```

Cada fase, antes de iniciarse, debe documentar en `docs/kubernetes/`:

- [ ] Arquitectura objetivo
- [ ] Requisitos (hardware, red, licencias)
- [ ] Cambios necesarios respecto a la fase anterior
- [ ] Riesgos
- [ ] Estrategia de migración
- [ ] Rollback a la fase anterior
- [ ] Validaciones posteriores

> No avances de fase solo porque "ya tienes el hardware" — la documentación de la fase siguiente debe estar completa **antes** de ejecutar la migración, no escrita a posteriori como registro de lo que se hizo.

---

## 📜 Filosofía de la Documentación

Toda modificación a la infraestructura queda documentada. Ningún cambio aplicado manualmente "para probar" se considera terminado hasta que esto se cumple.

Cada nuevo servicio, antes de marcarse como completo, debe tener:

- [ ] Guía de instalación
- [ ] Configuración
- [ ] Integración con el resto del stack
- [ ] Seguridad (qué expone, qué credenciales requiere, cómo se protegen)
- [ ] Monitorización (qué métricas/alertas existen)
- [ ] Backup
- [ ] Procedimiento de actualización
- [ ] Procedimiento de rollback
- [ ] Troubleshooting (errores comunes ya vistos, no hipotéticos)

> El objetivo no es tener documentación bonita. El objetivo es que cualquier administrador pueda reconstruir el laboratorio completo siguiendo **únicamente este repositorio** — sin preguntarle a quien lo configuró originalmente.

---

## 🧩 Convenciones de Nomenclatura

| Elemento | Convención | Ejemplo |
|---|---|---|
| Documentos raíz de `docs/` | Prefijo numérico de 2 dígitos + kebab-case | `05-drivers-nvidia.md` |
| Documentos dentro de subcarpetas temáticas | kebab-case sin prefijo numérico (el orden lo da la carpeta, no el archivo) | `servicios/openwebui.md` |
| Carpetas | kebab-case, en español, plural cuando agrupan varias entradas similares | `modelos/`, `runbooks/` |
| Runbooks | Verbo en infinitivo + objeto | `reemplazar-gpu.md`, `agregar-mcp.md` |
| ADRs (si se adoptan) | `NNNN-titulo-corto.md`, numeración secuencial sin reusar números eliminados | `0007-migrar-a-k3s.md` |

Mantener esto consistente es lo que permite que `runbooks/agregar-mcp.md` o `runbooks/agregar-agente.md` puedan automatizarse después (por ejemplo, con el `documentation-agent` del framework de gobernanza) sin tener que adivinar dónde va cada cosa nueva.
