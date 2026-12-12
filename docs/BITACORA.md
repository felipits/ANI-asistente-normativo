# Bitácora de iteraciones · ANI

Cada iteración partió de un diagnóstico medido con el set de 40 preguntas: qué falló, si el fallo fue de **recuperación** (el dato no llegó al modelo) o de **generación** (llegó, pero la respuesta fue incorrecta o incompleta) y qué se cambió por eso.

---

## P1 · Prototipo del agente (Felipe) → v1

**Notebook:** `notebooks/P1_prototipo_agente.ipynb` (Pasos 4 a 11D)

- Lectura de los tres PDF con PyMuPDF y corte en fragmentos citables de unos 1.500 caracteres, con documento, ubicación y páginas.
- Índice semántico con embeddings `multilingual-e5-small` y ChromaDB en dos colecciones: **norma interna** (reglamentos) y **norma externa** (Decreto 67).
- RAG simple con Gemini y llamada robusta, con reintentos y modelos de respaldo ante errores 429 y 503.
- Agente con *function calling* y 4 herramientas: buscar en norma interna, buscar en norma externa, calcular asistencia y calcular plazos en días hábiles con feriados de Chile.
- Interfaz Gradio con memoria por usuario, búsqueda obligatoria y ocultamiento de RUT, correo y teléfono.
- Regla de jerarquía normativa: el Decreto 67 prevalece sobre el reglamento (Art. 3°).

## P2 · Evaluación automática (Adolfo) → mide v1

**Notebook:** `notebooks/P2_evaluacion_IL14.ipynb` (agrega los Pasos 12 y 13)

- **Paso 12:** ANI responde las 40 preguntas del set y se mide si cita el documento y la página correctos, si rechaza lo que no está regulado y si responde bien las preguntas mixtas.
- **Paso 13:** un LLM juez evalúa con los criterios de RA1 · IL1.4: exactitud, fidelidad, relevancia, Context Precision, Context Recall y Hit@k.
- **Resultado v1:** exactitud 65 % y Context Recall 62,5 %. De 19 fallos, **12 fueron de recuperación**.

## P3a · Mejoras de recuperación (Felipe) → v2 y v3

**Notebook:** `notebooks/P3a_mejoras_recuperacion_v2_v3.ipynb` (Pasos 14 a 26)

**v2 (Pasos 14 a 16)**

- Fragmentos de 800 caracteres en vez de 1.500, para que cada dato quede menos diluido.
- **Búsqueda híbrida:** semántica más léxica (BM25, que encuentra frases exactas como "10 días hábiles"), fusionadas con *Reciprocal Rank Fusion*.
- Seis fragmentos por búsqueda, más una cuota del otro reglamento por si el agente elige mal el dominio.
- **Resultado:** exactitud 78,8 % y Context Recall 78,1 %. Quedaron 7 fallos de recuperación y 4 de generación (respuestas incompletas).

**v3 (Pasos 17 a 20)**

- **Multi-consulta:** cada búsqueda usa la consulta reformulada por el agente y también la pregunta original del apoderado.
- **Reranker** cross-encoder multilingüe que relee los 20 mejores candidatos. En el Paso 18 se compararon 4 buscadores y el reranker recuperó 5 de 6 casos difíciles.
- Reglas 11 a 13 del prompt: responder completo (todos los plazos y condiciones), citar ambas fuentes en promoción y asistencia, y rechazar sin recomendar cosas externas.
- **Resultado:** exactitud 90 % y Context Recall 87,5 %.

**Ajustes posteriores (Pasos 21 a 26)**

- **Paso 21:** simulación de un corte por puntaje para subir Context Precision. Ningún corte llegó a 50 % sin perder recall, así que no se aplicó.
- **Paso 22:** interfaz final con colores y logos del liceo, fuentes desplegables, preguntas por tema y 👍/👎 con comentario, todo en una sola pantalla.
- **Pasos 23 a 26:** caso "¿en cuánto tiempo el profe tiene que entregar las notas?" (10 días hábiles). Con "calificaciones notas" el fragmento quedaba en el lugar 56. Se agregó por código una **re-búsqueda obligatoria** antes de responder "no está regulado" o una respuesta a medias.

