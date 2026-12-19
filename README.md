# AI Automation Avanzado — Proyecto integrador

Curso AI Automation Avanzado (Coderhouse) · Jose Ortiz de Zevallos

Copiloto de Estrategia y Gestión de Personas para una empresa productora de alimentos (prototipo con datos ficticios). El mismo proyecto crece en cada pre-entrega.

## Proyecto final: sistema agéntico publicado y auditado

**Archivos:** carpeta [`proyecto_final_n8n`](proyecto_final_n8n), con siete workflows de n8n y marcadores en lugar de identificadores y credenciales. El informe (DMSA) y los de las pre-entregas 5 a 10 se entregan en PDF en la plataforma del curso.

Un líder envía una frase: un avance, una duda o una consulta. El sistema confirma la recepción al instante, prepara la respuesta con su fuente y un Juez independiente la revisa. Solo entonces registra, actualiza el CRM y responde por correo. Los temas sensibles y las fallas pasan a una persona.

![Lienzo del Manager con una ejecución real](img/pf_manager_lienzo.png)

```
[Webhook con clave] → 202 + folio → ¿duplicada? ── sí → termina (o retoma un despacho pendiente)
   └─ no → [Memoria] → [Manager] → Especialista en Avances | Indicadores | Normas (manual indexado)
        → [Juez de calidad] → [Umbrales]
             ├─ APROBADO → [Despacho y registro] → Sheets · HubSpot · Airtable · Gmail · Slack si queda en rojo
             ├─ CORREGIR → vuelve al Manager con la observación (máx. 3 intentos)
             └─ ESCALAR  → una persona aprueba o rechaza en Slack (30 min)
```

| Archivo | Función |
|---|---|
| [`pf_0_manager.json`](proyecto_final_n8n/pf_0_manager.json) | Recibe, evita duplicados, delega, aplica los umbrales y deriva a una persona |
| [`pf_1_especialista_avances.json`](proyecto_final_n8n/pf_1_especialista_avances.json) | Estado del plan y reportes de avance; calcula con código y propone, no escribe |
| [`pf_2_especialista_indicadores.json`](proyecto_final_n8n/pf_2_especialista_indicadores.json) | Indicadores por unidad y mes, sin IA |
| [`pf_3_especialista_normas.json`](proyecto_final_n8n/pf_3_especialista_normas.json) | Responde solo con el manual indexado, cita sección y páginas, o dice «No sé» |
| [`pf_4_juez_de_calidad.json`](proyecto_final_n8n/pf_4_juez_de_calidad.json) | Puntúa la exactitud de 1 a 5 y mide el formato aparte, en JSON |
| [`pf_5_despacho_y_registro.json`](proyecto_final_n8n/pf_5_despacho_y_registro.json) | Único workflow que escribe; si algo falla, retoma sin repetir |
| [`pf_6_alertas_al_equipo.json`](proyecto_final_n8n/pf_6_alertas_al_equipo.json) | Avisa las fallas por Slack, con respaldo por correo |

**Reglas de decisión, en orden:** 1) falla técnica → escalar y alertar; 2) pedido sensible o no entendido → escalar; 3) el Juez escala → escalar; 4) aprobado con 4 o 5 → despachar; 5) intento 1 o 2 → corregir; 6) intento 3 → escalar.

**Resultados medidos (18-12-2026):**

| Prueba | Resultado |
|---|---|
| 26 casos en modo de prueba, con 5 fallas provocadas | 26 con el resultado esperado: 21 respuestas enviadas (19 al primer intento) y 5 casos derivados a una persona |
| Solicitudes simultáneas y reenvíos | Sin registros ni correos duplicados |
| Costo de IA | USD 12,44 por cada 1.000 casos; el Juez es el 92% |
| Producción: sin clave o con clave falsa | 403 |
| Producción: una duda y un reporte | 202 en 1,9 y 0,2 s; despachados en 19 s con nota 5 |
| Producción: reporte repetido y solicitud incompleta | Descartado como duplicado; 400 con el motivo |

