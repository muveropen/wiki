# Investigación autónoma de IA

## Definición
Enfoque donde agentes de IA realizan ciclos de experimentación, aprendizaje y mejora sin intervención humana constante, aplicando el método científico de forma automática.

## Explicación Detallada
La investigación autónoma de IA implica crear sistemas donde los agentes de IA pueden:
1. Formular hipótesis sobre mejoras en modelos o algoritmos
2. Diseñar y ejecutar experimentos para probar esas hipótesis
3. Evaluar resultados usando métricas predefinidas
4. Aprender de los resultados y generar nuevas hipótesis
5. Iterar continuamente en ciclos de mejora

En el caso de karpathy/autoresearch, el agente:
- Modifica el archivo `train.py` (código de entrenamiento de LLM)
- Ejecuta entrenamiento por un tiempo fijo (5 minutos)
- Evalúa el resultado usando val_bpb (validation bits per byte)
- Decide si mantener o descartar los cambios basándose en la mejora
- Repite el ciclo autónomamente

## Fuentes de Referencia
- [[fuentes/2026-04-09_karpathy-autoresearch.md]] (implementación práctica)

## Conceptos Relacionados
- Similar a: [[AutoML]], [[Optimización bayesiana]]
- Opuesto a: [[Investigación manual de IA]]
- Parte de: [[Sistemas de IA autoreproductivos]], [[MLOps avanzado]]

## Aplicaciones
- Optimización de hiperparámetros y arquitecturas de modelos
- Descubrimiento de nuevas técnicas de entrenamiento
- Exploración de espacios de soluciones demasiado grandes para búsqueda manual
- Investigación continua durante períodos de baja actividad humana (noche, fines de semana)

## Notas
Requiere definir claramente:
- Espacio de búsqueda (qué puede modificar el agente)
- Métrica de evaluación objetiva
- Presupuesto de recursos (tiempo, computación)
- Mecanismos de seguridad para evitar cambios destructivos