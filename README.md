<p align="center">
  <img src="ANI/logo_liceo.png" height="90" alt="Logo del liceo">
</p>

# ANI · Asistente Normativo Institucional

Agente de IA que acompaña a apoderados y apoderadas del **Liceo Polivalente Guillermo Labarca Hubertson** en dos tareas:

1. **Responder dudas** sobre el *Reglamento de Evaluación y Promoción 2026*, el *Reglamento Interno de Convivencia Escolar 2026* y el *Decreto 67/2018 (MINEDUC)*. Cada respuesta cita el **documento, la ubicación (título, punto, protocolo o artículo) y la página**. Si algo no está en los documentos, ANI lo dice en vez de inventarlo.
2. **Gestionar tres trámites**: reprogramación de una evaluación, situación de promoción y reclamo por plazo de entrega de notas. ANI decide qué corresponde según el reglamento, calcula el plazo en días hábiles y, **solo si el apoderado confirma**, registra la solicitud para UTP, genera un borrador formal y crea un recordatorio para el calendario. Con un código de caso, el trámite se puede retomar otro día.

> Proyecto de la asignatura **ISY0101 · Ingeniería de Soluciones con IA** (DUOC UC), desarrollado por **Felipe Villalobos** y **Adolfo Medina**. La EP1 construyó el asistente de consultas (v1 → v7). La EP2 lo convirtió en un agente con LangChain que también hace trámites (v8). La EP3 le agregó observabilidad: trazas por consulta, métricas, análisis de logs, dashboard de monitoreo y validación con UTP (v11). Para el examen final, el apoderado se identifica y descarga un registro PDF de su consulta, y UTP accede con clave a un resumen en Excel (v12).

---

## Cómo ejecutarlo

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/felipits/ANI-asistente-normativo/blob/main/notebooks/P8_ANI_examen_v12.ipynb)