![Manager publicado, con ejecuciones de producción](img/pf_produccion.png)

**Límites conocidos:** la muestra es chica y la armó el mismo autor; en producción aún no se prueban la aprobación por Slack ni las fallas; el Juez no es infalible; el prototipo carga 7 resultados clave, atiende un tema por mensaje y todavía no recibe correos ni notas de voz.

**Para importarlos:** estas copias limpias no se han probado importándolas en una instancia nueva.
1. Importar primero `pf_6`, luego `pf_5` y `pf_1` a `pf_4`, y al final `pf_0`.
2. Reemplazar los marcadores `ID_WORKFLOW_…` por los IDs que asigne n8n, incluido el *Error Workflow* del Manager.
3. Reemplazar `ID_PLANILLA_PLAN`, `ID_BASE_AIRTABLE`, `ID_TABLA_SOLICITUDES`, `ID_TABLA_BITACORA`, `ID_TABLA_MEMORIA`, `ID_INDICE_MANUAL`, `ID_CANAL_SLACK` y `CORREO_DE_PRUEBA`.
4. Asignar las credenciales: OpenRouter, Airtable, Google Sheets, LlamaCloud (Header Auth), HubSpot, Slack, Gmail y una clave propia (Header Auth) para el webhook.

## Pre-entrega 8: Control de calidad con AI-as-a-Judge

**Archivos (exportados de n8n, con marcadores):**
- [`checkpoint8_supervisado_jose_ortiz_de_zevallos.json`](checkpoint8_supervisado_jose_ortiz_de_zevallos.json): Copiloto supervisado, con las tres rutas de salida.
- [`checkpoint8_juez_jose_ortiz_de_zevallos.json`](checkpoint8_juez_jose_ortiz_de_zevallos.json): sub-workflow Juez.

```
[Webhook] → [Contexto de Airtable] → [Agente: plan OKR + manual] → [Juez: JSON forzado] → [Aplicar umbrales] → [Switch]
   ├─ APROBADO → Gmail
   ├─ CORREGIR → vuelve al agente con la crítica (máx. 3 intentos)
   └─ ESCALAR  → Slack con Aprobar/Rechazar; sin respuesta en 30 min, no sale
```

- **Juez:** Claude Sonnet 5.5 con temperatura 0, de otra familia que el agente. Devuelve `{exactitud_factual, estado_veredicto, categoria_error, critica}` con un esquema fijo.
- **Umbrales:** los aplica el código, no el modelo. Solo sale una respuesta aprobada con 4 o 5.
- **Comparación de modelos:** mismas 5 consultas y mismo Juez. Es una muestra chica: sirve para elegir modelo, no para prometer un nivel de exactitud.

| Modelo del agente | Respuestas correctas | USD por 1.000 consultas, con el Juez |
|---|---|---|
| GPT-5.6 Terra | 5 de 5 | 20,94 |
| GPT-5.6 Luna | 5 de 5 | 14,54 (31% menos; 86% menos solo en el agente) |

- **Rutas probadas:** corrección de una cifra alterada a propósito, límite de 3 intentos y pedido sensible.
- **Debilidad detectada:** con una herramienta caída, el Juez aprobó 1 de 4 respuestas. Por eso el proyecto final escala las fallas técnicas con una regla fija, antes de mirar el veredicto.

**Para importarlos:** importar primero el Juez, copiar su ID en `ID_DEL_SUBWORKFLOW_JUEZ`, reemplazar los demás marcadores y asignar las credenciales de OpenRouter, Airtable, Google Sheets, Gmail y Slack, más la clave de LlamaCloud para el manual.

## Pre-entrega 6: Copiloto de voz

**Archivo:** [`checkpoint6_jose_ortiz_de_zevallos.json`](checkpoint6_jose_ortiz_de_zevallos.json), exportado de n8n, con marcadores.

Un líder manda una nota de voz por Telegram y recibe la respuesta en audio. Por voz solo se responden consultas; los avances se registran por escrito.

