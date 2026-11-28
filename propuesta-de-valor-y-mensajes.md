# Propuesta de valor y mensajes

> Une la propuesta del trabajo de fundamentos (2026-11-27) con la promesa "ejecuta y aprende" (2026-11-15) y deja claro **qué se dice a quién y qué todavía no se puede prometer**.
> Estado técnico tomado de [`capacidades-de-tresiclos.md`](./capacidades-de-tresiclos.md) (verificado el 2026-11-04 y revisado el 2026-11-28 por commits y código, sin arranque ni pruebas; **hay que probarlo en vivo** antes de usarlo en una venta).
> Leyenda: 📌 definición del fundador · ⚠️ hipótesis · 🔧 repo · ✅ validado (ninguna todavía).
> Hermanos: [fundamentos](./fundamentos.md) · [clientes y segmentos](./clientes-y-segmentos.md) · [canvas](./lean-canvas-tresiclos.md) · [plan comercial](./plan-comercial.md)

## 1. Jerarquía de mensajes

| Nivel | Texto | Para qué sirve |
|---|---|---|
| **Promesa corta** 📌 | **Ejecuta y aprende.** | Lo que se recuerda y se verifica |
| **Propuesta de valor** 📌 (v3, acordada el 2026-11-27) | Ampliamos la capacidad del equipo empresarial para conectar la estrategia con la operación: procesos visibles y controlados, ejecutados por personas y agentes de IA, que aprenden de cada caso. | Definición interna, en forma de párrafo descriptivo (como el de la plantilla de Vecina); la frase corta vive en el High Level Concept. Abre con la ampliación de la capacidad del equipo (coherente con Waze, §2) y se acortó al mensaje core: conectar estrategia y operación, con control, ejecutada por personas y agentes, y que aprende. Salieron de la PUV, por decisión del fundador: el gancho "deja de perseguir su operación y vuelve a dirigirla", "reglas, permisos y trazabilidad" (queda como "controlados"; el detalle vive en Control, §3 del canvas) y "la IA te acompaña y propone qué mejorar". ⚠️ "Ejecuta" es hoy parcial (`ai_task` Blocked) y esta versión ya no lleva la cautela "participación creciente de la IA": decidir si se reincorpora. Proactividad ("viene a buscarte") fuera por no estar construida; vive en el claim largo |
| **Transformación del cliente** 📌 (campo "Cómo cambia la vida del cliente" del canvas) | Con TRESICLOS, el equipo empresarial gestiona con más precisión sus procesos, los alinea con la estrategia y fortalece su contribución a crear valor. | Qué cambia en el cliente, sin depender de la tecnología |
| **Concepto de alto nivel (HLC)** 📌 (acordado 2026-11-27) | **El copiloto empresarial: tú diriges, la IA ejecuta y aprende contigo.** | Es el campo High Level Concept del canvas. Usarlo siempre con "ejecuta": sin ese verbo "copiloto" se lee como asistente de chat. Waze queda como analogía de apoyo (§2) |
| **Palabras clave** 📌 (acordadas 2026-11-27) | Dirección, Estrategia, Procesos, Visibilidad, Control, Trazabilidad, Ejecución, Aprendizaje, Acompañamiento, Copiloto | Campo "Palabras clave" del canvas; salen de la PUV, el HLC y los fundamentos. Fuera a propósito: IA/agentes (son un medio), mejora continua (cubierta por aprendizaje) |
| **Claim largo** | "El único sistema que no solo ordena la operación de tu pyme, sino que aprende de cada caso que cierras — con la voz de tus clientes incluida — y viene a buscarte con la mejora antes de que tú la pidas." | Visión a ~12 meses; no se promete de entrada |

**Cómo conviven:** *el copiloto* es el concepto corto, *Waze explica* (destino, ruta, alertas, recálculo), *"ejecuta y aprende" promete* (los agentes ejecutan procesos y la empresa aprende de cada caso). La analogía tiene un límite reconocido: Waze acompaña el viaje, TRESICLOS además puede ejecutar parte de él.

## 2. Analogía de apoyo: Waze para la dirección empresarial 📌