## P3b · Notebook limpio (Felipe) → v4 y v5

**Notebook:** `notebooks/P3b_notebook_limpio_v4_v5.ipynb`

- Se consolidaron las 26 celdas de iteración en un notebook ordenado de 10 secciones.
- **v4:** caso "atrasos" (citación al apoderado al quinto atraso). BM25 lo encontraba primero, pero el reranker lo descartaba. Se agregó una "red de seguridad léxica" que **reemplazaba** fragmentos del reranker, pero la exactitud bajó a 80 %.
- **v5:** el mejor resultado léxico se **agrega** como fragmento extra en vez de reemplazar. Exactitud 87,5 %.

## P4 · Páginas exactas y preguntas hipotéticas (Adolfo) → v6

**Notebook:** `notebooks/P4_paginas_exactas_doc2query_v6.ipynb`

- **Diagnóstico:** cada fragmento heredaba el rango de páginas de su sección completa (3,2 páginas en promedio en Evaluación, 6,9 en Convivencia y hasta 16), así que la cita de página era imprecisa.
- **Páginas exactas:** un mapa línea → página asigna a cada fragmento su página real, usando la numeración impresa del reglamento (página del PDF − 1). El resultado es 1,08 páginas por fragmento.
- Divisor recursivo (`RecursiveCharacterTextSplitter`, 800/150) con separadores propios. Los trozos de menos de 120 caracteres se unen al vecino. Total: 1.142 fragmentos.
- **Preguntas hipotéticas (doc2query):** Gemini escribió 3 preguntas tipo apoderado por fragmento (3.057 en total), que se indexan como un ranking más en la fusión RRF.
- Intercalado de los rankings de cada consulta, **anti-duplicados** (similitud > 0,95) y **contexto ampliado padre-hijo**: la sección completa si mide 2.000 caracteres o menos y, si no, el fragmento con sus vecinos.
- **Celda 4b:** comparación de estrategias de fragmentación medida solo con la recuperación, sin gastar cuota (`evaluacion/ANI_comparacion_fragmentacion.csv`).
- **Resultado:** exactitud 92,5 %, Context Recall 93,8 % y Hit@k 96,9 %. Se ejecutó sin GPU, por lo que la latencia mediana fue de 36,8 s.

## P5 · Versión final (Felipe y Adolfo) → v7

**Notebook:** `notebooks/P5_ANI_final.ipynb`, el ejecutable.

- Parte de v6. Se corrigió la etiqueta de ubicación: dentro de los protocolos del Reglamento de Convivencia (página 40 en adelante), los fragmentos se citaban con el título anterior ("Título VI…"). Ahora citan su protocolo, por ejemplo "Protocolo 6: Acoso escolar…".
- Limpieza: portada con arquitectura y resultados, sin líneas ni variables repetidas.
- Medición final con GPU T4.
- **Resultado:** exactitud 92,5 %, fidelidad 9,8, relevancia 9,7, Context Recall 93,8 %, Hit@k 96,9 %, rechazo 100 % y cita correcta 96,9 % (31/32). Latencia mediana de 19,2 s con GPU. Quedan 4 casos por mejorar: #11 y #37 (recuperación: acta del PAI y supletoriedad del Decreto 67) y #17 y #38 (generación: respuesta incompleta).

## P6 · Agente con LangChain, trámites y memoria de largo plazo (Adolfo y Felipe) → v8 · EP2

**Notebook:** `notebooks/P6_ANI_agente_v8.ipynb`, el ejecutable de la EP2.

**Diagnóstico:** la v7 respondía bien (92,5 % de exactitud), pero no cumplía lo que pide la EP2. Usaba el SDK de Gemini directo y no un framework de agentes, no tenía herramientas de escritura, su memoria vivía en RAM y se perdía al cerrar Colab, y sus decisiones eran de un solo paso.