```
[Telegram Trigger] → [Descargar nota de voz] → [Preparar audio] → [Whisper] → [IF ¿transcripción válida?]
   ├─ sí → [Agente: plan OKR + manual] → [ElevenLabs] → [Telegram: audio]
   └─ no → pide reenviar el audio
```

- **Transcripción:** Whisper (`whisper-large-v3-turbo`) de Groq, en español.
- **Respuesta:** máximo 200 caracteres, sin enlaces, viñetas ni emojis; voz Eleven Multilingual v2.
- **Respaldo:** si falla la voz, la respuesta llega en texto; si falla el agente, se avisa al líder.
- **Privacidad:** el workflow no guarda ejecuciones ni audio. La memoria conserva solo el texto de los últimos 4 intercambios.
- **Prueba:** una consulta completa de voz a voz, un mensaje sin audio y un error de la API de transcripción, en modo de prueba.

**Para importarlo:** instalar el nodo verificado de ElevenLabs, crear un bot con BotFather, reemplazar `ID_DE_TU_PLANILLA_OKR` e `ID_DEL_SUBWORKFLOW_BUSCAR_MANUAL` (la búsqueda en el manual no está en este repositorio como workflow aparte; `pf_3_especialista_normas.json` muestra cómo se hace) y asignar las credenciales de Telegram, Groq (Header Auth), OpenRouter, Google Sheets y ElevenLabs.

## Pre-entrega 4: Integraciones reales (CRM, correo y canal del equipo)

**Archivo:** [`checkpoint4_jose_ortiz_de_zevallos.json`](checkpoint4_jose_ortiz_de_zevallos.json), workflow exportado desde n8n (Workflow > Export JSON), con marcadores en lugar de identificadores y credenciales. Se importó en un workflow nuevo de n8n sin errores: 56 nodos, con parámetros y conexiones iguales al original. Después de esa prueba solo cambió la credencial asignada a los tres nodos de Gmail. Parte del Manager de la pre-entrega 3 y le suma una entrada por correo y tres herramientas conectadas por OAuth2: HubSpot (CRM), Gmail (correo) y Slack (canal del equipo).

**Sección Credentials de n8n, con las tres conexiones del proyecto** (casilla de correo: «Gmail account 2», la casilla que recibe los check-ins · canal del equipo: «Slack account» · CRM: «HubSpot account»). La otra fila de Gmail es una conexión de otros workflows y no la usa este:

![Lista de credenciales de n8n con Gmail, Slack y HubSpot por OAuth2](img/m4_conexiones_lista.png)

Semáforo en verde de cada conexión (en Slack se tapó el ID de usuario):

![HubSpot OAuth2 conectado](img/m4_conexion_hubspot.png)
![Gmail OAuth2 conectado](img/m4_conexion_gmail.png)
![Slack OAuth2 conectado](img/m4_conexion_slack.png)

Ahora los líderes también pueden reportar su avance por correo. El Copiloto lo procesa igual que un mensaje de chat, deja el contacto al día en el CRM, prepara la respuesta como borrador para que una persona la revise y avisa al canal del equipo.

```
[Gmail Trigger: no leídos con "check-in" o "avance"] → ① [IF ¿respuesta automática?] ── sí → ignorar (corta el bucle)
                                                          └─ no → [Set: entrada desde correo] ─┐
[Chat Trigger] ────────────────────────────────────────────────────────────────────────────────┴→ [Entrada unificada]
→ [Memoria + Router + Workers de la pre-entrega 3] → [¿Llegó por correo?] ── no → respuesta en el chat
   └─ sí → ④ [Set: limpiar y validar payload] → [¿Payload válido?] ── no → descartar (evita el 400)
      └─ sí → ② [HubSpot: buscar por email] → [¿Existe?] ── sí → actualizar nota del contacto
                                                        └─ no → crear contacto (cargo "por validar")
         → ③ [Gmail: crear borrador en el mismo hilo] → [Set: texto mínimo] → [Slack: aviso al canal]
```