1. **Copia la carpeta [`ANI/`](ANI/) de este repositorio a tu Google Drive.** Tiene que llamarse `ANI` y puede ir en cualquier lugar dentro de *Mi unidad*. Debe contener los documentos (`.pdf` o `.md`), `ANI_preguntas_hipoteticas.json`, `ANI_set_preguntas_prueba.xlsx` y los dos logos. Si un documento está en `.md` y en `.pdf`, ANI usa el `.md`.
2. Haz clic en **Abrir en Colab** (arriba).
3. **Entorno de ejecución → Cambiar tipo de entorno de ejecución → T4 GPU → Guardar.** Sin GPU funciona, pero cada respuesta tarda más.
4. Crea una clave gratuita de Gemini en [Google AI Studio](https://aistudio.google.com/apikey) y guárdala en el ícono 🔑 *Secretos* de Colab con el nombre `GEMINI_API_KEY`, con *Acceso al notebook* activado. Agrega también `ANI_UTP_PASS`, la clave de la pestaña 🔐 UTP (si no existe, el notebook muestra una clave temporal).
5. Elige **Entorno de ejecución → Ejecutar todas**. Si el notebook está compartido, Colab desactiva esa opción: ejecuta cada celda en orden con **Mayús + Intro**. Tarda unos 5 a 10 minutos con GPU. Acepta el acceso a Google Drive cuando Colab lo pida. Si Colab pide reiniciar la sesión después de la celda 1, reinicia y vuelve a ejecutar.
6. La celda **6b** muestra las pruebas automáticas (`17/17`) y la celda **7** entrega un link `…gradio.live` con la interfaz, que funciona mientras Colab esté abierto.

**Ojo:** el P8 contiene solo el producto. La evaluación (40 preguntas + juez LLM), la variabilidad, el análisis de logs y el dashboard están en el [P7](notebooks/P7_ANI_observabilidad_v11.ipynb), que tarda unos 30 a 40 minutos y gasta cuota de Gemini. Si no quieres ejecutarlo, los notebooks muestran sus salidas directamente en GitHub.

La memoria de casos (`ani_memoria.db`) se crea sola en tu carpeta `ANI` la primera vez.

## Arquitectura

ANI tiene dos flujos que comparten la interfaz y la memoria de largo plazo:

- **💬 Consulta:** un agente con LLM entiende la pregunta, elige herramientas y responde con citas.
- **📋 Trámites:** un planner determinista decide con las reglas del reglamento y solo escribe después de la confirmación del apoderado.

```mermaid
flowchart TD
    U(["Apoderado"]) --> UI["Interfaz Gradio"]

    UI -->|"💬 Consulta"| PII["Oculta RUT, correo y teléfono"]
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

    UI -->|"📋 Trámites"| F["Formulario del trámite"]
    F --> PL["Planner determinista<br/>11 reglas · re-planificación"]
    PL --> ESC{"¿La acción escribe?"}
    ESC -->|"no"| R2["Informa o pide los datos que faltan"]
    ESC -->|"sí"| CONF{"¿Confirmó el apoderado?"}
    CONF -->|"no"| R3["Pide confirmación"]
    CONF -->|"sí"| W["registrar_solicitud<br/>redactar_solicitud<br/>crear_recordatorio"]
    W --> OUT["Registro para UTP + borrador .md + recordatorio .ics"]

    PL --> ML[("Memoria de largo plazo<br/>casos en SQLite (Drive)")]
    T6 --> ML
```

El mismo diagrama, en la versión del informe: [`docs/ANI_diagrama_orquestacion_v8.png`](docs/ANI_diagrama_orquestacion_v8.png).

| Componente | Implementación |
|---|---|
| Fragmentación | PDF (PyMuPDF) o Markdown, por sección, artículo, punto o protocolo. Fragmentos de 800 caracteres con solape de 150 y su **página exacta** (1.142 fragmentos) |
| Preguntas hipotéticas | *doc2query*: 3 preguntas tipo apoderado por fragmento (3.057 en total), generadas una vez con Gemini |
| Recuperación | Multi-consulta + búsqueda híbrida: semántica (`multilingual-e5-small` + ChromaDB), léxica (BM25) y preguntas hipotéticas, con fusión RRF, reranker `mmarco-mMiniLMv2-L12`, anti-duplicados y contexto ampliado a la sección |
| Agente | LangChain (`AgentExecutor` + `create_tool_calling_agent`) con Gemini (`gemini-3.1-flash-lite` y dos modelos de respaldo ante saturación o cuota) |
| Memoria de corto plazo | Ventana con los últimos 6 turnos de la conversación |
| Memoria de largo plazo | Casos en SQLite dentro de Drive, identificados por un código (`C-4E9B52`), sin RUT ni login, y borrados a los 60 días sin movimiento |
| Trámites | Planner de 11 reglas en orden de prioridad, re-planificación cuando cambian los datos y confirmación humana antes de escribir |
| Controles | Búsqueda obligatoria, re-búsqueda antes de responder "no está regulado", ocultamiento de datos personales y panel de trazabilidad |
| Interfaz | Gradio con dos pestañas: 💬 Consulta (chat, fuentes desplegables, preguntas frecuentes y 👍/👎 con comentario) y 📋 Trámites (formulario, confirmación, descargas y retomar caso) |

### Herramientas

| Tipo | Herramienta | Qué hace | La usa |
|---|---|---|---|
| Consulta | `buscar_norma_interna` | Busca en los reglamentos del liceo (evaluación o convivencia) | Agente |
| Consulta | `buscar_norma_externa` | Busca en el Decreto 67/2018 | Agente |
| Consulta | `consultar_caso` | Recupera un trámite guardado por su código | Agente |
| Razonamiento | `calcular_asistencia` | Calcula el % de asistencia y lo compara con el 85 % | Agente |
| Razonamiento | `calcular_plazo_habil` | Suma días hábiles, descontando fines de semana y feriados de Chile | Agente |
| Razonamiento | `evaluar_promocion` | Aplica el Art. 10 (promedio 4,5 con 1 reprobada, 5,0 con 2, asistencia 85 %) | Agente |
| Escritura | `registrar_solicitud` | Agrega la solicitud al registro de la unidad con ID `ANI-2026-0001` y estado "pendiente" | Flujo de trámites |
| Escritura | `redactar_solicitud` | Genera un borrador formal en Markdown con la norma citada y campos para completar fuera de ANI | Flujo de trámites |
| Escritura | `crear_recordatorio` | Genera un archivo `.ics` con el plazo, que se abre en cualquier calendario | Flujo de trámites |

Las herramientas de cálculo hacen la operación en Python, no en el modelo. Las de escritura rechazan el texto si detectan un RUT, un correo o un teléfono, y **el agente LLM no tiene acceso a ellas**: solo las ejecuta el flujo de trámites, después de la confirmación.

### Reglas del planner de trámites

Se evalúan en orden y el planner se detiene en la primera que se cumple.

| # | Si… | ANI hace | ¿Escribe? | Fuente |
|---|---|---|---|---|
| 1 | Es una situación de convivencia | Deriva a Convivencia Escolar | Sí | — |
| 2 | No es un trámite | Lo responde el agente en el chat | No | — |
| 3 | Faltan datos | Pregunta lo que falta | No | — |
| 4 | Faltó a una prueba sin justificación | Explica que la reprogramación exige justificación | No | Reglamento de Evaluación, Art. 5 |
| 5 | Justificó, pero pasaron más de 5 días hábiles | Deriva a UTP | Sí | Reglamento de Convivencia, pág. 23 |
| 6 | Justificó a tiempo | Prepara la solicitud de reprogramación | Sí | Reglamento de Evaluación, Art. 5 |
| 7 | Cumple notas y asistencia | Informa que pasa de curso | No | Reglamento de Evaluación, Art. 10 |
| 8 | No cumple por notas | Deriva a análisis de UTP | Sí | Art. 10 y 11 |
| 9 | No cumple solo por asistencia | Prepara la solicitud a Dirección y UTP | Sí | Art. 10, 2) d) |
| 10 | Pasaron más de 10 días hábiles sin notas | Prepara el reclamo a UTP | Sí | Reglamento de Evaluación, pág. 9 |
| 11 | Las notas están dentro del plazo | Informa cuántos días van | No | Reglamento de Evaluación, pág. 9 |

