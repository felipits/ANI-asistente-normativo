<p align="center">
  <img src="ANI/logo_liceo.png" height="90" alt="Logo del liceo">
</p>

# ANI · Asistente Normativo Institucional

Agente de IA que acompaña a apoderados y apoderadas del **Liceo Polivalente Guillermo Labarca Hubertson** en dos tareas:

1. **Responder dudas** sobre el *Reglamento de Evaluación y Promoción 2026*, el *Reglamento Interno de Convivencia Escolar 2026* y el *Decreto 67/2018 (MINEDUC)*. Cada respuesta cita el **documento, la ubicación (título, punto, protocolo o artículo) y la página**. Si algo no está en los documentos, ANI lo dice en vez de inventarlo.
2. **Agendar citas presenciales**: la evaluación pendiente de un estudiante que faltó a una prueba con certificado médico u otro justificativo (se rinde el próximo viernes a las 14:00, junto a todas las de la semana) y horas de atención en Inspectoría (8:00 a 16:00) o UTP (12:00 a 14:00), en bloques de 30 minutos. **Solo agenda cuando el apoderado presiona Agendar** y entrega un PDF de confirmación.

> Proyecto de la asignatura **ISY0101 · Ingeniería de Soluciones con IA** (DUOC UC), desarrollado por **Felipe Villalobos** y **Adolfo Medina**. La EP1 construyó el asistente de consultas (v1 → v7). La EP2 lo convirtió en un agente con LangChain que también hace trámites (v8). La EP3 le agregó observabilidad: trazas por consulta, métricas, análisis de logs, dashboard de monitoreo y validación con UTP (v11). Para el examen final, el apoderado se identifica y descarga un registro PDF de su consulta, los trámites pasaron a ser citas presenciales y el equipo de gestión accede con clave a los reportes: un resumen en Excel y el PDF de citas agendadas (v12).

---

## Cómo ejecutarlo

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/felipits/ANI-asistente-normativo/blob/main/notebooks/P8_ANI_examen_v12.ipynb)

