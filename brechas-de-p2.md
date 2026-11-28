# Brechas de P2 (planificar) — qué cubren hoy MCA y el dashboard, y qué no

> Revisión de código en el servidor de dev (solo lectura, 2026-11-28): `schema.prisma`, `STATUS.md` y specs canónicas de backend, frontend y agentes. **No es prueba en vivo:** confirma que algo existe y está conectado, no que funcione con datos reales.
> Alcance: P2 de la Solución del canvas: *"Planificar la organización con acompañamiento de IA: estructura, roles, objetivos, metas, indicadores, procesos e iniciativas"*.
> Estados: **Cubierto** · **Parcial** · **Falta** · **Sin verificar**. Documento de trabajo: las Definiciones y el canvas solo llevan la línea de estado resumida.
> Hermanos: [lean-canvas-tresiclos.md](./lean-canvas-tresiclos.md) §4 · [capacidades-de-tresiclos.md](./capacidades-de-tresiclos.md) · [doc-finales/definiciones-estrategicas.md](./doc-finales/definiciones-estrategicas.md)

## 1. Elemento por elemento

| Elemento de P2 | Estado | Qué lo cubre hoy (evidencia) | Qué falta o limita |
|---|---|---|---|
| Estructura | **Cubierto** | Árbol organizacional: departamentos y roles (`Department`, `OrganizationalRole`, `UserRoleAssignment`); `/admin/org-structure` y `/settings/org-structure` | Sin verificar con una organización real |
| Roles | **Cubierto** | Roles con jerarquía, ligados a actividades y con tablero por defecto por rol (`OrganizationalRole` → `AnalysisDashboard`) | — |
| Procesos | **Cubierto** | Diseñador de procesos versionado (`Process`, `ProcessVersion`, `/settings/process-designer`) | — |
| Indicadores | **Cubierto, con salvedad** | MCA: indicadores `lag`/`lead`/`equilibrio` por iniciativa, medidos sobre un **proceso** o una etapa (`metric_process_id`, `metric_stage_id`), con mediciones (`McaMedicion`) manuales o `api_interna` (Oleada 12.5 Done). Centro de Análisis: catálogo de métricas (`AnalysisMetricDefinition`) ligado a indicadores MCA | Las fuentes externas (ERP) como `metric_set` están fuera de alcance; la tool `consultar_metricas` para el agente sigue en Backlog; lo medido a mano depende de quien lo cargue |
| Iniciativas | **Cubierto** | MCA: iniciativa (`McaIniciativa`: brecha, hipótesis, perspectivas, cadencia, duración) y mejora con ciclo de 10 estados, actas y acciones acordadas; UI en `/mca/iniciativas`, `/mca/ejecucion`, `/mca/cierre` | — |
| Metas | **Parcial** | Meta numérica por indicador en la mejora (`meta_valor`) y en el catálogo de métricas, con límites y semáforo (QB-10/11); **metas comerciales MVP** (D-205): cuotas por proceso, agente y mes, con pantalla `/dashboard/sales-quotas` y columnas Meta/% en tableros | Las metas existen para mejoras y para ventas; no hay una meta de proceso genérica ni metas que cuelguen de un objetivo |
| Objetivos | **Parcial** | Se **visualizan en el dashboard** (confirmado por el fundador) como indicadores contra meta con semáforo. La iniciativa MCA hace de objetivo de mejora: `duracion_objetivo` (alcanzar y cerrar / mantener siempre) y 7 perspectivas | **No hay una entidad "objetivo" ni "estrategia" en el modelo** (ningún modelo con ese nombre en `schema.prisma`). El objetivo es hoy una iniciativa o un indicador con meta, no un nivel propio del que cuelguen metas, procesos e iniciativas |
| Acompañamiento de IA | **Parcial** | `agente_mejora_continua` y Koda: consultan y crean iniciativas, leen mejoras, registran hallazgos y actas; la persona confirma | Sin agente de planificación; el agente no muta el estado de la mejora (D-MCA-17, fuera de alcance); no propone la estrategia ni los objetivos |

## 2. Lo que queda fuera, por diseño

- **Módulo estratégico (BSC / planeación corporativa):** el spec de MCA lo declara **fuera de alcance** (D-MCA-21: "dominio distinto"). Se retiraron además `contexto_estrategico` y el JSON `objetivo` de las mejoras (D-MCA-98).
- **Perspectivas:** las iniciativas llevan 7 perspectivas (las 4 de Kaplan y Norton más ejecución, riesgo e innovación). Etiquetan, no construyen un mapa estratégico.
- Consecuencia: lo que falta de P2 es **el nivel de arriba** (plan estratégico y objetivos como entidad, con cascada a metas, procesos e iniciativas) y el **agente que acompañe esa planificación**.

## 3. Lectura

- De los 7 elementos que define P2, **5 están cubiertos** (estructura, roles, procesos, indicadores con salvedad, iniciativas) y **2 parciales** (metas, objetivos). Ninguno falta del todo.
- La conexión proceso → indicador → meta → mejora **existe hoy** vía MCA. No existe el origen estratégico de esas metas.
- El dashboard permite ver objetivos y metas con semáforo, pero sobre entidades que no son "objetivos": quien los define lo hace fuera del modelo o como indicadores.

## 4. Sin verificar (para el fundador)

- Que el dashboard muestre los "objetivos" tal como los usa el fundador, con datos reales (se tomó de su palabra).
- Qué hace exactamente `/mca/iniciativas` con una organización completa (revisión de código, no de pantalla).
- Si los agentes ya pueden ayudar a *definir* indicadores y metas (hoy se vio solo crear iniciativas y leer mejoras).

**Última actualización:** 2026-11-28
