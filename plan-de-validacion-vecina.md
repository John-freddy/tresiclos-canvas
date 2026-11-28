# Qué probar en Vecina Inmobiliaria

> Lista resumida de lo que debe demostrarse en Vecina (cliente de validación) con TRESICLOS para que se cumplan las promesas del Lean Canvas y de las Definiciones estratégicas.
> Estado: se parte de lo verificado el 2026-11-28 (código del servidor dev, sin pruebas en vivo). Nada está probado todavía en una operación real.
> Estados: **Por probar** (existe en dev) · **Por construir** (no existe o está bloqueado).
> ✏️ **Por completar por el fundador:** umbrales de éxito (columna *Criterio*), métricas y responsable de la línea base (#14), fechas y regla de decisión. Se marcan con `[ ]`.
> Hermanos: [lean-canvas-tresiclos.md](./lean-canvas-tresiclos.md) · [doc-finales/definiciones-estrategicas.md](./doc-finales/definiciones-estrategicas.md) · [brechas-de-p2.md](./brechas-de-p2.md)

## A. Ejecutar (P1: "ejecuta")

| # | Qué probar | Criterio de éxito | Estado |
|---|---|---|---|
| 1 | Procesos de Vecina modelados, con casos reales, responsables, plazos e historial | Operación real corriendo en TRESICLOS | Por probar |
| 2 | Agentes atendiendo casos reales (WhatsApp) con permisos acotados | % de casos cerrados por la IA sin traspaso | Por probar |
| 3 | Traspaso a una persona en los casos especiales, sin perder el caso | Casos caídos antes y después | Por probar |
| 4 | El motor ejecuta actividades por agente (`ai_task`) | Actividad completada por agente dentro del proceso | **Por construir** (Blocked) |

## B. Planificar (P2)

| # | Qué probar | Criterio de éxito | Estado |
|---|---|---|---|
| 5 | Estructura, roles y procesos de Vecina cargados y en uso | Organigrama y roles reales con tablero por rol | Por probar |
| 6 | Objetivos, metas e indicadores visibles en el dashboard con datos reales | La dirección los consulta y los entiende | Por probar (confirmar con datos reales) |
| 7 | Un proceso ligado a un indicador y a una meta, y la estrategia moviendo la operación | Meta con semáforo alimentada por la operación | Por probar |
| 8 | Plan estratégico como entidad y agente de planificación | Objetivos de los que cuelgan metas, procesos e iniciativas | **Por construir** |

## C. Aprender (P3: "aprende")

| # | Qué probar | Criterio de éxito | Estado |
|---|---|---|---|
| 9 | Ciclo completo de mejora: hallazgo, acción, acta confirmada y efecto medido | Un indicador que se mueve tras la mejora | Por probar |
| 10 | Indicadores con datos reales | Cuántos se alimentan solos (hoy a mano) | Por probar |
| 11 | Voz del cliente al cierre (D-135) y mejora proactiva ("viene a buscarte") | El sistema propone la mejora sin que se pida | **Por construir** (solo spec) |

## D. Control y trazabilidad (transversal)

| # | Qué probar | Criterio de éxito | Estado |
|---|---|---|---|
| 12 | Cada decisión del agente se reconstruye: quién, qué, por qué y con qué permiso | Auditoría de casos reales sin huecos | Por probar |
| 13 | La dirección se entera a tiempo de un caso caído | Tiempo hasta enterarse, sin perseguir a nadie | Por probar |

## E. Que el conjunto importa

| # | Qué probar | Criterio de éxito | Estado |
|---|---|---|---|
| 14 | **Línea base de Vecina antes de TRESICLOS:** tiempo de ciclo por caso (métrica principal), casos caídos, tiempo de primera respuesta y horas de coordinación | Números del "antes" registrados | **Por hacer primero** (no existe) |
| 15 | Costo y esfuerzo de armar lo mismo con CRM, n8n o Zapier y agentes; incluir Camunda, Pega, ServiceNow y Zoho Creator, que el informe no examinó | Tabla comparada con fuente (verificado / del fundador) | Por hacer |
| 16 | Vecina cambia cómo opera y depende del sistema | Costo de cambio real al dejarlo | Por probar |
| 17 | Costo de IA por caso y por usuario | Margen cubierto en el rango de US$10–20 por usuario | Por medir |
| 18 | Esfuerzo de puesta en marcha por cliente: horas y semanas de configuración, y quién las hace | Un cliente nuevo arranca sin depender del fundador. Umbral: [ ] | Por medir |
| 19 | **Mejora medida frente a la línea base:** tiempo de ciclo por caso y casos caídos, antes y después | Mejora sobre la línea base igual o mayor al umbral: [ ] | Por probar (depende de #14) |
| 20 | **Ciclo completo con un mismo caso:** meta → proceso → caso → hallazgo → mejora → indicador movido | La cadena se reconstruye de punta a punta sin datos cargados a mano | Por probar |

## Condiciones previas (antes de usar datos reales)

1. **Ambientes:** producción y desarrollo separados. Hoy solo existe desarrollo, y `/opt/tresiclos/prod` requiere aprobación explícita por acción y ruta.
2. **Revisión de seguridad:** correr `workflows/CLAUDE_SECURITY_REVIEW_WORKFLOW.md` (multi-tenancy, auth, datos de usuario) y reportar hallazgos con severidad antes de pasar de datos de prueba a reales.
3. **Datos personales:** autorización y base legal para tratar los datos de los clientes de Vecina (Ley 1581), y reglas de Meta para WhatsApp.

## Línea base de Vecina (#14) ✏️

| Métrica | Quién la registra | Cada cuánto | Desde |
|---|---|---|---|
| **Tiempo de ciclo por caso** (apertura a cierre; principal) | [ ] | [ ] | [ ] |
| Casos caídos: % sin acción en N días (N = [ ]) | [ ] | [ ] | [ ] |
| Tiempo de primera respuesta | [ ] | [ ] | [ ] |
| Horas de coordinación (registro de dos semanas) | [ ] | [ ] | [ ] |

Sin sistema previo, el "antes" se reconstruye de los últimos 30–50 casos de un proceso (WhatsApp, Excel, correos) y se marca como *estimado*. "Caído" y "cierre" deben significar lo mismo antes y después. Proceso de Vecina a medir primero: [ ].

## Cómo se atribuye el efecto (#9)

- Se compara un periodo antes y uno después de la mejora, de duración comparable y con los mismos procesos.
- Se anota qué más cambió en ese periodo (personas, campañas, temporada, precios) para descartarlo o declararlo.
- Una mejora cuenta solo si el indicador se mueve y la mejora quedó registrada antes del cambio. Duración del ciclo: [ ] semanas.

## Sesgo de Vecina

Vecina es una operación propia: el resultado puede leerse como autoverificado. Para mitigarlo, las métricas las registra alguien distinto de quien configura TRESICLOS, la línea base se congela antes de empezar y el siguiente paso es un segundo caso con otra empresa.

## Calendario y regla de decisión ✏️

| Bloque | Responsable | Fecha de revisión |
|---|---|---|
| Condiciones previas | [ ] | [ ] |
| Línea base (#14) | [ ] | [ ] |
| A, B y C | [ ] | [ ] |
| Construir lo bloqueado (#4, #8, #11) | [ ] | [ ] |
| Comparación y costos (#15–18) | [ ] | [ ] |

**Regla de decisión:** [ ] qué resultado significa *seguir*, cuál *ajustar* y cuál *parar*. Sin esto cualquier resultado se puede leer a favor.

## Lo que Vecina no puede probar

Va a entrevistas y a un segundo cliente: que el mercado paga, que otra empresa lo adopta sin el fundador, y el segmento de medianas de 51 a 200 trabajadores. Vecina prueba que funciona, no que el mercado paga.

## Orden sugerido

1. **14 primero:** sin línea base no hay resultado que mostrar.
2. **A, B y C** con lo que ya existe (1–3, 5–7, 9–10, 12–13), tras las condiciones previas.
3. **Construir lo bloqueado** (4, 8, 11) y luego probarlo.
4. **15–18** en paralelo, como evidencia para entrevistas.
5. **19 y 20** al final, cuando A, B y C estén probados: son las que muestran el resultado y el ciclo completo.

**Última actualización:** 2026-11-28
