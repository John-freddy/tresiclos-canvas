# Definiciones estratégicas de TRESICLOS

> Hoja "Definiciones Estrategicas" del Google Sheet del canvas: lleva solo lo que **no** está en la hoja "Lean Canvas" (secciones 0, 1, 2, 15 y 16: espíritu, Golden Circle, identidad como empresa y como producto, tesis y principios; columnas sección, definición, estado/origen). Las secciones 3 a 14 viven en el canvas; aquí se conservan como documento final con referencias. Si cambia una definición de 1 o 2, se actualiza también en la hoja.

## 0. Espíritu de TRESICLOS

TRESICLOS está hecho para que una empresa pueda ser **atendida por inteligencia artificial y asistida por personas**. La empresa modela sus procesos; sobre ellos se ponen agentes de IA hasta donde se pueda, de modo que solo los casos especiales lleguen a una persona. Antes de la operación, la IA ayuda a la dirección a construir sus planes estratégicos, que derivan en procesos y metas; después acompaña la ejecución y la revisión en tiempo real: le responde a la dirección y apoya a las personas de la operación. No se logra de la noche a la mañana: requiere trabajo con cada empresa.

*Estado: es la dirección de la plataforma, no la promesa de hoy. Existen el motor de procesos, los casos, los agentes por conversación y el traspaso a personas; faltan la ejecución por agente dentro del motor (`ai_task`, Blocked) y la planificación estratégica (P2, parcialmente cubierta). Estado técnico verificado el 2026-11-04 y revisado el 2026-11-28 (commits y código del servidor dev, sin arranque ni pruebas; sin cambios en `ai_task` ni en planificación).*

⚠️ **Hipótesis de diferencia (por validar):** TRESICLOS no pretende hacer algo que nadie más haga; la diferencia propuesta es **el conjunto y la forma**: estrategia, procesos, agentes y personas, indicadores y mejora comparten un solo modelo, con permisos acotados, traspaso a personas, trazabilidad y aprendizaje de cada caso, para medianas y en español. Cada pieza por separado ya se consigue ([`evidencia-de-mercado.md`](../evidencia-de-mercado.md) §9; informe de la investigación del 2026-11-28, [`reports/`](../reports/)). "La IA atiende y las personas ven las excepciones" ya es un patrón común: la diferencia, si existe, está en reunirlo todo y en cómo se hace.

---

## 1. Golden Circle

### WHY — Por qué existimos

Creemos que actualmente todas las organizaciones tienen la posibilidad de desarrollar la capacidad de conectar sus aspiraciones estratégicas con su operación cotidiana y, a partir de esa integración, construir organizaciones capaces de prosperar y perdurar en el tiempo.

### HOW — Cómo lo hacemos

Conectamos la dirección estratégica con la operación cotidiana a través de la gestión de procesos, facilitando el acceso a los conocimientos, metodologías y recursos que permiten a las organizaciones convertir su aprendizaje en mejoras reales y sostenibles de su funcionamiento.

### WHAT — Qué hacemos

Nuestra contribución se materializa a través de tres grandes componentes:

- Desarrollo y divulgación de conocimiento.
- Construcción de entornos de experimentación y demostración empresarial.
- Desarrollo de soluciones tecnológicas.

En su componente tecnológico:

Contribuimos a construir organizaciones capaces de mantener la coherencia entre sus aspiraciones estratégicas y su operación cotidiana mediante soluciones tecnológicas.

## 2. ¿Qué es TRESICLOS?

### 2a. Como empresa

TRESICLOS es una empresa tecnológica especializada en conectar la dirección estratégica con la operación cotidiana de las organizaciones a través de la gestión de procesos, fortaleciendo su capacidad de mejorar continuamente, prosperar y perdurar en el tiempo.

### 2b. Como producto

TRESICLOS es una plataforma tecnológica de gestión empresarial que permite conectar la estrategia con la operación, gestionar procesos y desarrollar capacidades de mejora continua.

*Estado: en desarrollo, sin producción ni clientes. De qué está hecha la plataforma (componentes, agentes, Koda) vive en la Solución del canvas, no en la definición.*

## 3. Propuesta de valor

**PUV conceptual**

Ampliamos la capacidad del equipo empresarial para conectar la estrategia con la operación: procesos visibles y controlados, ejecutados por personas y agentes de IA, que aprenden de cada caso.

