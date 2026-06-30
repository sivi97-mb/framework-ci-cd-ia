# ⚙️ Configuración de OpenCode para este Framework de Gobernanza IA

> Esta guía traduce la metodología descrita en el [`README.md`](./README.md) a una configuración concreta de **[OpenCode](https://opencode.ai)**, la alternativa open source mencionada en el framework original junto a Claude Code, OpenClaw y Cursor. Es la contraparte de [`CLAUDE_CODE_SETUP.md`](./CLAUDE_CODE_SETUP.md) para equipos que usan OpenCode en vez de (o además de) Claude Code.

---

## 📑 Tabla de Contenidos

- [0. Diferencias clave vs. Claude Code](#0-diferencias-clave-vs-claude-code)
- [1. Requisitos previos e instalación](#1-requisitos-previos-e-instalación)
- [2. Estructura de `.opencode/` para este proyecto](#2-estructura-de-opencode-para-este-proyecto)
- [3. AGENTS.md del proyecto](#3-agentsmd-del-proyecto)
- [4. Mapeo: Agentes de la metodología → Agentes de OpenCode](#4-mapeo-agentes-de-la-metodología--agentes-de-opencode)
- [5. `opencode.json`: permisos, plugins y políticas globales](#5-opencodejson-permisos-plugins-y-políticas-globales)
- [6. AI Review Gate en OpenCode](#6-ai-review-gate-en-opencode)
- [7. Memoria organizacional: limitaciones honestas](#7-memoria-organizacional-limitaciones-honestas)
- [8. MCP: conectar herramientas externas](#8-mcp-conectar-herramientas-externas)
- [9. Integración CI/CD con GitHub Actions](#9-integración-cicd-con-github-actions)
- [10. Checklist de implementación](#10-checklist-de-implementación)
- [11. Comandos de verificación](#11-comandos-de-verificación)

---

## 0. Diferencias clave vs. Claude Code

OpenCode no es un clon de Claude Code: comparte el concepto de "agentes definidos en Markdown", pero el modelo de permisos, memoria y extensibilidad es distinto. Antes de portar literalmente la configuración del otro documento, conviene tener clara esta tabla:

| Concepto | Claude Code | OpenCode |
|---|---|---|
| Archivo de instrucciones del proyecto | `CLAUDE.md` | `AGENTS.md` (si existen ambos en el repo, OpenCode usa `AGENTS.md`) |
| Config principal | `settings.json` | `opencode.json` / `opencode.jsonc` |
| Definición de agentes | `.claude/agents/*.md` (siempre subagente) | `.opencode/agents/*.md`, con `mode: primary \| subagent \| all` |
| Control de acceso a herramientas | `tools`, `disallowedTools`, `permissionMode` | `permission` (`allow`/`ask`/`deny`, con patrones por comando/ruta) |
| Reglas con carga condicional por ruta tocada | `.claude/rules/*.md` con frontmatter `paths:` | No hay equivalente nativo — todo lo listado en `instructions` se carga siempre, completo |
| Hooks / extensibilidad | `hooks` en `settings.json` (scripts de shell) | `plugins` (`.opencode/plugins/*.ts`, JS/TS) |
| Memoria entre sesiones | Auto memory (Claude decide qué recordar) | No hay equivalente nativo oficial (ver sección 7) |
| Revisión de seguridad integrada | Plugin oficial `security-guidance`, todos los planes | No hay plugin oficial equivalente — se construye con un subagente + comando propio |
| Acción de GitHub | `claude-code-action` | `anomalyco/opencode/github@latest` |
| Restricción de plan en alguna capa | Sí (Code Review gestionado: solo Team/Enterprise) | No — todo se factura contra tu propia API key de proveedor, sin capa "gestionada" separada que validar |
| Default de permisos sin configurar nada | Conservador (pide confirmación por defecto) | **Permisivo**: por defecto casi todo es `allow`, incluida la edición y bash — hay que configurar `permission` explícitamente para obtener el mismo nivel de control |
| Bug conocido relevante para gobernanza | — | Los hooks de plugin (`tool.execute.before`) **no interceptan** llamadas hechas por subagentes vía el tool `task` ([issue #5894](https://github.com/anomalyco/opencode/issues/5894)) — no uses plugins como única barrera de seguridad para subagentes, usa `permission` en el frontmatter de cada agente |

El punto más importante operacionalmente: **OpenCode es permisivo por defecto**. Si no configuras `permission` explícitamente, el equivalente de "Nunca generes secretos / nunca deshabilites mecanismos de seguridad" del framework no se aplica por sí solo — hay que declararlo (sección 5).

---

## 1. Requisitos previos e instalación

```bash
# Script oficial (detecta SO/arquitectura)
curl -fsSL https://opencode.ai/install | bash

# Alternativas vía gestor de paquetes
npm install -g opencode-ai@latest      # o bun/pnpm/yarn
brew install anomalyco/tap/opencode    # macOS/Linux, siempre actualizado
```

Verificar e iniciar sesión:

```bash
opencode --version
opencode            # abre la TUI; usa /connect para configurar un proveedor (Anthropic, OpenAI, etc.)
```

> A diferencia de Claude Code, OpenCode no requiere una suscripción propia: te conectas con la API key del proveedor de modelos que elijas (Anthropic, OpenAI, etc.) o con OpenCode Zen. La facturación depende exclusivamente de ese proveedor.

---

## 2. Estructura de `.opencode/` para este proyecto

```text
tu-repo/
├── AGENTS.md                       # Instrucciones del proyecto (equivalente a CLAUDE.md)
├── opencode.json                   # Config: permisos, MCP, instructions, agente por defecto
└── .opencode/
    ├── agents/
    │   ├── architect-agent.md
    │   ├── developer-agent.md
    │   ├── test-agent.md
    │   ├── security-agent.md
    │   ├── devops-agent.md
    │   ├── documentation-agent.md
    │   └── code-reviewer-agent.md
    ├── commands/
    │   └── security-review.md      # Comando /security-review a demanda
    └── plugins/
        ├── protect-files.ts        # Bloquea ediciones a archivos protegidos
        ├── auto-format.ts          # Formatea automáticamente tras cada edición
        └── audit-log.ts            # Bitácora de tool calls y sesiones
```

> OpenCode también lee skills en `.claude/skills/*/SKILL.md` si ya las tienes ahí por compatibilidad con Claude Code — no necesitas duplicarlas. `agents/`, `commands/` y `plugins/` (plural) son los nombres de directorio recomendados actualmente; las formas en singular (`agent/`, `command/`, `plugin/`) siguen funcionando por compatibilidad si tu equipo ya las usa.

---

## 3. AGENTS.md del proyecto

Genera el borrador con `/init` (analiza el repo) y ajústalo con las reglas del framework, igual que se hace con `CLAUDE.md` en Claude Code:

```bash
opencode
# dentro de la TUI:
/init
```

```markdown
# Proyecto — Instrucciones para OpenCode

## Stack
- [tu stack: lenguaje, framework, gestor de paquetes]
- Build: `[comando]` · Test: `[comando]` · Lint: `[comando]`

## Golden Rules (no negociables)
1. La IA propone, los humanos deciden. Ningún agente aprueba sus propios Pull Requests.
2. Toda funcionalidad debe ser verificable mediante pruebas (cobertura objetivo >80%).
3. Toda decisión arquitectónica relevante se documenta como ADR en `docs/ADR/`.
4. Todo despliegue debe contemplar una estrategia de rollback.
5. Todo cambio debe ser observable: logging estructurado, manejo de errores, correlation IDs.

## Seguridad
- Nunca generes secretos reales, credenciales ni los expongas en código o logs.
- Nunca deshabilites mecanismos de seguridad (linters, plugins, escaneos) para "que pase" un build.
- Reporta hallazgos de seguridad por severidad: Crítico / Alto / Medio / Bajo.

## Flujo de trabajo
- Antes de codificar, consulta los ADRs existentes en `docs/ADR/` y la arquitectura vigente.
- Usa el agente correspondiente para cada etapa (ver `.opencode/agents/`) en vez de hacerlo todo desde un único agente genérico.
```

Para reutilizar guías que ya existen en el repo sin duplicarlas dentro de `AGENTS.md`, decláralas en `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "CONTRIBUTING.md",
    "docs/ADR/*.md",
    "docs/development-standards.md"
  ]
}
```

> A diferencia de las reglas `paths:`-scoped de Claude Code, **todo lo listado en `instructions` se carga siempre, completo, en cada sesión** — no hay carga condicional por archivo tocado. Si tu lista crece mucho, vigila el costo de contexto con `opencode` y el indicador de tokens en la TUI.

---

## 4. Mapeo: Agentes de la metodología → Agentes de OpenCode

Cada "agente" del framework se implementa como un **subagente de OpenCode**: un archivo Markdown en `.opencode/agents/` cuyo nombre de archivo se convierte en su nombre invocable. Se usan como `mode: subagent` para que cualquier agente primario (`build`, `plan`, o uno propio) pueda delegarles tareas automáticamente según su `description`, o para invocarlos manualmente con `@nombre-agente` sin abandonar tu sesión actual — el equivalente más cercano al modelo de subagentes de Claude Code.

```mermaid
flowchart LR
    PO["Product Owner"] --> ARCH["@architect-agent\n(edit: deny)"]
    ARCH --> DEV["@developer-agent\n(edit: allow)"]
    DEV --> TEST["@test-agent\n(edit: allow, solo tests)"]
    TEST --> SEC["@security-agent\n(edit: deny)"]
    SEC --> REV["@code-reviewer-agent\n(edit: deny)"]
    REV --> HUM["Human Review"]
    HUM --> CI["CI / CD"]

    style ARCH fill:#cfe2ff,stroke:#0d6efd
    style SEC fill:#f8d7da,stroke:#dc3545
    style HUM fill:#fff3cd,stroke:#d39e00
```

### Tabla de mapeo

| Agente del framework | Archivo | `mode` | `permission.edit` | `model` orientativo | Nota de gobernanza |
|---|---|---|---|---|---|
| Architect Agent | `architect-agent.md` | subagent | `deny` | `opus` | Edición denegada a nivel de configuración: no depende de que "obedezca" la instrucción de no codificar |
| Developer Agent | `developer-agent.md` | subagent | `allow` | `sonnet` | `bash` en `ask` salvo patrones explícitamente permitidos (`git *`, `npm *`) |
| Test Agent | `test-agent.md` | subagent | `allow` | `sonnet` | Solo puede correr comandos de test sin pedir confirmación |
| Security Agent | `security-agent.md` | subagent | `deny` | `opus` | Independiente de quien escribió el código; solo lectura + `git diff` |
| DevOps Agent | `devops-agent.md` | subagent | `allow` | `sonnet` | `terraform apply`/`kubectl apply` siempre en `ask`, sin excepción |
| Documentation Agent | `documentation-agent.md` | subagent | `allow` | `haiku` | `bash` denegado por defecto: no necesita ejecutar comandos para documentar |
| Code Review Agent | `code-reviewer-agent.md` | subagent | `deny` | `opus` | Nunca puede "arreglar" lo que revisa — separación de funciones explícita |

> Los IDs de modelo (`opus`/`sonnet`/`haiku`) son orientativos: en OpenCode el campo `model` usa el formato `proveedor/id-de-modelo` (por ejemplo `anthropic/claude-opus-4-5`). Corre `opencode models` para ver los disponibles en tu cuenta y ajusta el ID exacto.
>
> `architect-agent` y `devops-agent` también son candidatos razonables para `mode: primary` si tu equipo prefiere dedicar una sesión completa (Tab) al diseño o a infraestructura, en vez de invocarlos como subagente puntual — ambos modos son válidos, elige el que mejor calce con cómo trabaja tu equipo.

Los 7 archivos completos (`architect-agent.md`, `developer-agent.md`, `test-agent.md`, `security-agent.md`, `devops-agent.md`, `documentation-agent.md`, `code-reviewer-agent.md`) se entregan junto a este documento, listos para copiar a `.opencode/agents/`. Ejemplo de dos de ellos:

**`.opencode/agents/architect-agent.md`**

```markdown
---
description: Diseña arquitectura, evalúa riesgos y trade-offs. Invócalo antes de implementar cualquier funcionalidad nueva o cambio estructural relevante.
mode: subagent
model: anthropic/claude-opus-4-5
temperature: 0.2
permission:
  edit: deny
  bash:
    "*": ask
  webfetch: allow
---

Actúa como Arquitecto de Software Enterprise.

Objetivos: escalabilidad, seguridad, mantenibilidad, costos controlados.

Genera:
- Propuesta de arquitectura y diagramas conceptuales (Mermaid en texto)
- Riesgos y trade-offs
- Estrategia de despliegue

Nunca generes código de implementación en este modo — tu permiso de edición está
denegado a nivel de configuración. Si el cambio es arquitectónicamente relevante,
indica que debe registrarse como ADR en docs/ADR/ antes de pasar a developer-agent.
```

**`.opencode/agents/security-agent.md`**

```markdown
---
description: Audita cambios de código en busca de vulnerabilidades OWASP. Invócalo proactivamente después de cualquier cambio que toque autenticación, datos de usuario o endpoints expuestos.
mode: subagent
model: anthropic/claude-opus-4-5
permission:
  edit: deny
  bash:
    "*": ask
    "git diff*": allow
    "git log*": allow
---

Actúa como Security Engineer Senior, independiente de quien escribió el código.

Analiza: OWASP Top 10, secrets expuestos, SQL Injection, XSS, CSRF, SSRF,
Broken Authentication, Broken Access Control.

Clasifica cada hallazgo: Crítico / Alto / Medio / Bajo, con mitigación concreta.

No corriges el código: solo reportas. La corrección la hace developer-agent.
```

**Invocación:**

```text
@architect-agent diseña el módulo de pagos
@security-agent revisa los cambios de autenticación de este PR
```

---

## 5. `opencode.json`: permisos, plugins y políticas globales

Como se señaló en la sección 0, OpenCode **no es conservador por defecto** — hay que declarar explícitamente lo que el framework exige.

**`opencode.json`** (en la raíz del repo, versionado en Git):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-4-5",
  "instructions": [
    "docs/ADR/*.md"
  ],
  "permission": {
    "edit": "ask",
    "bash": {
      "*": "ask",
      "git *": "allow",
      "npm *": "allow",
      "rm -rf *": "deny",
      "terraform apply *": "ask",
      "kubectl apply *": "ask"
    },
    "read": {
      "*": "allow",
      "*.env": "deny",
      "*.env.*": "deny",
      "**/secrets/**": "deny"
    },
    "webfetch": "ask"
  }
}
```

> `read` para archivos `.env` ya viene denegado por defecto en OpenCode; se incluye aquí de forma explícita para que quede documentado en el repo y no dependa del comportamiento implícito del cliente.

Los plugins se activan simplemente colocándolos en `.opencode/plugins/` — no es necesario declararlos en `opencode.json` (esa lista solo es para plugins distribuidos vía npm).

**`.opencode/plugins/protect-files.ts`** — equivalente al hook `PreToolUse` de Claude Code:

```ts
import type { Plugin } from "@opencode-ai/plugin"

const PROTECTED = [
  /\.env$/,
  /\.env\..+$/,
  /package-lock\.json$/,
  /(^|\/)\.git\//,
  /(^|\/)secrets\//,
]

export const ProtectFiles: Plugin = async () => {
  return {
    "tool.execute.before": async (input, output) => {
      const path = output.args?.filePath as string | undefined
      if (!path) return
      if ((input.tool === "edit" || input.tool === "write") && PROTECTED.some((re) => re.test(path))) {
        throw new Error(`Bloqueado: ${path} coincide con un patrón protegido`)
      }
    },
  }
}
```

> ⚠️ **Limitación conocida:** los hooks de plugin como este no interceptan tool calls hechas por subagentes invocados vía el tool `task` ([issue #5894](https://github.com/anomalyco/opencode/issues/5894)). Trata este plugin como una red de seguridad adicional para el agente primario, **no** como el mecanismo que impide que `architect-agent` o `security-agent` editen código — esa garantía la da el `permission: { edit: deny }` en el frontmatter de cada agente (sección 4), que sí se respeta por agente.

**`.opencode/plugins/auto-format.ts`** — equivalente al hook `PostToolUse` de formato:

```ts
import type { Plugin } from "@opencode-ai/plugin"

export const AutoFormat: Plugin = async ({ $ }) => {
  return {
    "tool.execute.after": async (input, output) => {
      if (input.tool === "edit" || input.tool === "write") {
        const path = output.args?.filePath as string | undefined
        if (path) await $`npx prettier --write ${path}`.quiet()
      }
    },
  }
}
```

**`.opencode/plugins/audit-log.ts`** — equivalente a la bitácora de trazabilidad:

```ts
import type { Plugin } from "@opencode-ai/plugin"
import { appendFileSync, mkdirSync } from "fs"

mkdirSync(".opencode/audit", { recursive: true })

export const AuditLog: Plugin = async () => {
  return {
    "tool.execute.after": async (input) => {
      appendFileSync(
        ".opencode/audit/tools.log",
        JSON.stringify({ ts: new Date().toISOString(), tool: input.tool }) + "\n",
      )
    },
    event: async ({ event }) => {
      if (event.type === "session.idle") {
        appendFileSync(
          ".opencode/audit/sessions.log",
          JSON.stringify({ ts: new Date().toISOString(), type: event.type }) + "\n",
        )
      }
    },
  }
}
```

| Bloque | Traducción del framework |
|---|---|
| `permission.bash` con `rm -rf *: deny` | "Seguridad: nunca deshabilitar mecanismos de seguridad" — bloqueado técnicamente, no solo solicitado |
| `permission.bash` con `terraform apply *` / `kubectl apply *` en `ask` | Cambios de infraestructura de alto impacto siempre pasan por aprobación humana (Nivel 1 — Humano) |
| `protect-files.ts` | Bloquea ediciones a `.env`, `package-lock.json`, `.git/`, `secrets/` para el agente primario |
| `auto-format.ts` | "Observabilidad/Calidad": consistencia de formato automática |
| `audit-log.ts` | "Trazabilidad": registro de qué tool y qué sesión actuó, y cuándo |

---

## 6. AI Review Gate en OpenCode

OpenCode no tiene un plugin oficial equivalente a `security-guidance` de Claude Code, ni una función gestionada equivalente a "Code Review". El AI Review Gate se construye con piezas propias, todas plan-agnósticas porque se facturan contra tu propia API key:

```mermaid
flowchart LR
    A["Edición de código\n(plugin protect-files +\nreglas de AGENTS.md)"] --> B["A demanda\n(/security-review →\n@security-agent)"]
    B --> C["Pull Request / CI\n(GitHub Action autoalojada)"]
    C --> D["Human Review"]
    D --> E["Deploy"]

    style C fill:#cfe2ff,stroke:#0d6efd
    style D fill:#fff3cd,stroke:#d39e00
```

1. **Dentro de la sesión** — `AGENTS.md` y los plugins de la sección 5 actúan como primera línea: bloquean rutas protegidas y aplican formato, pero no son una auditoría de seguridad sustantiva.

2. **A demanda** — crea un comando que delegue en `security-agent`:

   **`.opencode/commands/security-review.md`**

   ```markdown
   ---
   description: Ejecuta una revisión de seguridad puntual sobre los cambios actuales
   agent: security-agent
   ---

   Revisa los cambios actuales (`git diff` contra la rama base) en busca de OWASP
   Top 10, secretos expuestos y deserialización insegura. Clasifica cada hallazgo
   por severidad y propone una mitigación concreta. No corrijas el código, solo
   reporta.
   ```

   Esto habilita `/security-review` dentro de la TUI, equivalente al `/security-review` de Claude Code.

3. **En el Pull Request / CI** — instala la GitHub App y agrega el workflow (ver sección 9). Si no le das un `prompt` explícito en eventos `pull_request`, OpenCode **revisa el PR automáticamente por defecto** — una ventaja operativa frente a Claude Code, que requiere instalar y configurar un plugin específico para lograr lo mismo.

4. **Human Review** — sigue siendo, como dicta la Regla 1 del framework, la aprobación final antes de mergear.

> Si tu equipo ya usa o evalúa plugins de la comunidad orientados a seguridad o políticas (por ejemplo, capas de políticas basadas en OPA/Rego), recuerda que los plugins **ejecutan código arbitrario con tus credenciales** — revisa el código fuente antes de instalar cualquiera que no sea de tu propia organización.

---

## 7. Memoria organizacional: limitaciones honestas

El framework exige un *Memory Importance Scoring* de 4 niveles gestionado por un "Memory Manager" único. A diferencia de Claude Code, **OpenCode no tiene un mecanismo nativo de memoria persistente entre sesiones** (no hay equivalente a la Auto Memory). Mapeo realista, sin sobrevender lo que la herramienta hace hoy:

| Score del framework | Mecanismo más cercano en OpenCode | Limitación |
|---|---|---|
| 1 — Descartar | (nada se guarda) | — |
| 2 — Opcional | ❌ No hay equivalente nativo | El hook `experimental.session.compacting` preserva contexto *dentro* de una sesión larga al resumirla, pero no persiste *entre* sesiones distintas |
| 3 — Persistir | `AGENTS.md` / archivos listados en `instructions` | Manual, versionado por el equipo vía PR — cumple la "Regla Fundamental" (ningún agente escribe ahí directamente) pero no hay clasificación automática |
| 4 — Persistencia obligatoria | `AGENTS.md` + configuración gestionada vía `.well-known/opencode` (defaults organizacionales) | Requiere que la organización exponga ese endpoint; no es tan inmediato como el CLAUDE.md gestionado por MDM de Claude Code |

Si tu equipo necesita memoria persistente real entre sesiones (decisiones recurrentes de `security-agent`, patrones de `code-reviewer-agent`), las opciones hoy son: (a) que `documentation-agent` registre esos hallazgos recurrentes como texto en `docs/Lessons-Learned/` dentro del flujo normal de trabajo, tratándolo como Score 3 manual, o (b) evaluar plugins de la comunidad que añaden memoria persistente (por ejemplo, vía SQLite) — con la misma advertencia de confianza de la sección 6.

---

## 8. MCP: conectar herramientas externas

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "github": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-github"],
      "environment": {
        "GITHUB_TOKEN": "{env:GITHUB_TOKEN}"
      },
      "enabled": true
    }
  }
}
```

```bash
# Alternativa guiada por CLI
opencode mcp add
opencode mcp list
```

Para no exponer un servidor MCP completo (por ejemplo, un escáner de seguridad) a todos los agentes, restringe su acceso con un patrón en `permission`:

```json
{
  "permission": {
    "snyk_*": "ask"
  }
}
```

> Los servidores MCP añaden tokens de contexto en cada turno — el equipo de OpenCode recomienda explícitamente ser selectivo con cuáles se habilitan, especialmente servidores grandes como el de GitHub.

---

## 9. Integración CI/CD con GitHub Actions

1. Instala la GitHub App: corre `opencode github install` desde el repo, o instala manualmente desde [github.com/apps/opencode-agent](https://github.com/apps/opencode-agent).
2. Agrega `ANTHROPIC_API_KEY` (o la key del proveedor que uses) como secret del repositorio.
3. Crea el workflow del AI Review Gate:

```yaml
# .github/workflows/ai-review-gate.yml
name: AI Review Gate
on:
  pull_request:
    types: [opened, synchronize]

permissions:
  id-token: write
  contents: read
  pull-requests: write

jobs:
  opencode-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          persist-credentials: false
      - uses: anomalyco/opencode/github@latest
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        with:
          model: anthropic/claude-sonnet-4-5
          prompt: |
            Actúa como security-agent y code-reviewer-agent de este repositorio
            (ver .opencode/agents/). Revisa el diff de este PR: bugs, seguridad
            (OWASP), rendimiento, mantenibilidad y duplicación. Clasifica cada
            hallazgo por severidad.
```

Y un workflow para que cualquiera pida ayuda desde un PR o issue comentando `/oc`:

```yaml
# .github/workflows/opencode-assist.yml
name: OpenCode
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]

permissions:
  id-token: write
  contents: write
  pull-requests: write
  issues: write

jobs:
  opencode:
    runs-on: ubuntu-latest
    steps:
      - uses: anomalyco/opencode/github@latest
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

> Si omites `prompt` en un evento `pull_request`, OpenCode revisa el PR automáticamente por defecto (ver sección 6, punto 3). `AGENTS.md` se respeta igual dentro de la Action, sin configuración adicional. Si tu organización usa GitLab, OpenCode también soporta integración con GitLab CI/Duo Workflow — el patrón es análogo.

---

## 10. Checklist de implementación

- [ ] OpenCode instalado y conectado a un proveedor en cada máquina del equipo (`opencode --version` correcto)
- [ ] `AGENTS.md` raíz creado (usar `/init` como punto de partida) y commiteado
- [ ] Los 7 agentes creados en `.opencode/agents/` y probados individualmente (`@nombre-agente`)
- [ ] `opencode.json` commiteado con `permission` explícito (no depender de los defaults permisivos)
- [ ] Plugins `protect-files.ts`, `auto-format.ts` y `audit-log.ts` colocados en `.opencode/plugins/`
- [ ] Comando `/security-review` creado en `.opencode/commands/`
- [ ] `opencode.json` con los servidores MCP que el equipo necesita (GitHub como mínimo)
- [ ] GitHub App `opencode-agent` instalada y `ANTHROPIC_API_KEY` configurada como secret
- [ ] Workflows `ai-review-gate.yml` y `opencode-assist.yml` en `.github/workflows/`
- [ ] Rama principal protegida exigiendo al menos una aprobación humana (Human Review real, no solo la Action)
- [ ] Equipo informado de la limitación de la sección 7 (sin memoria persistente nativa entre sesiones)

---

## 11. Comandos de verificación

| Comando | Qué muestra |
|---|---|
| `opencode agent list` | Agentes configurados (los 7 del framework deberían aparecer) |
| `opencode mcp list` | Servidores MCP conectados y su estado |
| `opencode models` | Modelos disponibles según tu proveedor configurado |
| `/init` (dentro de la TUI) | Regenera o mejora `AGENTS.md` in situ |
| `opencode --version` / `opencode --help` | Diagnóstico general de instalación |

---

## Recursos oficiales

- [Agentes](https://opencode.ai/docs/agents/) · [Reglas / AGENTS.md](https://opencode.ai/docs/rules/) · [Config](https://opencode.ai/docs/config/) · [Permisos](https://opencode.ai/docs/permissions/) · [Plugins](https://opencode.ai/docs/plugins/)
- [MCP servers](https://opencode.ai/docs/mcp-servers/) · [GitHub Action](https://opencode.ai/docs/github/) · [CLI](https://opencode.ai/docs/cli/)

Esta página puede quedar desactualizada a medida que OpenCode evoluciona (es un proyecto de ritmo de cambio muy alto); en caso de duda, `opencode --help` y la documentación oficial enlazada arriba son siempre la fuente de verdad más reciente.
