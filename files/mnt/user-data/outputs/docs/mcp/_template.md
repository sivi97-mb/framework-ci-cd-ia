# MCP: [Nombre]

> Copia este archivo como `docs/mcp/[nombre-mcp].md` y agrega una fila en `docs/mcp/catalogo-mcp.md` al terminar.

## Propósito

¿Qué le da este MCP a los agentes que no tenían antes?

## Requisitos

- [ ] Versión mínima de Node/Python/runtime:
- [ ] Cuenta o API key del servicio externo (si aplica):
- [ ] Acceso de red necesario:

## Variables de entorno

| Variable | Descripción | Obligatoria | Dónde se obtiene |
|---|---|---|---|
| `EXAMPLE_TOKEN` | | Sí/No | |

## Configuración

```json
{
  "mcpServers": {
    "[nombre]": {
      "type": "stdio",
      "command": "...",
      "args": [],
      "env": {}
    }
  }
}
```

> Si este MCP se usa con Claude Code u OpenCode, refleja esta misma configuración en `.mcp.json` / `opencode.json` (ver `CLAUDE_CODE_SETUP.md` / `OPENCODE_SETUP.md`). No la dupliques con valores distintos entre ambos lugares.

## Permisos

¿Qué puede hacer este MCP? ¿Qué **no** puede hacer?

- Lectura:
- Escritura:
- Ejecución:

## Autenticación

¿Cómo se autentica? ¿Dónde vive el secreto? (nunca en este documento ni en el repo en texto plano)

## Docker Compose

```yaml
# si el MCP corre como contenedor
services:
  mcp-[nombre]:
    image:
    environment:
      -
```

## Ejemplos de uso

```text
[prompt de ejemplo que un agente usaría para invocar este MCP]
```

## Casos de uso

-
-

## Riesgos de seguridad

| Riesgo | Severidad | Mitigación |
|---|---|---|
| | Crítico / Alto / Medio / Bajo | |

## Procedimiento de actualización

Sigue la plantilla en `docs/actualizaciones/_template.md`; referencia aquí el archivo específico una vez creado: `docs/actualizaciones/mcps.md`.

## Procedimiento de eliminación

1. Deshabilitar el servidor en `.mcp.json` / `opencode.json` y reiniciar agentes
2. Revocar credenciales/tokens asociados
3. Eliminar la fila correspondiente en `docs/mcp/catalogo-mcp.md`

---

**Estado:** 🟢 Activo / 🟡 En prueba / 🔴 Deprecado · **Fecha de incorporación:** `YYYY-MM-DD` · **Responsable:** `[nombre]`