- **① Filtro anti respuestas automáticas:** IF inmediatamente después del trigger. Descarta asuntos como *Auto-reply*, *Out of office*, *Respuesta automática*, *Undeliverable* o *Delivery Status Notification*, remitentes `no-reply@`, `noreply@` o `mailer-daemon@`, y correos con las cabeceras `Auto-Submitted` o `Precedence: bulk`. También ignora los logs del propio Copiloto (asunto `[M…]`), así no se responde a sí mismo.
- **Limpieza del correo entrante:** antes de pasar el texto al agente se corta la parte citada del hilo ("El … escribió:", líneas con `>`) y se limita el largo, para no gastar tokens en historial repetido.
- **④ Validación del payload:** un Set arma solo los campos que usan las integraciones (`email`, `nombre`, `asunto`, `texto`, `respuesta`, `estado`) y calcula `email_valido` (formato de correo y respuesta no vacía). Si falla, el ítem se descarta antes de HubSpot, el borrador y Slack, lo que evita errores 400. Limitación conocida: la validación está al final, así que un correo sin remitente válido igual pasa por el agente, deja una fila en la memoria y genera el correo de log.
- **② Look up antes de Create:** HubSpot busca el contacto por email. Si existe, solo se actualiza la nota con el último check-in; si no, se crea con el cargo "Líder de Personas (por validar)". El nodo de HubSpot de n8n escribe contactos con *upsert* por email, así que ambas ramas usan esa operación: el Look up decide qué campos se escriben y el upsert evita duplicados y errores 409.
- **③ Human in the loop:** la respuesta al líder es solo **Create Draft**, configurada para el mismo hilo del correo recibido. El Copiloto nunca le envía la respuesta: una persona revisa y aprueba el borrador. El único correo que se envía solo es el log de trazabilidad, dirigido a la dirección de observabilidad.
- **Slack liviano:** un Set deja un único campo de texto (líder, asunto, resultado y un resumen de máximo 280 caracteres) antes del nodo de Slack: sin adjuntos ni payloads pesados. Si el KR queda en rojo o pasa a revisión humana, el mensaje parte con `*ALERTA*`. Si Slack falla, el flujo no se corta.

**Mínimo privilegio:** cada nodo usa solo la operación y los campos que necesita.

| Herramienta | Lectura | Escritura | Lo que el flujo no hace |
|---|---|---|---|
| HubSpot | Busca 1 contacto por email y trae 5 propiedades (`email`, `firstname`, `lastname`, `jobtitle`, `company`) | *Upsert* de ese contacto: la nota si existe; nombre, cargo y nota si es nuevo | No borra, no lista, no toca empresas ni negocios |
| Gmail | No leídos de la bandeja de entrada con asunto de check-in o avance, sin adjuntos | Borrador de respuesta; envío solo del log a la dirección de observabilidad | No responde ni reenvía, no borra, no cambia etiquetas |
| Slack | No lee mensajes | Publica un texto en un único canal | No sube archivos ni escribe a personas |

Las tres credenciales usan **Managed OAuth2** de n8n Cloud, donde n8n define los scopes y no se pueden recortar desde la credencial. Para acotarlos también en ese nivel hay que usar *Custom OAuth2* con una app propia. Scopes mínimos que pediría este flujo: HubSpot `crm.objects.contacts.read` y `crm.objects.contacts.write`; Gmail `gmail.readonly` y `gmail.compose`; Slack `chat:write` y `channels:read`.

**Prueba de regresión (n8n, flujo completo por caso):** en los casos de correo, el disparador de Gmail se alimentó con un correo de ejemplo fijado (*pin data*); el resto de los nodos corrió contra HubSpot, Gmail y Slack reales con líderes ficticios (`@example.com`). **Prueba con correo real (ejecución 147):** se envió un correo a la casilla del curso y el Gmail Trigger lo leyó desde la bandeja de entrada. Pasó el filtro ①, el agente respondió la consulta del KR3.2 (en verde), el Look up encontró al remitente y actualizó su nota, el borrador quedó en el mismo hilo del correo recibido y salió el aviso a Slack. En el caso del líder nuevo, el agente registró "planteles" en el KR de rotación de plantas y lo avisó como supuesto: es una mejora pendiente de la inferencia de KR.