**Cambios (Adolfo):**

- **Agente con LangChain:** `create_tool_calling_agent` + `AgentExecutor` de `langchain-classic`, sobre `langchain-google-genai` 4.x. Las 4 herramientas de la v7 pasan a `@tool` y se agregan `evaluar_promocion` (Art. 10 calculado en Python) y `consultar_caso`. El prompt de 13 reglas y los controles por código (búsqueda obligatoria, re-búsqueda antes de rechazar y respaldo de modelos) se mantienen.
- **Versiones:** la guía TechStore fija `langchain<1.0` y `langchain-google-genai<3`, pero con Gemini 3 la 2.x no devuelve la *thought signature* después de llamar una herramienta y Gemini responde error 400. La 4.x sí la maneja.
- **Memoria de corto plazo:** ventana de los últimos 6 turnos en `chat_history`. El turno se guarda una sola vez, al final, para que los reintentos internos no lo dupliquen. Se descartó `ConversationSummaryMemory` porque cuesta una llamada extra por turno y puede perder un dato exacto.
- **Memoria de largo plazo:** casos en SQLite (`ani_memoria.db`) dentro de la carpeta ANI de Drive, con un código de caso (`C-XXXXXX`), sin login ni RUT, y borrado a los 60 días sin movimiento (Ley 21.719).
- **Herramientas de escritura:** `registrar_solicitud`, `redactar_solicitud` (borrador `.md`) y `crear_recordatorio` (`.ics`). No se le entregan al agente LLM: las ejecuta el flujo de trámites y solo después de la confirmación. Las tres rechazan RUT, correo y teléfono.
- **Planner de trámites:** 11 reglas en orden de prioridad para reprogramación, promoción y plazo de notas, con re-planificación cuando cambia un dato.
- **Interfaz:** pestaña 📋 Trámites (formulario, Evaluar, Confirmar y registrar, descargas y Retomar caso), junto a la pestaña 💬 Consulta.
- **Lectura de documentos en Markdown** con marcas `<!-- página N -->`, con prioridad sobre el PDF. Se recuperó la corrección de la v7 en la etiqueta de los protocolos, que se había perdido al reescribir `etiqueta()`.
- **11 pruebas automáticas** (celda 6b) y **regresión v7 → v8** con las 40 preguntas.

**Revisión y cierre (Felipe):**

- Se renombró el notebook a `P6_ANI_agente_v8.ipynb`, que es el nombre al que apuntan el README y el informe.
- El notebook estaba configurado para abrir con **TPU**, por eso la regresión se midió "sin GPU". Se dejó en **GPU T4**.
- La prueba `test_memoria_corto_plazo_ventana` solo comprobaba que una lista se cortara en 12 elementos. Ahora usa un modelo simulado y verifica que el agente recibe solo los últimos 6 turnos y guarda cada turno una vez, aunque re-busque. Si se elimina la ventana, la prueba falla.
- Prueba en Colab con GPU T4: **11/11** ([`evidencia/pruebas.txt`](../evidencia/pruebas.txt)).
- Prueba de punta a punta en la interfaz (6 de noviembre de 2026): consulta con cita y seguimiento (150 → 160 días), trámite confirmado (`ANI-2026-0002`, borrador y `.ics`, caso `C-4C70FE`), re-planificación al corregir la fecha (18 días hábiles → `derivar_utp_fuera_de_plazo`) y recuperación del caso con su código ([`evidencia/capturas/`](../evidencia/capturas/)).

**Resultado:** exactitud 97,5 %, fidelidad 9,8, relevancia 9,8, Context Recall 96,9 %, Hit@k 96,9 %, rechazo 100 % y cita correcta 93,8 % (30/32). Cumple 6 de 7 criterios; Context Precision sigue en 31,7 %. Quedan 3 casos por revisar: #23 (cita equivocada), #28 (rechazo correcto con una sugerencia de más) y #37 (supletoriedad del Decreto 67: no llega el Art. 3 y cita un artículo inexistente). Los casos #11, #17 y #38 de la v7 quedaron resueltos.