Los umbrales (85 %, 4,5, 5,0, 5 y 10 días hábiles) están definidos una sola vez en la celda 1, con el artículo de donde salen.

## Ejemplos de flujo

**Consulta con memoria de corto plazo**
1. *"Mi hijo ha ido 150 de 180 días de clases. ¿Repite?"* → el agente usa `calcular_asistencia` (83,3 %) y busca en el reglamento y en el decreto. Responde que está bajo el 85 % y que la promoción la resuelven Dirección y UTP, con las citas.
2. *"¿Y si fueron 160 días?"* → entiende que es la misma situación sin que se repita (88,9 %, cumple).

**Trámite con confirmación y re-planificación**
1. Reprogramación, inasistencia del 04-11-2026, con certificado → **Evaluar** → `solicitar_reprogramacion` y plazo calculado en días hábiles. ANI pide confirmación.
2. **Confirmar y registrar** → registro `ANI-2026-0002`, borrador de solicitud para UTP y recordatorio `.ics`, listos para descargar, más un código de caso.
3. Si la fecha se corrige al 13-10-2026 → **Evaluar** → ANI re-planifica: `solicitar_reprogramacion` → `derivar_utp_fuera_de_plazo`, porque ya pasaron más de 5 días hábiles.
4. Otro día, con el código de caso → **Retomar caso** → ANI recupera el trámite, la última acción y el plazo.

**Planificación de promoción:** con 150 de 180 días y sin asignaturas reprobadas la acción es `solicitar_promocion_excepcional`. Si el apoderado corrige a 160 días, ANI re-planifica y pasa a `informar_promocion`.

## Pruebas

La celda **6b** corre 17 pruebas automáticas que no gastan cuota de Gemini. Usan una base temporal, así que no tocan la memoria real, y fechas fijas, así que dan lo mismo cualquier día. Resultado en la v11: **17/17** (la salida de la v8, con 11 pruebas, está en [`evidencia/pruebas.txt`](evidencia/pruebas.txt)).

