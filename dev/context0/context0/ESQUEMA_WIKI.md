# Esquema para Wiki de LLM - Enfoque en Proyectos y Desarrollo IA

Este documento define la estructura y flujos de trabajo para la wiki generada por LLM, optimizada para seguimiento de proyectos tecnológicos y desarrollos en IA.

## Estructura de Directorios

```
/fuentes_originales/        # Documentos fuente inmutables (artículos, PDFs, clips web, etc.)
/wiki_generada/             # Archivos Markdown generados por el LLM
  index.md                  # Catálogo de contenido de la wiki
  log.md                    # Registro cronológico de actividades
  proyectos/                # Seguimiento de proyectos personales y profesionales
  ia_novedades/             # Últimas novedades y avances en IA
  herramientas/             # Catálogo de herramientas y tecnologías
  resumenes_diarios/        # Resúmenes de actividades diarias
  entidades/                # Páginas de entidades (personas, organizaciones, lugares)
  conceptos/                # Páginas de conceptos temáticos (IA, programación, etc.)
  fuentes/                  # Resúmenes de fuentes originales
  sintesis/                 # Páginas de síntesis y análisis
  comparaciones/            # Comparaciones entre enfoques, herramientas, etc.
  buenas_practicas/         # Documentación de mejores prácticas aprendidas
```

## Convenciones de Nomenclatura

- Archivos en minúsculas con guiones bajos: `nombre_del_archivo.md`
- Enlaces internos usando doble corchetes: `[[Nombre de la página]]`
- Fechas en formato ISO: `YYYY-MM-DD`
- Encabezado YAML opcional en cada página para metadata

## Flujos de Trabajo

### 1. Ingestión de Fuentes y Registro Diario
Al agregar una nueva fuente o registro diario:
1. LLM lee la fuente completa o el resumen del día
2. Extrae puntos clave, entidades, conceptos, herramientas y relaciones relevantes
3. Clasifica el contenido según su naturaleza:
   - **Proyectos**: Actualiza `/wiki_generada/proyectos/` con avances, decisiones y bloqueos
   - **IA Novedades**: Actualiza `/wiki_generada/ia_novedades/` con papers, releases y tendencias
   - **Herramientas**: Actualiza `/wiki_generada/herramientas/` con nuevas tecnologías descubiertas
   - **Resúmenes Diarios**: Crea entrada en `/wiki_generada/resumenes_diarios/` con fecha y actividades
   - **Fuentes**: Crea/actualiza resumen en `/wiki_generada/fuentes/`
4. Crea/actualiza páginas de entidades y conceptos relevantes
5. Actualiza `/wiki_generada/index.md`
6. Añade entrada a `/wiki_generada/log.md`

### 2. Consulta Específica por Dominio
Según el tipo de pregunta, el LLM consulta áreas específicas:
- **Sobre proyectos**: Consulta principalmente `proyectos/` y `resumenes_diarios/`
- **Sobre IA**: Consulta principalmente `ia_novedades/` y `conceptos/` relacionados con IA
- **Sobre herramientas**: Consulta principalmente `herramientas/` y `buenas_practicas/`
- **Sobre decisiones técnicas**: Consulta múltiples áreas y genera síntesis en `sintesis/` o `comparaciones/`
3. Lee las páginas identificadas
4. Sintetiza respuesta con citas específicas
5. Opcionalmente archiva la respuesta como nueva página según su categoría

### 3. Seguimiento de Proyectos y Tendencias
El LLM ayuda a mantener:
- **Estado de proyectos**: Actualizando avances, bloqueos y próximos pasos
- **Tendencias de IA**: Identificando patrones en las novedades ingesta
- **Herramientas evaluadas**: Manteniendo un registro de pros/contras de herramientas probadas
- **Buenas prácticas aplicadas**: Documentando qué funcionó y qué no en cada contexto
- **Conexiones entre dominios**: Detectando cómo avances en IA aplican a tus proyectos específicos

### 4. Mantenimiento Periódico
El LLM debe revisar:
- Proyectos estancados o sin actualizaciones recientes
- Contradicciones entre páginas (especialmente en buenas prácticas)
- Herramientas mencionadas pero sin página propia de evaluación
- Conceptos de IA importantes sin página explicativa
- Actualizar información obsoleta con fuentes más recientes
- Identificar oportunidades de aplicar nuevas herramientas o técnicas IA en proyectos activos

## Formato de Páginas

### Página de Fuente
```
# Resumen: [Título de la Fuente]

**Tipo:** [Artículo/Libro/Podcast/etc.]
**Fecha de ingesta:** YYYY-MM-DD
**Fuente original:** `[[fuentes_originales/ruta/al/archivo]]`

## Puntos Clave
- Punto 1
- Punto 2

**Entidades mencionadas:** [[Entidad 1]], [[Entidad 2]]
**Conceptos relacionados:** [[Concepto A]], [[Concepto B]]

## Notas
[Observaciones del LLM sobre la fuente]
```

### Página de Entidad
```
# [Nombre de la Entidad]

**Tipo:** [Persona/Organización/Lugar/etc.]

## Descripción
[Breve descripción de la entidad]

## Apariciones en Fuentes
- [[Fuente 1]] (punto clave específico)
- [[Fuente 2]] (punto clave específico)

## Relaciones
- Relacionado con: [[Entidad Relacionada]]
- Mencionado en contexto de: [[Concepto Relacionado]]

## Notas
[Información adicional relevante]
```

### Página de Concepto
```
# [Nombre del Concepto]

## Definición
[Definición clara y concisa]

## Explicación Detallada
[Desarrollo del concepto con ejemplos]

## Fuentes de Referencia
- [[Fuente 1]] (explicación en sección X)
- [[Fuente 2]] (aplicación en caso Y)

## Conceptos Relacionados
- Similar a: [[Concepto Similar]]
- Opuesto a: [[Concepto Opuesto]]
- Parte de: [[Concepto Más Amplio]]

## Aplicaciones
[Aplicaciones prácticas o teóricas del concepto]

## Notas
[Debates abiertos, evoluciones recientes, etc.]
```

## Archivo Index.md
```
# Índice de la Wiki

Última actualización: YYYY-MM-DD
Total de fuentes ingeridas: X
Total de páginas: Y

## Fuentes
- [[fuentes/resumen_del_articulo_1]]
- [[fuentes/resumen_del_libro_2]]

## Entidades
- [[entidades/nombre_de_persona]]
- [[entidades/nombre_de_organizacion]]

## Conceptos
- [[conceptos/nombre_del_concepto_1]]
- [[conceptos/nombre_del_concepto_2]]

## Síntesis y Análisis
- [[sintesis/analisis_del_tema]]
- [[comparaciones/comparacion_enfoques]]
```

## Archivo Log.md
```
## [YYYY-MM-DD] ingest | Título de la Fuente
- Procesada y añadida a la wiki
- Actualizadas N páginas de entidades
- Actualizadas M páginas de conceptos
- Añadida página de resumen

## [YYYY-MM-DD] query | Pregunta realizada
- Pregunta: [texto de la pregunta]
- Páginas consultadas: [lista]
- Respuesta generada y [archivada/no archivada]

## [YYYY-MM-DD] review | Revisión de mantenimiento
- Revisadas X páginas para consistencia
- Resueltas Y contradicciones
- Actualizadas Z páginas con información nueva
```