## 4. High Level Concept

El copiloto empresarial: tú diriges, la IA ejecuta y aprende contigo.

## 5. Palabras clave

Dirección, Estrategia, Procesos, Visibilidad, Control, Trazabilidad, Ejecución, Aprendizaje, Acompañamiento, Copiloto

## 6. Cómo cambia la vida del cliente

Con TRESICLOS, el equipo empresarial gestiona con más precisión sus procesos, los alinea con la estrategia y fortalece su contribución a crear valor.

## 7. Problema (3 principales)

| Contexto (Cuando...) | JOB (Quiero...) | Outcome (Para...) |
|---|---|---|
| La operación depende de personas dispersas, WhatsApp y memoria del equipo, y un caso se cae sin que me entere | Ver y controlar cada caso en curso, con responsables, plazos e historial | Enterarme a tiempo y confiar en lo que se hizo y por qué |
| La dirección define metas y planes, pero el día a día los diluye y no sé qué parte de la operación los está moviendo | Que cada proceso esté alineado con las metas e indicadores que persigo | Que la estrategia se convierta en resultados sin perseguir a cada persona |
| Busco mejorar, pero no sé qué cambiar primero ni si lo que cambié funcionó | Que la organización aprenda de cada caso y me lleguen mejoras concretas, con evidencia | Mejorar de forma continua sin soltar la operación ni contratar una consultora |

## 8. Alternativas existentes

Texto del Sheet (resumen): Control: Excel, WhatsApp, coordinador, CRM · Estrategia: Excel, BI, consultoría · Mejora: capacitación, consultores · Todos: suites pyme (Zoho), CRM-WhatsApp (Kommo), IA genérica (ChatGPT), agentes de IA para pymes (Meteor IA), software de estrategia con IA (Cascade). Versión completa por problema en [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md).

## 9. Solución

P1 Modelar procesos y ejecutarlos con agentes de IA y personas: casos, responsables y plazos; la persona atiende los casos especiales · P2 Planificar la organización con acompañamiento de IA: estructura, roles, objetivos, metas, indicadores, procesos e iniciativas · P3 IA que acompaña la mejora: hallazgos, acciones y actas confirmadas.

