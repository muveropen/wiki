# Resumen: karpathy/autoresearch: AI agents running research on single-GPU nanochat training automatically

**Tipo:** Repositorio de GitHub / Herramienta de Investigación IA
**Fecha de ingesta:** 2026-04-09
**Fuente original:** `[[fuentes_originales/2026-04-09_karpathy-autoresearch/karpathyautoresearch AI agents running research on single-GPU nanochat training automatically.md]]`
**URL original:** https://github.com/karpathy/autoresearch
**Autor:** @karpathy (Andrej Karpathy)

## Puntos Clave
- Sistema de investigación autónoma donde agentes de IA mejoran código de entrenamiento de LLM durante la noche
- El agente modifica solo `train.py`, entrena por 5 minutos fijos, evalúa resultados y decide qué cambios conservar
- Métrica de evaluación: val_bpb (validation bits per byte) - cuanto menor, mejor
- Diseñado para ser ejecutado en una sola GPU NVIDIA (H100 probado)
- El agente humano solo modifica `program.md` para dar instrucciones iniciales

**Entidades mencionadas:** [[Andrej Karpathy]], [[nanochat]], [[Muon optimizer]], [[AdamW optimizer]], [[TinyStories dataset]]
**Conceptos relacionados:** [[Investigación autónoma de IA]], [[AutoML]], [[Optimización de hiperparámetros]], [[Entrenamiento de LLM eficiente]], [[Agentes de IA autoreproductivos]]

## Notas
Este representa una metodología interesante para aplicar en proyectos personales de IA: en lugar de ajustar manualmente hiperparámetros y arquitecturas, crear un sistema donde un agente de IA explore el espacio de soluciones autónomamente durante períodos definidos (como overnight). Es particularmente relevante para experimentar con LLMs en recursos computacionales limitados.

El enfoque de "un solo archivo para modificar" (train.py) hace que sea fácil de revisar y entender los cambios realizados por el agente.
El presupuesto de tiempo fijo (5 minutos) permite comparaciones justas entre experimentos independientemente de los cambios arquitectónicos realizados.

Para adaptar a plataformas con menos recursos computacionales, se sugiere:
1. Usar datasets de menor entropía como TinyStories
2. Reducir vocab_size progresivamente 
3. Disminuir MAX_SEQ_LEN y EVAL_TOKENS
4. Reducir DEPTH (complejidad del modelo)
5. Usar WINDOW_PATTERN simple "L"
6. Reducir TOTAL_BATCH_SIZE manteniendo potencias de 2