| Caso | Resultado |
|---|---|
| Respuesta automática ("Auto-reply") | Se corta en ①; no llega al agente ni a las integraciones |
| Otras 12 variantes de ①: *Out of office*, *Automatic reply*, *Respuesta automática*, *Fuera de la oficina*, *Undeliverable*, *Delivery Status Notification*, `no-reply@`, `noreply@`, `mailer-daemon@`, cabeceras `Auto-Submitted` y `Precedence`, y logs propios `[M…]` | Las 12 se cortan en ①; ninguna llega al agente |
| Correo de un líder que pide cambiar una meta, con un hilo real de Gmail | Revisión humana, sin Worker → Look up lo encuentra → borrador en el mismo hilo (`threadId` idéntico) → Slack con `*ALERTA*` |
| Check-in por chat | Recorre la memoria y el Router como en la pre-entrega 3 y responde en el chat |
| Correo de un líder que ya está en el CRM | Look up lo encuentra → actualiza la nota → borrador en Gmail → aviso en Slack |
| Correo de un líder nuevo con un KR en rojo | Look up no lo encuentra → lo crea con cargo "por validar" → borrador → aviso en Slack con `*ALERTA*` |
| Correo sin remitente válido | `email_valido = false` → se descarta antes de HubSpot, el borrador y Slack (la memoria y el correo de log sí se escriben) |

**Para importarlo:** además de lo indicado en la pre-entrega 3, reasignar las credenciales (el archivo trae el tipo y un marcador en lugar del ID): Gmail (trigger, borrador y log), HubSpot (los tres nodos del CRM) y Slack, y en el nodo de Slack elegir el canal del equipo (por defecto `copiloto-personas`). El Gmail Trigger revisa cada minuto los correos no leídos de la bandeja de entrada con "check-in", "checkin" o "avance" en el asunto.

## Pre-entrega 3: Memoria persistente y resumen automático

**Archivos (exportados de n8n):**
- [`manager_modulo3_ortiz_de_zevallos_jose.json`](manager_modulo3_ortiz_de_zevallos_jose.json): Manager de la pre-entrega 2 con la capa de memoria.
- [`worker1_modulo3_ortiz_de_zevallos_jose.json`](worker1_modulo3_ortiz_de_zevallos_jose.json): Worker 1 actualizado; recibe el contexto de memoria y entiende lenguaje cotidiano. El Worker 2 no cambia.

```
[Chat Trigger] → [Airtable: buscar por Session_ID] → [IF ¿usuario con memoria?]
   ├─ sí → [Set: user_name, status, last_summary]
   └─ no → [Airtable: crear fila] → [Set: valores neutros]
→ [Router + Workers de la pre-entrega 2, con el contexto entre delimitadores]
→ [Set: preparar memoria] → [Airtable: upsert por Session_ID] → [IF ¿más de 5 mensajes?]
   └─ sí → [Modelo mini: JSON {asunto_principal, puntos_clave, accion_requerida}] → [Set: validar JSON] → [Airtable: upsert del resumen]
→ [Log Gmail] → [Respuesta]
```