| Prueba | Qué verifica |
|---|---|
| `test_convivencia_va_primero` | La regla de convivencia gana aunque también sea un trámite |
| `test_falta_dato_pide_info` | Si falta un dato, pide información en vez de decidir |
| `test_reprogramacion_justificada_escribe` | La reprogramación justificada a tiempo es una acción que escribe |
| `test_replanifica_si_falto_hace_semanas` | Cambia de plan si la inasistencia quedó fuera de plazo |
| `test_replanifica_si_corrige_asistencia` | Cambia de plan si se corrige la asistencia (150 → 160 días) |
| `test_notas_fuera_de_plazo` | Prepara el reclamo si pasaron más de 10 días hábiles |
| `test_plazo_salta_feriados` | El plazo salta el 18 y 19 de septiembre |
| `test_no_escribe_sin_confirmacion` | Sin confirmación no se genera ningún archivo ni registro |
| `test_confirmado_escribe_y_guarda_caso` | Con confirmación se generan el registro, el borrador y el recordatorio, y se guarda el caso |
| `test_escritura_rechaza_rut` | El registro rechaza un texto con RUT |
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
| [P8](notebooks/P8_ANI_examen_v12.ipynb) | Felipe y Adolfo | v12 | Examen final: identificación del apoderado con registro PDF, pestaña UTP con resumen en Excel y notebook reducido al producto (21 celdas) |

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

Dos funciones nuevas, pedidas por la UTP del liceo en la validación de la EP3:

- **Registro de la consulta en PDF.** Antes de chatear, el apoderado ingresa su nombre, el del estudiante y el curso. Al apretar **Terminar y descargar PDF**, ANI genera un registro con esos datos y cada pregunta y respuesta con su fecha, hora y fuentes. La identificación vive solo en la memoria de la sesión: no se envía a Gemini, no va al log ni a Drive, y se borra al terminar.
- **Acceso UTP con resumen en Excel.** La pestaña 🔐 UTP pide una clave (secreto `ANI_UTP_PASS`) y descarga el resumen de los últimos 7, 15, 30 o 60 días: indicadores, consultas por día, temas, fuentes citadas, trámites, votos y un detalle sin texto. Cada consulta queda registrada solo con fecha, hora y tema; nunca con el texto de la pregunta ni con nombres.

Además, el notebook se redujo al producto: de 35 a 21 celdas y de unos 197 mil a 115 mil caracteres de código (−42 %). Prueba del 11-12-2026 en Colab con GPU T4: 6b **17/17**, registro PDF y resumen UTP generados correctamente.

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

Prueba de punta a punta en la interfaz, ejecutada en Colab con GPU T4 el 6 de noviembre de 2026.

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
- La memoria de largo plazo no guarda nombres, RUT ni texto escrito por el apoderado. Solo guarda lo que decide el planner (trámite, acción, razón y plazo), identificado por un código de caso. Los casos se borran a los 60 días sin movimiento (Ley 21.719).
- Las herramientas de escritura rechazan cualquier texto con RUT, correo o teléfono. Los borradores dejan campos como `[Nombre del estudiante]` para completarlos fuera de ANI.
- Nada se registra sin la confirmación del apoderado.
- La identificación del apoderado (nombre, estudiante y curso) solo existe durante la sesión y en el PDF que él descarga; no se envía a Gemini ni se guarda.
- El resumen UTP no incluye nombres ni el texto de las preguntas: solo fecha, hora, tema, fuentes citadas y tiempos.
- Los logs de observabilidad enmascaran RUT, correo y teléfono, no guardan el texto del chat real, se borran a los 60 días y no se publican en este repositorio.
- El dashboard de monitoreo funciona aparte de la interfaz de apoderados y pide usuario y clave.
- Los votos 👍/👎 (`ANI_feedback.csv`) y la memoria de casos (`ani_memoria.db`) quedan en Drive y no se publican en este repositorio.
- El link `…gradio.live` es temporal y expira cuando se cierra Colab.

## Declaración de uso de IA

| Herramienta | Uso | Validado por |
|---|---|---|
| Gemini (Google) | Motor del agente, generación de preguntas hipotéticas y juez de la evaluación | Felipe y Adolfo |
| Claude (Anthropic) | Análisis de la pauta y del material del curso, propuesta de diseño para la EP2, código base de las celdas 5a, 5b, 6b y 7, refuerzo de la prueba de memoria, redacción de este README y de la bitácora, y formato del informe. En la EP3: código base de observabilidad (celdas 4c, 4d, 6d, 11, 12 y 13), pauta de la prueba con UTP, informe, presentación y borradores de conclusiones y reflexiones revisados por el equipo. En el examen (v12): código base del registro PDF, la pestaña UTP y la reducción del notebook | Felipe y Adolfo |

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