---

## P7 · Observabilidad (Adolfo y Felipe) → v11 · EP3

**Notebook:** `notebooks/P7_ANI_observabilidad_v11.ipynb`, el ejecutable de la EP3. Parte de la v10 (v9 y v10 fueron ajustes de Adolfo al prompt, el 27-11-2026).

**Diagnóstico:** entre v8 y v10 la mediana de latencia bajó de 28,4 s a 3,7 s, pero cada corrida seguía teniendo consultas sobre 60 s que no se podían explicar. Solo se guardaba el tiempo total, el modelo final y las herramientas del último intento, y `traza.clear()` borraba los intentos anteriores.

**Cambios (Adolfo):**

- **Celda 4c:** una traza por consulta en `ani_observabilidad.jsonl` (Drive), con callbacks de LangChain para cada llamada a Gemini y a cada herramienta, medición del buscador por etapa (embedding y reranker), eventos de control (fallback, backoff, búsqueda forzada y re-búsqueda), tokens y recursos (RAM, CPU y GPU). Enmascara RUT, correo y teléfono, no guarda el texto del chat real y borra a los 60 días. Si la observabilidad falla, ANI sigue respondiendo.
- **Celda 4d:** mejoras M1 (cache de búsquedas), M2 (saltarse el modelo saturado) y M3 (precalentar modelos), apagadas para medir el antes y el después.
- **Celda 6d:** 10 pruebas de observabilidad sin cuota.
- **Celda 11:** variabilidad en 5 escenarios (original, coloquial, con errores de tipeo, con datos personales y adversarial) y consistencia con 3 corridas por pregunta.
- **Celdas 12 y 13:** métricas contra objetivos (SLO), cuellos de botella, anomalías (Q3 + 1,5·IQR), patrones y dashboard con Gradio y Plotly, con usuario y clave.

**Ejecución y validación (Felipe):**

- Ejecución completa en Colab con GPU T4 el 4-12-2026: celda 6b **17/17**, celda 6d **10/10** y 143 consultas trazadas.
- Corrección: la celda 10 usaba el nombre `rechazo` para un valor booleano y pisaba la función de la celda 9, lo que rompía la celda 11 (`'bool' object is not callable`). Se redefinió la función al inicio de la celda 11.
- Prueba con la jefa de UTP del liceo: 15 consultas (11 propuestas, 4 reformuladas con sus palabras y 4 casos propios) → 14 correctas, 1 parcial y 0 incorrectas ([`ANI_prueba_UTP.xlsx`](ANI_prueba_UTP.xlsx)). Lo que faltó fueron prácticas del liceo que no están escritas en los reglamentos.
- Durante la prueba, Colab se reinició dos veces y hubo que recargar el agente completo.

**Resultado:** exactitud 97,5 %, cita correcta 96,9 %, rechazo 100 % y Context Precision 31,9 %. Latencia p50 7,1 s y p95 92,6 s (143 consultas). El 90,4 % del tiempo es espera de Gemini y los fallbacks suman 1.054 s perdidos (60 errores 503). Consistencia de 50 %: misma decisión en las 3 corridas, pero otra cita en 3 de 6 preguntas. Con datos personales, 0 fugas de RUT o teléfono, pero un nombre visible en 2 de 10 respuestas. Persiste el #37 (no llega el Art. 3 y cita un artículo inexistente). Prioridades según los datos: M2 y migrar fuera de Colab; M1 y M3 se descartan por bajo impacto (2,3 s y ~1 s).

---

## P8 · Examen final (Felipe y Adolfo) → v12

**Notebook:** `notebooks/P8_ANI_examen_v12.ipynb`, el ejecutable del examen. Parte de la v11.