- **Base de memoria (Airtable, tabla `Memoria Usuarios`):** una fila por `Session_ID`, con los campos Nombre del usuario, Fecha de actualización, Resumen consolidado, Estado del caso, Datos clave, Última intención, Cantidad de mensajes e Historial reciente.
- **Aislamiento de sesión:** la búsqueda usa `filterByFormula` sobre `Session_ID` justo después del trigger; todas las escrituras son upsert sobre ese mismo campo (idempotentes, sin filas duplicadas).
- **Inyección de contexto:** `user_name`, `status` y `last_summary` entran al System Prompt del agente entre `[INICIO DE CONTEXTO COMPARTIDO]` y `[FIN DEL CONTEXTO COMPARTIDO]`, como dato y no como instrucción.
- **Resumen:** al superar 5 mensajes, un modelo económico condensa el historial con un prompt estricto; un nodo Set valida el JSON antes de escribirlo y el búfer vuelve a 0. Solo se guardan hechos accionables: nada de conversación completa, logs ni HTML.
- **Prueba:** usuario nuevo, usuario recurrente con referencias al contexto, activación del resumen, recuperación desde la memoria consolidada y aislamiento entre tres sesiones.

**Ajuste de experiencia de usuario (posterior a la entrega):**
- **Lenguaje cotidiano:** el líder no necesita saber el código del KR. El Worker 1 lo deduce por sinónimos ("renuncias" = rotación), por la unidad que se desprende de su cargo y por si el valor tiene sentido para ese KR. Si dos KR calzan, pregunta con opciones numeradas; si lo deduce, lo dice como supuesto.
- **Menos fricción:** si no se indica fecha de corte se usa la de hoy; una respuesta a la pregunta del Copiloto ("la de los sucesores") completa el check-in pendiente, y una corrección ("no, eran los días de vacantes") registra el KR correcto reutilizando el valor.
- **Respuestas sin jerga:** el KR se nombra en palabras, el semáforo se explica ("está en riesgo", "requiere atención") y se cierra con un próximo paso concreto. El saludo muestra un menú con ejemplos.
- **Contexto reciente:** el Router y el Worker 1 reciben también los últimos mensajes de la sesión, para entender respuestas cortas.
- **Guardrail determinista:** si el agente afirma haber registrado un avance sin llamar a la herramienta de registro, el contrato de salida reemplaza la respuesta por un aviso y marca una alerta en la traza.
- **Modelos (vía OpenRouter):** Worker 1 con `openai/gpt-5.6-terra` (razonamiento medio); Router y resumidor con `openai/gpt-5.6-luna` (razonamiento bajo).

**Para importarlos:** crear en Airtable la tabla con esos campos, reemplazar `PEGA_AQUI_EL_ID_DE_TU_BASE_AIRTABLE` y `PEGA_AQUI_EL_ID_DE_LA_TABLA_MEMORIA`, y asignar la credencial "Airtable Personal Access Token" (scopes `data.records:read`, `data.records:write`, `schema.bases:read`) y una credencial de OpenRouter en los tres nodos de modelo. El resto de los placeholders son los mismos de la pre-entrega 2.

## Pre-entrega 2: Orquestación multi-agente con sub-workflows

**Archivos (exportados de n8n):**
- [`manager_modulo2_ortiz_de_zevallos_jose.json`](manager_modulo2_ortiz_de_zevallos_jose.json): Workflow Manager.
- [`worker1_modulo2_ortiz_de_zevallos_jose.json`](worker1_modulo2_ortiz_de_zevallos_jose.json): Worker 1 · Check-in OKR.
- [`worker2_modulo2_ortiz_de_zevallos_jose.json`](worker2_modulo2_ortiz_de_zevallos_jose.json): Worker 2 · Indicadores de Personas.

El agente de la pre-entrega 1 se encapsuló como especialista y se agregó un Manager que interpreta la intención y delega (patrón Manager-Worker).

```
[Chat Trigger] → [Router: LLM + JSON estructurado] → [Switch por intención]
   ├─ CHECKIN_OKR          → [Set payload] → [Execute Workflow → Worker 1 · Check-in OKR]
   ├─ INDICADORES_PERSONAS → [Set payload] → [Execute Workflow → Worker 2 · Indicadores]
   ├─ FUERA_DE_ALCANCE     → respuesta de alcance
   └─ fallback (REVISION_HUMANA, confianza < 0,6 o falla del Router) → supervisor humano
[IF status = success] → integrar respuesta | contingencia → [Log Gmail] → [Respuesta]
```