| Waze | TRESICLOS |
|---|---|
| Destino | Aspiraciones estratégicas |
| Ubicación actual | Realidad de la organización |
| Rutas | Procesos |
| Información en tiempo real | Operación observable |
| Alertas e incidentes | Riesgos y desviaciones |
| Rutas alternativas | Oportunidades de mejora |
| Recalcular | Adaptación y transformación |
| Conductor | Equipo empresarial |

TRESICLOS no fija el destino: amplía la capacidad del equipo para llegar. ⚠️ Prueba pendiente: que un empresario entienda la analogía sin explicación y que "estrategia" sea lo que le duele (ver [segmentos](./clientes-y-segmentos.md) §4).

## 3. Trazabilidad: problema → solución → propuesta → transformación

Estado = según verificación del 2026-11-04 (revisada el 2026-11-28), en desarrollo; **nada en producción**.

| Problema (hipótesis) | Cómo lo resuelve TRESICLOS | Capacidades (ver doc) | Estado | Transformación |
|---|---|---|---|---|
| Cuesta traducir estrategia en resultados | Metas e indicadores con responsables y seguimiento; iniciativas de mejora | 13, 7, 11 | Parcial (metas comerciales e indicadores; modelo estratégico tipo Kaplan y Norton sin verificar) | Alinea procesos con la estrategia |
| Poca capacidad de gestionar, medir y mejorar procesos | Procesos con SLA y trazabilidad; tableros; diagnóstico y gestión de mejoras (MCA V1) | 1, 2, 7, 8, 10, 11 | Hecho en dev; indicadores cargados a mano; sin datos reales | Gestiona con más precisión |
| Poco acceso a conocimiento y recursos de gestión | Agente de mejora continua con lentes (BSC, 4DX, PDCA…) y Koda como acompañamiento bajo demanda | 10, 12, 14 | Parcial: proactividad solo desde backend (Roy); sin iniciativa propia del agente | Fortalece su contribución a crear valor |
| *(operativos observados)* Leads sin respuesta, personas clave, herramientas dispersas | Inbox + agentes por WhatsApp con traspaso a humanos; procesos estandarizados; workbox | 1–6 | Hecho en dev | Operación que no depende de la memoria de nadie |

**Lo que aún no se puede prometer:** que el motor ejecute actividades por agente (`ai_task`, Blocked); la voz del cliente al cierre (D-135, sin código); un agente que traiga la mejora por iniciativa propia; resultados medidos (no hay producción ni línea base).

## 4. Mensajes por interlocutor ⚠️

Un mismo producto, tres lenguajes (de la estrategia comercial); el dolor real por rol está por registrar.

| Interlocutor | Beneficio principal | Prueba que necesitará |
|---|---|---|
| Propietario / gerente | Control de la compañía y menos dependencia de su intervención | Ver su operación sin preguntar; un caso medido |
| Director comercial | Mejor atención, seguimiento y ejecución comercial | Menos leads sin respuesta; tiempo de primera respuesta |
| Responsable de operaciones | Procesos que avanzan, menos tareas repetitivas, más trazabilidad | SLA cumplido; historial de quién hizo qué |

## 5. Qué se vende primero

Sigue vigente la conclusión de auditoría: **primero tranquilidad y control** (lo construido), segundo la voz del cliente, y la mejora proactiva se *demuestra* después. La promesa "aprende" se enuncia, pero se demuestra con el primer ciclo real de mejora.

## 6. Categoría candidata (Ries) ⚠️

"Sistema operativo de la inmobiliaria asistido por IA"; a futuro, "plataforma que convierte la intención del gerente en operación ejecutada y controlada". Tensiones: estrecha el mensaje a una vertical donde ganan Wasi, Tokko y EasyBroker; decide el segmento que se dejó abierto; deja fuera "aprende". Se decide con evidencia de entrevistas, no antes.

## 7. Pendiente

Registrar el dolor por rol; probar el HLC (copiloto) y Waze con compradores reales; verificar que "copiloto empresarial" no esté ocupado en el mercado; reverificar el estado técnico; decidir categoría.

**Última actualización:** 2026-11-27
