# 🤖 AI Governance Framework

### Metodología de desarrollo de software combinando IA Multi-Agente, DevSecOps y CI/CD

> Un framework de gobernanza para equipos de ingeniería que integran agentes de IA en su ciclo de vida de desarrollo, manteniendo siempre control, trazabilidad y responsabilidad humana sobre las decisiones críticas.

---

## 📑 Tabla de Contenidos

- [🎯 Objetivo y Visión](#-objetivo-y-visión)
- [🏛️ Jerarquía de Responsabilidad](#️-jerarquía-de-responsabilidad)
- [🧩 Catálogo de Agentes Técnicos](#-catálogo-de-agentes-técnicos)
  - [Arquitecto (Architect Agent)](#arquitecto-agent)
  - [Desarrollador (Developer Agent)](#desarrollador-agent)
  - [Pruebas (Test Agent)](#test-agent)
  - [Seguridad (Security Agent)](#security-agent)
  - [DevOps (DevOps Agent)](#devops-agent)
  - [Documentación (Documentation Agent)](#documentation-agent)
  - [Revisión de Código (Code Review Agent)](#code-reviewer-agent)
- [🔄 Pipeline DevSecOps Completo](#-pipeline-devsecops-completo)
- [🚦 AI Review Gate](#-ai-review-gate)
- [🧠 Política de Memoria Organizacional](#-política-de-memoria-organizacional)
- [⭐ Golden Rules](#-golden-rules)
- [🔧 Implementación Técnica](#-implementación-técnica)
  - [Para Claude Code](#para-claude-code)
  - [Para OpenCode](#para-opencode)
- [📚 Homelab de IA y Documentación](#-homelab-de-ia-y-documentación)
- [🚀 Primeros Pasos](#-primeros-pasos)
- [📜 Licencia](#-licencia)

---

## 🎯 Objetivo y Visión

Garantizar que toda interacción entre **desarrolladores**, **agentes de IA** y **pipelines** mantenga:

| Pilar | Descripción |
|-------|-------------|
| ✅ **Calidad** | Código mantenible, testeable y libre de deuda técnica innecesaria |
| 🔒 **Seguridad** | Cumplimiento de buenas prácticas y mitigación proactiva de riesgos |
| 🔍 **Trazabilidad** | Toda decisión queda documentada y es auditable |
| 🏛️ **Gobernanza** | Roles y responsabilidades claramente definidos |
| 📋 **Cumplimiento normativo** | Alineación con estándares organizacionales |

> **Visión Final**: El objetivo no es desarrollar más rápido. El objetivo es construir software: **seguro, escalable, mantenible, trazable y automatizado**, utilizando la IA como acelerador de productividad sin perder el control humano sobre la calidad y la toma de decisiones críticas.

---

## 🏛️ Jerarquía de Responsabilidad

```mermaid
flowchart TD
    subgraph N1["🧑 Nivel 1 · Humano"]
        H1["Aprueba diseños, Pull Requests, despliegues y cambios arquitectónicos"]
    end
    subgraph N2["🤖 Nivel 2 · Agentes IA"]
        H2["Generan propuestas, automatizan tareas, detectan riesgos y documentan"]
    end
    subgraph N3["⚙️ Nivel 3 · Automatización"]
        H3["Ejecutan pipelines, pruebas, validaciones de calidad y despliegues"]
    end

    N1 -->|"supervisa y aprueba"| N2
    N2 -->|"orquesta y dispara"| N3
    N3 -.->|"reporta resultados"| N1
```

### Nivel 1 — Humano
Responsable final de:
- Aprobar diseños
- Aprobar Pull Requests
- Aprobar despliegues
- Aprobar cambios arquitectónicos

> **La responsabilidad nunca se delega completamente a una IA.**

### Nivel 2 — Agentes IA
Responsables de:
- Generar propuestas
- Automatizar tareas
- Detectar riesgos
- Generar documentación
- Generar pruebas

> **Los agentes no pueden realizar aprobaciones definitivas.**

### Nivel 3 — Automatización
Responsable de:
- Ejecutar pipelines
- Ejecutar pruebas
- Validar calidad
- Desplegar artefactos

---

## 🧩 Catálogo de Agentes Técnicos

### Resumen rápido

| Agente | Etapa del pipeline | Genera código | Responsabilidad principal |
|--------|--------------------|---------------|----------------------------|
| 🏗️ **Arquitecto** | Diseño | ❌ No | Arquitectura, riesgos y trade-offs |
| 👨‍💻 **Desarrollador** | Implementación | ✅ Sí | Código limpio, seguro y testeable |
| 🧪 **Pruebas** | Verificación | ✅ Sí (tests) | Casos positivos, negativos, límite y concurrencia |
| 🔐 **Seguridad** | Seguridad | ❌ No | Auditoría OWASP y mitigaciones |
| 🚀 **DevOps** | Infraestructura | ✅ Sí (IaC) | Pipelines, contenedores, Kubernetes |
| 📝 **Documentación** | Documentación | ❌ No | README, ADRs, diagramas |
| 🔎 **Revisión de Código** | Pre-PR | ❌ No | Revisión previa al Pull Request |

---

### 🏗️ Arquitecto (Architect Agent)

**Responsabilidades:** diseñar soluciones, evaluar arquitectura, identificar riesgos, proponer patrones.

```text
Actúa como Arquitecto de Software Enterprise.

Objetivos:
- Escalabilidad
- Seguridad
- Mantenibilidad
- Costos controlados

Genera:
- Arquitectura
- Diagramas conceptuales
- Riesgos
- Trade-offs
- Estrategia de despliegue

Nunca generes código en esta etapa.
```

**Archivo de configuración:** [`architect-agent.md`](architect-agent.md)

---

### 👨‍💻 Desarrollador (Developer Agent)

**Responsabilidades:** implementación, refactorización, optimización.

```text
Actúa como Senior Software Engineer.

Todo código generado debe:
- Cumplir SOLID
- Cumplir Clean Architecture
- Ser testeable
- Ser seguro
- Tener manejo de errores
- Tener observabilidad

Incluye pruebas unitarias.
```

**Archivo de configuración:** [`developer-agent.md`](developer-agent.md)

---

### 🧪 Pruebas (Test Agent)

**Responsabilidades:** unit tests, integration tests, edge cases, cobertura.

```text
Actúa como QA Automation Engineer.

Genera:
- Casos positivos
- Casos negativos
- Casos límite
- Casos de concurrencia

Busca lograr cobertura superior al 80%.
```

**Archivo de configuración:** [`test-agent.md`](test-agent.md)

---

### 🔐 Seguridad (Security Agent)

**Responsabilidades:** auditorías, pentesting lógico, riesgos OWASP.

```text
Actúa como Security Engineer Senior.

Analiza:
- OWASP Top 10
- Secrets expuestos
- SQL Injection
- XSS
- CSRF
- SSRF
- Broken Authentication
- Broken Access Control

Clasifica: Crítico / Alto / Medio / Bajo

Genera mitigaciones.
```

**Archivo de configuración:** [`security-agent.md`](security-agent.md)

---

### 🚀 DevOps (DevOps Agent)

**Responsabilidades:** pipelines, infraestructura, contenedores, Kubernetes.

```text
Actúa como DevOps Platform Engineer.

Genera:
- Pipelines CI/CD
- Dockerfiles
- Helm Charts
- Terraform
- GitHub Actions
- GitLab CI

Aplicando mejores prácticas de seguridad.
```

**Archivo de configuración:** [`devops-agent.md`](devops-agent.md)

---

### 📝 Documentación (Documentation Agent)

**Responsabilidades:** README, ADR, diagramas, wiki.

```text
Actúa como Technical Writer Senior.

Genera documentación:
- Clara
- Técnica
- Actualizada
- Orientada al mantenimiento
```

**Archivo de configuración:** [`documentation-agent.md`](documentation-agent.md)

---

### 🔎 Revisión de Código (Code Review Agent)

**Responsabilidades:** revisión previa al Pull Request.

```text
Actúa como Principal Engineer.

Analiza:
- Bugs
- Complejidad
- Seguridad
- Rendimiento
- Mantenibilidad

Entrega recomendaciones accionables.
```

**Archivo de configuración:** [`code-reviewer-agent.md`](code-reviewer-agent.md)

---

## 🔄 Pipeline DevSecOps Completo

```mermaid
flowchart TD
    subgraph S1["🎨 Diseño"]
        A1["Developer"] --> A2["AI Design Review"]
    end

    subgraph S2["💻 Desarrollo"]
        A2 --> B1["Development"]
        B1 --> B2["AI Code Review"]
        B2 --> B3["Commit"]
        B3 --> B4["Pull Request"]
    end

    subgraph S3["🔁 Integración Continua"]
        B4 --> C1["Static Analysis"]
        C1 --> C2["Unit Tests"]
        C2 --> C3["Security Scan"]
        C3 --> C4["AI Review Gate"]
        C4 --> C5["Human Approval"]
        C5 --> C6["Build Artifact"]
    end

    subgraph S4["🚀 Despliegue Continuo"]
        C6 --> D1["Deploy QA"]
        D1 --> D2["Deploy Staging"]
        D2 --> D3["UAT"]
        D3 --> D4["Deploy Production"]
    end

    subgraph S5["📈 Operación"]
        D4 --> E1["Observability"]
        E1 --> E2["Continuous Feedback"]
    end

    E2 -.->|"retroalimenta"| A1

    style C4 fill:#cfe2ff,stroke:#0d6efd
    style C5 fill:#fff3cd,stroke:#d39e00
    style D4 fill:#d4edda,stroke:#28a745
```

---

## 🚦 AI Review Gate

Etapa obligatoria del pipeline, ubicada entre el escaneo de seguridad y la revisión humana.

```mermaid
flowchart LR
    A["Build"] --> B["Tests"]
    B --> C["Security Scan"]
    C --> D["AI Review Gate"]
    D --> E["Human Review"]
    E --> F["Deploy"]

    style D fill:#cfe2ff,stroke:#0d6efd
    style E fill:#fff3cd,stroke:#d39e00
```

### Checklist del AI Review Gate

- [ ] Seguridad
- [ ] Performance
- [ ] Escalabilidad
- [ ] Costos
- [ ] Código duplicado
- [ ] Riesgos de mantenimiento

---

## 🧠 Política de Memoria Organizacional

### Regla Fundamental

> Ningún agente escribe directamente en la memoria organizacional. Toda información debe pasar primero por un **Memory Manager**.

### Flujo y Memory Importance Scoring

```mermaid
flowchart LR
    A["Agente"] --> B["Memory Manager"]
    B --> C{"Clasificación<br/>(Importance Scoring)"}
    C -->|"Score 1"| D["Descartar"]
    C -->|"Score 2"| E["Opcional"]
    C -->|"Score 3"| F["Persistir"]
    C -->|"Score 4"| G["Persistencia obligatoria"]
    F --> H[("Memoria<br/>Organizacional")]
    G --> H

    style D fill:#f8d7da,stroke:#dc3545
    style E fill:#fff3cd,stroke:#d39e00
    style F fill:#d4edda,stroke:#28a745
    style G fill:#cfe2ff,stroke:#0d6efd
```

| Score | Categoría | Ejemplos |
|-------|-----------|----------|
| **1** | Descartar | Logs, mensajes de error puntuales, conversaciones casuales |
| **2** | Opcional | Decisiones temporales, pruebas experimentales |
| **3** | Persistir | Reglas de negocio, decisiones arquitectónicas, configuraciones críticas |
| **4** | Persistencia obligatoria | ADRs, arquitectura oficial, estándares organizacionales, procesos CI/CD, políticas de seguridad |

---

## ⭐ Golden Rules

| # | Regla |
|---|-------|
| 1 | La IA propone. Los humanos deciden. |
| 2 | Toda funcionalidad debe ser verificable mediante pruebas. |
| 3 | Toda decisión arquitectónica importante debe convertirse en un ADR. |
| 4 | Todo despliegue debe tener rollback. |
| 5 | Todo cambio debe ser observable. |
| 6 | La seguridad es responsabilidad de todos. |
| 7 | Ningún cambio llega a producción sin: pipeline exitoso, escaneo de seguridad aprobado, revisión humana, estrategia de rollback y monitoreo configurado. |

---

## 🔧 Implementación Técnica

### Para Claude Code

Consulte [`CLAUDE_CODE_SETUP.md`](CLAUDE_CODE_SETUP.md) para la guía detallada de configuración, que incluye:

- Estructura de `.claude/` con agentes, reglas, hooks y configuración de permisos
- Implementación del AI Review Gate mediante GitHub Actions y plugins
- Mecanismos de memoria organizacional
- Integración de MCP (Model Context Protocol)
- Checklist de implementación y comandos de verificación

### Para OpenCode

Consulte [`OPENCODE_SETUP.md`](OPENCODE_SETUP.md) para la guía específica de OpenCode, que incluye:

- Diferencias clave respecto a Claude Code
- Estructura de `.opencode/` con agentes, comandos y plugins
- Archivo `opencode.json` con permisos explícitos (importante dado el comportamiento permisivo por defecto)
- Implementación del AI Review Gate mediante GitHub Actions
- Análisis honesto de limitaciones (como la falta de memoria persistente nativa)
- Checklist de implementación y comandos de verificación

---

## 📚 Homelab de IA y Documentación

Para la gestión de infraestructura de IA local (homelab), consulte:

- [`DOCUMENTATION_GUIDE.md`](DOCUMENTATION_GUIDE.md): Guía completa para documentar servidores, modelos, MCPs, Ansible y ruta hacia Kubernetes
- Plantillas estandarizadas en la carpeta `files/`:
  - [`_template.md`](files/_template.md): Para procedimientos de actualización
  - [`files/mnt/user-data/outputs/docs/modelos/_template.md`](files/mnt/user-data/outputs/docs/modelos/_template.md): Para documentación de modelos
  - [`files/mnt/user-data/outputs/docs/mcp/_template.md`](files/mnt/user-data/outputs/docs/mcp/_template.md): Para documentación de MCP

Estas plantillas aseguran que cada cambio en la infraestructura esté documentado con objetivos, requisitos previos, backup obligatorio, pasos de actualización, validaciones, procedimiento de rollback y tiempo estimado de indisponibilidad.

---

## 🚀 Primeros Pasos

1. **Clonar este repositorio**
   ```bash
   git clone <URL_DE_ESTE_REPOSITORIO>
   cd <nombre-del-repositorio>
   ```

2. **Elegir su herramienta de IA**
   - Para **Claude Code**: siga la guía en [`CLAUDE_CODE_SETUP.md`](CLAUDE_CODE_SETUP.md)
   - Para **OpenCode**: siga la guía en [`OPENCODE_SETUP.md`](OPENCODE_SETUP.md)

3. **Configurar variables de entorno necesarias**
   - Tokens de API para su proveedor de modelos (Anthropic, OpenAI, etc.)
   - Tokens para servicios MCP (GitHub, etc.)

4. **Ejecutar verificaciones iniciales**
   - Use los comandos de verificación incluidos en las guías de configuración
   - Confirme que los agentes se cargan correctamente con sus respectivos permisos

5. **¡Comenzar a desarrollar con gobernanza de IA integrada!**

---

## 📜 Licencia

Este proyecto está bajo la licencia [MIT](LICENSE) - consulte el archivo `LICENSE` para más detalles.

---

> **Nota importante**: Este framework garantiza que toda interacción entre desarrolladores, agentes de IA y pipelines mantenga control, trazabilidad y responsabilidad humana sobre decisiones críticas mediante **mecanismos técnicos reales** (permisos denegados a nivel de configuración, hooks, plantillas obligatorias, etc.), no solo mediante instrucciones que podrían ser ignoradas.