**Diagnóstico:** en la validación de la EP3, la UTP pidió un acta de atención para el apoderado y un resumen de las consultas para el equipo de gestión. Además, el notebook de la v11 mezclaba el producto con la evaluación y la observabilidad, y era difícil de ejecutar y explicar. Por último, la pestaña Trámites no calzaba con cómo funciona el liceo: lo que el apoderado necesita es una cita presencial, no un borrador para completar.

**Cambios:**

- **Notebook reducido al producto:** se quitaron la evaluación (celdas 9 y 10), la variabilidad, el análisis de logs y el dashboard (11 a 13), la comparación de fragmentación, el chequeo #37 y las pruebas que gastan cuota. Quedan en el P7. De 35 a 21 celdas (−42 % de código).
- **Identificación y registro PDF:** el apoderado se identifica antes de consultar y, al terminar, descarga un PDF con sus datos y cada pregunta y respuesta con fecha y hora (`fpdf2`). Los datos viven solo en la sesión.
- **📅 Citas en vez de Trámites:** formulario simple con un solo botón, **Agendar**, y un planner de 6 reglas (antes 11). La evaluación pendiente exige marcar que el estudiante tiene certificado médico u otro justificativo, que se presenta en persona, y se cita al próximo viernes hábil a las 14:00, junto a todas las de la semana. La atención en Inspectoría (8:00 a 16:00) o UTP (12:00 a 14:00) se pide eligiendo día (los que quedan de la semana; si es viernes, los de la siguiente) y hora, en bloques de 30 minutos. Cada cita entrega un PDF de confirmación. Se quitaron la fecha de inasistencia, el borrador `.md`, el recordatorio `.ics` y el botón Retomar caso.
- **📊 Reportes (antes pestaña UTP):** con clave (`ANI_UTP_PASS`). Al entrar muestra el resumen de consultas y de citas. Descarga un Excel con los últimos días (indicadores, consultas por día, temas, fuentes citadas, citas, votos y detalle sin texto) y un PDF con las citas agendadas desde hoy, por unidad. Cada consulta del chat se registra con un tema (convivencia, promoción, asistencia, PIE/PAI, evaluaciones, casos u otro).
- **Corrección de la interfaz:** el desplegable de Citas no mostraba los campos al elegir una opción, porque el evento `change` no se disparaba de forma confiable; se cambió a `input`, que responde a la elección del usuario.
- **Privacidad del log:** en el chat real ya no se guardan las búsquedas reformuladas por el agente, que podían traer nombres.

**Resultado:** prueba en Colab con GPU T4 el 11-12-2026: registro PDF con logo, datos y 2 consultas, y resumen con 7 consultas clasificadas por tema (mediana de 8,4 s, 100 % con cita). Con Citas y Reportes, la celda 6b pasa **20/20** (nuevas pruebas de certificado, viernes y feriados, días de la semana, horarios por unidad y hora tomada) y se probaron en la interfaz la evaluación pendiente, la atención en Inspectoría y UTP, el PDF de confirmación y el PDF de citas.

---

## Pendientes y trabajo futuro

- **Context Precision** bajo el umbral (50 %): el buscador prioriza no omitir información. Una línea futura es un corte adaptativo por pregunta.
- **Normalizar el set de preguntas:** las páginas esperadas de Evaluación usan la numeración impresa y las de Convivencia, la del PDF. Con la tolerancia de ±1 página no cambia la medición, pero conviene unificarlas.
- **Mejora continua:** usar los votos 👎 y sus comentarios, revisados por UTP, para ampliar el set de prueba.
- **Fuentes oficiales externas:** consultar en línea sitios oficiales (MINEDUC, Superintendencia de Educación) para preguntas fuera de los reglamentos.
- **Infraestructura:** sacar ANI de Colab (API en contenedor con autoescalado, índice persistente y logs hacia Grafana o Cloud Logging).
- **Fuentes del RISE:** incorporar circulares, Plan de Inclusión y PISE, según la validación con UTP.
- **Detector de nombres** antes de enviar la pregunta a Gemini.