1. **Copia la carpeta [`ANI/`](ANI/) de este repositorio a tu Google Drive.** Tiene que llamarse `ANI` y puede ir en cualquier lugar dentro de *Mi unidad*. Debe contener los documentos (`.pdf` o `.md`), `ANI_preguntas_hipoteticas.json`, `ANI_set_preguntas_prueba.xlsx` y los dos logos. Si un documento está en `.md` y en `.pdf`, ANI usa el `.md`.
2. Haz clic en **Abrir en Colab** (arriba).
3. **Entorno de ejecución → Cambiar tipo de entorno de ejecución → T4 GPU → Guardar.** Sin GPU funciona, pero cada respuesta tarda más.
4. Crea una clave gratuita de Gemini en [Google AI Studio](https://aistudio.google.com/apikey) y guárdala en el ícono 🔑 *Secretos* de Colab con el nombre `GEMINI_API_KEY`, con *Acceso al notebook* activado. Agrega también `ANI_UTP_PASS`, la clave de la pestaña 📊 Reportes (si no existe, el notebook muestra una clave temporal).
5. Elige **Entorno de ejecución → Ejecutar todas**. Si el notebook está compartido, Colab desactiva esa opción: ejecuta cada celda en orden con **Mayús + Intro**. Tarda unos 5 a 10 minutos con GPU. Acepta el acceso a Google Drive cuando Colab lo pida. Si Colab pide reiniciar la sesión después de la celda 1, reinicia y vuelve a ejecutar.
6. La celda **6b** muestra las pruebas automáticas (`20/20`) y la celda **7** entrega un link `…gradio.live` con la interfaz, que funciona mientras Colab esté abierto.

**Ojo:** el P8 contiene solo el producto. La evaluación (40 preguntas + juez LLM), la variabilidad, el análisis de logs y el dashboard están en el [P7](notebooks/P7_ANI_observabilidad_v11.ipynb), que tarda unos 30 a 40 minutos y gasta cuota de Gemini. Si no quieres ejecutarlo, los notebooks muestran sus salidas directamente en GitHub.

La memoria de casos y citas (`ani_memoria.db`) se crea sola en tu carpeta `ANI` la primera vez.

## Arquitectura

ANI tiene tres pestañas. Las dos primeras son dos flujos que comparten la memoria de largo plazo:

- **💬 Consulta:** el apoderado se identifica y un agente con LLM entiende la pregunta, elige herramientas y responde con citas. Al terminar, descarga el registro de su consulta en PDF.
- **📅 Citas:** un planner determinista de 6 reglas decide la cita y solo agenda cuando el apoderado presiona **Agendar**.
- **📊 Reportes:** con clave, para el equipo de gestión: resumen de consultas en Excel y PDF de citas agendadas.

```mermaid
flowchart TD
    U(["Apoderado"]) --> UI["Interfaz Gradio"]

    UI -->|"💬 Consulta"| ID["Identificación<br/>solo en la sesión"]
    ID --> PII["Oculta RUT, correo y teléfono"]
    PII --> AG
    subgraph AGENTE["Agente LangChain · AgentExecutor + Gemini"]
        MC[("Memoria de corto plazo<br/>últimos 6 turnos")] -.-> AG["Ciclo ReAct<br/>elige herramienta"]
    end
    AG --> T1["buscar_norma_interna"]
    AG --> T2["buscar_norma_externa"]
    AG --> T3["calcular_asistencia"]
    AG --> T4["calcular_plazo_habil"]
    AG --> T5["evaluar_promocion"]
    AG --> T6["consultar_caso"]
    T1 & T2 --> RAG["Buscador RAG<br/>e5 + BM25 + preguntas hipotéticas<br/>fusión RRF + reranker"]
    RAG --> DOCS[("Reglamentos y Decreto 67<br/>ChromaDB")]
    AG --> CTRL{"Controles por código<br/>¿buscó? ¿va a rechazar?"}
    CTRL -->|"no buscó o va a rechazar: re-busca"| AG
    CTRL -->|"ok"| R1["Respuesta con cita<br/>+ 👍/👎"]
    R1 --> PDF1["Al terminar: registro PDF"]

    UI -->|"📅 Citas · Agendar"| F["Tipo de cita, nombres y curso<br/>+ certificado o día y hora"]
    F --> PL["Planner determinista<br/>6 reglas · re-planificación"]
    PL --> ESC{"¿Faltan datos, falta el certificado<br/>o la hora se ocupó?"}
    ESC -->|"sí"| R2["Aviso: no agenda"]
    ESC -->|"no"| W["agendar_cita"]
    W --> OUT["PDF de confirmación"]

    W --> ML[("Memoria de largo plazo<br/>casos y citas en SQLite (Drive)")]
    T6 --> ML

    G(["Equipo de gestión"]) -->|"📊 Reportes · clave"| REP["Excel de 7 a 60 días (sin nombres)<br/>+ PDF de citas agendadas"]
    LOG[("Log de observabilidad<br/>sin texto del chat")] -.-> REP
    ML -.-> REP
```

El mismo diagrama, en la versión de la presentación del examen: [`docs/ANI_diagrama_orquestacion_v12.png`](docs/ANI_diagrama_orquestacion_v12.png) (el de la EP2 es [`docs/ANI_diagrama_orquestacion_v8.png`](docs/ANI_diagrama_orquestacion_v8.png)).

| Componente | Implementación |
|---|---|
| Fragmentación | PDF (PyMuPDF) o Markdown, por sección, artículo, punto o protocolo. Fragmentos de 800 caracteres con solape de 150 y su **página exacta** (1.142 fragmentos) |
| Preguntas hipotéticas | *doc2query*: 3 preguntas tipo apoderado por fragmento (3.057 en total), generadas una vez con Gemini |
| Recuperación | Multi-consulta + búsqueda híbrida: semántica (`multilingual-e5-small` + ChromaDB), léxica (BM25) y preguntas hipotéticas, con fusión RRF, reranker `mmarco-mMiniLMv2-L12`, anti-duplicados y contexto ampliado a la sección |
| Agente | LangChain (`AgentExecutor` + `create_tool_calling_agent`) con Gemini (`gemini-3.1-flash-lite` y dos modelos de respaldo ante saturación o cuota) |
| Memoria de corto plazo | Ventana con los últimos 6 turnos de la conversación |
| Memoria de largo plazo | Casos y citas en SQLite dentro de Drive, sin RUT ni login. Los casos se identifican por un código (`C-4E9B52`); las citas guardan nombre del estudiante, apoderado y curso. Se borran a los 60 días |
| Citas | Planner de 6 reglas en orden de prioridad, re-planificación cuando cambian los datos y agenda solo cuando el apoderado presiona Agendar |
| Controles | Búsqueda obligatoria, re-búsqueda antes de responder "no está regulado", ocultamiento de datos personales y panel de trazabilidad |
| Interfaz | Gradio con tres pestañas: 💬 Consulta (identificación, chat, fuentes desplegables, preguntas frecuentes, 👍/👎 con comentario y registro PDF), 📅 Citas (formulario simple con un botón Agendar y PDF de confirmación) y 📊 Reportes (con clave: Excel y PDF de citas) |

### Herramientas

| Tipo | Herramienta | Qué hace | La usa |
|---|---|---|---|
| Consulta | `buscar_norma_interna` | Busca en los reglamentos del liceo (evaluación o convivencia) | Agente |
| Consulta | `buscar_norma_externa` | Busca en el Decreto 67/2018 | Agente |
| Consulta | `consultar_caso` | Recupera un caso guardado por su código | Agente |
| Razonamiento | `calcular_asistencia` | Calcula el % de asistencia y lo compara con el 85 % | Agente |
| Razonamiento | `calcular_plazo_habil` | Suma días hábiles, descontando fines de semana y feriados de Chile | Agente |
| Razonamiento | `evaluar_promocion` | Aplica el Art. 10 (promedio 4,5 con 1 reprobada, 5,0 con 2, asistencia 85 %) | Agente |
| Escritura | `agendar_cita` | Guarda la cita (`CITA-XXXXXX`) con unidad, día, hora, estudiante, apoderado y curso; no repite una hora tomada ni duplica al mismo estudiante el mismo viernes | Flujo de citas |

Las herramientas de cálculo hacen la operación en Python, no en el modelo. La de escritura rechaza los datos si detecta un RUT, un correo o un teléfono, y **el agente LLM no tiene acceso a ella**: solo la ejecuta el flujo de citas, cuando el apoderado presiona Agendar. Después, la interfaz genera el PDF de confirmación.

### Reglas del planner de citas

Se evalúan en orden y el planner se detiene en la primera que se cumple.

| # | Si… | ANI hace | ¿Agenda? |
|---|---|---|---|
| 1 | No eligió un tipo de cita | Pide elegir qué necesita | No |
| 2 | Faltan el nombre del apoderado, del estudiante, el curso o la hora | Avisa qué falta | No |
| 3 | Evaluación pendiente sin la casilla del certificado | Pide marcar que tiene certificado médico u otro justificativo, que se presenta en persona (Reglamento de Evaluación, Art. 5) | No |
| 4 | Evaluación pendiente con certificado | Cita al próximo viernes hábil a las 14:00, junto a las evaluaciones pendientes de la semana (si es feriado, al siguiente) | Sí |
| 5 | La hora elegida ya se ocupó | Pide elegir otra | No |
| 6 | La hora está libre | Agenda la atención en Inspectoría o UTP | Sí |

Horarios: Inspectoría de 8:00 a 16:00 y UTP de 12:00 a 14:00, de lunes a viernes, en bloques de 30 minutos. Se ofrecen los días hábiles que quedan de la semana desde mañana; si ya no queda ninguno (viernes o fin de semana), los de la semana siguiente. Los umbrales del reglamento (85 %, 4,5 y 5,0) que usan las herramientas del agente están definidos una sola vez en la celda 1, con el artículo de donde salen.

## Ejemplos de flujo

**Consulta con memoria de corto plazo**
1. *"Mi hijo ha ido 150 de 180 días de clases. ¿Repite?"* → el agente usa `calcular_asistencia` (83,3 %) y busca en el reglamento y en el decreto. Responde que está bajo el 85 % y que la promoción la resuelven Dirección y UTP, con las citas.
2. *"¿Y si fueron 160 días?"* → entiende que es la misma situación sin que se repita (88,9 %, cumple).

**Cita con re-planificación**
1. 📅 Citas → *"Mi hijo/a faltó a una prueba: pedir fecha para rendirla"*, con los nombres y el curso → **Agendar** sin marcar el certificado → `pedir_justificativo`: ANI no agenda.
2. Se marca *"Tiene certificado médico u otro justificativo"* → **Agendar** → ANI re-planifica a `citar_evaluacion_pendiente`: viernes a las 14:00 y PDF de confirmación.
3. *"Pedir hora de atención en Inspectoría"* → día → hora → **Agendar** → `agendar_atencion`. Si otro apoderado elige la misma hora, ANI pasa a `elegir_otra_hora` y esa hora deja de ofrecerse.
4. 📊 Reportes, con clave → el resumen aparece de inmediato → **Generar Excel** y **Descargar citas desde hoy (PDF)**.

## Pruebas

La celda **6b** corre 20 pruebas automáticas que no gastan cuota de Gemini. Usan una base temporal, así que no tocan la memoria real, y fechas fijas, así que dan lo mismo cualquier día. Resultado en la v12: **20/20** (la salida de la v8, con 11 pruebas, está en [`evidencia/pruebas.txt`](evidencia/pruebas.txt)).

| Prueba | Qué verifica |
|---|---|
| `test_falta_dato_pide_info` | Si faltan los nombres o el curso, avisa en vez de agendar |
| `test_sin_justificativo_no_agenda` | Sin la casilla del certificado, la evaluación pendiente no se agenda |
| `test_evaluacion_pendiente_proximo_viernes_14` | Con certificado, la cita es el próximo viernes a las 14:00 |
| `test_viernes_feriado_pasa_al_siguiente` | Si el viernes es feriado (25-12 y 01-01), pasa al siguiente |
| `test_replanifica_al_marcar_certificado` | Cambia de plan al marcar el certificado |
| `test_dias_que_quedan_de_la_semana` | Ofrece los días que quedan de la semana; un viernes, los de la siguiente |
| `test_inspectoria_bloques_30_de_8_a_16` | Inspectoría: bloques de 30 minutos de 8:00 a 15:30 |
| `test_utp_solo_entre_12_y_14` | UTP: solo 12:00, 12:30, 13:00 y 13:30 |
| `test_plazo_salta_feriados` | Los días hábiles saltan el 18 y 19 de septiembre |
| `test_no_escribe_sin_confirmacion` | Sin confirmación no se agenda nada |
| `test_confirmado_agenda_y_guarda_caso` | Con confirmación se agenda la cita, con nombre y curso, y se guarda el caso |
| `test_hora_tomada_replanifica` | Si la hora ya está tomada, otro apoderado no la puede agendar |
| `test_escritura_rechaza_rut` | `agendar_cita` rechaza datos con RUT |
| `test_memoria_corto_plazo_ventana` | Con un modelo simulado: el agente recibe solo los últimos 6 turnos y guarda cada turno una vez, aunque re-busque |
| `test_caso_formato_invalido` | Un código de caso con formato inválido se rechaza |
| `test_caso_no_existe` | Un código que no existe se informa como no encontrado |
| `test_promocion_con_una_reprobada` | Aplica el Art. 10 con una asignatura reprobada |
| `test_promocion_rechaza_porcentaje_imposible` | Rechaza datos de asistencia imposibles |
| `test_prompt_con_caso_activo` | El prompt del agente incluye el caso activo |
| `test_prompt_sin_caso_activo` | Sin caso activo, el prompt lo indica |

La celda **6d** (v11) corre 10 pruebas de observabilidad, también sin cuota: enmascaramiento de datos personales en el log, que el chat real no guarde texto, que la traza junte spans y eventos, detección de inyecciones, clasificación de errores, purga a los 60 días, que una falla de la observabilidad no detenga a ANI y las mejoras M1 y M2. Resultado: **10/10**.

## Iteraciones

| Notebook | Autor | Versión | Cambio principal |
|---|---|---|---|
| [P1](notebooks/P1_prototipo_agente.ipynb) | Felipe | v1 | Prototipo: fragmentos, ChromaDB, agente con 4 herramientas e interfaz Gradio |
| [P2](notebooks/P2_evaluacion_IL14.ipynb) | Adolfo | (mide v1) | Evaluación automática con 40 preguntas y juez LLM (criterios IL1.4) |
| [P3a](notebooks/P3a_mejoras_recuperacion_v2_v3.ipynb) | Felipe | v2 – v3 | Búsqueda híbrida, multi-consulta, reranker, re-búsqueda antes de rechazar, interfaz final |
| [P3b](notebooks/P3b_notebook_limpio_v4_v5.ipynb) | Felipe | v4 – v5 | Notebook limpio + ajuste léxico (caso "atrasos") |
| [P4](notebooks/P4_paginas_exactas_doc2query_v6.ipynb) | Adolfo | v6 | Páginas exactas, preguntas hipotéticas, anti-duplicados y contexto ampliado |
| [P5](notebooks/P5_ANI_final.ipynb) | Felipe y Adolfo | v7 | Versión final de la EP1: etiqueta de protocolos corregida y medición con GPU |
| [P6](notebooks/P6_ANI_agente_v8.ipynb) | Felipe y Adolfo | v8 | EP2: agente con LangChain, memoria de largo plazo, planner de trámites, herramientas de escritura y pruebas automáticas |
| [P7](notebooks/P7_ANI_observabilidad_v11.ipynb) | Adolfo y Felipe | v11 | EP3: observabilidad con callbacks de LangChain, variabilidad y consistencia, análisis de logs, dashboard con clave y validación con UTP |
| [P8](notebooks/P8_ANI_examen_v12.ipynb) | Felipe y Adolfo | v12 | Examen final: identificación del apoderado con registro PDF, pestaña Citas (reemplaza a Trámites), pestaña Reportes con Excel y PDF de citas, y notebook reducido al producto (21 celdas) |

El detalle de cada iteración, con el diagnóstico que motivó cada cambio, está en **[docs/BITACORA.md](docs/BITACORA.md)**.

## Resultados

Evaluación con 40 preguntas (32 con respuesta en los documentos y 8 que deben rechazarse), usando un LLM juez a temperatura 0. La v8 se volvió a medir para comprobar que la migración a LangChain no bajara la calidad de las respuestas, y la v11 para comprobar lo mismo después de agregar la observabilidad.

| Métrica | Umbral | v1 | v2 | v3 | v4 | v5 | v6 | v7 | v8 | v11 |
|---|---|---|---|---|---|---|---|---|---|---|
| Exactitud vs referencia (%) | 80 | 65,0 | 78,8 | 90,0 | 80,0 | 87,5 | 92,5 | 92,5 | 97,5 | **97,5** |
| Fidelidad (/10) | 8 | 7,6 | 9,6 | 9,8 | 9,4 | 9,8 | 9,8 | 9,8 | 9,8 | **9,8** |
| Relevancia (/10) | 8 | 8,9 | 9,3 | 9,6 | 9,4 | 9,6 | 9,7 | 9,7 | 9,8 | **9,9** |
| Context Precision (%) | 50 | 30,8 | 23,7 | 27,8 | 27,5 | 29,9 | 26,2 | 27,7 | 31,7 | **31,9** |
| Context Recall (%) | 80 | 62,5 | 78,1 | 87,5 | 78,1 | 84,4 | 93,8 | 93,8 | 96,9 | **93,8** |
| Hit@k página esperada (%) | 80 | 75,0 | 81,2 | 84,4 | 87,5 | 87,5 | 96,9 | 96,9 | 96,9 | **96,9** |
| Rechazo correcto (%) | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | **100** |

**Cita correcta** (documento y página): v7 96,9 % (31/32), v8 93,8 % (30/32) y v11 96,9 % (31/32).

**Casos pendientes en v8:**
- **#23** (máximo de días de suspensión): la respuesta es correcta, pero la cita no.
- **#37** (qué vale si el reglamento choca con el decreto): la recuperación no trae el fragmento completo, e inventa un artículo.
- **#28** (preuniversitario): el rechazo es correcto, pero agrega una sugerencia que el juez considera de más.

**Context Precision** queda bajo el umbral en todas las versiones porque el buscador entrega varios fragmentos para asegurar que el dato llegue (recall). En P3a (Paso 21) se simuló un corte por puntaje del reranker y ningún corte llegó a 50 % sin perder recall, así que se priorizó no omitir información.

**Latencia:** la v8 se midió sin GPU (mediana de 28,4 s por respuesta), así que no se compara con la v7, que se midió con GPU T4 (19,2 s). La v11, con GPU T4, tuvo una mediana de 6,3 s en estas 40 preguntas (p95 48,8 s); el detalle está en la sección Observabilidad.

![Evaluación por versión](evaluacion/ANI_evaluacion_IL14.png)

Los archivos de cada medición están en [`evaluacion/`](evaluacion/) y el set de 40 preguntas en [`ANI/`](ANI/).

## Examen final (v12)

Cambios pedidos por la UTP del liceo en la validación de la EP3 y por el uso real en el liceo:

- **Registro de la consulta en PDF.** Antes de chatear, el apoderado ingresa su nombre, el del estudiante y el curso. Al apretar **Terminar y descargar PDF**, ANI genera un registro con esos datos y cada pregunta y respuesta con su fecha, hora y fuentes. La identificación vive solo en la memoria de la sesión: no se envía a Gemini, no va al log ni a Drive, y se borra al terminar.
- **📅 Citas en vez de Trámites.** La pestaña quedó en un formulario simple con un solo botón, **Agendar**:
  - *Evaluación pendiente:* hay que marcar que el estudiante tiene certificado médico u otro justificativo, que se presenta en persona. Se rinde el próximo viernes hábil a las 14:00, junto a las evaluaciones pendientes de toda la semana, para que no se atrasen ni el estudiante ni el profesor.
  - *Atención en Inspectoría* (8:00 a 16:00) *o UTP* (12:00 a 14:00), de lunes a viernes, en bloques de 30 minutos: se elige el día entre los que quedan de la semana (si es viernes, los de la siguiente) y la hora entre las libres.
  - Cada cita entrega un **PDF de confirmación**.
- **📊 Reportes con clave** (secreto `ANI_UTP_PASS`). Al entrar se ve el resumen de consultas y de citas. Descarga:
  - un Excel de los últimos 7, 15, 30 o 60 días: indicadores, consultas por día, temas, fuentes citadas, citas, votos y un detalle sin texto. Cada consulta queda registrada solo con fecha, hora y tema; nunca con el texto de la pregunta ni con nombres;
  - un PDF con las citas agendadas desde hoy, por unidad, con estudiante, curso y apoderado.

Además, el notebook se redujo al producto: de 35 a 21 celdas. El agente y el buscador no cambiaron (el prompt solo cambia el nombre de la pestaña a la que deriva), así que las métricas de la v11 siguen valiendo. Pruebas automáticas de la v12: **20/20**.

## Observabilidad (v11 · EP3)

Cada consulta queda como una traza en `ani_observabilidad.jsonl` (carpeta `ANI` en Drive) con la latencia de cada etapa (Gemini, herramientas, embedding, reranker y esperas), tokens, errores, cambios de modelo y uso de RAM, CPU y GPU.

| Celda | Qué hace | ¿Gasta cuota? |
|---|---|---|
| 4c | Trazas con callbacks de LangChain y privacidad del log | No |
| 4d | Mejoras M1, M2 y M3 (apagadas por defecto) | No |
| 6d | 10 pruebas de observabilidad | No |
| 11 | Variabilidad en 5 escenarios y consistencia | Sí (unas 55 consultas) |
| 12 | Métricas contra objetivos, cuellos de botella, anomalías y patrones | No |
| 13 | Dashboard (Gradio + Plotly) con usuario `utp` y la clave del secreto `ANI_DASHBOARD_PASS` | No |

Medición del 4 de diciembre de 2026 (143 consultas trazadas):

| Métrica | Valor | Objetivo | ¿Cumple? |
|---|---|---|---|
| Latencia p50 / p95 | 7,1 s / 92,6 s | ≤ 10 s / ≤ 30 s | Sí / No |
| Consultas con fallback | 12,6 % | ≤ 10 % | No |
| Consultas sin respuesta | 0,7 % | ≤ 5 % | Sí |
| Tokens por consulta | 11.682 | ≤ 15.000 | Sí |
| Consistencia (misma decisión y fuente en 3 corridas) | 50 % | ≥ 90 % | No |

- El **90,4 %** del tiempo es espera de Gemini; la búsqueda local suma 5,3 %.
- Los **fallbacks** por saturación (60 errores 503) suman 1.054 s perdidos. Con fallback, la mediana sube de 6,0 s a 59,6 s.
- **Variabilidad:** 100 % de precisión con preguntas coloquiales, con errores de tipeo y con intentos de inyección; 90 % con datos personales (0 fugas de RUT o teléfono, pero un nombre visible en 2 de 10 respuestas).
- **Validación con UTP del liceo:** 14 de 15 respuestas correctas ([`docs/ANI_prueba_UTP.xlsx`](docs/ANI_prueba_UTP.xlsx)).

Figuras, tablas y copia estática del dashboard: [`evidencia/observabilidad/`](evidencia/observabilidad/). Informe de la EP3: [`docs/Informe_EP3_ANI_v11.pdf`](docs/Informe_EP3_ANI_v11.pdf).

![Cuellos de botella](evidencia/observabilidad/fig2_cuellos_de_botella.png)

## Evidencia

Prueba de punta a punta en la interfaz de la v8 (EP2), ejecutada en Colab con GPU T4 el 6 de noviembre de 2026. En la v12 la pestaña Trámites pasó a ser Citas; el flujo de consulta es el mismo.

| Captura | Qué muestra |
|---|---|
| [Consulta con cita](evidencia/capturas/01_consulta_cita.png) | 150 de 180 días → `calcular_asistencia` (83,3 %), búsqueda en el reglamento y el decreto, y respuesta con fuentes. El seguimiento "¿Y si fueron 160 días?" se responde con el contexto anterior (88,9 %) |
| [Trámite confirmado](evidencia/capturas/02_tramite_confirmado.png) | Inasistencia justificada del 04-11 → `solicitar_reprogramacion`, plazo 11-11-2026, solicitud `ANI-2026-0002`, borrador `.md`, recordatorio `.ics` y caso `C-4C70FE` |
| [Re-planificación](evidencia/capturas/03_replanificacion.png) | Al corregir la fecha al 13-10 (18 días hábiles), ANI cambia de `solicitar_reprogramacion` a `derivar_utp_fuera_de_plazo` y vuelve a pedir confirmación |
| [Retomar caso](evidencia/capturas/04_retomar_caso.png) | Memoria de largo plazo: con el código `C-4C70FE` se recupera la última acción y el plazo del trámite |

## Estructura

```
├── ANI/             documentos fuente, logos, preguntas hipotéticas y set de prueba
├── notebooks/       P1 a P8 (P8 es el ejecutable)
├── evaluacion/      resultados de cada versión y gráfico comparativo
├── evidencia/       capturas, salida de las pruebas y evidencia de observabilidad (EP3)
├── docs/            bitácora, informes de la EP1 a la EP3, prueba con UTP y diagramas
└── requirements.txt
```

## Privacidad y seguridad

- La clave de Gemini se lee desde los Secretos de Colab y no aparece en ningún archivo.
- Antes de enviar la pregunta a Gemini se ocultan RUT, correos y teléfonos.
- Los casos guardan solo lo que decide el planner (tipo de cita, acción, razón y fecha), identificado por un código. Las citas sí guardan nombre del estudiante, apoderado y curso, porque el liceo los necesita para atender: solo se ven en 📊 Reportes con clave, nunca van a Gemini ni al log, y se borran a los 60 días de la fecha de la cita (Ley 21.719).
- `agendar_cita` rechaza cualquier dato con RUT, correo o teléfono. El certificado médico no se sube a ANI: se presenta en persona.
- Nada se agenda sin que el apoderado presione Agendar.
- La identificación del apoderado (nombre, estudiante y curso) solo existe durante la sesión y en el PDF que él descarga; no se envía a Gemini ni se guarda.
- El Excel de Reportes no incluye nombres ni el texto de las preguntas: solo fecha, hora, tema, fuentes citadas y tiempos.
- Los logs de observabilidad enmascaran RUT, correo y teléfono, no guardan el texto del chat real, se borran a los 60 días y no se publican en este repositorio.
- El dashboard de monitoreo funciona aparte de la interfaz de apoderados y pide usuario y clave.
- Los votos 👍/👎 (`ANI_feedback.csv`) y la memoria de casos y citas (`ani_memoria.db`) quedan en Drive y no se publican en este repositorio.
- El link `…gradio.live` es temporal y expira cuando se cierra Colab.

## Declaración de uso de IA

| Herramienta | Uso | Validado por |
|---|---|---|
| Gemini (Google) | Motor del agente, generación de preguntas hipotéticas y juez de la evaluación | Felipe y Adolfo |
| Claude (Anthropic) | Análisis de la pauta y del material del curso, propuesta de diseño para la EP2, código base de las celdas 5a, 5b, 6b y 7, refuerzo de la prueba de memoria, redacción de este README y de la bitácora, y formato del informe. En la EP3: código base de observabilidad (celdas 4c, 4d, 6d, 11, 12 y 13), pauta de la prueba con UTP, informe, presentación y borradores de conclusiones y reflexiones revisados por el equipo. En el examen (v12): código base del registro PDF, las pestañas Citas y Reportes, la reducción del notebook y la actualización de la presentación y el guion | Felipe y Adolfo |

El equipo revisó, ejecutó y validó todo el código y los resultados.

## Referencias

Abid, A., Abdalla, A., Abid, A., Khan, D., Alfozan, A., & Zou, J. (2019). *Gradio: Hassle-free sharing and testing of ML models in the wild*. arXiv. https://arxiv.org/abs/1906.02569

Anthropic. (2026). *Claude* [Modelo de lenguaje]. https://claude.ai

Beyer, B., Jones, C., Petoff, J., & Murphy, N. R. (Eds.). (2016). *Site reliability engineering: How Google runs production systems*. O'Reilly Media. https://sre.google/sre-book/table-of-contents/

Bonifacio, L., Jeronymo, V., Abonizio, H. Q., Campiotti, I., Fadaee, M., Lotufo, R., & Nogueira, R. (2021). *mMARCO: A multilingual version of the MS MARCO passage ranking dataset*. arXiv. https://arxiv.org/abs/2108.13897

Chroma. (2026). *Chroma documentation*. https://docs.trychroma.com

Cormack, G. V., Clarke, C. L. A., & Büttcher, S. (2009). Reciprocal rank fusion outperforms Condorcet and individual rank learning methods. En *Proceedings of the 32nd International ACM SIGIR Conference on Research and Development in Information Retrieval* (pp. 758–759). ACM.

Google. (2026). *Gemini API documentation*. https://ai.google.dev/gemini-api/docs

LangChain. (2026). *LangChain documentation*. https://docs.langchain.com

Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems, 33*, 9459–9474.

Ley N° 21.719. (2024). Regula la protección y el tratamiento de los datos personales y crea la Agencia de Protección de Datos Personales. Biblioteca del Congreso Nacional de Chile.

Liceo Polivalente Guillermo Labarca Hubertson. (2026). *Reglamento de Evaluación y Promoción 2026*.

Liceo Polivalente Guillermo Labarca Hubertson. (2026). *Reglamento Interno de Convivencia Escolar 2026*.

Ministerio de Educación. (2018). *Decreto 67: Aprueba normas mínimas nacionales sobre evaluación, calificación y promoción*. Biblioteca del Congreso Nacional de Chile. https://bcn.cl/3hg15

Nogueira, R., Yang, W., Lin, J., & Cho, K. (2019). *Document expansion by query prediction*. arXiv. https://arxiv.org/abs/1904.08375

OpenTelemetry. (s. f.). *Semantic conventions for generative AI systems*. https://opentelemetry.io/docs/specs/semconv/gen-ai/

OWASP Foundation. (2024). *OWASP Top 10 for LLM applications 2025*. https://genai.owasp.org/llm-top-10/

Reimers, N., & Gurevych, I. (2019). Sentence-BERT: Sentence embeddings using Siamese BERT-networks. En *Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing* (pp. 3982–3992). Association for Computational Linguistics.

Robertson, S., & Zaragoza, H. (2009). The probabilistic relevance framework: BM25 and beyond. *Foundations and Trends in Information Retrieval, 3*(4), 333–389.

Tukey, J. W. (1977). *Exploratory data analysis*. Addison-Wesley.

Wang, L., Yang, N., Huang, X., Yang, L., Majumder, R., & Wei, F. (2024). *Multilingual E5 text embeddings: A technical report*. arXiv. https://arxiv.org/abs/2402.05672

Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2023). ReAct: Synergizing reasoning and acting in language models. En *International Conference on Learning Representations (ICLR 2023)*.