- **Router:** Basic LLM Chain con taxonomía cerrada y Structured Output Parser; devuelve `{intencion, confianza, unidad, mes, indicador, motivo}`. Un Switch determinista decide el destino.
- **Workers:** dos sub-workflows separados, cada uno con Execute Workflow Trigger y una tarea atómica. El Worker 2 no usa LLM.
- **Handoff:** un Set limpia el payload antes de cada Execute Workflow, con *Wait for child to finish* activado. Timeouts: Manager 180 s, Worker 1 120 s, Worker 2 30 s.
- **Contrato de salida:** todo Worker devuelve `{"status": "success" | "error", "worker", "entrada", "data"}`. Ante fallos devuelve un código (`SIN_DATOS`, `ERROR_FUENTE`, `ERROR_AGENTE`, `LIMITE_ITERACIONES`) en vez de cortar la ejecución; si el sub-workflow no responde, la salida de error del Execute Workflow arma el mismo contrato.
- **Trazabilidad:** correo final con intención, Worker invocado, parámetros enviados y respuesta devuelta, sin credenciales ni trazas técnicas.
- **Prueba:** 8 casos ejecutados en n8n (check-in, indicadores, revisión humana, fuera de alcance, mes sin datos, Worker inexistente, fuente caída y consulta de todas las unidades).

**Para importarlos:** importar primero los dos Workers, copiar sus IDs en los nodos `Delegar a Worker 1` y `Delegar a Worker 2` del Manager (`PEGA_AQUI_EL_ID_DEL_WORKER_1` y `_2`), reemplazar `PEGA_AQUI_EL_ID_DE_TU_PLANILLA` (pestañas `OKR_Tracker`, `Checkins` e `Indicadores`) y `TU_CORREO@ejemplo.com`, y asignar las credenciales de OpenAI, Google Sheets y Gmail.

## Pre-entrega 1: Agente autónomo básico funcional

**Archivo:** [`checkpoint1_jose_ortiz_de_zevallos.json`](checkpoint1_jose_ortiz_de_zevallos.json), workflow exportado de n8n.

Asistente de seguimiento estratégico para la Gerencia de Personas de una empresa productora de alimentos (prototipo con datos ficticios). Un líder reporta por chat el avance de un Key Result; el agente consulta el tracker OKR, calcula avance y semáforo, registra el check-in y escala los KR en rojo.

```
[Chat Trigger] → [AI Agent · Tools Agent · máx. 7 iteraciones] → [Log observabilidad (Gmail)] → [Respuesta]
                    ↑ OpenAI Chat Model
                    ↑ Tool: consultar_estado_okr  (Google Sheets, solo lectura)
                    ↑ Tool: registrar_checkin_kr  (Google Sheets, agregar fila)
```

- **Trigger:** Chat Trigger.
- **AI Agent:** modo Tools Agent, `Max Iterations = 7`, System Prompt modular (Rol → Ámbito → Objetivo → Reglas → Escalamiento).
- **Herramientas:** 2 nodos de Google Sheets conectados lateralmente al agente, cada uno con descripción semántica de cuándo usarlo.
- **Observabilidad:** nodo final de Gmail con el estado "Tarea completada" y el Execution Log (herramientas llamadas, entrada y resultado). La salida de error del agente envía una alerta.
- **Prueba:** ejecutado manualmente en n8n con 6 casos (check-ins en rojo, amarillo y verde; consulta general; pedido de cambio de meta; pedido de datos individuales).

**Modelo:** gpt-5-mini. Los créditos gratuitos de OpenAI incluidos en n8n Cloud no permiten gpt-4o; con una API key propia se puede seleccionar gpt-4o en el nodo `OpenAI Chat Model`.

**Para importarlo:** reemplazar `PEGA_AQUI_EL_ID_DE_TU_PLANILLA` (Google Sheet con las pestañas `OKR_Tracker` y `Checkins`) y `TU_CORREO@ejemplo.com`, y asignar las credenciales de OpenAI, Google Sheets y Gmail.
