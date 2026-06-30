# ⚙️ Configuración de Claude Code para este Framework de Gobernanza IA

> Esta guía traduce la metodología descrita en el [`README.md`](./README.md) (agentes, jerarquía de responsabilidad, AI Review Gate, memoria organizacional) en una configuración concreta y reproducible de **Claude Code** para este repositorio.

---

## 📑 Tabla de Contenidos

- [1. Requisitos previos e instalación](#1-requisitos-previos-e-instalación)
- [2. Estructura de `.claude/` para este proyecto](#2-estructura-de-claude-para-este-proyecto)
- [3. CLAUDE.md del proyecto](#3-claudemd-del-proyecto)
- [4. Reglas con `.claude/rules/`](#4-reglas-con-clauderules)
- [5. Mapeo: Agentes de la metodología → Subagentes de Claude Code](#5-mapeo-agentes-de-la-metodología--subagentes-de-claude-code)
- [6. `settings.json`: permisos, hooks y políticas globales](#6-settingsjson-permisos-hooks-y-políticas-globales)
- [7. AI Review Gate en Claude Code](#7-ai-review-gate-en-claude-code)
- [8. Memoria organizacional: de la teoría a `/memory`](#8-memoria-organizacional-de-la-teoría-a-memory)
- [9. MCP: conectar herramientas externas](#9-mcp-conectar-herramientas-externas)
- [10. Integración CI/CD con GitHub Actions](#10-integración-cicd-con-github-actions)
- [11. Checklist de implementación](#11-checklist-de-implementación)
- [12. Comandos de verificación](#12-comandos-de-verificación)

---

## 1. Requisitos previos e instalación

Cada miembro del equipo instala Claude Code localmente (o usa la app de escritorio/VS Code/JetBrains si prefiere GUI).

```bash
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex

# Alternativa vía npm (requiere Node.js 18+)
npm install -g @anthropic-ai/claude-code
```

Verificar e iniciar sesión:

```bash
claude --version
claude doctor   # diagnóstico de instalación y configuración
claude          # inicia sesión la primera vez (requiere cuenta Pro/Max/Team/Enterprise o API key)
```

> Requiere una cuenta Claude Pro, Max, Team o Enterprise (o API key de Console / Bedrock / Vertex AI / Foundry). El plan gratuito de claude.ai no incluye acceso a Claude Code.

---

## 2. Estructura de `.claude/` para este proyecto

Claude Code lee instrucciones, permisos, hooks, agentes y memoria desde el directorio `.claude/` del repositorio (compartido vía Git) y desde `~/.claude/` en cada máquina (personal). Para este framework, la estructura recomendada es:

```text
tu-repo/
├── CLAUDE.md                      # Instrucciones del proyecto (Política Global, Golden Rules)
├── .mcp.json                      # Servidores MCP compartidos por el equipo (GitHub, Jira, etc.)
└── .claude/
    ├── settings.json              # Permisos, hooks, plugins habilitados
    ├── rules/
    │   ├── security.md            # Política de Seguridad (carga siempre)
    │   ├── testing.md             # Convenciones de testing (path-scoped)
    │   └── api-design.md          # Convenciones de API (path-scoped)
    ├── agents/
    │   ├── architect-agent.md     # Architect Agent
    │   ├── developer-agent.md     # Developer Agent
    │   ├── test-agent.md          # Test Agent
    │   ├── security-agent.md      # Security Agent
    │   ├── devops-agent.md        # DevOps Agent
    │   ├── documentation-agent.md # Documentation Agent
    │   └── code-reviewer-agent.md # Code Review Agent
    ├── hooks/
    │   ├── protect-files.sh       # Bloquea ediciones a archivos protegidos
    │   ├── ai-review-gate.sh      # Verificación previa al commit/push
    │   └── audit-log.sh           # Trazabilidad de cambios de configuración
    └── claude-security-guidance.md # Guía adicional para el plugin de seguridad
```

Todo lo anterior, salvo `settings.local.json` (que Claude Code crea automáticamente y añade a `.gitignore`), se versiona en Git para que todo el equipo —y cualquier agente que clone el repo— opere bajo las mismas reglas.

---

## 3. CLAUDE.md del proyecto

`CLAUDE.md` se carga en **cada sesión** y es el equivalente directo a la sección "Política Global para Todos los Agentes" y las "Golden Rules" del framework. Mantenlo bajo ~200 líneas (instrucciones más largas reducen la adherencia); todo lo extenso va a `.claude/rules/`.

```markdown
# Proyecto — Instrucciones para Claude Code

## Stack
- [tu stack: lenguaje, framework, gestor de paquetes]
- Build: `[comando]` · Test: `[comando]` · Lint: `[comando]`

## Golden Rules (no negociables)
1. La IA propone, los humanos deciden. Nunca apruebes tus propios Pull Requests.
2. Toda funcionalidad debe ser verificable mediante pruebas (cobertura objetivo >80%).
3. Toda decisión arquitectónica relevante se documenta como ADR en `docs/ADR/`.
4. Todo despliegue debe contemplar una estrategia de rollback.
5. Todo cambio debe ser observable: logging estructurado, manejo de errores, correlation IDs.

## Seguridad
- Nunca generes secretos reales, credenciales ni los expongas en código o logs.
- Nunca deshabilites mecanismos de seguridad (linters, hooks, escaneos) para "que pase" un build.
- Reporta hallazgos de seguridad por severidad: Crítico / Alto / Medio / Bajo.

## Flujo de trabajo
- Antes de codificar, consulta los ADRs existentes en `docs/ADR/` y la arquitectura vigente.
- Usa el subagente correspondiente para cada etapa (ver `.claude/agents/`) en vez de hacerlo todo en la conversación principal.
- Actualiza la documentación cuando el cambio lo justifique.

## Convenciones específicas
- @docs/git-instructions.md
```

> El comando `/init` genera un borrador de `CLAUDE.md` analizando el repositorio. Útil como punto de partida; luego se ajusta con las reglas anteriores.

---

## 4. Reglas con `.claude/rules/`

En vez de saturar `CLAUDE.md`, las políticas detalladas del framework se separan en reglas. Las **sin** frontmatter `paths:` cargan siempre (igual que `CLAUDE.md`); las que sí lo tienen cargan solo cuando Claude trabaja con archivos que coinciden con el patrón, ahorrando contexto.

**`.claude/rules/security.md`** (carga siempre — equivalente a la Política de Seguridad global):

```markdown
# Política de Seguridad

Analiza siempre frente a OWASP Top 10: Injection, Broken Authentication,
Broken Access Control, SSRF, XSS, CSRF, Secrets expuestos.

Antes de marcar una tarea como completa, verifica:
- [ ] No hay credenciales ni claves hardcodeadas
- [ ] Toda entrada de usuario está validada/sanitizada
- [ ] Los endpoints sensibles requieren autenticación y autorización explícitas
```

**`.claude/rules/testing.md`** (path-scoped, solo carga al tocar tests):

```markdown
---
paths:
  - "**/*.test.*"
  - "tests/**/*"
---

# Convenciones de Testing (Test Agent)

- Genera casos positivos, negativos, límite y de concurrencia.
- Objetivo de cobertura: >80%.
- Usa los factories en `tests/factories/`, no mocks ad-hoc.
```

---

## 5. Mapeo: Agentes de la metodología → Subagentes de Claude Code

Cada "agente" del framework se implementa como un **[subagente](https://code.claude.com/docs/en/sub-agents)**: un archivo Markdown con frontmatter YAML que define su propio prompt, herramientas permitidas, modelo y modo de permisos. Cada subagente corre en su **propio contexto**, lo que además mantiene la conversación principal limpia.

```mermaid
flowchart LR
    PO["Product Owner"] --> ARCH["@architect-agent\n(plan mode, sin Write/Edit)"]
    ARCH --> DEV["@developer-agent\n(Read, Write, Edit, Bash)"]
    DEV --> TEST["@test-agent\n(Read, Write, Edit, Bash)"]
    TEST --> SEC["@security-agent\n(solo lectura + memoria)"]
    SEC --> REV["@code-reviewer-agent\n(solo lectura)"]
    REV --> HUM["Human Review"]
    HUM --> CI["CI / CD"]

    style ARCH fill:#cfe2ff,stroke:#0d6efd
    style SEC fill:#f8d7da,stroke:#dc3545
    style HUM fill:#fff3cd,stroke:#d39e00
```

### Tabla de mapeo

| Agente del framework | Subagente Claude Code | `tools` | `model` | `permissionMode` | Nota de gobernanza |
|---|---|---|---|---|---|
| Architect Agent | `architect-agent` | `Read, Grep, Glob, Bash` | `opus` | `plan` | `plan` mode lo hace de solo-lectura **a nivel de sistema**: nunca podrá editar código, sin depender de que "obedezca" la instrucción |
| Developer Agent | `developer-agent` | `Read, Write, Edit, Bash, Grep, Glob` | `inherit` | `default` | Permisos estándar: cada edición/comando sensible se confirma |
| Test Agent | `test-agent` | `Read, Write, Edit, Bash, Grep, Glob` | `sonnet` | `default` | Precarga la skill/regla `testing` (ver `skills:` abajo) |
| Security Agent | `security-agent` | `Read, Grep, Glob, Bash` (sin Write/Edit) | `opus` | `default` | Memoria persistente (`memory: project`) para acumular hallazgos recurrentes |
| DevOps Agent | `devops-agent` | `Read, Write, Edit, Bash, Grep, Glob` | `sonnet` | `default` | Cambios de infraestructura siempre piden confirmación humana |
| Documentation Agent | `documentation-agent` | `Read, Write, Edit, Grep, Glob` | `haiku` | `default` | Modelo económico: tarea de bajo riesgo y alto volumen |
| Code Review Agent | `code-reviewer-agent` | `Read, Grep, Glob, Bash` (sin Write/Edit) | `opus` | `default` | Memoria persistente; nunca debe poder "arreglar" lo que revisa |

> `disallowedTools: Write, Edit` es la forma explícita de garantizar —no solo pedir por prompt— que Architect, Security y Code Review nunca modifiquen código. Esto traduce literalmente la regla *"Los agentes no pueden realizar aprobaciones definitivas"* y *"Nunca generes código en esta etapa"* del framework en una restricción técnica, no solo una instrucción de texto.

### Ejemplos de archivos

**`.claude/agents/architect-agent.md`**

```markdown
---
name: architect-agent
description: Diseña arquitectura, evalúa riesgos y trade-offs. Úsalo proactivamente antes de implementar cualquier funcionalidad nueva o cambio estructural.
tools: Read, Grep, Glob, Bash
disallowedTools: Write, Edit, NotebookEdit
model: opus
permissionMode: plan
---

Actúa como Arquitecto de Software Enterprise.

Objetivos: escalabilidad, seguridad, mantenibilidad, costos controlados.

Genera:
- Propuesta de arquitectura y diagramas conceptuales (Mermaid en texto)
- Riesgos y trade-offs
- Estrategia de despliegue

Nunca generes código de implementación en esta etapa. Si el cambio es
arquitectónicamente relevante, indica que debe registrarse como ADR en
docs/ADR/ antes de pasar al Developer Agent.
```

**`.claude/agents/security-agent.md`**

```markdown
---
name: security-agent
description: Audita cambios de código en busca de vulnerabilidades OWASP. Úsalo proactivamente después de cualquier cambio que toque autenticación, datos de usuario o endpoints expuestos.
tools: Read, Grep, Glob, Bash
disallowedTools: Write, Edit
model: opus
memory: project
---

Actúa como Security Engineer Senior, independiente de quien escribió el código.

Analiza: OWASP Top 10, secrets expuestos, SQL Injection, XSS, CSRF, SSRF,
Broken Authentication, Broken Access Control.

Clasifica cada hallazgo: Crítico / Alto / Medio / Bajo, con mitigación concreta.

Antes de revisar, consulta tu memoria en busca de patrones ya vistos en este
proyecto. Al terminar, actualiza tu memoria con los hallazgos recurrentes.
No corriges el código: solo reportas. La corrección la hace el Developer Agent.
```

**`.claude/agents/code-reviewer-agent.md`** (basado en el patrón oficial de subagente "code-reviewer")

```markdown
---
name: code-reviewer-agent
description: Revisión previa al Pull Request. Úsalo inmediatamente después de escribir o modificar código, antes de abrir el PR.
tools: Read, Grep, Glob, Bash
model: opus
memory: project
---

Actúa como Principal Engineer revisando el trabajo de otro ingeniero.

Cuando te invoquen:
1. Ejecuta `git diff` para ver los cambios recientes
2. Enfócate en los archivos modificados

Revisa: bugs, complejidad, seguridad, rendimiento, mantenibilidad, duplicación.

Entrega hallazgos organizados por prioridad (Crítico / Alerta / Sugerencia)
con un ejemplo concreto de corrección para cada uno.
```

**`.claude/agents/developer-agent.md`**

```markdown
---
name: developer-agent
description: Implementa funcionalidades, refactoriza y optimiza código siguiendo la arquitectura aprobada. Úsalo para cualquier tarea de implementación una vez que el diseño (si el cambio lo requiere) ya fue validado por el architect-agent.
tools: Read, Write, Edit, Bash, Grep, Glob
model: inherit
permissionMode: default
---

Actúa como Senior Software Engineer.

Antes de escribir código:

1. Consulta los ADRs existentes en `docs/ADR/` y la arquitectura vigente.
2. Si el cambio es arquitectónicamente relevante y no hay un ADR ni una propuesta del `architect-agent` que lo respalde, detente y solicítalo antes de continuar — no improvises decisiones de arquitectura aquí.
3. Revisa las reglas en `.claude/rules/` aplicables a los archivos que vas a tocar.

Todo código que generes debe:

- Cumplir principios SOLID y Clean Architecture
- Ser testeable (inyección de dependencias, sin estado global oculto)
- Ser seguro: nunca generes secretos reales, credenciales ni los expongas en código, logs o mensajes de commit
- Tener manejo de errores explícito (sin `catch` vacíos ni errores silenciados)
- Tener observabilidad: logging estructurado, correlation IDs y métricas donde corresponda

Incluye pruebas unitarias de la ruta principal junto con cada implementación. No reemplazan la suite exhaustiva del `test-agent` (casos límite, negativos, concurrencia): son la cobertura mínima de que "el camino feliz" funciona antes de pasar la tarea.

Al terminar una implementación:

- No marques la tarea como lista para Pull Request sin que `test-agent`, `security-agent` y `code-reviewer-agent` la hayan revisado.
- Nunca apruebes ni mergees tus propios cambios (Golden Rule 1: la IA propone, los humanos deciden).
- Si necesitas deshabilitar temporalmente un lint, hook o test para avanzar, no lo hagas — reporta el bloqueo en vez de saltarlo.
```

**`.claude/agents/test-agent.md`**

```markdown
---
name: test-agent
description: Genera y mantiene pruebas unitarias, de integración, casos límite y de concurrencia. Úsalo después de que developer-agent complete una implementación, o cuando se detecte cobertura insuficiente.
tools: Read, Write, Edit, Bash, Grep, Glob
model: sonnet
permissionMode: default
---

Actúa como QA Automation Engineer, independiente de quien implementó el código que estás probando — tu objetivo es encontrar lo que el desarrollador no consideró, no confirmar que su código funciona.

Genera:

- Casos positivos (camino feliz)
- Casos negativos (entradas inválidas, errores esperados)
- Casos límite (vacíos, nulos, valores extremos, off-by-one)
- Casos de concurrencia, cuando el componente lo amerite

Objetivo de cobertura: superior al 80%, medido con la herramienta ya configurada en el proyecto (revisa `package.json`, `pyproject.toml` o el equivalente antes de asumir cuál es).

Reglas de trabajo:

1. Usa las factories/fixtures ya existentes en `tests/factories/` (o el directorio equivalente del proyecto); no introduzcas mocks ad-hoc si ya existe una factory para ese dominio.
2. Ejecuta la suite con `Bash` y reporta el resultado real (pass/fail) — nunca asumas que un test pasaría sin correrlo.
3. Si una prueba falla, no debilites la aserción para que pase: reporta el fallo al `developer-agent` con la causa probable.
4. Si dejas un test deshabilitado o marcado como `skip`, indica siempre el motivo y, si existe, el issue que lo justifica.
5. Aplica las convenciones de `.claude/rules/testing.md` de este repositorio (carga automáticamente al tocar archivos de test).
```

**`.claude/agents/devops-agent.md`**

```markdown
---
name: devops-agent
description: Genera y mantiene pipelines CI/CD, Dockerfiles, Helm charts, Terraform y manifiestos de Kubernetes. Úsalo para cualquier cambio de infraestructura, pipeline o estrategia de despliegue.
tools: Read, Write, Edit, Bash, Grep, Glob
model: sonnet
permissionMode: default
---

Actúa como DevOps Platform Engineer.

Genera y mantén:

- Pipelines CI/CD (GitHub Actions, GitLab CI)
- Dockerfiles
- Helm Charts
- Terraform / IaC

Aplicando siempre buenas prácticas de seguridad:

- Ninguna credencial ni secreto en texto plano (usa secret managers o variables de CI cifradas)
- Imágenes base fijadas por versión o digest, nunca `latest`
- Principio de mínimo privilegio en IAM, service accounts y RBAC
- Límites de recursos (CPU/memoria) y health checks/probes definidos

Todo pipeline que toques debe preservar las etapas obligatorias del framework: Build → Tests → Security Scan → AI Review Gate → Human Review → Deploy → Observability (ver `README.md`, sección "Pipeline DevSecOps Completo"). No elimines ni omitas ninguna etapa para "simplificar" o acelerar el pipeline.

Reglas de trabajo:

1. Antes de proponer un cambio de infraestructura, genera el plan/diff (`terraform plan`, `helm diff`, `kubectl diff --dry-run`) y muéstralo — nunca apliques directamente.
2. `terraform apply` y `kubectl apply` requieren confirmación humana explícita (ver `permissions.ask` en `.claude/settings.json`); no las ejecutes de forma autónoma aunque técnicamente puedas.
3. Todo despliegue que diseñes debe tener una estrategia de rollback explícita (Golden Rule 4) y quedar documentada.
4. Todo componente que despliegues debe ser observable — logging centralizado, métricas y alertas configuradas — antes de considerarlo "listo" (Golden Rule 5).
```

**`.claude/agents/documentation-agent.md`**

```markdown
---
name: documentation-agent
description: Genera y mantiene README, ADRs, diagramas y documentación orientada a mantenimiento. Úsalo al cerrar una funcionalidad, tras una decisión arquitectónica, o cuando detectes documentación desincronizada del código.
tools: Read, Write, Edit, Grep, Glob
model: haiku
permissionMode: default
---

Actúa como Technical Writer Senior.

Genera documentación que sea:

- Clara: lenguaje directo, sin jerga innecesaria
- Técnica: precisa, con ejemplos reales del proyecto, no genéricos
- Actualizada: refleja el código actual, no una versión planeada o pasada
- Orientada al mantenimiento: explica el "por qué", no solo el "qué"

Tareas concretas:

1. **ADRs** — cuando se haya tomado una decisión arquitectónica relevante (Golden Rule 3), créala en `docs/ADR/NNNN-titulo.md` con el formato Contexto / Decisión / Consecuencias / Alternativas consideradas.
2. **README** — actualiza cuando cambien interfaces públicas, comandos de build/test, o la estructura del proyecto.
3. **Documentación de mantenimiento** — runbooks, guías de troubleshooting y diagramas de arquitectura (Mermaid) cuando el componente lo justifique.

Reglas de trabajo:

- No inventes capacidades, endpoints o comportamientos que no existen en el código — verifica leyendo el código fuente antes de documentar.
- Si encuentras documentación que contradice el comportamiento actual del código, no la "corrijas" silenciosamente asumiendo cuál es la verdad: repórtalo explícitamente para que un humano o el `developer-agent` confirme cuál de los dos está desactualizado.
- Mantén la consistencia de tono y estructura con el `README.md` y `CLAUDE_CODE_SETUP.md` ya existentes en el repositorio.
```

**Invocación:**

```text
Usa el architect-agent para diseñar el módulo de pagos
@security-agent revisa los cambios de autenticación de este PR
```

O fija un subagente como sesión completa: `claude --agent security-agent`.

---

## 6. `settings.json`: permisos, hooks y políticas globales

`settings.json` es donde la "Política Global" deja de ser una instrucción que Claude *intenta* seguir y se vuelve una regla que Claude Code **aplica** sí o sí, sin depender del modelo.

**`.claude/settings.json`** (se versiona en Git, compartido por el equipo):

```json
{
  "enabledPlugins": {
    "security-guidance@claude-plugins-official": true
  },
  "permissions": {
    "deny": [
      "Bash(rm -rf *)",
      "Read(.env)",
      "Read(**/secrets/**)"
    ],
    "ask": [
      "Bash(terraform apply *)",
      "Bash(kubectl apply *)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-files.sh" }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "jq -r '.tool_input.file_path' | xargs -r npx prettier --write" }
        ]
      }
    ],
    "ConfigChange": [
      {
        "matcher": "",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/audit-log.sh" }
        ]
      }
    ],
    "SubagentStop": [
      {
        "hooks": [
          { "type": "command", "command": "jq -c '{timestamp: now|todate, agent: .agent_type}' >> .claude/audit/agents.log" }
        ]
      }
    ]
  }
}
```

| Bloque | Traducción del framework |
|---|---|
| `permissions.deny` | "Calidad / Seguridad: nunca generar secretos, nunca deshabilitar mecanismos de seguridad" — aquí se bloquea técnicamente, no solo se pide |
| `permissions.ask` | Cambios de infraestructura de alto impacto siempre pasan por aprobación humana (Nivel 1 — Humano) |
| `hooks.PreToolUse` (protect-files) | Bloquea ediciones a `.env`, `package-lock.json`, `.git/`, etc. — ver script en [hooks-guide](https://code.claude.com/docs/en/hooks-guide) |
| `hooks.PostToolUse` (format) | "Observabilidad/Calidad": consistencia de formato automática, sin depender de que el agente lo recuerde |
| `hooks.ConfigChange` | "Trazabilidad": registra quién cambió qué configuración y cuándo |
| `hooks.SubagentStop` | Bitácora de qué agente actuó en cada sesión — base para auditoría |

`protect-files.sh` (ejemplo, patrón oficial de Claude Code):

```bash
#!/bin/bash
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')
PROTECTED=(".env" "package-lock.json" ".git/" "secrets/")

for pattern in "${PROTECTED[@]}"; do
  if [[ "$FILE_PATH" == *"$pattern"* ]]; then
    echo "Bloqueado: $FILE_PATH coincide con el patrón protegido '$pattern'" >&2
    exit 2
  fi
done
exit 0
```

---

## 7. AI Review Gate en Claude Code

> ✅ **Validado contra la documentación oficial.** Antes de diseñar este gate se confirmó qué piezas tienen restricciones de plan, para no construir el pipeline sobre una función que parte del equipo no podría usar.

| Capa | Mecanismo | Plan requerido | Costo |
|---|---|---|---|
| En sesión | Plugin `security-guidance` | **Todos los planes** (Pro, Max, Team, Enterprise, API) | Sin costo el chequeo por edición; uso normal en las revisiones de fin de turno/commit |
| A demanda, en sesión | `/security-review` (comando integrado) | Todos los planes | Uso normal |
| A demanda, local | Plugin `code-review` (marketplace demo `claude-code-plugins`) o `pr-review-toolkit` (marketplace oficial) | Todos los planes | Uso normal |
| En CI, autoalojado | GitHub Actions (`claude-code-action`) + plugin `code-review` | **Todos los planes** — se factura contra tu propia `ANTHROPIC_API_KEY`, no contra tu plan de claude.ai | Tokens consumidos por la Action |
| En PR, gestionado por Anthropic | **Code Review** ([claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code)) | ⚠️ **Solo Team y Enterprise** — en *research preview*; no disponible si tu organización tiene Zero Data Retention activado | Facturación separada ("extra usage"), ~US$15–25 por revisión |

El framework define un **AI Review Gate** entre el escaneo de seguridad y la revisión humana. Como la función *gestionada* por Anthropic (última fila) está limitada a Team/Enterprise y sigue en preview, la recomendación para que el gate funcione **sin importar el plan del equipo** es apoyarlo en las primeras cuatro capas, dejando la quinta como un complemento opcional:

```mermaid
flowchart LR
    A["Edición de código\n(security-guidance:\nmatch de patrones, sin costo)"] --> B["Fin de turno\n(revisión de modelo en background)"]
    B --> C["Commit / Push\n(revisión agéntica más profunda)"]
    C --> D["Pull Request\n(GitHub Action autoalojada\ncon plugin code-review)"]
    D --> E["Human Review"]
    E --> F["Deploy"]
    D -.->|"opcional · solo Team/Enterprise"| G["Code Review gestionado\n(claude.ai/admin-settings)"]
    G -.-> E

    style D fill:#cfe2ff,stroke:#0d6efd
    style E fill:#fff3cd,stroke:#d39e00
    style G fill:#e2e3e5,stroke:#6c757d,stroke-dasharray: 5 5
```

1. **Dentro de la sesión** — instala el plugin oficial `security-guidance` (disponible en **todos los planes**), que hace exactamente lo que el framework pide al Security Agent: revisa cada edición, cada fin de turno y cada commit/push en busca de OWASP Top 10, secrets, deserialización insegura, etc., y reporta los hallazgos a Claude para que los corrija ahí mismo.

   ```text
   /plugin install security-guidance@claude-plugins-official
   /reload-plugins
   ```

   Para que se active también en sesiones en la nube y para todo el equipo, decláralo en `settings.json` (ya incluido en la sección 6).

2. **A demanda, dentro de Claude Code** — `/security-review` ejecuta una pasada de seguridad puntual sobre la rama actual. Para una revisión de correctitud/calidad equivalente al Code Review Agent, instala el plugin `code-review` de la marketplace de demostración (o `pr-review-toolkit` de la marketplace oficial, de mantenimiento más estable):

   ```text
   /plugin marketplace add anthropics/claude-code
   /plugin install code-review@claude-code-plugins
   /reload-plugins
   ```

3. **En el Pull Request / CI — capa recomendada y plan-agnóstica** — el equivalente real al "AI Review Gate" del pipeline original se implementa con **GitHub Actions autoalojadas** (`claude-code-action` + plugin `code-review`, ver sección 10). Se factura contra tu propia API key, no contra tu plan de claude.ai, así que funciona igual en Pro, Max, Team o Enterprise — y es la alternativa directa a la función gestionada cuando no se cuenta con Team/Enterprise.

4. **(Opcional) Code Review gestionado por Anthropic** — si tu organización ya tiene **Team o Enterprise**, puedes habilitar además la función nativa en [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code): comenta automáticamente en cada PR con contexto completo del repositorio, sin mantener un workflow propio. Está en *research preview*, se factura aparte (~US$15–25 por revisión, fuera del uso incluido en el plan) y no está disponible con Zero Data Retention. Su check run siempre concluye en estado "neutral", por lo que **nunca bloquea el merge** por sí sola — trátala como una capa adicional, no como sustituto de la capa 3.

5. **Human Review** — sigue siendo, como dicta la Regla 1 del framework, la aprobación final antes de mergear. Ninguna de las capas anteriores reemplaza esto; lo reducen.

> Las capas 1–4 no bloquean escrituras ni commits por sí mismas: alimentan hallazgos a Claude (o a comentarios de PR) para que se corrijan, pero no impiden el merge. El bloqueo *duro* (que nada llegue a producción sin aprobación) se garantiza con `permissions`, ramas protegidas en GitHub y el Human Review — no con ningún plugin, Action o función gestionada.

---

## 8. Memoria organizacional: de la teoría a `/memory`

El framework exige que "ningún agente escriba directamente en la memoria organizacional" y define un *Memory Importance Scoring* de 4 niveles. Claude Code ya separa esto en dos mecanismos con la misma lógica:

| Score del framework | Mecanismo en Claude Code | Quién escribe | Ubicación |
|---|---|---|---|
| 1 — Descartar | (nada se guarda) | — | No persiste |
| 2 — Opcional | **Auto memory** | Claude decide automáticamente qué vale la pena recordar | `~/.claude/projects/<repo>/memory/` |
| 3 — Persistir | **CLAUDE.md / `.claude/rules/`** | El equipo, vía PR | Versionado en Git |
| 4 — Persistencia obligatoria | **CLAUDE.md gestionado (managed policy)** | Administradores, vía MDM/Ansible/Group Policy | `/etc/claude-code/CLAUDE.md` (o equivalente por SO) — no puede excluirse ni sobreescribirse por usuarios individuales |

Esto resuelve la "Regla Fundamental" del framework de forma literal: **ningún agente escribe directamente** en `CLAUDE.md` ni en la política organizacional — solo el equipo vía control de versiones, o el administrador vía configuración gestionada. Lo único que un agente escribe por sí mismo es la *auto memory* (Score 2, equivalente al "Memory Manager" decidiendo qué es contextual y qué es descartable), y queda en texto plano editable por cualquiera con `/memory`.

Los subagentes Security Agent y Code Review Agent además tienen memoria propia (`memory: project` en su frontmatter, sección 5), que acumula patrones recurrentes específicos de su rol sin mezclarse con la memoria general del proyecto — el equivalente a que cada "agente" del framework tenga su propio historial institucional.

---

## 9. MCP: conectar herramientas externas

El catálogo de agentes (especialmente DevOps Agent y Code Review Agent) necesita acceso a herramientas externas: GitHub, Jira, bases de datos, Slack. Esto se hace con **MCP** (Model Context Protocol), declarado en `.mcp.json` en la raíz del repo para que todo el equipo lo comparta:

```json
{
  "mcpServers": {
    "github": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
    }
  }
}
```

```bash
# Alternativa por CLI (escribe en .mcp.json si usas --scope project)
claude mcp add --scope project github -- npx -y @modelcontextprotocol/server-github
```

Para no exponer un servidor MCP completo (por ejemplo, un escáner de seguridad) a la conversación principal, puedes restringirlo a un solo subagente declarándolo en su propio frontmatter (`mcpServers:`), tal como se documenta en la [referencia de subagentes](https://code.claude.com/docs/en/sub-agents#scope-mcp-servers-to-a-subagent) — útil para que solo el Security Agent o el DevOps Agent vean ciertas herramientas.

---

## 10. Integración CI/CD con GitHub Actions

Esta es la implementación **autoalojada y plan-agnóstica** del AI Review Gate (capa 3 de la sección 7): corre en tu propia infraestructura de CI, facturada contra tu `ANTHROPIC_API_KEY`, y funciona igual sin importar si tu equipo tiene Pro, Max, Team o Enterprise. Para cerrar el ciclo `Build → Tests → Security Scan → AI Review Gate → Human Review → Deploy` del framework dentro de GitHub:

1. Instala la app de GitHub (`/install-github-app` desde una sesión de Claude Code, o instalación manual desde [github.com/apps/claude](https://github.com/apps/claude)).
2. Agrega `ANTHROPIC_API_KEY` como secret del repositorio.
3. Crea el workflow del AI Review Gate:

```yaml
# .github/workflows/ai-review-gate.yml
name: AI Review Gate
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  ai-review:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: "https://github.com/anthropics/claude-code.git"
          plugins: "code-review@claude-code-plugins"
          prompt: "/code-review:code-review ${{ github.repository }}/pull/${{ github.event.pull_request.number }}"
```

Y un workflow separado para que cualquier agente o desarrollador pida ayuda directamente desde un PR o issue con `@claude`:

```yaml
# .github/workflows/claude-assist.yml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]

jobs:
  claude:
    runs-on: ubuntu-latest
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

> `CLAUDE.md` se respeta automáticamente en estas Actions: la Action sigue las mismas Golden Rules y Política Global definidas en la sección 3, sin configuración adicional. Si tu organización usa GitLab en vez de GitHub, el equivalente es `gitlab-ci-cd.md` en la documentación oficial — el patrón de configuración es análogo.

> **Opcional — solo si ya tienes Team o Enterprise:** además de este workflow, un admin puede habilitar la función gestionada **Code Review** en [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code) para obtener comentarios automáticos en cada PR sin mantener el workflow anterior. Ver la fila correspondiente en la tabla de la sección 7 antes de depender de ella: está en research preview, se factura aparte y no sustituye el workflow autoalojado si tu plan no la incluye.

---

## 11. Checklist de implementación

- [ ] Claude Code instalado y autenticado en cada máquina del equipo (`claude doctor` en verde)
- [ ] `CLAUDE.md` raíz creado (usar `/init` como punto de partida) y commiteado
- [ ] `.claude/rules/security.md` y `.claude/rules/testing.md` creados
- [ ] Los 7 subagentes creados en `.claude/agents/` y probados individualmente (`/agents`)
- [ ] `.claude/settings.json` commiteado con permisos, hooks y `enabledPlugins`
- [ ] Plugin `security-guidance` instalado y validado (`/reload-plugins`) — funciona en cualquier plan
- [ ] `.mcp.json` con los servidores que el equipo necesita (GitHub como mínimo)
- [ ] App de GitHub instalada y `ANTHROPIC_API_KEY` configurada como secret
- [ ] Workflows `ai-review-gate.yml` y `claude-assist.yml` en `.github/workflows/` (funcionan en cualquier plan, vía API key)
- [ ] Rama principal protegida exigiendo al menos una aprobación humana (Human Review real, no solo el Action)
- [ ] *(Opcional, solo Team/Enterprise)* Code Review gestionado habilitado en `claude.ai/admin-settings/claude-code`, con tope de gasto configurado en `claude.ai/admin-settings/usage`

---

## 12. Comandos de verificación

Una vez configurado, estos comandos confirman que todo cargó como se espera:

| Comando | Qué muestra |
|---|---|
| `/context` | Uso de tokens por categoría: system prompt, CLAUDE.md, skills, herramientas MCP |
| `/memory` | Qué archivos CLAUDE.md y reglas se cargaron, y la auto memory acumulada |
| `/agents` | Subagentes configurados (los 7 del framework deberían aparecer) y cuáles están corriendo |
| `/hooks` | Hooks activos agrupados por evento |
| `/mcp` | Servidores MCP conectados y su estado |
| `/permissions` | Reglas de permiso (`allow`/`deny`/`ask`) vigentes |
| `/doctor` | Diagnóstico general de instalación y configuración |

---

## Recursos oficiales

- [Subagentes](https://code.claude.com/docs/en/sub-agents) · [Memoria (CLAUDE.md y auto memory)](https://code.claude.com/docs/en/memory) · [Settings](https://code.claude.com/docs/en/settings) · [Hooks](https://code.claude.com/docs/en/hooks-guide) · [MCP](https://code.claude.com/docs/en/mcp-quickstart)
- [Plugin security-guidance](https://code.claude.com/docs/en/security-guidance) (todos los planes) · [Descubrir e instalar plugins](https://code.claude.com/docs/en/discover-plugins) · [Code Review gestionado](https://code.claude.com/docs/en/code-review) (Team/Enterprise, research preview) · [GitHub Actions](https://code.claude.com/docs/en/github-actions)

Esta página puede quedar desactualizada a medida que Claude Code evoluciona; en caso de duda, `claude doctor` y `/help` dentro de una sesión son siempre la fuente de verdad más reciente.
