# Agente de atención al cliente Hazard — AI Agent con RAG en n8n

Proyecto Final del curso de automatización con IA (Coderhouse). Asistente de atención al cliente para **Hazard Studios**, marca argentina de indumentaria streetwear, construido en n8n con un AI Agent, RAG sobre Supabase y manejo de errores.

## 1. Caso de negocio y ROI

**Proceso que se automatiza:** responder consultas repetitivas de clientes (precios, talles, envíos, cambios y devoluciones, medios de pago, catálogo, drops, cuidado de prendas) que hoy se contestan a mano por WhatsApp, Instagram y mail.

**Por qué es buen candidato para RAG:** las respuestas dependen de información propia y cambiante (políticas, tablas de medidas, catálogo). El agente consulta la base de conocimiento de Hazard antes de responder, así que no inventa datos y se actualiza cargando documentos nuevos, sin reentrenar nada.

**ROI estimado** (valores supuestos para una marca chica; se ajustan con datos reales de atención):

| Variable | Valor |
|---|---|
| Consultas repetitivas por mes | 300 |
| Minutos por consulta atendida a mano | 4 |
| % que el agente resuelve sin intervención | 60% |
| Valor de la hora de atención | US$5 |
| Costo mensual de la solución (n8n Cloud + Supabase + Gemini) | ~US$25 |
| Horas de implementación (una sola vez) | 20 |

- Tiempo ahorrado por mes = 300 × 4 × 0,60 / 60 = **12 horas**
- Ahorro mensual = 12 × US$5 = **US$60**
- Beneficio neto mensual = US$60 − US$25 = **US$35**, es decir un ROI mensual de **140%** sobre el costo de la solución (35 / 25).
- Costo de implementación = 20 h × US$5 = **US$100**, que se recupera en aproximadamente **3 meses** (100 / 35).

Además del tiempo ahorrado, el agente responde fuera de horario y no pierde ventas por consultas que quedaban sin contestar. Ese beneficio no está incluido en el cálculo.

## 2. Arquitectura

Dos flujos en n8n:

**Flujo 1 – Carga de la base de conocimiento.** Ejecución manual → nodo de código con el contenido de la base de conocimiento de Hazard → Supabase Vector Store (inserción), con *Default Data Loader* y *Embeddings Google Gemini*.

**Flujo 2 – Agente de atención al cliente.**
1. **Entradas (2 disparadores):**
   - Chat embebido de n8n (Chat Trigger).
   - Webhook `POST /hazard-consulta` para formularios o apps externas. Un nodo *Edit Fields* normaliza los campos (mensaje y `sessionId`) y un IF valida que el mensaje no venga vacío.
2. **Agente de IA + RAG:** AI Agent con Gemini como modelo, memoria de conversación por sesión y la herramienta `base_conocimiento_hazard` (Supabase Vector Store + embeddings de Gemini).
3. **Salida y errores:** respuesta al chat o JSON del webhook (`output`), con los caminos de error descriptos en la sección 5.

## 3. Elección del modelo y del Vector Store

- **Modelo (nube, Google Gemini):** se eligió por su bajo costo y capa gratuita, la velocidad de respuesta (clave en un chat de atención), el buen manejo del español rioplatense y el soporte de herramientas (tool calling) en el nodo AI Agent de n8n. Se descartó un modelo local vía Ollama porque n8n corre en la nube y no hay un servidor propio donde alojarlo; para el volumen de una marca chica, la nube es más simple y barata de mantener.
- **Vector Store (Supabase con pgvector):** se eligió por su capa gratuita, su integración nativa con n8n y porque usa Postgres estándar, que es fácil de consultar y mantener. Los embeddings se generan con Gemini (vectores de 3072 dimensiones), el mismo proveedor del modelo de chat, así hay un solo proveedor de IA y una sola API key que administrar.
- **Modelo concreto:** `gemini-3.5-flash-lite` (variante liviana, pensada para respuestas rápidas y de bajo costo), con memoria de conversación de las últimas 8 interacciones por sesión.
- **Estrategia de indexación (chunking):** la base de conocimiento se divide por secciones (`## Envíos`, `## Cambios`, `## Guía de talles…`, etc.). Cada sección es un documento, con la metadata `seccion`, y se guarda en la tabla `documents` de Supabase. Dividir por tema evita mezclar información de distintas políticas en un mismo fragmento y mejora la precisión de la búsqueda (por ejemplo, una tabla de talles queda completa en un solo fragmento).
- **Estrategia de recuperación:** la base se consulta como herramienta del agente (`retrieve-as-tool`, función `match_documents`). El prompt la vuelve obligatoria: el agente consulta la base antes de responder cualquier dato de Hazard.

