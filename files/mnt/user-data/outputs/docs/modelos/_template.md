# Modelo: [Nombre]

> Copia este archivo como `docs/modelos/[nombre-modelo].md` y agrega una fila en `docs/modelos/catalogo.md` al terminar.

## Proveedor

## Licencia

## Tamaño

- Parámetros:
- Tamaño en disco (cuantizado):

## Cuantización

| Variante | VRAM requerida | Calidad relativa | Cuándo usarla |
|---|---|---|---|
| Q4_K_M | | | |
| Q8_0 | | | |
| FP16 | | | |

## Contexto máximo

## VRAM requerida

## RAM recomendada

## Casos de uso

-
-

## Rendimiento

| Métrica | Valor | Hardware |
|---|---|---|
| Tokens/s (generación) | | |
| Tiempo a primer token | | |

## Benchmark interno

Referencia al archivo en `benchmarks/` con los resultados completos: `benchmarks/[nombre-modelo]-YYYY-MM-DD.md`

## Configuración de LiteLLM

```yaml
model_list:
  - model_name:
    litellm_params:
      model:
```

## Configuración de Ollama o vLLM

```bash
# Ollama
ollama pull [modelo]

# o vLLM
```

## Prompt recomendado

```text
[system prompt o plantilla recomendada para este modelo]
```

## Parámetros óptimos

| Parámetro | Valor recomendado |
|---|---|
| temperature | |
| top_p | |
| max_tokens | |

## Fecha de incorporación

`YYYY-MM-DD`

## Responsable

`[nombre]`