Núcleo definido por el fundador (planificar, ejecutar, mejorar), una funcionalidad por problema. P2 está parcialmente cubierta (revisión de brechas del 2026-11-28, [`brechas-de-p2.md`](../brechas-de-p2.md)): existen estructura, roles, procesos, indicadores e iniciativas de mejora (MCA), y las metas y los objetivos son visibles en el dashboard; faltan el nivel estratégico (objetivos y plan como entidad) y el agente de planificación. Estado técnico (solo en desarrollo; verificado el 2026-11-04 y revisado el 2026-11-28) y detalle por solución en [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §4. Punto de partida, no redacción final.

## 10. Métricas clave

Hoy: a medir, aún sin clientes ni producción · Validación: entrevistas con dolor priorizado y disposición de pago · Adquisición: prospectos calificados por fuente · Activación: tiempo hasta el primer resultado útil · Retención: cuentas con casos en curso cada semana · Ingresos: recurrente, CAC y costo de IA por cliente · Referencia: clientes que traen a otros.

Miden el negocio de TRESICLOS (AARRR de Maurya), no los resultados del cliente. La métrica que importa hoy es la de validación; con clientes, la retención. Detalle en [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §8.

## 11. Ventaja competitiva

Hoy: ninguna demostrada · A construir: costo de cambio por el aprendizaje y los procesos acumulados de cada cliente · Acceso a una operación real (Vecina) y a TRESICLOS como su propio tenant · Hipótesis: mejora continua con agentes frente a consultoría por horas. · Hipótesis de diferencia (2026-11-28): no una función única sino el conjunto y la forma (un solo modelo de proceso del que cuelgan agentes, personas, indicadores y mejora; agentes con permisos acotados y traspaso a una persona; trazabilidad de cada decisión; aprendizaje de cada caso; estrategia conectada con la operación; pensado para medianas y en español); cada pieza por separado se consigue.

Marco de Maurya (prueba de Cohen y 7 Powers de Helmer). Lo construido (motor, permisos, trazabilidad) no cuenta porque se puede copiar. Detalle en [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §9. Una ventaja de conjunto solo existe si la empresa cambia cómo opera y si el conjunto supera a lo que armaría por su cuenta (n8n o Zapier más un CRM): se prueba con clientes.

## 12. Segmento de mercado y early adopter

Entrada (por validar): empresas medianas en crecimiento (51 a 200 trabajadores) cuya complejidad operativa crece más rápido que su capacidad de gestión, con procesos interdependientes y operación distribuida · Cliente: el equipo directivo, que decide y paga · Usuarios: equipos comercial, de servicio y operativo · Validación: Vecina (Royal). Prueba que funciona, no que el mercado paga.

Early adopter: reconocen el problema y buscan una solución · ya probaron algo (Excel, CRM, consultoría) · tienen presupuesto y pagan por acceso temprano · acceso directo al decisor.

Detalle y alternativa (hipótesis B) en [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §2 y [`clientes-y-segmentos.md`](../clientes-y-segmentos.md) §3.

## 13. Eventos disparadores emocionales

Se cae un caso y el cliente reclama que nadie respondió · Falta o se va una persona clave y la operación se frena · La empresa crece (nueva sede, línea o equipo) y gestionar a pulso ya no alcanza · Se repite un error, o una mejora pagada no muestra resultados. Hipótesis: por confirmar en entrevistas.

Los dos primeros los observó el fundador; los otros dos son hipótesis. Detalle en [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §1.

---

## 14. Componente emocional

| Rol | Necesidad de alto nivel | Emoción |
|---|---|---|
| Dirección (dueño o gerente; decide y paga) | Saber que lo decidido se cumple sin perseguir a cada persona | Tranquilidad: bajar la ansiedad |
| Director comercial | Que ninguna oportunidad se pierda por falta de seguimiento | Seguridad y control |
| Responsable de operaciones | Que los procesos avancen sin depender de su memoria | Alivio: dejar de ser el cuello de botella |

Hipótesis: la primera fila viene de lo que el fundador observa; las emociones de las otras dos no están observadas. Por confirmar en entrevistas (pregunta 4). Detalle en [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §1.

---

## 15. Tesis y capacidad de fondo

Toda pyme vive dos desafíos en tensión: administrar eficientemente lo que existe y emprender para crecer hacia lo que todavía no existe. No resuelve bien ninguno por cuatro barreras observadas: mindset, framework, tecnología y acompañamiento. La capacidad de fondo que TRESICLOS construye es la capacidad de la empresa de aprender; normalizar la operación es el medio, no el fin.

**Alcance (acordado el 2026-11-27):** hoy TRESICLOS aborda "administrar eficientemente". "Emprender para crecer" queda como **visión futura**: no tiene problema, solución ni métrica en el canvas (capacidades 14 y 15 parciales o planeadas; el CRM para crecer está fuera de alcance). **Precisión (2026-11-28):** la capacidad 13 (estrategia → metas con responsables) no es visión futura: es P2 y el Problema 2, parte del alcance actual, aunque en [`capacidades-de-tresiclos.md`](../capacidades-de-tresiclos.md) se listó bajo el Reto 3.

| Barrera | Dónde se atiende hoy (lectura) |
|---|---|
| Tecnología | Problema 1 (control de casos): motor de procesos, casos, SLA, trazabilidad |
| Framework | Problema 2 (estrategia → resultados) y lentes metodológicas del agente de mejora (BSC, 4DX); parcial |
| Mindset y acompañamiento | HOW (acceso a conocimientos, metodologías y recursos); acompañamiento bajo demanda (Koda); son las barreras más débiles |
| Capacidad de aprender | Problema 3 y principios 4 y 5 |

---

## 16. Principios

*Formulación definitiva pendiente (fundador).*

1. **Coherencia estratégica:** la operación cotidiana contribuye conscientemente a las aspiraciones estratégicas.
2. **Gestión por procesos:** los procesos articulan estrategia, personas, recursos, información y tecnología.
3. **Accesibilidad:** las capacidades avanzadas de gestión no deben quedar reservadas a quien tiene más recursos o estructuras especializadas. ⚠️ **Abierto (2026-11-27):** choca con el segmento de entrada (medianas con capacidad de pago); no se resuelve todavía.
4. **Aprendizaje organizacional:** no solo identificar problemas; comprenderlos, hallar alternativas, movilizar recursos y transformar el funcionamiento.
5. **Mejora continua:** el aprendizaje se convierte en mejoras reales y sostenibles.
6. **Ampliación de capacidades humanas:** la tecnología y la IA amplían al equipo sin sustituir su responsabilidad de dirección.

| Principio | Dónde se refleja hoy (lectura) |
|---|---|
| 1 | WHY y PUV (conectar estrategia y operación) |
| 2 | HOW y motor de procesos |
| 3 | Sin reflejo: tensión con el segmento de entrada |
| 4 y 5 | Problema 3, promesa "aprende", agente de mejora continua |
| 6 | Control en la PUV: permisos acotados, validación del motor, supervisión humana |

---

## Referencias

| Sección de este documento | Origen | Documento de trabajo |
|---|---|---|
| 0. Espíritu de TRESICLOS | Audio del fundador (2026-11-28), ordenado sin cambiar su contenido; la hipótesis de mercado se contrastó con una búsqueda web el mismo día | [`evidencia-de-mercado.md`](../evidencia-de-mercado.md) §9 · [`capacidades-de-tresiclos.md`](../capacidades-de-tresiclos.md) |
| 1. Golden Circle (WHY, HOW, WHAT) | Definiciones del fundador: texto "TRESICLOS — Fundamentos estratégicos y modelo de negocio", §3.1–3.3 (entregado el 2026-11-27; no existe como archivo en el repo) | [`fundamentos.md`](../fundamentos.md) §3 |
| 2a. TRESICLOS como empresa | Mismo texto, §4 "Identidad empresarial" | [`fundamentos.md`](../fundamentos.md) §4 |
| 2b. TRESICLOS como producto | Definición del fundador (2026-11-27). Reemplazó una versión propuesta a partir de un resumen técnico-comercial, que listaba componentes y se descartó por ser inventario y no definición | [`fundamentos.md`](../fundamentos.md) §4 y §5 (coherente con identidad, principios y PUV) |
| 3. Propuesta de valor | Definición del fundador (texto de fundamentos, §6.1), reformulada el 2026-11-27 por acuerdo en la conversación de trabajo (v3: abre con la ampliación de la capacidad del equipo empresarial y se redujo al mensaje core: estrategia↔operación, control, ejecución por personas y agentes, aprendizaje) | [`propuesta-de-valor-y-mensajes.md`](../propuesta-de-valor-y-mensajes.md) §1 |
| 4. High Level Concept | Propuesto por el fundador como "el Waze para la dirección empresarial" (texto de fundamentos, §6.3); reformulado y acordado el 2026-11-27 como "copiloto empresarial". Waze queda como analogía de apoyo | [`propuesta-de-valor-y-mensajes.md`](../propuesta-de-valor-y-mensajes.md) §1 y §2 |
| 5. Palabras clave | Derivadas el 2026-11-27 de la PUV, el HLC y los fundamentos (WHY, HOW, principios); acordadas con el fundador | [`propuesta-de-valor-y-mensajes.md`](../propuesta-de-valor-y-mensajes.md) §1 |
| 6. Cómo cambia la vida del cliente | Definición del fundador (trabajo de fundamentos del 2026-11-27), tal cual; confirmada el 2026-11-27 como contenido del campo del canvas | [`propuesta-de-valor-y-mensajes.md`](../propuesta-de-valor-y-mensajes.md) §1 |
| 7. Problema | Problemas estructurales de [`clientes-y-segmentos.md`](../clientes-y-segmentos.md) §4 (fundamentos del 2026-11-27) más los operativos observados por el fundador; reformulados como JTBD y acordados el 2026-11-27 | [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §1 |
| 8. Alternativas existentes | Lista previa del canvas, reorganizada por problema el 2026-11-27; evidencia de ANIF y DANE en [`evidencia-de-mercado.md`](../evidencia-de-mercado.md); nombres de herramientas sin verificar | [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md), sección Alternativas existentes |
| 9. Solución | Capacidades de [`capacidades-de-tresiclos.md`](../capacidades-de-tresiclos.md) (estado verificado el 2026-11-04, revisado el 2026-11-28) y secciones previas del canvas, reorganizadas por problema el 2026-11-27 | [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §4 |
| 10. Métricas clave | Marco de Maurya (métricas accionables, Customer Factory/AARRR) y Lean Analytics (una métrica según la etapa); indicadores del plan comercial §6; acordado el 2026-11-27 (primero se propuso mal con métricas de resultado del cliente y se corrigió) | [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §8 |
| 11. Ventaja competitiva | Marco de Maurya (prueba de Jason Cohen y 7 Powers de Hamilton Helmer); evaluación de poderes y recorte de lo construido acordados el 2026-11-27 | [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §9 |
| 12. Segmento de mercado y early adopter | Texto de fundamentos del fundador (§7: tres categorías de cliente, segmento de entrada, criterio de complejidad) cruzado con Steve Blank (earlyvangelists) y Maurya (segmento y early adopter); acordado el 2026-11-27 | [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §2 · [`clientes-y-segmentos.md`](../clientes-y-segmentos.md) §3 |
| 13. Eventos disparadores emocionales | Jobs-to-be-Done (Moesta) aplicado a los tres problemas, las observaciones del fundador y el segmento de entrada; acordado el 2026-11-27 | [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §1 |
| 14. Componente emocional | Mensajes por interlocutor de [`propuesta-de-valor-y-mensajes.md`](../propuesta-de-valor-y-mensajes.md) §4 y el primer problema JTBD; emociones por rol como hipótesis; acordado el 2026-11-27 | [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §1 |
| 15. Tesis y capacidad de fondo | Tesis del fundador (2026-08-01, observación empírica); "emprender para crecer" pasa a visión futura por decisión del 2026-11-27 | [`camino-de-tresiclos.md`](../camino-de-tresiclos.md) (La tesis) · [`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §1 y §4 · [`capacidades-de-tresiclos.md`](../capacidades-de-tresiclos.md) |
| 16. Principios | Fundamentos del fundador (§5), llevados tal cual; tabla de reflejo y tensión del principio 3 acordadas el 2026-11-27 | [`fundamentos.md`](../fundamentos.md) §5 y §7 |

Metodología de referencia del Golden Circle: Simon Sinek (ver [`fundamentos.md`](../fundamentos.md) §2).

**Puntos abiertos que afectan a este documento:**

- **Segmento de entrada:** medianas (A) frente a pymes con intensidad, empezando por inmobiliarias (B); por validar con entrevistas ([`clientes-y-segmentos.md`](../clientes-y-segmentos.md) §3).
- **Problema prioritario:** cuál de los tres es el que el cliente siente y paga; se decide con entrevistas (§6 del mismo documento).
- **Tipo de mercado** (Blank: existente, nuevo o resegmentado): sin definir.
- **Dolor por rol:** sin registrar; las emociones de dos de las tres filas del §14 son hipótesis.
- **Accesibilidad (principio 3)** frente al segmento de entrada de medianas con capacidad de pago.
- **"Gestión empresarial"** como etiqueta de producto puede leerse como ERP (Siigo, World Office, SAP): probar en entrevistas qué entiende el comprador al oírla.
- **PUV y principio 6** hablan de personas y agentes en paridad; el espíritu (§0) apunta a la IA como primera línea. Se deja la PUV como está porque `ai_task` sigue bloqueado (decisión del 2026-11-28).
- **2a y 2b no nombran la IA ni los agentes**, por decisión del fundador: el WHY es el propósito y el §0 el espíritu operativo del producto.
- **Unicidad:** la hipótesis del §0 de que reunir estrategia, procesos y agentes en un solo sistema para pymes no se consigue fácil; búsqueda corta, sin concluir ([`evidencia-de-mercado.md`](../evidencia-de-mercado.md) §9).
- **Alternativas existentes:** nombres de herramientas sin verificar funciones ni precios (§8).
- **Canales, Ingresos y Costos:** siguen en borrador y no reflejan el segmento de medianas; se rellenan con evidencia de las primeras entrevistas ([`lean-canvas-tresiclos.md`](../lean-canvas-tresiclos.md) §5 a §7).
- **Estado de P2:** parcial; falta el nivel estratégico y el agente de planificación, y confirmar con datos reales que el dashboard muestra los objetivos ([`brechas-de-p2.md`](../brechas-de-p2.md)).

**Última actualización:** 2026-11-28