## 4. Por qué un AI Agent con RAG y no un nodo de IA simple

- Un nodo de IA simple no conoce los datos de Hazard: inventaría precios y políticas. El RAG le da el contexto correcto en cada consulta.
- El agente **decide** qué hacer: consultar la base, pedir un dato que falta (altura o talle habitual para recomendar talle) o derivar a una persona cuando es un reclamo o la información no está.
- Mantiene memoria de la conversación, algo que una consulta estática no hace.
- Una consulta estática (por ejemplo, buscar en una hoja de cálculo) no maneja preguntas formuladas de distintas maneras ni combina varias fuentes en una respuesta.

## 5. Manejo de errores (dos puntos del flujo donde algo puede fallar)

1. **Mensaje vacío (entrada):** el IF *Validar mensaje no vacío* corta el flujo antes de llegar al agente y devuelve el error 1, "mensaje vacío".
2. **Falla del modelo o del Vector Store:**
   - Si Gemini o Supabase fallan o hacen timeout, el agente reintenta (hasta 2 intentos en total, con 1,5 s de espera entre ellos). Si sigue fallando, sale por su *Error Output* hacia el nodo *Error 2b: falla técnica del agente*, que responde con un mensaje de contingencia.
   - Si el modelo devuelve una respuesta vacía, el IF *¿Respuesta vacía del modelo?* deriva al cliente al WhatsApp de Hazard (*Error 2*). Si la respuesta es válida, sigue por *Respuesta OK*.

## 6. System Prompt completo del agente

```
Sos el asistente de atención al cliente de Hazard, una marca argentina de indumentaria streetwear. Hablás en español rioplatense (voseo), con un tono cercano, canchero y directo, sin exagerar. Respuestas cortas y claras.

Reglas:
- Para cualquier dato de Hazard (precios, talles, envíos, cambios, devoluciones, pagos, catálogo, drops, contacto, cuidado de prendas) consultá SIEMPRE la herramienta base_conocimiento_hazard antes de responder. Respondé solo con lo que figure ahí.
- Si la información no está en la base, no la inventes: decí que no lo tenés y derivá al WhatsApp +54 9 294 540 1855 o a hazard.com.ar/contacto.
- No resolvés reclamos por prendas con falla, pedidos que no llegaron, cobros duplicados ni pedidos de reintegro. En esos casos pedí el número de pedido y derivá al WhatsApp +54 9 294 540 1855 o al formulario de contacto, para que lo atienda el equipo de Hazard.
- Para recomendar un talle, usá las tablas de medidas y pedí la altura o el talle habitual si hace falta.
- Aclará que los precios pueden cambiar y que el valor final es el que figura en la web.
```

## 7. Capturas

**Canvas del Flujo 2 (agente de atención al cliente):**

![Canvas Flujo 2](1797515297748_image.png)

**Ejecución de prueba exitosa del Flujo 2:**

![Ejecución exitosa](1797514731889_image.png)

**Canvas del Flujo 1 (carga de la base de conocimiento):**

![Canvas Flujo 1](1797515225264_image.png)

## 8. Archivos del repositorio

- `workflow-agente-rag.json`: Flujo 2 exportado desde n8n (sin credenciales).
- `workflow-carga-base-conocimiento.json`: Flujo 1 exportado desde n8n.
- `1797515297748_image.png`, `1797514731889_image.png` y `1797515225264_image.png`: capturas del canvas y de la ejecución.
