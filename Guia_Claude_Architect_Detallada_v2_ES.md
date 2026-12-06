# Claude Certified Architect – Foundations

## Guía de estudio detallada — edición 2.0

**Preparada para Norman · Edición 2.0 · 6 de diciembre de 2026**

Esta edición desarrolla los conceptos con recorridos completos, código comentado, comparación de alternativas y escenarios resueltos. Cada dominio combina una entrada conceptual con lecciones de profundización que debes estudiar antes de los casos avanzados.

Esta guía fusiona los cinco capítulos de `domains/` de dnacenta y los siete volúmenes disponibles en `volumes/` de saqif-i. Está escrita de nuevo en español: organiza lo que se repite, explica el vocabulario antes de utilizarlo y transforma las reglas abstractas en decisiones concretas. Las referencias y las diferencias corregidas están al final.

El objetivo es que puedas explicar **qué problema resuelve cada mecanismo, cuándo elegirlo y por qué las alternativas fallan**. No necesitas memorizar una lista interminable de parámetros para empezar.

Es material de preparación independiente. Los ejercicios son originales, no preguntas reales ni oficiales del examen. Los ejemplos de Integration Factory son ficticios y educativos: no representan decisiones aprobadas para Diriyah.

### Cómo estudiar esta guía

1. Lee los fundamentos y después los cinco dominios en orden.
2. Al terminar cada dominio, resuelve el ejercicio antes de leer la solución.
3. Usa el caso integrado para conectar lo aprendido.
4. Completa las 30 preguntas sin consultar las respuestas.
5. Resuelve los 20 casos avanzados, explicando por qué descartas cada alternativa.
6. Revisa tus errores por dominio y sigue el plan de 20 sesiones.

La primera lectura debería buscar comprensión. La segunda, capacidad para comparar opciones. La tercera, resolver escenarios con poco tiempo. Conservamos los nombres técnicos en inglés porque así puedes reconocerlos en las fuentes y en las preguntas.

## 0. Antes de estudiar: entender las piezas

### 0.1 Qué examen estamos preparando

Por los repositorios indicados, el alcance es **Claude Certified Architect – Foundations, CCAR-F**. No es Architect – Professional ni una certificación genérica de uso de Claude.

La guía oficial v1.1, efectiva en noviembre de 2026, indica 60 preguntas, 120 minutos, selección única y múltiple, cuatro escenarios elegidos de un banco de seis y aprobación con una puntuación escalada de 720. **720 no significa necesariamente 72 % de respuestas correctas.** La distribución que utilizaremos es:

| Dominio | Peso | Pregunta que debes aprender a responder |
|---|---:|---|
| D1. Arquitectura y orquestación de agentes | 27 % | ¿Quién decide el siguiente paso y quién controla su ejecución? |
| D2. Diseño de herramientas y MCP | 18 % | ¿Cómo permito que el agente use sistemas externos correctamente? |
| D3. Configuración y flujos de Claude Code | 20 % | ¿Dónde configuro las instrucciones y capacidades del equipo? |
| D4. Prompts y salidas estructuradas | 20 % | ¿Cómo obtengo una respuesta útil y comprobable? |
| D5. Contexto y fiabilidad | 15 % | ¿Cómo evito pérdidas de información y errores silenciosos? |

Fuente del formato y pesos: [guía oficial del examen](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf). Consulta esa página antes de reservar; las condiciones pueden cambiar.

### 0.2 Claude, Claude Code, API y Agent SDK

Imagina que quieres construir un asistente para evaluar nuevas solicitudes de integración.

**Claude es el modelo:** interpreta una solicitud, propone una clasificación o redacta una explicación. Por sí solo, una llamada al modelo no le da acceso a tu repositorio ni a tus sistemas.

**Claude API es la interfaz para llamarlo desde tu aplicación.** Tu código envía mensajes y recibe respuestas. Si proporcionas herramientas propias, también debes resolver cómo se ejecutan y cómo se devuelven sus resultados, directamente o con ayuda del SDK.

**Claude Code es una aplicación de trabajo sobre código.** Ya incorpora un entorno capaz de explorar archivos, ejecutar herramientas y mantener una sesión. Le pides investigar un error y coordina esos pasos dentro de sus permisos.

**Claude Agent SDK permite incorporar ese tipo de funcionamiento a una aplicación.** Aporta el entorno de ejecución del agente y herramientas; tú sigues diseñando objetivos, permisos, integración y despliegue. No equivale simplemente al SDK que facilita llamadas HTTP a la API.

**MCP es un protocolo de integración.** Un servidor MCP puede exponer consultas a tu catálogo de APIs. No es un modelo ni un agente: ofrece capacidades que una aplicación de IA puede descubrir y usar.

**Una skill es un procedimiento reutilizable.** Por ejemplo, cómo revisar un contrato OpenAPI siguiendo una lista de criterios. No tiene por qué ejecutar un agente separado.

| Pieza | Analogía | En el ejemplo de integraciones |
|---|---|---|
| Modelo | Profesional que interpreta y decide | Clasifica una solicitud |
| Herramienta | Acción concreta disponible | Consulta una API por identificador |
| Aplicación o entorno del agente | Oficina con acceso y procedimientos | Ejecuta herramientas y mantiene la sesión |
| MCP | Forma común de conectar servicios | Expone el catálogo a diferentes clientes |
| Skill | Manual para una tarea recurrente | Explica cómo revisar OpenAPI |
| Contexto | Documentos que tiene sobre la mesa | Solicitud, contrato y resultados consultados |

### 0.3 El ejemplo que nos acompañará

Una empresa recibe solicitudes para publicar APIs. Nuestro asistente ficticio debe leer la solicitud, identificar información faltante, revisar documentación y preparar una recomendación. Para publicar un cambio necesita una aprobación válida que verifica el sistema.

Esto nos permite separar dos responsabilidades: **Claude interpreta; el software aplica las condiciones obligatorias**. El modelo puede recomendar una publicación. La recomendación no es, por sí misma, una autorización.

### 0.4 Ocho ideas que aparecen una y otra vez

| Idea | Traducción sencilla | Ejemplo |
|---|---|---|
| Control programático | Una regla obligatoria se comprueba en código | No publicar sin aprobación registrada |
| Autonomía proporcional | Dar libertad solo donde aporta valor | Clasificar y validar puede ser un flujo fijo |
| Contexto explícito | Entregar los datos que necesita cada componente | Pasar el ID y contrato al revisor |
| Herramientas claras | Explicar qué hace cada acción y cuándo usarla | Buscar por texto no es consultar por ID |
| Errores visibles | Explicar qué falló y qué se pudo recuperar | Timeout no equivale a catálogo vacío |
| Contexto seleccionado | Mantener lo relevante, no acumularlo todo | Conservar hallazgos y referencias |
| Comprobación externa | Verificar con evidencia, no con seguridad verbal | Validar esquema y reglas de negocio |
| Escalamiento objetivo | Pedir ayuda cuando hay un bloqueo real | Falta una decisión que el agente no puede tomar |

## 1. D1 — Arquitectura y orquestación de agentes

**Idea central:** un agente puede decidir qué hacer después; tu aplicación conserva el control sobre qué se puede ejecutar y bajo qué condiciones.

Fuentes fusionadas: dnacenta D1 y saqif-i volúmenes 1, 2 y 3.

### 1.1 Workflow o agente: la primera decisión

Un **workflow** tiene una secuencia definida por ti. Por ejemplo: recibir solicitud, extraer campos, validar campos obligatorios y devolver faltantes. Puede utilizar un modelo en varios pasos y seguir siendo un workflow. Usar IA no convierte automáticamente un proceso en un agente.

Un **agente** elige el próximo paso según lo que descubre. Ante «investiga por qué falla esta integración», puede revisar logs, encontrar un problema de autenticación, inspeccionar configuración y después comprobar el contrato. No conocías todo ese camino al principio.

| Situación | Elección inicial razonable | Motivo |
|---|---|---|
| Extraer datos y aplicar tres validaciones conocidas | Workflow | Secuencia estable y fácil de comprobar |
| Investigar una incidencia desconocida | Agente | Los hallazgos determinan la investigación |
| Revisar varios aspectos independientes de un sistema grande | Agente coordinador con especialistas, si compensa | División útil y posible trabajo simultáneo |
| Responder una pregunta con un documento corto | Una llamada al modelo | No hace falta más coordinación |

**Error típico:** elegir muchos agentes porque parece una solución más avanzada. Cada agente añade llamadas, contexto, latencia y posibilidades de fallo. La pregunta correcta es qué necesidad concreta justifica esa complejidad.

### 1.2 El bucle del agente, sin misterio

Supón que el usuario pregunta: «¿La solicitud INT-042 tiene lo necesario para pasar a revisión?».

1. Tu aplicación envía la pregunta, instrucciones y herramientas disponibles a Claude.
2. Claude solicita `get_integration_request` con el ID INT-042.
3. Tu aplicación comprueba la llamada y ejecuta la herramienta.
4. Devuelve el resultado a Claude.
5. Claude decide si necesita consultar el contrato o si ya puede responder.
6. El proceso continúa hasta que termina el turno o aparece una condición que requiere tratamiento.

La herramienta externa no se ejecuta porque el modelo diga «voy a consultar». Se ejecuta porque produce una solicitud estructurada que el entorno procesa.

**`stop_reason` es la señal de control.** No debes detectar el final buscando palabras como «listo» ni asumir que cualquier texto es una respuesta final.

| Valor | Qué significa para el bucle | Qué hace tu aplicación |
|---|---|---|
| `tool_use` | Hay llamadas a herramientas que atender | Ejecutarlas si están permitidas y devolver sus resultados |
| `end_turn` | El modelo ha terminado este turno | Evaluar la respuesta y comprobar si satisface la tarea |
| `max_tokens` | Se alcanzó el límite de salida | Tratar como salida potencialmente incompleta |
| `pause_turn` | Una operación con herramientas del servidor necesita continuar | Seguir el mecanismo de continuación de la API |
| Otros motivos | Hay otra condición de terminación | Manejarla explícitamente; no asumir éxito |

**Terminar el turno no demuestra que la tarea esté completa.** Una respuesta puede reconocer un bloqueo o entregar trabajo parcial. La finalización técnica y los criterios de aceptación son comprobaciones distintas.

Un límite de tiempo, coste o iteraciones es una protección útil. El error es usar «cinco vueltas» como definición de éxito: la tarea puede completarse en dos o seguir incompleta tras cinco.

### 1.3 Cómo viajan las llamadas y los resultados

Esta es una representación mínima de una llamada solicitada por Claude:

```json
{
  "type": "tool_use",
  "id": "call_01",
  "name": "get_integration_request",
  "input": {"request_id": "INT-042"}
}
```

El resultado debe indicar a qué llamada responde:

```json
{
  "type": "tool_result",
  "tool_use_id": "call_01",
  "content": "La solicitud INT-042 no incluye contrato OpenAPI."
}
```

En la Messages API, conserva la respuesta del asistente con sus bloques y añade el mensaje de resultados de herramientas. Si existen varias llamadas, cada resultado debe corresponder al identificador correcto. No conserves solamente el texto visible: perderías información del protocolo.

Si una herramienta falla, devuélvelo como error. En este protocolo se utiliza `is_error`; en MCP encontrarás `isError`. No intercambies nombres de campos entre interfaces.

### 1.4 Varios agentes: coordinar trabajo, no multiplicar conversaciones

Un coordinador puede encargar a un especialista la revisión de autenticación y a otro la revisión del contrato. Después compara los hallazgos y prepara la recomendación. Este patrón centralizado se llama **hub-and-spoke**.

El coordinador tiene cuatro obligaciones: repartir un alcance completo, entregar contexto, gestionar errores y combinar resultados. Si asigna solo seguridad y contrato, nadie habrá revisado observabilidad. Que ambos especialistas terminen correctamente no demuestra que la evaluación global esté completa.

Cada encargo necesita un objetivo concreto y un resultado comprobable:

```text
Objetivo: identificar campos faltantes del contrato de INT-042.
Entrada: contrato adjunto, versión 3, y criterios de revisión indicados.
Límite: solo lectura; no modificar ni publicar.
Salida: hallazgo, evidencia, ubicación y dato necesario para resolverlo.
Finalización: cubrir autenticación, operaciones, respuestas y errores.
```

**No presupongas que un subagente nuevo conoce la conversación principal.** Pasa los hechos relevantes o una referencia accesible que deba leer. El historial de un fork puede heredarse; esa modalidad no es equivalente a crear un especialista con contexto nuevo.

El material del examen utiliza el nombre `Task` para la delegación; documentación reciente utiliza `Agent`. Aprende la función y reconoce ambos nombres. Un coordinador necesita acceso a la herramienta de delegación y una definición adecuada de sus especialistas.

### 1.5 Paralelizar y dividir bien

Puedes revisar seguridad y observabilidad al mismo tiempo si disponen de la información necesaria y no dependen entre sí. No puedes preparar una recomendación final antes de recibir esos análisis.

| Patrón | Explicación sencilla | Caso apropiado |
|---|---|---|
| Prompt chaining | Una salida alimenta el siguiente paso | Extraer, validar y redactar |
| Routing | Elegir el camino adecuado | Derivar solicitud SAP al especialista correspondiente |
| Parallelization | Ejecutar tareas independientes simultáneamente | Revisar varios documentos separados |
| Orchestrator-workers | Un coordinador decide qué especialistas necesita | Investigación cuyo alcance cambia |
| Evaluator-optimizer | Evaluar un borrador y mejorarlo con criterios | Corregir un informe que omite evidencia |

Una división demasiado pequeña genera más coordinación que trabajo útil. Una división demasiado amplia vuelve a saturar el contexto. Una división demasiado estrecha en temas puede dejar áreas enteras sin cubrir.

Para revisar un cambio grande, utiliza **dos niveles**: revisión local de archivos y una revisión posterior de sus relaciones. Dos archivos pueden estar bien por separado y ser incompatibles entre sí: uno emite `customer_id` y el otro espera `client_id`.

### 1.6 Hooks y condiciones obligatorias

Un **hook** ejecuta una acción en un punto definido del funcionamiento del agente. Piensa en un control situado antes o después de una herramienta.

| Momento | Función | Ejemplo |
|---|---|---|
| `PreToolUse` | Inspeccionar o bloquear antes de ejecutar | Impedir publicar sin aprobación válida |
| `PostToolUse` | Procesar un resultado después de ejecutar | Normalizar fechas o registrar evidencias |

Una instrucción «no publiques sin aprobación» orienta al modelo. Una comprobación en el servicio de publicación impide la operación cuando no se cumple la condición. Para una restricción obligatoria necesitas esa segunda clase de control.

Pseudocódigo del ejemplo:

```text
antes_de_publicar(solicitud, version, entorno):
    aprobacion = consultar_registro_confiable(solicitud, version, entorno)
    si no hay aprobacion valida:
        bloquear y explicar el requisito pendiente
    si no se puede consultar el registro:
        bloquear y devolver error de verificacion
    permitir la operacion
```

**Fail closed** significa bloquear cuando no se puede verificar la condición. Si el control deja pasar una operación al sufrir un timeout, no ofrece la garantía que esperabas. El estado de aprobación debe provenir de un sistema confiable; no basta con que el modelo genere `approved: true`.

Un hook también puede emplear un modelo para evaluar algo. Por eso «es un hook» no convierte automáticamente cualquier criterio en determinista. La garantía depende de la implementación, la cobertura de todos los caminos y el comportamiento ante errores.

Un control posterior puede detectar un problema, pero no evita una acción que ya ocurrió. Para prevenir una publicación indebida, comprobar después es demasiado tarde.

### 1.7 Sesiones, reanudación y entrega a humanos

**Reanudar** conserva continuidad. Es adecuado cuando sigues investigando el mismo problema y la información sigue vigente. Si cambiaron unos archivos, informa cuáles y vuelve a comprobarlos. Si todo el estado quedó obsoleto, una sesión nueva con un resumen validado puede ser más clara.

**Bifurcar o forkear** parte de una base compartida para explorar alternativas separadas. Es útil para comparar dos estrategias sin mezclar conclusiones. No implica necesariamente aislamiento del sistema de archivos: dos conversaciones pueden modificar el mismo repositorio si no existen controles adicionales.

**Escalar a una persona** exige entregar un caso entendible sin leer todo el historial: solicitud, hechos confirmados, evidencia, acciones realizadas, bloqueo y decisión pendiente. No presentes una hipótesis de causa raíz como si estuviera confirmada.

### 1.8 Ejercicio resuelto — el agente publica antes de tiempo

El prompt dice «valida primero la aprobación». En las pruebas funciona, pero una solicitud consigue publicar sin ella. El equipo propone añadir más ejemplos al prompt.

**Tu decisión:** ¿mejorar ejemplos o incorporar una comprobación antes de publicar?

**Solución:** incorporar la comprobación programática y verificarla también en el backend. Los ejemplos pueden ayudar al agente a seguir el proceso, pero no hacen imposible el salto. Prueba aprobación ausente, caducada, de otra versión, de otro entorno y fallo del registro. El resultado esperado es bloqueo en todos esos casos.

**Comprueba que lo entendiste:** explica por qué un workflow puede usar IA, por qué `end_turn` no demuestra éxito de negocio y qué información necesita un subagente nuevo.

### 1.9 Laboratorio explicado — seguir un agente turno a turno

Hasta aquí conocemos las piezas. Ahora vamos a observar qué ocurre realmente al ejecutar un caso. Esta lectura desarrolla los objetivos D1.1 y D1.4 y conecta con diseño de herramientas y gestión de contexto.

Una clienta escribe: «Me habéis cobrado dos veces el pedido O-73. Quiero que devolváis el segundo cargo». El asistente dispone de herramientas para identificar a la clienta, consultar cargos y solicitar devoluciones. El modelo no sabe si hubo duplicidad y tampoco tiene autoridad para afirmarla solo porque la usuaria lo diga. Su primera responsabilidad es reunir evidencia; la aplicación debe impedir una devolución sin los requisitos correspondientes.

**Primer turno: decidir qué falta.** La petición contiene un pedido, pero no una identidad verificada. Claude puede explicar que comprobará el caso y solicitar una herramienta de identificación. Ambas cosas, explicación y llamada, pueden coexistir en `content`. La aplicación debe conservar los bloques de respuesta, no buscar una frase determinada dentro del texto.

**Segundo turno: interpretar el resultado.** La herramienta devuelve una identidad verificada y el pedido asociado. Ahora Claude solicita los cargos. El resultado previo debe incorporarse al historial enviado al modelo; guardar el resultado únicamente en una variable de tu proceso no hace que Claude lo conozca. Son dos espacios distintos: el estado de tu aplicación y el contexto del modelo.

**Tercer turno: decidir con evidencia.** La consulta devuelve dos registros, pero uno está anulado y el otro confirmado. Dos filas no son necesariamente dos cobros. El agente debe entender el significado de los estados o consultar su definición. Si devuelve dinero simplemente porque contó dos registros, el problema es semántico, aunque todas sus llamadas sean JSON válido.

**Cuarto turno: comunicar el resultado.** Si la evidencia indica un único cargo efectivo, el asistente explica la diferencia entre autorización y cargo. Puede terminar con `end_turn`. Si el usuario sigue viendo dos cargos confirmados en su banco, el proceso podría requerir evidencia adicional o una derivación. El fin del turno no convierte la primera conclusión en un hecho definitivo para siempre.

| Momento | Lo que conoce el modelo | Lo que controla la aplicación | Qué error debes evitar |
|---|---|---|---|
| Petición inicial | El usuario afirma un doble cargo | Identidad, permisos y herramientas disponibles | Tratar una afirmación como una verificación |
| Identificación | El resultado que le devolviste | Estado de autenticación confiable | Confiar en un identificador inventado por el modelo |
| Consulta | Cargos, importes, fechas y estados | Consulta autorizada y tratamiento de fallos | Interpretar timeout como ausencia de cargos |
| Decisión | Evidencia disponible y política | Requisitos previos a una escritura | Permitir que una recomendación autorice la operación |
| Respuesta final | Conclusión o bloqueo | Criterios de finalización y registro | Confundir final de turno con resolución completa |

**Por qué este ejemplo importa en el examen.** Las preguntas suelen describir un síntoma del sistema, no pedirte una definición. «La herramienta se ejecutó pero el modelo vuelve a pedirla» puede significar que no recibió su resultado. «El agente responde y nunca consulta» puede indicar una selección incorrecta o una herramienta no disponible. «Se emitió una devolución sin verificación» apunta a un control de ejecución ausente, no simplemente a una respuesta de mala calidad.

### 1.10 Código comentado — qué hace un bucle manual

El siguiente fragmento es **Python ilustrativo**. Las funciones `pedir_respuesta`, `comprobar_permiso` y `ejecutar_herramienta` son puntos de integración que tendrías que implementar. El objetivo es entender el orden de las responsabilidades, no copiar una aplicación incompleta a producción.

```python
def atender(mensajes, herramientas, max_pasos=12):
    for paso in range(max_pasos):
        # 1. El modelo recibe el historial que TU aplicación le entrega.
        respuesta = pedir_respuesta(mensajes, herramientas)

        # 2. Conserva todos los bloques, no solo el texto visible.
        mensajes.append({
            "role": "assistant",
            "content": respuesta["content"]
        })

        motivo = respuesta["stop_reason"]

        if motivo == "tool_use":
            resultados = []
            for bloque in respuesta["content"]:
                if bloque["type"] != "tool_use":
                    continue

                # 3. Una llamada propuesta todavía no está autorizada.
                permiso = comprobar_permiso(bloque["name"], bloque["input"])
                if permiso["allowed"]:
                    resultado = ejecutar_herramienta(
                        bloque["name"], bloque["input"]
                    )
                else:
                    resultado = {
                        "error": True,
                        "message": permiso["reason"]
                    }

                # 4. Este ID une cada resultado con SU llamada.
                resultados.append({
                    "type": "tool_result",
                    "tool_use_id": bloque["id"],
                    "is_error": resultado["error"],
                    "content": serializar(resultado)
                })

            # 5. Ahora el modelo podrá interpretar lo que ocurrió.
            mensajes.append({"role": "user", "content": resultados})
            continue

        if motivo == "end_turn":
            # Fin del turno: la evaluación de negocio viene después.
            return {"status": "turn_ended", "response": respuesta}

        # 6. Truncamiento, pausa o rechazo requieren una política propia.
        return {"status": "needs_handling", "reason": motivo}

    # La protección del bucle no declara la tarea resuelta.
    return {"status": "budget_exhausted", "completed": False}
```

El `for` no define cuándo la tarea tuvo éxito. Define cuánto trabajo permites antes de devolver un estado controlado. La rama de `end_turn` expresa otra condición: el modelo terminó ese turno. Por último, una validación de negocio debe comprobar si la respuesta realmente resolvió el objetivo. Si el usuario pidió un artefacto validado y solo recibió un plan, el bucle terminó pero la tarea no está aceptada.

Este código omite deliberadamente concurrencia, persistencia, excepciones de transporte y reintentos. No significa que sean irrelevantes. Significa que son capas adicionales que debes distinguir del protocolo básico. Si mezclas todo en una sola condición, después resulta difícil diagnosticar si falló la API, la herramienta, el modelo o la regla de negocio.

**Variación con dos herramientas.** Si Claude solicita dos consultas independientes en una misma respuesta, puedes ejecutarlas simultáneamente y devolver ambos resultados, cada uno con su ID. La ejecución simultánea la organiza el entorno; producir dos bloques no elimina por sí solo dependencias ni conflictos. No paralelices dos escrituras sobre el mismo recurso sin una estrategia de consistencia.

**Variación con resultado parcial.** Si una consulta funciona y otra falla, debes devolver ambos resultados de forma fiel. No es correcto omitir la llamada fallida ni devolver su ID con el contenido de la exitosa. El modelo necesita saber qué evidencia tiene y cuál sigue faltando.

### 1.11 Diseñar el coordinador: planificación, cobertura y síntesis

El objetivo D1.2 no se reduce a dibujar un coordinador con especialistas. Lo difícil es decidir **qué trabajo hay que repartir y qué criterio permite unirlo**.

Considera una evaluación de una API de ventas. Si asignas a tres agentes «revisar seguridad», probablemente obtendrás duplicación. Si asignas «autenticación», «contrato» y «operación», tendrás áreas distintas, pero todavía necesitas una definición de cobertura. Por ejemplo, operación puede incluir observabilidad, manejo de fallos y recuperación. Sin esa definición, cada especialista interpreta su tarea de forma diferente y el informe final parece completo por su longitud, no por su cobertura.

Un coordinador puede empezar con una matriz de preguntas: qué necesita decidir el usuario, qué evidencia permitiría responder y quién la puede obtener. Esa matriz es más útil que una lista fija de nombres de agentes.

| Pregunta | Evidencia necesaria | Especialista | Condición de cobertura |
|---|---|---|---|
| ¿Quién puede invocar la API? | Contrato y configuración de autenticación | Seguridad | Método y restricciones comprobados o ausencia documentada |
| ¿Es compatible el cambio? | Versiones anterior y nueva del contrato | Contratos | Diferencias analizadas en operaciones, tipos y campos |
| ¿Podemos detectar un fallo? | Configuración de diagnósticos y correlación | Operación | Evidencia disponible o bloqueo de acceso explícito |

La síntesis no consiste en concatenar tres textos. Debe resolver relaciones: si el contrato permite una operación pero la autorización nunca la concede, existe un problema entre áreas. Si dos especialistas discrepan, el coordinador conserva sus evidencias y busca la causa: distinta versión, distinto entorno o interpretación diferente.

Un ciclo de refinamiento se inicia cuando la síntesis descubre una carencia concreta: «no sabemos si la restricción de audiencia aplica a todas las operaciones». El coordinador devuelve esa pregunta al especialista adecuado. Repetir «investiga más» a todos desperdicia trabajo y no define cuándo detenerse.

**Criterio de parada del refinamiento:** todas las preguntas obligatorias tienen evidencia suficiente o un bloqueo declarado; las contradicciones materiales están resueltas o explicitadas; y el presupuesto permite cerrar. No se debe perseguir una certeza absoluta imposible ni ocultar la incertidumbre para poder terminar.

### 1.12 Entregar contexto: contenido, metadatos y límites de confianza

Para D1.3, imagina que delegas a una persona que acaba de incorporarse. «Continúa lo hablado» no basta. Necesita el objetivo, los materiales y las decisiones previas que afectan a su trabajo. Pero tampoco necesita todos los mensajes de coordinación, pruebas descartadas o conversaciones irrelevantes.

Un contrato de delegación podría verse así:

```json
{
  "task_id": "INT-042-contract-review",
  "objective": "Detectar cambios incompatibles",
  "inputs": [
    {"path": "contracts/v2.yaml", "role": "baseline"},
    {"path": "contracts/v3.yaml", "role": "candidate"}
  ],
  "constraints": ["solo lectura", "no inferir campos ausentes"],
  "output": ["finding", "evidence", "location", "impact", "unknowns"],
  "acceptance": "Revisar operaciones, campos, tipos y respuestas"
}
```

`task_id` identifica la tarea de esta ejecución, no sustituye al ID de una llamada de herramienta. Los paths son referencias; el subagente debe tener acceso y leerlas. `role` distingue la versión base de la candidata, algo que no puedes dejar a la intuición del modelo. `constraints` orienta el trabajo, mientras que solo lectura también debe estar garantizado por herramientas y permisos.

La respuesta debería separar hallazgos de metadatos. «Campo `customerId` eliminado» es el hallazgo; «v2, operación X, línea Y» es su procedencia. Si solo devuelves la conclusión, el coordinador no puede comprobar si el especialista comparó las versiones correctas.

| Modalidad | Historia de conversación | Uso adecuado | Riesgo |
|---|---|---|---|
| Especialista nuevo | No asumir herencia del diálogo principal | Encargo acotado y contexto seleccionado | Omitir datos necesarios |
| Reanudar especialista | Conserva su propia sesión según el entorno | Continuar su investigación | Mantener lecturas obsoletas |
| Fork de conversación | Parte del historial compartido | Explorar otra estrategia desde una base común | Heredar supuestos y contenido irrelevante |

No confundas aislamiento de contexto con aislamiento de archivos, red o credenciales. Son propiedades separadas. Un agente que tiene contexto nuevo puede seguir usando las mismas credenciales del proceso. Un fork con contexto compartido puede editar un worktree separado. El nombre «aislado» necesita siempre un complemento: aislado respecto a qué.

### 1.13 Definición de subagente y elección del entorno

En el SDK aparece el concepto `AgentDefinition`: una descripción, instrucciones del especialista y herramientas permitidas. La **descripción** ayuda al coordinador a elegirlo; las **instrucciones** guían al especialista una vez elegido. Confundir ambas lleva a definiciones que saben trabajar pero nunca son invocadas, o se invocan para tareas equivocadas.

Configuración conceptual, no llamada ejecutable a un SDK:

```yaml
name: contract-reviewer
description: Compara dos versiones de OpenAPI y detecta incompatibilidades.
instructions: |
  Usa la versión anterior como baseline.
  Conserva evidencia de cada diferencia y su ubicación.
  No afirmes compatibilidad si falta alguna versión.
tools:
  - Read
  - Grep
  - Glob
```

La lista excluye herramientas de escritura porque ese rol no debe editar. El coordinador necesita a su vez una herramienta de delegación habilitada. Si no puede delegar, revisa disponibilidad, permisos y nombres; cambiar el texto de la descripción no resuelve una capacidad que no existe.

También debes decidir quién ejecuta el bucle. Con una API y bucle manual controlas toda la secuencia, pero escribes más código. Un helper de tool running reduce trabajo repetitivo con tus propias herramientas. El Agent SDK aporta un entorno de agente más amplio. Los servicios gestionados pueden añadir infraestructura hospedada. Elige por las necesidades de control, herramientas y operación, no porque todos contengan la palabra «agent».

### 1.14 Hooks: el orden exacto cambia el resultado

D1.5 exige reconocer por qué interceptar antes y después son mecanismos distintos. Una devolución de 900 euros requiere aprobación. Si la compruebas después de llamar al proveedor, ya se pudo haber ejecutado. Un registro de auditoría perfecto documentaría una acción incorrecta: la observabilidad no equivale a prevención.

Un `PreToolUse` puede revisar herramienta y argumentos, consultar estado autorizado y bloquear. Un `PostToolUse` puede preparar el resultado para el modelo, por ejemplo convertir timestamps o añadir contexto. La capacidad exacta de sustituir resultados depende del SDK, evento y tipo de herramienta; si no está disponible, utiliza un adaptador en la propia herramienta. No presupongas que todos los hooks pueden reescribir cualquier salida.

Ejemplo ilustrativo de **salida de decisión** de un hook de Claude Code:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "No existe aprobación para esta versión."
  }
}
```

El nombre del evento indica a qué momento se aplica. `deny` bloquea esa acción. El motivo explica el requisito pendiente y ayuda al agente a recuperarse. No incluye una aprobación nueva ni debe sugerir al agente que escriba él mismo la evidencia que falta.

Para normalizar resultados, considera dos sistemas: uno devuelve fecha Unix en segundos y otro ISO 8601. Si envías ambos sin unidad, el modelo debe inferir qué representa cada número. Un adaptador puede convertirlos a un campo común con zona horaria y conservar el valor original. Así haces la interpretación repetible y evitas gastar razonamiento en una transformación determinista.

La prueba crucial de un control previo no es solo «bloquea un caso sin aprobación». También debe comprobar herramienta con nombre calificado, parámetros inesperados, registro inaccesible, aprobación de otro usuario o versión y acción alternativa que produzca el mismo efecto. Si un camino permite publicar por una herramienta diferente sin pasar por el control, la regla no está realmente cubierta.

### 1.15 Dependencias y coste: cuándo el paralelismo ayuda

En D1.6 tienes que distinguir tareas independientes de tareas que simplemente llevan nombres diferentes. Leer dos documentos es normalmente paralelizable. Crear un resumen del segundo usando las conclusiones del primero tiene dependencia. Dos acciones que modifican el mismo archivo pueden ser conceptualmente independientes y aun así competir por el mismo recurso.

Ejemplo numérico educativo: tres análisis tardan 20, 35 y 25 segundos. En serie suman 80 segundos. En paralelo, el tramo principal se aproxima al más lento, 35, más coordinación y síntesis. Eso puede mejorar latencia, pero no hace que desaparezca el coste de los tres análisis. Si cada agente vuelve a leer los mismos 50 documentos, el coste podría aumentar sustancialmente.

La revisión por archivo es una partición por unidad. La revisión de seguridad frente a rendimiento es una partición por criterio. Ambas son válidas, pero tienen puntos ciegos diferentes. Por archivo puedes perder relaciones; por criterio puedes duplicar lecturas. Elige según el fallo observado y añade una pasada de integración cuando sea necesaria.

**Prueba de comprensión:** una pregunta dice que todos los archivos se revisan con profundidad, pero se omiten errores de interfaces entre módulos. No necesitas dividir más los archivos: necesitas una revisión de las relaciones. Si los últimos archivos apenas se analizan, sí debes repartir la carga de lectura.

### 1.16 Reanudar sin volver a creer todo lo anterior

D1.7 trata la sesión como continuidad de trabajo, no como una fotografía siempre verdadera. Si ayer leíste `auth.py` y hoy cambió, el historial puede contener una descripción exacta de una versión que ya no existe.

Antes de reanudar, identifica qué sigue vigente: objetivo, decisiones aprobadas, artefactos generados y observaciones asociadas a versiones. Cuando el cambio es acotado, informa al agente de los archivos afectados y pide volver a leerlos. Cuando el entorno cambió ampliamente, prepara una sesión nueva con un resumen de hechos verificados, hipótesis pendientes y referencias que deben releerse.

Para comparar estrategias, bifurca desde una base explícita. Ambas ramas deben conocer el mismo requisito y los mismos criterios de evaluación. Si una optimiza latencia y otra facilidad de mantenimiento sin que lo adviertas, estarás comparando respuestas a preguntas diferentes.

**Mini caso:** tras una actualización, el agente insiste en que la API usa una clave estática, aunque ahora usa OAuth. «Aumentar su esfuerzo de razonamiento» puede hacer que desarrolle mejor la conclusión antigua. La intervención directa es refrescar la evidencia y señalar qué parte del contexto quedó obsoleta. Pensar más sobre datos desactualizados no los actualiza.


## 2. D2 — Herramientas y MCP

**Idea central:** una buena herramienta ayuda al modelo a elegir correctamente y ayuda al sistema a ejecutar de forma controlada.

Fuentes fusionadas: dnacenta D2 y saqif-i volúmenes 2 y 6.

### 2.1 Diseñar la herramienta como un contrato de API

El modelo necesita saber el nombre, propósito, entradas y resultado de una herramienta. No debes confiar en que deduzca tu intención a partir de una función llamada `process`.

Compara:

| Diseño ambiguo | Diseño claro |
|---|---|
| `search`: «busca información» | `search_api_catalog`: «busca APIs por descripción; devuelve coincidencias con ID» |
| `lookup`: «consulta información» | `get_api_by_id`: «devuelve una API usando un ID exacto; no busca por texto» |
| `manage_api`: «gestiona APIs» | `create_api_draft`: «crea un borrador; no publica ni activa tráfico» |

Una descripción útil explica **cuándo usarla, qué necesita, qué devuelve y qué límites tiene**. Si dos herramientas se confunden, revisa esas diferencias antes de añadir más instrucciones generales.

Define parámetros tipados: `request_id`, `environment` y `version` son más claros que un único campo `instruction` que debe contener todo. Declara qué campos son obligatorios y permite ausencia cuando sea legítima.

Si una herramienta nunca se usa, comprueba primero si está disponible: servidor conectado, configuración correcta, permisos y definición visible. Si está disponible pero se elige de forma incorrecta, investiga nombres, descripciones e instrucciones contradictorias.

### 2.2 Dar las capacidades necesarias

Un revisor de contratos necesita lectura y búsqueda; no necesita publicar cambios. Quitar una capacidad innecesaria reduce tanto la confusión como el impacto de una mala decisión.

Las fuentes recomiendan conjuntos pequeños, a menudo cuatro o cinco herramientas por rol. **Es una orientación de diseño, no un límite universal de la plataforma.** Lo relevante es la claridad, la especialización y qué herramientas están realmente cargadas en cada decisión.

Mover veinte herramientas a dos servidores MCP no reduce las veinte opciones si el mismo agente sigue viendo todas. Puedes mejorar la situación limitando herramientas por rol, consolidando operaciones realmente similares o utilizando descubrimiento bajo demanda donde esté disponible.

No consolides acciones sin relación en una herramienta «hacer todo». `convert_currency` con distintas monedas es coherente; `manage_everything` con modos de búsqueda, borrado y despliegue mezcla responsabilidades y permisos.

### 2.3 `tool_choice`: decidir si debe usar herramientas

Este parámetro regula la selección, no la autorización del backend.

| Modo | Intención |
|---|---|
| `auto` | El modelo decide si utiliza herramientas |
| `none` | No utilizar herramientas en esa respuesta |
| `any` | Utilizar alguna herramienta, sin fijar cuál |
| `tool` con nombre | Utilizar una herramienta concreta |

`any` y `tool` dependen del modelo y de la configuración de razonamiento; no están admitidos en todas las combinaciones actuales. Para estudiar, entiende sus diferencias. Para implementar, verifica la compatibilidad. Si necesitas una respuesta JSON, la salida estructurada directa puede ser más apropiada que forzar una herramienta.

**Tres preguntas diferentes:** ¿se invocará una herramienta?, ¿sus argumentos respetan un esquema?, ¿la operación está autorizada? `tool_choice`, validación de esquema y controles de acceso resuelven aspectos diferentes.

### 2.4 Errores que permitan decidir

Supón que el catálogo no responde. Si la herramienta devuelve `[]`, el agente puede concluir «no hay APIs». El problema real es que no pudo consultar.

| Resultado | Significado | Acción razonable |
|---|---|---|
| Éxito con cero coincidencias | La consulta se realizó y no encontró coincidencias | Informar ese resultado o ajustar la búsqueda |
| Error temporal | Timeout, saturación o caída breve | Reintento limitado si es seguro |
| Error de validación | Parámetro incorrecto | Corregir la entrada antes de repetir |
| Regla de negocio | La acción no cumple una política | Explicar, ofrecer alternativa o escalar |
| Permiso insuficiente | La identidad no puede realizar la acción | Resolver por el proceso autorizado; no insistir igual |

Un posible contrato de aplicación es:

```json
{
  "status": "error",
  "category": "transient",
  "retryable": true,
  "operation": "search_api_catalog",
  "message": "El catálogo no respondió dentro del plazo.",
  "partial_results": [],
  "request_id": "INT-042"
}
```

Los campos `category` y `retryable` son convenciones de nuestra aplicación, no campos obligatorios universales de MCP. Adapta el envoltorio al protocolo que uses.

**Un timeout al escribir exige cuidado:** el servidor podría haber ejecutado la acción y perdido la respuesta. Antes de repetir una creación o un envío, consulta su estado o usa una clave de idempotencia. Idempotencia significa que repetir la misma petición identificada no produce un segundo efecto.

Un especialista puede resolver un fallo temporal localmente. Tras los intentos permitidos, debe comunicar qué intentó, qué obtuvo, qué falta y si hay alternativas. No ocultar el error ni reintentar indefinidamente.

### 2.5 MCP explicado como integración

MCP permite exponer capacidades mediante una interfaz común. Un servidor puede envolver una API REST existente; no sustituye automáticamente a esa API ni a sus controles.

| Componente | Responsabilidad |
|---|---|
| Host | Aplicación de IA que coordina la interacción, por ejemplo Claude Code |
| Cliente MCP | Componente del host que se conecta con un servidor |
| Servidor MCP | Programa que ofrece capacidades sobre datos o servicios |

La separación conceptual de sus tres primitivas es:

| Primitiva | Qué ofrece | Control habitual | Ejemplo |
|---|---|---|---|
| Tool | Acción o consulta ejecutable | El modelo propone su uso; el host aplica permisos | Buscar una API por criterios |
| Resource | Contenido identificable por URI | La aplicación decide cómo incorporarlo | Documento de estándares |
| Prompt | Plantilla reutilizable | El usuario la selecciona | Plantilla de revisión de contrato |

Una resource no entra mágicamente en todos los contextos: el host debe descubrirla, leerla e incorporarla según su diseño. Y «model-controlled» no significa que el modelo pueda saltarse autorización.

Para procesos locales se utiliza habitualmente **stdio**, comunicación por entrada y salida estándar. Para servidores remotos, **Streamable HTTP**. Encontrarás SSE como transporte legado en materiales anteriores. La negociación y los mensajes concretos dependen de la versión del protocolo; no mezcles fragmentos de versiones diferentes.

### 2.6 Configuración compartida y secretos

En Claude Code, `.mcp.json` en el proyecto permite compartir definiciones de servidores. Las credenciales deben llegar por mecanismos seguros, por ejemplo variables de entorno o el flujo de autenticación soportado, no como valores versionados.

| Necesidad | Alcance apropiado |
|---|---|
| Servidor para todo el equipo del repositorio | Proyecto |
| Experimento personal solo en este proyecto | Local |
| Herramienta personal para todos tus proyectos | Usuario |

Compartir la configuración no da a todos los desarrolladores los mismos permisos en el sistema externo. Cada acceso debe tener la autorización correspondiente.

El nombre que ve Claude Code para una herramienta MCP suele estar calificado como `mcp__servidor__herramienta`. Un hook que busque únicamente el nombre corto puede no coincidir. Ese formato pertenece al cliente y no debe confundirse con un requisito de nomenclatura de todo servidor MCP.

### 2.7 Herramientas para explorar código

| Herramienta | Pregunta que responde |
|---|---|
| `Glob` | ¿Qué archivos tienen este nombre o extensión? |
| `Grep` | ¿En qué archivos aparece este texto? |
| `Read` | ¿Qué contiene este archivo? |
| `Edit` | ¿Cómo cambio un fragmento concreto? |
| `Write` | ¿Cómo creo o reemplazo contenido completo? |
| `Bash` | ¿Cómo ejecuto un comando permitido? |

Para investigar un fallo: encuentra el punto de entrada, lee el archivo, sigue sus dependencias y amplía la búsqueda según la evidencia. Leer todo el repositorio al principio llena el contexto sin darte necesariamente más comprensión.

Si `Edit` encuentra varias coincidencias, amplía el fragmento con contexto hasta identificar la correcta. Cambiar todas solo es adecuado cuando quieres modificar todas. Reescribir un archivo completo es una alternativa de mayor alcance, no la primera reacción.

### 2.8 Ejercicio resuelto — un catálogo aparentemente vacío

Un agente informa que no existe ninguna API de pagos. La herramienta devolvió una lista vacía, pero el servicio estaba caído.

**Solución:** separar éxito vacío de error de acceso; devolver categoría, operación y datos parciales; aplicar recuperación limitada. La respuesta al usuario debe ser «no pude consultar el catálogo», no «no existe». Cambiar el prompt para que sea más prudente no corrige un contrato de herramienta que esconde el fallo.

**Comprueba que lo entendiste:** distingue tool, resource y prompt; explica por qué separar servidores no elimina la sobrecarga; y por qué un reintento puede duplicar un efecto.

### 2.9 Diseñar una herramienta desde el problema, no desde el backend

El objetivo D2.1 pide diseñar interfaces que el modelo pueda seleccionar y utilizar. Tu backend puede tener un endpoint enorme con veinte parámetros, pero no estás obligado a exponerlo literalmente como herramienta. La interfaz del agente debe representar tareas comprensibles y capacidades apropiadas.

Supón que el backend permite buscar clientes por ID, correo, texto libre y filtros, además de actualizarlos. Exponer `customer_api(action, payload)` reproduce la flexibilidad del backend, pero traslada toda su complejidad al modelo. Una alternativa es separar `search_customers`, `get_customer_by_id` y `update_customer_contact`. Cada una tiene una intención identificable y controles distintos.

No se trata de separar cada parámetro en otra herramienta. Eso produciría demasiados pasos y decisiones. El criterio es si una operación tiene propósito, contrato y permisos coherentes. Buscar por nombre y por ciudad pueden ser filtros de una misma búsqueda; buscar y borrar una cuenta son capacidades diferentes.

Ejemplo de definición de una herramienta de consulta en la forma conceptual de la Messages API:

```json
{
  "name": "get_api_contract",
  "description": "Lee el contrato de una API mediante su ID y versión exactos. Úsala cuando ya conoces ambos. Para descubrir APIs por descripción, usa search_api_catalog. Devuelve contrato y versión encontrada; no modifica ni publica contenido.",
  "input_schema": {
    "type": "object",
    "properties": {
      "api_id": {
        "type": "string",
        "description": "ID estable del catálogo; no el nombre visible."
      },
      "version": {
        "type": "string",
        "description": "Versión exacta que se quiere revisar."
      }
    },
    "required": ["api_id", "version"],
    "additionalProperties": false
  }
}
```

**Cómo leer esta definición.** El nombre comunica una consulta específica. La descripción establece una precondición: conocer ID y versión. También diferencia búsqueda de recuperación y declara que no hay efecto de escritura. El esquema permite validar que llegaron los parámetros previstos. El backend todavía debe comprobar que existen, que pertenecen al ámbito correcto y que el usuario puede acceder.

Si `version` no está disponible, el agente debe buscarla o preguntar según el flujo. Inventar «latest» cuando el contrato requiere una versión exacta no arregla el problema: cambia silenciosamente la operación. Si quieres admitir la última versión, define explícitamente esa semántica y devuelve cuál resolviste para conservar trazabilidad.

**Antipatrón frecuente:** una descripción indica «solo lectura», pero la implementación permite modificar si aparece cierto valor en el payload. El modelo puede recibir una promesa equivocada. Las capacidades reales deben corresponder al contrato; las palabras no vuelven inocua una función demasiado poderosa.

### 2.10 Diagnosticar por qué no se utiliza la herramienta correcta

Los fallos de selección tienen varias causas. Si diagnosticas todas como un problema de prompt, puedes mejorar instrucciones mientras la integración sigue desconectada.

| Observación | Hipótesis inicial | Comprobación útil |
|---|---|---|
| No aparece en ninguna llamada | No está cargada o no está autorizada | Revisar catálogo visible y estado de conexión |
| Aparece, pero falla siempre al iniciar | Configuración o credenciales | Revisar el error real del servidor |
| La confunde con otra | Descripciones solapadas | Comparar ejemplos de selección correcta e incorrecta |
| La selecciona bien, pero envía mal datos | Esquema o semántica de parámetros | Revisar nombres, tipos, unidades y ejemplos |
| La selecciona bien y funciona, pero la conclusión es mala | Interpretación del resultado | Revisar salida, contexto y criterio de decisión |

Un buen diagnóstico utiliza una pequeña batería de peticiones contrastadas. «Busca APIs relacionadas con facturación» debería elegir búsqueda. «Lee el contrato de API-17 versión 2» debería elegir recuperación exacta. «Publica API-17» no debería resolverse mediante una herramienta de lectura. Incluye también casos donde no debe utilizarse ninguna herramienta.

Después mide el error por categoría. Si solo falla cuando la solicitud contiene la palabra «cuenta», quizá una instrucción global «verifica siempre la cuenta» esté dominando la selección. Mejorar la descripción no siempre basta: el contexto puede contener reglas que activan herramientas por palabras en lugar de por intención.

**Herramientas incorporadas frente a MCP.** Si una herramienta propia consulta una fuente autorizada y otra incorporada busca información genérica, la descripción debe explicar esa ventaja concreta. «Esta herramienta es mejor» no informa al modelo de cuándo elegirla. «Consulta el catálogo interno vigente y devuelve ID, versión y propietario» sí proporciona una diferencia operativa.

### 2.11 Contratos de error: protocolo y significado de negocio

En D2.2 debes separar el envoltorio del protocolo del contenido de tu aplicación. MCP utiliza `isError` para señalar un fallo de ejecución de herramienta. La Messages API utiliza `is_error` en el resultado que recibe el modelo. Un adaptador puede traducir entre ambos, pero no debes copiar campos arbitrariamente y esperar que todos los entornos los interpreten.

Ejemplo de respuesta MCP ilustrativa, con metadatos de aplicación en el contenido:

```json
{
  "isError": true,
  "content": [
    {
      "type": "text",
      "text": "{\"category\":\"transient\",\"retryable\":true,\"operation\":\"get_api_contract\",\"message\":\"Timeout consultando la versión 2.\"}"
    }
  ]
}
```

La categoría describe la causa; `retryable` indica si repetir podría ayudar. Ninguna de las dos reemplaza la política de ejecución: una llamada temporalmente fallida puede ser peligrosa de repetir si tiene efectos no idempotentes. Por eso también necesitas conocer la operación.

**Error transitorio.** La consulta no respondió por saturación. Reintentar tras una espera creciente puede funcionar. Una espera creciente —backoff— evita golpear repetidamente un servicio saturado. El número de intentos y el presupuesto deben ser limitados.

**Error de validación.** Se envió `amount: "mucho"`. Repetir exactamente la misma llamada no cambia nada. Debes corregir con información disponible o solicitar el dato; no inferir un importe arbitrario para satisfacer el tipo.

**Resultado o rechazo de negocio.** La devolución supera el máximo autorizado. El sistema está funcionando al rechazarla. No se resuelve esperando ni cambiando el texto del prompt: se necesita la alternativa permitida, como aprobación humana.

**Problema de permiso.** La identidad no puede leer ese registro. No deberías buscar credenciales alternativas de manera oportunista. El proceso autorizado puede renovar una credencial expirada si esa capacidad está prevista; una falta de autorización real requiere otro tratamiento. «401 o 403» por sí solos no deben impulsar reintentos ciegos.

**Error interno frente a información para el usuario.** El operador puede necesitar un código de correlación y diagnóstico. El usuario necesita saber qué no se pudo comprobar y cuál es el siguiente paso. No es necesario exponer tokens, consultas con datos sensibles o trazas completas para que el error sea útil.

### 2.12 Reducir herramientas sin perder capacidad

D2.3 trata dos problemas relacionados: herramientas ajenas al rol y demasiadas opciones simultáneas. A veces basta mejorar descripciones. Otras veces necesitas dividir responsabilidades. El número aislado no identifica la causa.

Considera 18 herramientas: seis buscan fuentes, seis analizan documentos y seis publican resultados. Un sintetizador con acceso a todas puede decidir buscar más, publicar antes de revisión o gastar contexto explorando interfaces que no necesita. Puedes darle únicamente lectura de hallazgos y creación de borradores. La especialización cambia lo que puede hacer, no solo el nombre de su rol.

Ahora imagina 18 herramientas que solo convierten distintas monedas. Puede tener sentido una única herramienta con parámetros `amount`, `from_currency` y `to_currency`. La consolidación elimina duplicación real. No es equivalente a crear una función genérica que acepta cualquier código y tiene permiso de ejecución total.

Si el catálogo es amplio, el descubrimiento bajo demanda permite cargar definiciones relevantes cuando hacen falta. Su coste es otro paso de búsqueda y una posible selección inicial incorrecta. Debes conservar disponibles los mecanismos que permiten descubrir las herramientas y evaluar si las descripciones permiten encontrarlas. El descubrimiento no repara una mala taxonomía por sí solo.

**Regla de decisión:** si hay dos herramientas confusas, empieza por sus interfaces; si hay responsabilidades mezcladas, separa capacidades por rol; si hay variantes equivalentes, considera parametrización; si hay un catálogo grande con necesidades variables, estudia descubrimiento. Estas respuestas no son intercambiables.

### 2.13 MCP de extremo a extremo

En D2.4, piensa en MCP como un contrato de comunicación entre una aplicación y un proveedor de capacidades. El host contiene clientes MCP; un cliente se conecta con un servidor. El servidor puede llamar a una base de datos o a una API de negocio. El modelo no se comunica directamente con la base de datos solo por «hablar MCP».

Un recorrido típico a nivel conceptual es: el host establece la conexión compatible, descubre capacidades, decide cuáles expone, el modelo solicita una operación, el host comprueba permisos, el servidor ejecuta y devuelve un resultado. La inicialización y negociación exactas cambian con la revisión de MCP; conserva el concepto de compatibilidad sin memorizar mensajes de otra versión como si fueran universales.

Ejemplo de `.mcp.json` para un servidor local de laboratorio, no una instalación que esta guía realice:

```json
{
  "mcpServers": {
    "api-catalog": {
      "command": "python",
      "args": ["tools/catalog_server.py"],
      "env": {
        "CATALOG_API_TOKEN": "${CATALOG_API_TOKEN}"
      }
    }
  }
}
```

`mcpServers` agrupa definiciones. `api-catalog` es el nombre local que ayuda a identificar al servidor. `command` y `args` indican cómo iniciar el proceso. `env` entrega configuración al proceso; la cadena con `${...}` referencia una variable, no contiene el secreto. Este ejemplo requiere que el intérprete, el script y la variable existan en el entorno de ejecución.

En un servidor remoto utilizas el transporte y URL soportados por el cliente, por ejemplo una definición HTTP. Entonces debes analizar autenticación, disponibilidad de red y autorización por usuario. El hecho de que el endpoint responda desde tu terminal no garantiza que el proceso de Claude Code herede las mismas variables ni pueda acceder a la misma red.

**Qué comprobar al incorporar un servidor:** que arranca o conecta; que expone las herramientas esperadas; que los parámetros llegan correctamente; que la identidad solo puede acceder al ámbito previsto; que los errores se propagan; y que el modelo elige las capacidades adecuadas. Es posible superar las primeras comprobaciones y fallar la última: conectividad no es calidad de uso.

**Resources frente a tools.** Si quieres que la aplicación incorpore un catálogo estable al comenzar, una resource puede representar ese contenido. Si el modelo debe buscar dinámicamente por filtros, una tool es más natural. Un prompt MCP puede empaquetar una forma de revisión que el usuario selecciona. Ninguna de estas primitivas implica que el cliente tenga que cargar todo sin selección.

### 2.14 Explorar código conservando la evidencia

D2.5 se entiende mejor con una investigación concreta: «¿Qué código decide si un usuario puede cancelar un pedido?». Empezar leyendo todo el repositorio produce volumen, pero no un recorrido.

Primero busca el nombre del endpoint o una cadena del error. Esa es una búsqueda de contenido, por lo que corresponde `Grep` o una herramienta equivalente. Después lee los archivos localizados. Sigue las llamadas a servicios y políticas de autorización. Usa búsquedas adicionales para encontrar consumidores, wrappers y reexportaciones; no te quedes con la primera coincidencia.

Si solo sabes que el repositorio contiene archivos `*.policy.ts`, utiliza `Glob` para encontrar rutas. Una herramienta que encuentra nombres de archivos no puede demostrar dónde se invoca una función; una búsqueda de contenido no conoce por sí sola cuál de varias coincidencias forma parte de la ruta ejecutada.

Una nota útil conserva la cadena de evidencia: endpoint, servicio, regla y test. «La autorización está en el módulo de seguridad» es demasiado general para revisar una conclusión. «La ruta llama al servicio X, que consulta Y, y el test Z cubre cancelación ajena» permite comprobarla.

Para modificar, `Edit` debe identificar un fragmento concreto. Si hay varias coincidencias, el contexto alrededor del fragmento diferencia la intención. `replace_all` es correcto cuando realmente se quiere cambiar todas. Si reescribes el archivo entero como primera reacción, puedes introducir diferencias no relacionadas y perder cambios concurrentes.

### 2.15 Caso comparado — tres propuestas para una herramienta demasiado amplia

Un agente de análisis documental usa `fetch_url` para navegar por sitios no relacionados, aun cuando su misión es revisar documentos ya aprobados. Se proponen tres soluciones.

**Propuesta A: añadir «no navegues» al prompt.** Mejora orientación, pero la capacidad sigue presente. Puede ser suficiente como preferencia de bajo impacto, no cuando el límite de fuentes es un requisito obligatorio.

**Propuesta B: bloquear dos dominios donde se desvió.** Actúa sobre ejemplos observados, pero no sobre la capacidad general. El próximo dominio produce el mismo fallo. Es útil si esos dominios son el requisito específico; no si el requisito es restringir el agente a documentos aprobados.

**Propuesta C: sustituir la herramienta por `read_approved_document(document_id)`.** El servicio valida el identificador contra el repositorio autorizado y entrega contenido de solo lectura. La restricción coincide con el requisito. El modelo puede interpretar documentos, pero no ampliar por su cuenta el universo de fuentes.

La respuesta más adecuada es C bajo ese requisito. Si el objetivo cambiara a investigación abierta en la web, esa misma herramienta quedaría demasiado restringida. En el examen debes elegir la capacidad que satisface el escenario, no la más restrictiva de forma automática.


## 3. D3 — Claude Code: configuración y flujos de trabajo

**Idea central:** cada mecanismo tiene un propósito. Las instrucciones describen cómo trabajar; los permisos limitan las acciones; las skills organizan procedimientos; los subagentes separan trabajo.

Fuentes fusionadas: dnacenta D3 y saqif-i volumen 4, con aclaraciones de documentación actual.

### 3.1 `CLAUDE.md`: instrucciones del proyecto

Un `CLAUDE.md` puede explicar la estructura del repositorio, comandos de prueba, convenciones y decisiones que deben respetarse. Piensa en el documento de bienvenida de un nuevo desarrollador.

Un buen contenido sería: «los contratos viven en `contracts/`; valida con el comando indicado; los errores siguen este esquema; comprueba compatibilidad antes de cambiar campos».

No es un almacén de secretos ni una barrera técnica de seguridad. Escribir «no borrar archivos» no retira la capacidad de borrarlos.

| Ubicación | Uso |
|---|---|
| `CLAUDE.md` o `.claude/CLAUDE.md` del proyecto | Instrucciones compartidas |
| `~/.claude/CLAUDE.md` | Preferencias personales entre proyectos |
| `CLAUDE.local.md` | Notas personales de un proyecto, fuera del control de versiones |
| `CLAUDE.md` en subdirectorio | Convenciones asociadas a esa zona |

Los archivos de instrucciones se incorporan al contexto; no funcionan como un reemplazo de claves JSON donde el último elimina al anterior. Evita contradicciones entre ellos. La carga de instrucciones locales y las políticas de permisos son mecanismos diferentes.

### 3.2 Imports y reglas por archivos

Un import permite reutilizar instrucciones:

```text
@docs/api-standards.md
@docs/testing-guide.md
```

Sirve cuando una misma fuente de estándares debe mantenerse en un único lugar. No es una condición: importar contenido lo incorpora cuando se carga el archivo que lo referencia.

Las reglas en `.claude/rules/` pueden activarse por rutas. Ejemplo conceptual:

```yaml
---
paths:
  - "**/*.test.ts"
---
Incluye casos de error y evita depender de servicios externos reales.
```

Si los tests están repartidos entre muchos directorios, el patrón captura todos. Si una convención pertenece únicamente a una carpeta, un `CLAUDE.md` de esa carpeta puede ser suficiente. Una regla sin condición de rutas puede cargarse de forma general.

### 3.3 Skills: procedimientos reutilizables

Una skill reúne instrucciones y, cuando conviene, recursos o scripts. El archivo principal es `SKILL.md`. Primero se presenta una descripción breve; el contenido detallado se carga cuando corresponde. Esto se conoce como **progressive disclosure**, es decir, mostrar detalle cuando hace falta.

Ejemplo de propósito: «Revisar un contrato OpenAPI y entregar hallazgos con evidencia». Es más específico que «Ayuda con APIs».

Una skill puede ser invocada por el usuario o por Claude según la configuración. Los comandos personalizados antiguos siguen existiendo, pero no memorices una separación absoluta «comando manual, skill automática»: esa distinción ya no describe todas las posibilidades actuales.

| Campo | Qué aporta |
|---|---|
| `description` | Ayuda a identificar cuándo usar la skill |
| `argument-hint` | Muestra qué argumento espera; no valida por sí solo |
| `$ARGUMENTS` | Inserta los argumentos recibidos |
| `disable-model-invocation: true` | Reserva la invocación al usuario |
| `context: fork` | Ejecuta la skill en contexto separado de subagente |

**Detalle importante de permisos:** `allowed-tools` de una skill preaprueba herramientas; no significa que todas las demás estén prohibidas. Para aislar un revisor usa herramientas restringidas en su definición de subagente y controles efectivos de permisos. Nunca conviertas un campo de comodidad en una garantía de seguridad que no ofrece.

Las skills personales y de proyecto tienen distintos alcances. Si coinciden nombres, comprueba qué versión se está cargando; no asumas que todos los integrantes del equipo están ejecutando el mismo contenido.

### 3.4 Subagente o skill

Una skill responde «¿qué procedimiento sigo?». Un subagente responde «¿a quién delego esta parte del trabajo y con qué contexto y herramientas?».

Puedes dar a un subagente una skill. También puedes ejecutar una skill en la conversación principal. Son piezas combinables.

Para explorar un repositorio grande, un subagente de lectura puede buscar y devolver un resumen con archivos relevantes. La conversación principal recibe los hallazgos, no todas las búsquedas. El encargo debe indicar qué investigar y qué información conservar.

### 3.5 Settings, permisos y plan mode

Los settings controlan aspectos operativos. Las instrucciones en Markdown orientan el comportamiento, pero no sustituyen estos controles.

| Archivo | Alcance típico |
|---|---|
| `.claude/settings.json` | Configuración compartida del proyecto |
| `.claude/settings.local.json` | Configuración personal para ese proyecto |
| `~/.claude/settings.json` | Preferencias de usuario |
| Configuración administrada | Políticas de la organización |

En permisos, `allow` autoriza, `ask` requiere confirmación y `deny` bloquea. Una autorización no debe interpretarse como capacidad de ignorar una prohibición aplicable. Aplica mínimo privilegio y prueba los caminos que realmente quieres permitir o impedir.

Bloquear un único comando como `rm` no bloquea todas las formas de borrar archivos: otras herramientas o scripts podrían hacerlo. Para limitar un revisor a lectura, controla su conjunto de herramientas y el acceso al entorno, no solo una cadena de texto.

**Plan mode** sirve para investigar y plantear una solución antes de implementarla. Es especialmente útil cuando el cambio afecta muchos archivos, existen varias alternativas o el repositorio es desconocido. Una corrección pequeña y clara puede ejecutarse directamente con sus verificaciones.

Los tests pueden definir el comportamiento esperado. Un ciclo de generar, probar y corregir mejora con feedback concreto: «esperaba HTTP 400 para un campo obligatorio ausente», no simplemente «está mal».

### 3.6 Claude Code en CI/CD

En automatización necesitas una ejecución no interactiva y una salida interpretable. El flag `-p` permite procesar una solicitud en modo print. Por ejemplo:

```text
claude -p "Revisa el diff y devuelve los hallazgos" --output-format json
```

Ese comando ilustra el modo de ejecución, no una pipeline completa. Debes suministrar el diff, los criterios, acceso permitido y autenticación adecuada. El formato JSON del CLI no sustituye por sí solo un esquema específico de hallazgos; si lo necesitas, configura la salida estructurada correspondiente.

Una revisión automática útil incluye: archivo, ubicación, problema, evidencia, impacto y recomendación. Valida la respuesta y contempla ejecución fallida, respuesta vacía, truncamiento y permisos no disponibles. En CI no suele haber una persona para responder a preguntas interactivas.

Para revisar código generado, utiliza una revisión independiente con los requisitos y el diff. Reduce el arrastre de las suposiciones del generador, aunque no garantiza encontrar todos los errores. Conserva pruebas y controles deterministas.

En una segunda revisión, proporciona los hallazgos anteriores y los nuevos cambios. Pide distinguir corregidos, pendientes y nuevos. Comparar solo cadenas de texto puede dejar pasar duplicados o borrar avisos diferentes que comparten palabras.

### 3.7 Tabla para decidir dónde colocar cada cosa

| Necesidad | Mecanismo principal |
|---|---|
| Convenciones estables del repositorio | `CLAUDE.md` |
| Estándar común reutilizado | Import de un archivo |
| Reglas para un patrón de archivos | `.claude/rules/` con `paths` |
| Procedimiento recurrente | Skill |
| Investigación que necesita contexto separado | Subagente |
| Bloquear una acción no autorizada | Permisos, control en herramienta/backend y, si corresponde, hook |
| Conectar un servicio externo | Configuración MCP |
| Revisión sin interacción en pipeline | `-p` y salida verificable |

### 3.8 Ejercicio resuelto — reglas para tests dispersos

Hay tests junto al código en 40 carpetas. El equipo quiere las mismas convenciones para todos, sin llenar las instrucciones generales de detalles de pruebas.

**Solución:** una regla por patrón de archivos en `.claude/rules/`. Duplicar 40 archivos de instrucciones aumenta mantenimiento y riesgo de divergencia. Un import modulariza contenido, pero no expresa por sí solo cuándo debe cargarse.

**Comprueba que lo entendiste:** explica qué diferencia una skill de un subagente, por qué `argument-hint` no valida entradas y por qué `CLAUDE.md` no sustituye permisos.

### 3.9 Construir una configuración de equipo y entender qué carga

En D3.1 la dificultad suele ser el alcance. Una configuración funciona para ti, pero no para un compañero recién incorporado. Antes de culpar al modelo, comprueba dónde escribiste las instrucciones.

Imagina que mantienes convenciones de API en `~/.claude/CLAUDE.md`. Ese archivo pertenece a tu usuario. Tu compañero clona el repositorio y no recibe esas instrucciones porque no forman parte del proyecto. Copiarle tu conversación anterior sería un parche; trasladar las convenciones compartidas a un archivo versionado del proyecto soluciona la distribución.

Un diseño de ejemplo puede separar las responsabilidades así:

| Ruta | Contenido que pondríamos | Razón |
|---|---|---|
| `CLAUDE.md` | Propósito, mapa del repo y comprobaciones generales | Necesario en la mayoría de tareas |
| `docs/api-standards.md` | Estándares compartidos de contratos | Una fuente mantenible y referenciable |
| `.claude/rules/contracts.md` | Instrucciones para archivos de contratos | Aplicación condicionada por rutas |
| `.claude/skills/review-contract/SKILL.md` | Procedimiento de revisión | Tarea recurrente que se carga cuando corresponde |
| `.claude/agents/contract-reviewer.md` | Especialista y herramientas | Delegación con contexto separado |
| `.claude/settings.json` | Controles y configuración compartida | Comportamiento operativo del proyecto |
| `.mcp.json` | Definición del catálogo externo | Integración reproducible para el equipo |

Un `CLAUDE.md` útil podría decir:

```markdown
# Trabajo en este repositorio
Los contratos publicados se encuentran en contracts/.
Antes de proponer un cambio, compara la versión base y la candidata.
Registra cualquier campo eliminado o convertido en obligatorio.
Para validar sintaxis utiliza el comando documentado en README.md.
No declares compatibilidad si no dispones de la versión base.

@docs/api-standards.md
```

El import evita copiar el estándar. No lo convierte en una política de ejecución: el contenido sigue siendo instrucciones para el modelo. Si hay una restricción crítica, por ejemplo «no escribir en producción», debe reflejarse también en credenciales y permisos.

**Conflictos.** Un archivo personal dice «usar Jest» y el proyecto dice «usar Vitest». No dependas de que el modelo elija siempre el texto más cercano o más reciente. Resuelve la contradicción y aclara el ámbito. La precedencia formal de settings no debe extrapolarse a instrucciones en lenguaje natural que se acumulan en contexto.

**Tamaño.** Un archivo de bienvenida con miles de líneas puede esconder lo importante y gastar contexto en cada tarea. Mantén una capa general breve y organiza detalles por tema y rutas. Modularidad no equivale automáticamente a carga selectiva: si importas todos los documentos desde la raíz, seguirás incorporándolos todos.

### 3.10 Rules e imports: dos formas de modularizar con efectos distintos

Para D3.3, distingue **reutilizar contenido** de **activar instrucciones según el archivo**. Un import resuelve duplicación. Una regla con `paths` resuelve pertinencia.

Supón que el repositorio contiene servicios Python y aplicaciones TypeScript. Importar todas las convenciones en la raíz ofrece disponibilidad global, pero el agente ve información que quizá no necesite. Puedes conservar en la raíz los principios comunes y activar reglas por extensiones o zonas.

Ejemplo de regla para contratos:

```yaml
---
paths:
  - "contracts/**/*.yaml"
  - "contracts/**/*.yml"
---
Compara cualquier cambio con la versión base indicada en la tarea.
Separa errores sintácticos de cambios incompatibles para consumidores.
Para cada incompatibilidad incluye operación, campo y efecto observable.
```

Los patrones se refieren a rutas. El texto bajo el frontmatter contiene las instrucciones. Si tus contratos viven fuera de `contracts/`, la regla no encaja: el archivo puede existir y estar perfectamente escrito, pero nunca aplicarse a las rutas reales.

Por eso una prueba de configuración debe utilizar un archivo que coincida y otro que no. Si activas reglas en todas las rutas para «asegurar que se cargan», eliminas precisamente la selección que buscabas. Si no tienen `paths`, las reglas pueden comportarse como instrucciones generales.

**Caso de examen:** estándares de tests compartidos por archivos colocados junto a cada módulo. La pista decisiva es que están dispersos y se identifican por patrón. Una regla por rutas escala mejor que un `CLAUDE.md` copiado en cada carpeta. Si una norma pertenece únicamente al directorio `billing/`, un archivo local de instrucciones puede ser más simple y suficiente.

### 3.11 Anatomía de una skill: activación, argumentos y ejecución

D3.2 requiere saber construir una capacidad reutilizable. La skill no necesita ser larga. Necesita un desencadenante comprensible, una tarea concreta, entradas conocidas y un resultado que pueda evaluarse.

Ejemplo ilustrativo para Claude Code:

```yaml
---
name: review-contract
description: Revisa cambios entre dos contratos OpenAPI y explica incompatibilidades.
argument-hint: "[ruta-base] [ruta-candidata]"
disable-model-invocation: true
context: fork
agent: contract-reviewer
---
Revisa los contratos indicados en $ARGUMENTS.
Si falta una ruta o no puede leerse, informa el bloqueo antes de concluir.
Compara operaciones, tipos, campos obligatorios y respuestas.
Entrega hallazgos con evidencia y una sección de cobertura pendiente.
```

**`name`.** Define el identificador de invocación. Un nombre específico ayuda al usuario a saber qué hace. No se convierte en una garantía de que solo se revisarán contratos: el contenido y las capacidades deben corresponder al propósito.

**`description`.** Describe cuándo resulta útil. Es especialmente relevante cuando permites que el modelo elija skills. «Ayuda con documentos» coincide con demasiadas tareas; «compara dos versiones OpenAPI» identifica una necesidad concreta.

**`argument-hint`.** Muestra cómo invocar. No obliga a que se reciban dos archivos válidos ni comprueba que la primera ruta sea realmente la base. El procedimiento o un validador deben controlar esas condiciones.

**`disable-model-invocation`.** En este ejemplo reservamos la invocación al usuario. Si quisieras que Claude la seleccionase automáticamente cuando corresponde, revisarías ese ajuste y la descripción. Este campo cambia quién puede dispararla, no quién está autorizado a modificar los sistemas externos.

**`context: fork` y `agent`.** Indican ejecución mediante un subagente. El encargo debe ser autosuficiente: no debe depender de una frase que el usuario escribió veinte mensajes atrás. El `agent` nombrado debe existir y tener las capacidades necesarias. La modalidad de skill con contexto separado no se debe confundir con una bifurcación que hereda toda la conversación.

**`$ARGUMENTS`.** Introduce el texto recibido. No lo utilices como autorización para ejecutar comandos arbitrarios. Si una skill incluye scripts, éstos deben validar sus entradas como cualquier programa.

**Prueba de funcionamiento.** Invoca la skill con dos contratos válidos, con una ruta ausente, con archivos idénticos y con un cambio incompatible conocido. Comprueba tanto el hallazgo como su evidencia. Una skill que produce un informe bonito sin haber leído la base no está haciendo la comparación solicitada.

### 3.12 Distinguir los controles que se parecen

Varias configuraciones utilizan la palabra tools y es fácil atribuirles el mismo efecto. Esa confusión puede aparecer en preguntas que combinan una skill, un subagente y permisos.

| Mecanismo | Qué pregunta responde | Qué no debes asumir |
|---|---|---|
| Herramientas expuestas al modelo | ¿Qué acciones puede solicitar? | Que todas están autorizadas para cada recurso |
| Restricción `tools` del subagente | ¿Con qué capacidades trabaja este especialista? | Que aísla por sí sola credenciales o archivos compartidos |
| Preaprobación `allowed-tools` de skill | ¿Qué herramientas listadas pueden evitar una petición de permiso? | Que las no listadas desaparecen |
| Reglas allow/ask/deny | ¿Cómo se autoriza una acción en el entorno? | Que sustituyen la autorización del servicio externo |
| Política de negocio del backend | ¿Esta identidad puede hacer esta operación sobre este recurso? | Que basta con haber superado un prompt de confirmación |

En una revisión de solo lectura, utiliza un especialista con lectura y búsqueda, evita herramientas de escritura y restringe las credenciales del sistema externo. Si concedes una shell genérica, debes considerar todo lo que permite ejecutar; prohibir un comando de borrado por nombre no transforma la shell en una interfaz de lectura segura.

Esto tampoco significa elegir siempre la opción más limitada. Un agente encargado de corregir errores necesita editar. El criterio es alinear capacidad con responsabilidad y mantener las aprobaciones donde el efecto lo requiere.

### 3.13 Planificar y refinar: la diferencia entre saber el objetivo y saber el camino

D3.4 y D3.5 se relacionan. Un objetivo claro puede tener una implementación incierta. «Migrar autenticación a la nueva librería» describe un destino, pero no revela cuántos consumidores, convenciones o errores de compatibilidad existen.

En ese caso, una fase de planificación debe investigar dependencias, identificar archivos afectados, comparar alternativas y proponer verificaciones. El resultado útil no es una lista genérica «analizar, implementar, probar». Es una propuesta basada en evidencia del repositorio: qué módulos cambian, qué interfaz se conserva, qué prueba detectaría una regresión y qué incógnitas bloquean la decisión.

Una vez elegido el enfoque, cambia a implementación y utiliza feedback concreto. Si un test falla porque cambió un código HTTP, no pidas «hazlo mejor». Da el resultado esperado, el obtenido y el requisito que explica la diferencia. El agente puede entonces corregir una causa específica.

**Patrón de entrevista.** Cuando el requisito es ambiguo, preguntar antes de implementar reduce retrabajo. Por ejemplo, «normaliza el nombre del cliente» puede significar mayúsculas, espacios o transliteración. Un ejemplo de entrada y salida aclara mejor que una explicación larga basada en términos vagos.

**Corrección de varios problemas.** Si un formato de salida tiene tres defectos relacionados, puedes describirlos juntos porque forman parte del mismo criterio. Si mezclas una refactorización de autenticación con un cambio visual y una migración de base de datos, la tarea puede requerir descomposición: los riesgos y verificaciones son distintos.

**Test-driven iteration.** Los tests aportan una señal observable, pero el agente podría hacer que pasen debilitando las comprobaciones. Por eso conserva el requisito y revisa cambios en las pruebas. «Todos los tests pasan» es una evidencia relevante; no demuestra que las pruebas sigan midiendo el comportamiento correcto.

### 3.14 Una revisión de CI/CD diseñada de principio a fin

Para D3.6, imagina una pipeline que comenta problemas en una pull request. Hay más decisiones que elegir `-p`.

**Entrada.** Proporciona el diff y el contexto necesario para interpretarlo. Si una función llamada por el cambio no está en el diff, el revisor puede necesitar leerla. Limitarlo al diff de forma absoluta puede producir falsos positivos; darle todo el repositorio sin criterio puede saturarlo. Define una exploración acotada a dependencias relevantes.

**Criterios.** Especifica qué hallazgos importan y qué evidencia deben tener. Una sugerencia de estilo no debe presentarse como fallo de seguridad. Si el propósito es bloquear merges por errores demostrables, separa recomendaciones de condiciones bloqueantes.

**Ejecución.** Usa modo no interactivo con autenticación y herramientas conocidas. En una ejecución sin persona presente, una solicitud de permiso no atendida puede convertirse en bloqueo o rechazo. Configura explícitamente las capacidades de lectura y los comandos de comprobación que necesitas; no resuelvas el problema dando permiso total por comodidad.

**Salida.** Define un contrato, por ejemplo una lista de hallazgos con archivo, ubicación, severidad, evidencia y explicación. Un JSON del CLI puede ser un envoltorio de ejecución; valida dónde viene el objeto de negocio y no supongas que cualquier objeto JSON ya tiene los campos de tu sistema.

**Publicación de comentarios.** Una capa determinista decide si el hallazgo tiene los campos necesarios, si la línea sigue existiendo y si ya fue publicado. La publicación externa es una acción con efectos; separarla de la generación facilita inspección, límites y deduplicación.

**Resultado incierto.** Si el revisor se corta o falla una lectura obligatoria, no conviertas la ausencia de hallazgos en aprobación. Un resultado puede ser «sin hallazgos», «con hallazgos» o «revisión incompleta». Son estados distintos.

| Estado de revisión | Significado | Posible política de pipeline |
|---|---|---|
| Completa sin hallazgos bloqueantes | Se ejecutaron las comprobaciones previstas | Continuar con los demás controles |
| Completa con hallazgos bloqueantes | Hay evidencia que requiere intervención | Detener según política y mostrar evidencia |
| Incompleta | No pudo terminar la evaluación | Reintentar de forma controlada o pedir revisión |

La política concreta depende del sistema. El punto examinable es no confundir «no detectó» con «no pudo revisar».

### 3.15 Revisión independiente y segunda pasada tras nuevos commits

Una revisión independiente recibe el código y los requisitos, pero no necesita recibir toda la defensa del autor sobre por qué su diseño es correcto. Eso reduce anclaje. No significa privarla de contexto técnico necesario: las decisiones aprobadas y restricciones sí son relevantes.

Después de un nuevo commit, el revisor debe distinguir tres situaciones. Un hallazgo anterior desapareció porque se corrigió; sigue presente; o cambió de ubicación pero sigue siendo el mismo problema. Además puede haber hallazgos nuevos. Una comparación literal del texto no modela esas relaciones.

Entrega el diff nuevo, hallazgos previos con identidad estable y evidencia actual. Pide verificar la resolución antes de cerrar. La capa de publicación puede actualizar comentarios existentes en lugar de crear uno nuevo por cada redacción ligeramente diferente.

**Caso comparado:** aumentar el contexto al máximo puede ayudar a incluir más código, pero no resuelve por sí solo el sesgo del autor ni la deduplicación. Cambiar a una sesión nueva ayuda a independencia, pero sin hallazgos previos no ayuda a evitar comentarios repetidos. Debes identificar cuál de los dos problemas plantea el escenario.


## 4. D4 — Prompts y salida estructurada

**Idea central:** pedir bien mejora la respuesta; estructurar y validar permite integrarla con otros sistemas.

Fuentes fusionadas: dnacenta D4 y saqif-i volumen 5.

### 4.1 Un prompt como encargo profesional

«Revisa esta API» deja demasiadas decisiones abiertas. ¿Seguridad, claridad, compatibilidad o estilo? ¿Debes corregirla o solo informar? ¿Qué evidencia exige un hallazgo?

Un encargo más claro sería:

```text
Revisa el contrato adjunto para detectar incompatibilidades con consumidores.
Marca cambios de campos obligatorios, tipos, operaciones y códigos de respuesta.
Para cada hallazgo entrega ubicación, cambio observado e impacto probable.
Si falta la versión anterior, indícalo: no puedes demostrar compatibilidad.
No modifiques el contrato.
```

Define tarea, criterios, entradas, límites y salida. Las etiquetas como `<documento>` y `<criterios>` ayudan a separar material de instrucciones, pero no son una protección completa frente a contenido malicioso. Los controles de autorización deben existir fuera del texto.

Cuando hay documentos largos, organiza las fuentes y destaca la pregunta y los hechos relevantes. No confíes en que una instrucción enterrada entre miles de líneas reciba la atención adecuada.

### 4.2 Criterios claros y ejemplos

Un **falso positivo** es marcar un problema que no existe. Un **falso negativo** es omitir uno real. «Sé conservador» no define dónde está el límite.

En revisión de comentarios de código, una regla concreta puede ser: «marca contradicciones entre lo que dice el comentario y lo que hace el código; no marques un comentario solo por ser breve».

**Few-shot** significa mostrar algunos ejemplos de entrada y salida. Incluye casos representativos, un caso límite y una explicación breve de la decisión. Dos a cuatro ejemplos bien elegidos pueden ser un buen inicio; el número debe probarse, no tratarse como una ley.

| Entrada de ejemplo | Decisión | Motivo |
|---|---|---|
| Comentario: «devuelve nombre completo»; código devuelve solo nombre | Hallazgo | Existe contradicción verificable |
| Comentario: «valida entrada»; código comprueba longitud | Sin hallazgo por contradicción | El comentario es general, pero compatible |
| Falta el código relacionado | Evidencia insuficiente | No se puede confirmar la contradicción |

Si los avisos de estilo generan mucho ruido, analiza esa categoría y ajústala o suspéndela mientras mejora. Reducir indiscriminadamente todas las alertas podría ocultar problemas de seguridad bien detectados.

### 4.3 Cuatro niveles de calidad de una salida

| Nivel | Pregunta | Ejemplo de fallo |
|---|---|---|
| JSON válido | ¿Puede leerlo un parser? | Comilla sin cerrar |
| Conforme al esquema | ¿Tiene campos y tipos esperados? | Importe como texto cuando se espera número |
| Coherente según reglas | ¿Cumple las relaciones comprobables? | Total diferente de líneas más impuestos |
| Fiel a la fuente | ¿Representa lo que dice el documento? | Importe válido pero tomado de otra factura |

Pedir «solo JSON» es una instrucción. Definir un esquema y usar un mecanismo de salida restringida ofrece mayor control estructural. Un `input_schema` normal orienta la llamada, pero no debes atribuirle por sí solo la garantía del modo estricto.

La API actual ofrece salida JSON mediante `output_config.format` y argumentos estrictos de herramientas mediante `strict: true`, donde estén soportados. Aun así, debes manejar rechazos, truncamiento y errores, además de validar el contenido de negocio.

La estructura no prueba la verdad. El número 500 puede cumplir el tipo `number` y ser incorrecto para una factura de 50.

### 4.4 Campos ausentes: enseñar al sistema a decir «no consta»

Imagina una solicitud que no indica el propietario de la API. Si obligas a devolver un texto no vacío, aumentas la presión para inventar un nombre.

Este esquema permite expresar la ausencia:

```json
{
  "type": "object",
  "properties": {
    "request_id": {"type": "string"},
    "owner": {"type": ["string", "null"]},
    "status": {
      "type": "string",
      "enum": ["ready_for_review", "missing_information", "unclear"]
    }
  },
  "required": ["request_id", "owner", "status"],
  "additionalProperties": false
}
```

`owner` es obligatorio como **clave**, pero su valor puede ser `null`. Esto permite un contrato estable y una respuesta honesta. «Required» y «no nulo» son cosas distintas.

En categorías cerradas, `other` sirve cuando el documento pertenece a una clase que tu catálogo no incluye. `unclear` sirve cuando la evidencia no permite decidir. `null` representa ausencia según el contrato. Define cada significado; no los mezcles.

Normaliza unidades y formatos: cantidad más moneda, fechas con contexto y porcentajes bajo una convención explícita. Si dice «mañana» y no conoces la fecha de referencia, no conviertas a una fecha inventada.

### 4.5 Validar, corregir y saber detenerse

Después de extraer datos, aplica validaciones. Algunas comprueban tipos; otras comparan campos o consultan sistemas de referencia.

Si el total no coincide, devuelve al modelo el documento relevante, la extracción anterior y el error concreto. Un feedback útil es: «las líneas suman 120, el total extraído es 102; revisa la fuente y conserva cualquier discrepancia».

No sobreescribas automáticamente el total declarado con uno calculado. El documento podría estar mal o podría faltar un descuento. Conserva ambos y aplica una comprobación en código que considere impuestos, descuentos y redondeos.

| Situación | ¿Reintentar? | Motivo |
|---|---|---|
| El modelo omitió un dato visible | Sí, con feedback concreto | Hay evidencia recuperable |
| Interpretó mal un campo | Sí, indicando el problema | Puede corregirlo |
| El documento no contiene el dato | No por insistencia | La evidencia no aparecerá por repetir |
| Se agotaron los intentos permitidos | Detener y gestionar | Evitar costes y correcciones sin fundamento |

Pydantic puede generar esquemas y ejecutar validadores en Python. Es una ayuda de implementación: no puede demostrar por sí solo que un valor representa fielmente un documento. Se necesitan reglas, evidencia y evaluación.

### 4.6 Batch: cuando no necesitas respuesta inmediata

Batch agrupa solicitudes para procesarlas de forma asíncrona. Es apropiado para un archivo histórico de documentos o evaluaciones nocturnas. Una persona esperando respuesta o un bloqueo de merge con plazo breve suele necesitar procesamiento síncrono.

Las condiciones consultadas indican un descuento del 50 % y una ventana de procesamiento de hasta 24 horas, con posibilidad de expiración. No conviertas esa ventana en una garantía de que todos los elementos tendrán éxito dentro del plazo.

Identifica cada petición mediante `custom_id`: los resultados no tienen por qué conservar el orden. Si fallan cinco de cien, identifica los cinco, corrige la causa y reenvía solo los necesarios.

**Matiz importante:** batch puede incluir historial y herramientas. Cada elemento devuelve una respuesta; no ejecuta automáticamente el bucle de tus herramientas cliente con intervención de tu aplicación. Podrías orquestar rondas externas, pero eso no lo hace adecuado para interacción en tiempo real. «Batch no admite herramientas» es una simplificación incorrecta.

Ejemplo de planificación: un plazo de 30 horas deja seis horas antes de entrar en una ventana potencial de 24 horas. Si necesitas reintentos o revisión, el margen útil es menor. Valida esa planificación con datos reales del servicio.

### 4.7 Revisar en varias pasadas

Hay dos problemas distintos:

- **Anclaje del autor:** quien generó una solución puede mantener sus supuestos al revisarla. Una revisión independiente ayuda.
- **Demasiados elementos a la vez:** los primeros archivos reciben más atención que los últimos. Divide la revisión y después comprueba relaciones.

Una etapa de evaluación también puede comprobar si un informe cubre todas las preguntas. Si faltan aspectos diferentes en cada caso, revisar contra criterios de cobertura es más flexible que intentar escribir un ejemplo para cada omisión posible.

No exijas que todos los revisores detecten el mismo problema para considerarlo válido: podrías suprimir un fallo real encontrado por uno solo. Investiga con evidencia.

### 4.8 Ejercicio resuelto — JSON perfecto, dato inventado

El sistema devuelve un propietario inexistente y el JSON pasa todas las pruebas de tipos. La solicitud original no identifica al propietario.

**Solución:** permitir ausencia, instruir cómo representarla y tratarla en el flujo de negocio. Si el propietario es obligatorio para avanzar, el resultado es «falta información», no un nombre fabricado. El esquema asegura la forma; la aceptación de negocio decide si esa ausencia bloquea.

**Comprueba que lo entendiste:** distingue los cuatro niveles de calidad, diseña un campo nullable y explica por qué no reintentarías indefinidamente una extracción incompleta.

### 4.9 Traducir un criterio subjetivo a una decisión comprobable

D4.1 se centra en mejorar precisión. Para hacerlo no basta con pedir «sé preciso». Debes definir qué evidencia justifica una conclusión.

Imagina una revisión que marca comentarios de código desactualizados. El prompt inicial dice: «señala comentarios que podrían mejorarse». Eso incluye errores, imprecisiones, falta de detalle y preferencias de estilo. Si los desarrolladores esperaban solo errores de comportamiento, interpretarán gran parte del informe como falsos positivos.

Podemos reformular el criterio: «marca un comentario cuando afirme un comportamiento que el código contradice; incluye la afirmación y el fragmento que demuestra la contradicción». Esta formulación crea una prueba para cada hallazgo. Si el comentario es vago pero verdadero, no satisface el criterio.

La diferencia no está en ser «más conservador», sino en delimitar la clase de error. Tampoco has resuelto todo: si el comportamiento depende de una función externa, debes permitir revisar esa dependencia o marcar evidencia insuficiente. Una regla clara aplicada a contexto incompleto todavía puede fallar.

| Dimensión | Pregunta que debe resolver el prompt |
|---|---|
| Inclusión | ¿Qué condición convierte algo en un hallazgo? |
| Exclusión | ¿Qué casos similares no cuentan? |
| Evidencia | ¿Qué fragmento demuestra el problema? |
| Severidad | ¿Qué consecuencia distingue alta, media y baja? |
| Incertidumbre | ¿Qué hacer si no puede verificarse? |
| Salida | ¿Qué necesita el destinatario para actuar? |

No inventes severidad por el tono del comentario. Un nombre mal escrito puede ser cosmético; una condición que autoriza pedidos de otro cliente tiene consecuencias distintas. Define categorías por impacto observable y posibilidad de explotación o fallo, dentro del alcance del ejercicio.

**Cómo evaluar si mejoró.** Prepara casos etiquetados con errores reales y casos parecidos que no son errores. Compara los resultados antes y después. Si solo pruebas ejemplos positivos, puedes creer que detecta todo mientras marca también todo lo que no debe.

### 4.10 Few-shot explicado: enseñar una frontera de decisión

D4.2 utiliza ejemplos para comunicar patrones difíciles de expresar solo con prosa. Un ejemplo no es únicamente una plantilla de formato: también enseña qué diferencias importan.

Supón que quieres clasificar solicitudes en `ready`, `missing_information` y `unclear`. Si todos tus ejemplos muestran solicitudes completas, el modelo aprende muy poco sobre ausencias. Si todos los incompletos omiten propietario, puede asociar la incompletitud solo con ese campo. La selección de ejemplos debe cubrir variaciones de la regla, no repetir la misma superficie.

| Ejemplo | Situación | Salida | Qué enseña |
|---|---|---|---|
| A | Contrato y propietario identificados, criterios completos | `ready` | Caso positivo |
| B | Contrato presente, propietario ausente | `missing_information` | Ausencia comprobable |
| C | Dos propietarios contradictorios sin fuente prevalente | `unclear` | Conflicto, distinto de ausencia |
| D | Nombre de propietario presente pero ilegible | `unclear` | Existencia de texto no equivale a dato utilizable |

Incluye una justificación breve: «no consta un propietario en la fuente» o «hay dos asignaciones incompatibles». No necesitas pedir que el modelo revele su razonamiento interno detallado. Lo útil para estudiar y auditar es una explicación sustentada por evidencia.

**Generalización.** Después prueba un caso nuevo: falta el consumidor, no el propietario. Si la regla dice que ambos son obligatorios, debería producir `missing_information`. Si solo acierta los mismos ejemplos que le mostraste, no has demostrado que entiende el criterio.

**Evitar evaluación contaminada.** No uses exclusivamente los ejemplos del prompt como prueba final. Conserva casos distintos para comprobar transferencia. Si ajustas el prompt cada vez que falla un caso del conjunto de evaluación, ese conjunto deja progresivamente de ser una evaluación independiente.

**Cuándo elegir ejemplos y cuándo otra técnica.** Formato inconsistente y categorías ambiguas suelen mejorar con ejemplos. Una operación que debe estar autorizada siempre necesita código, aunque añadas ejemplos. Un dato que no existe no aparecerá por mostrarle cómo se ve un documento completo. El mecanismo debe actuar sobre la causa.

### 4.11 Esquema de extracción: diseñarlo para representar la realidad

D4.3 exige comprender qué significa cada restricción. Vamos a extraer una factura ficticia: «Factura F-81. Importe 120 EUR. No se indica fecha de vencimiento». El sistema downstream necesita una estructura estable, pero no puede aceptar fechas inventadas.

```json
{
  "type": "object",
  "properties": {
    "invoice_id": {"type": "string"},
    "amount": {"type": "number"},
    "currency": {"type": "string"},
    "due_date": {"type": ["string", "null"]},
    "due_date_status": {
      "type": "string",
      "enum": ["present", "missing", "unreadable", "conflicting"]
    }
  },
  "required": [
    "invoice_id", "amount", "currency", "due_date", "due_date_status"
  ],
  "additionalProperties": false
}
```

`type: object` exige un objeto. `properties` describe sus campos. `required` exige que las claves aparezcan. La unión `string` o `null` permite que `due_date` esté presente con valor nulo. `additionalProperties: false` impide campos no definidos dentro del mecanismo de validación que aplica el esquema. `enum` fija valores posibles; todavía necesitas validar que se eligió el correcto.

La salida honesta sería:

```json
{
  "invoice_id": "F-81",
  "amount": 120,
  "currency": "EUR",
  "due_date": null,
  "due_date_status": "missing"
}
```

Ahora imagina `due_date: null` junto con `due_date_status: "present"`. Ambos campos pueden respetar sus tipos y aun así contradecirse. Esa relación necesita una validación adicional. No todas las restricciones de JSON Schema están soportadas por todos los mecanismos de generación estricta; comprueba el subconjunto de tu API y utiliza validación en código para las reglas restantes.

El campo de estado distingue falta, ilegibilidad y conflicto. Esa diferencia importa para recuperación. Si falta, pregunta al emisor. Si es ilegible, intenta una mejor imagen. Si hay conflicto, conserva las dos evidencias. Usar `null` para todo sin explicar su causa reduce las posibilidades del siguiente paso.

### 4.12 Tool use, modo estricto y salida JSON directa

Las fuentes presentan varios mecanismos y es importante no convertirlos en sinónimos.

**Tool use normal.** Defines una herramienta cuyo input representa la estructura deseada. El modelo emite un bloque de llamada y puedes inspeccionar `input`. Esto evita depender exclusivamente de una respuesta narrativa, pero un esquema normal no debe tratarse como garantía de todos los valores o restricciones.

**Strict tool use.** Activa restricciones de estructura en nombres y argumentos de las herramientas bajo las condiciones soportadas. No obliga por sí solo a llamar a una herramienta concreta ni verifica autorización de negocio. Si nunca se produjo una llamada, no existe un input que validar.

**Salida JSON directa.** Utilizas el formato estructurado de respuesta, como `output_config.format` en la API actual. Es natural cuando quieres un objeto extraído o un informe estructurado y no necesitas presentar la extracción como una operación externa.

**Tool choice forzado.** Donde esté soportado, `any` exige alguna herramienta y `tool` una concreta. Su compatibilidad depende del modelo y configuración; no debes copiar un ejemplo antiguo sin comprobarla. Cuando necesitas razonamiento previo, tampoco asumas que todos los modos forzados mantienen el mismo comportamiento de thinking.

| Necesidad | Mecanismo que debes considerar | Comprobación que sigue siendo necesaria |
|---|---|---|
| El modelo decide si consultar | Tool use con selección automática | Disponibilidad, permisos y errores |
| Los argumentos deben ajustarse al esquema | Strict tool use cuando esté soportado | Reglas semánticas y autorización |
| La respuesta final debe tener estructura fija | Salida JSON estructurada | Fidelidad a la fuente y estados de fallo |
| Es obligatorio utilizar una herramienta disponible | Selección forzada si es compatible | Que sea la operación permitida y adecuada |

Un resultado estructurado no elimina respuestas truncadas, errores de API o rechazos. Tu aplicación debe verificar que recibió una respuesta completa utilizable antes de parsearla como resultado de negocio. Una excepción no es un registro vacío y un registro vacío no es necesariamente éxito.

### 4.13 Validación y corrección: un ejemplo con números

Para D4.4, utiliza esta factura ficticia: dos líneas de 40 y 60, impuesto 21 y total declarado 121. La extracción devuelve líneas correctas y `total: 112`. Un validador puede detectar que 40 + 60 + 21 no es 112.

El feedback debería conservar la fuente y el error: «la suma calculada es 121; la extracción anterior indica 112; revisa el total declarado en la fuente». Esto orienta la corrección hacia evidencia, en lugar de pedir al modelo que ajuste números hasta que cuadren.

Ahora cambia el documento: el total impreso realmente es 112, aunque las líneas e impuesto suman 121. La extracción 112 podría ser fiel, y la discrepancia pertenece al documento. Corregir automáticamente a 121 destruiría esa evidencia. Por eso conviene conservar valor declarado, cálculo independiente y estado de conflicto.

Código Python ejecutable como ejemplo de validación determinista de importes ya extraídos:

```python
from decimal import Decimal

def reconcile(line_totals, tax, discount, stated_total):
    # Convertir desde texto decimal evita depender del redondeo binario.
    lines = sum((Decimal(x) for x in line_totals), Decimal("0"))
    calculated = lines + Decimal(tax) - Decimal(discount)
    stated = Decimal(stated_total)
    return {
        "stated_total": str(stated),
        "calculated_total": str(calculated),
        "conflict_detected": calculated != stated
    }

result = reconcile(["40.00", "60.00"], "21.00", "0.00", "112.00")
assert result["calculated_total"] == "121.00"
assert result["stated_total"] == "112.00"
assert result["conflict_detected"] is True
```

El código no decide cuál valor debe registrarse contablemente. Señala una discrepancia usando una convención de cálculo sencilla. Un caso real puede necesitar reglas de redondeo, impuestos por línea y monedas específicas. Esa separación es intencionada: extraer, comprobar y decidir la política no son la misma tarea.

**Reintentos con información.** Si la fuente permite corregir una lectura, reintentar puede aportar valor. Si el modelo ya copió fielmente una inconsistencia del documento, otra generación no soluciona la fuente. Debes gestionar el conflicto. Un límite de intentos impide bucles, pero no sustituye este diagnóstico.

### 4.14 Validadores, señales de confianza y aceptación

Una librería como Pydantic puede comprobar tipos, campos y reglas que programes. También puede servir como fuente de esquemas para reducir divergencia entre definición y validación. Pero aceptar un objeto en Pydantic no demuestra que la factura F-81 pertenece al proveedor correcto: necesitas evidencia o una consulta autorizada.

Piensa en una cadena de aceptación. Primero, la API produjo salida completa. Segundo, el parser la pudo leer. Tercero, cumple el contrato. Cuarto, cumple reglas de coherencia. Quinto, existe evidencia adecuada para los campos relevantes. Sexto, las condiciones de negocio permiten avanzar. Saltarte el quinto paso porque «el JSON pasó» es un error de arquitectura.

Puedes pedir una explicación breve o una referencia por campo para facilitar comprobación. Una confianza declarada por el modelo es, como máximo, una señal que necesitas calibrar. No debe convertirse automáticamente en permiso para omitir validaciones materiales.

### 4.15 Batch: correlación, fallos parciales y plazos reales

En D4.5, el objetivo es diseñar trabajo independiente que tolere espera. El ahorro no elimina el requisito de controlar qué ocurrió con cada elemento.

Supón que envías 1.000 facturas. Los resultados llegan en otro orden. Si emparejas la primera respuesta con la primera factura por posición, puedes registrar un importe correcto en el documento equivocado. El error no está en la extracción: está en tu correlación. Utiliza `custom_id` único y conserva la asociación con la entrada y su versión.

Al terminar, clasifica cada elemento: éxito, error, cancelación o expiración según el servicio. Los éxitos pasan a validación; los fallos se analizan por causa. Si cinco exceden contexto, segmenta esos cinco conservando identidad y relaciones. Reenviar los 1.000 añade coste y dificulta distinguir intentos.

**Idempotencia de aplicación.** Aunque extraer no escriba en un sistema financiero, el paso posterior puede registrar resultados. Un batch repetido puede generar respuestas nuevas para entradas ya procesadas. Mantén identificadores de documento, versión de extracción e intento para que el consumidor no duplique registros.

**Planificación.** Una ventana de hasta 24 horas no es un SLA de éxito para cada elemento. Si el informe debe estar a las 08:00, enviarlo a las 07:00 confiando en que «normalmente tarda poco» no cumple una planificación robusta. Añade margen para expiraciones, validación y revisión según criticidad.

**Herramientas cliente.** Si una respuesta pide una herramienta que tu aplicación debe ejecutar, el batch no se convierte automáticamente en una conversación interactiva. Podrías recoger las llamadas, ejecutarlas y enviar otra ronda, pero introduces coordinación y espera. Para soporte en tiempo real no suele ser la elección apropiada.

Antes de enviar miles de documentos, prueba un conjunto pequeño y variado. Un prompt mal calibrado multiplicado por 10.000 no mejora por volumen. El batch optimiza la ejecución de una tarea, no la calidad de su diseño.

### 4.16 Tres arquitecturas de revisión y sus diferencias

D4.6 agrupa mecanismos que a menudo se confunden.

**Autorrevisión.** El mismo agente compara su borrador con criterios y lo mejora. Puede detectar omisiones y errores sencillos. Es barata en coordinación, pero puede conservar los supuestos que originaron el fallo.

**Revisión independiente.** Otra instancia recibe el artefacto y requisitos, sin depender de la justificación del autor. Reduce anclaje y aporta una mirada distinta, pero no garantiza independencia estadística ni ausencia de errores compartidos. Dos instancias del mismo modelo pueden equivocarse igual.

**Revisión en varias pasadas.** Divide el problema: primero cada archivo, después relaciones entre archivos. Esto resuelve distribución de atención. Puede combinarse con revisión independiente, pero no es lo mismo.

| Síntoma | Intervención principal |
|---|---|
| El autor justifica siempre su decisión original | Revisor independiente con criterios claros |
| Los últimos archivos reciben análisis superficial | Particionar revisión y reservar atención por unidad |
| Cada archivo parece correcto, pero las interfaces no encajan | Pasada de integración entre archivos |
| Faltan preguntas diferentes en cada informe | Evaluación explícita de cobertura y revisión dirigida |
| Hallazgos contradictorios entre revisores | Comprobar evidencia y criterios; no votar sin análisis |

Un sistema de voto puede ayudar en determinadas evaluaciones, pero exigir unanimidad puede ocultar un fallo detectado por un solo revisor. La calidad depende de la evidencia y de la cobertura del proceso, no solo del número de agentes que estén de acuerdo.


## 5. D5 — Contexto y fiabilidad

**Idea central:** el sistema debe conservar los hechos importantes, reconocer lo que no pudo comprobar y saber cuándo necesita ayuda.

Fuentes fusionadas: dnacenta D5 y saqif-i volumen 7.

### 5.1 El contexto es la mesa de trabajo

Todo lo que el modelo recibe en una llamada ocupa contexto: instrucciones, mensajes, documentos, definiciones de herramientas y resultados. Más contenido no siempre significa mejor decisión.

Imagina revisar una integración con el contrato relevante, diez logs útiles y la solicitud vigente. Ahora añade todo el histórico del equipo y miles de logs repetidos. Has aumentado el material, pero también el esfuerzo para localizar la evidencia.

El efecto **lost in the middle** describe la dificultad que pueden tener los modelos para utilizar información relevante enterrada en entradas largas. No es una regla idéntica para todas las posiciones y modelos; es un riesgo que debes medir y mitigar.

Organiza el contexto por utilidad: objetivo, hechos clave, evidencia necesaria y detalles que se puedan recuperar después. Recorta resultados verbosos sin borrar el dato que permite comprobar la conclusión.

### 5.2 Resumir no es guardar exactamente

«Solicitud de publicación reciente» pierde el ID, la versión y el entorno. Es un resumen legible, pero insuficiente para ejecutar la acción correcta.

Conserva el estado crítico de forma estructurada fuera del historial que se resume:

```json
{
  "request_id": "INT-042",
  "contract_version": "3",
  "target_environment": "UAT",
  "approval_status": "pending",
  "missing_fields": ["owner"],
  "last_verified_at": "2026-12-06T10:00:00Z"
}
```

Ese registro debe ser almacenado y recuperado por la aplicación cuando corresponda. Escribir «no resumir» en un mensaje ayuda como instrucción, pero no crea almacenamiento duradero.

El estado también puede quedar obsoleto. Antes de una acción importante, vuelve a consultar la aprobación o condición vigente; una copia histórica no sustituye la fuente autorizada.

### 5.3 Cuatro mecanismos que no debes confundir

| Mecanismo | Qué hace | Qué no hace |
|---|---|---|
| Recorte o edición de contexto | Retira contenido seleccionado | No conserva necesariamente lo retirado |
| Compaction | Resume historial para liberar espacio | No garantiza preservar cada detalle exacto |
| Memoria externa | Guarda estado recuperable | No se incorpora sola si nadie la lee |
| Prompt caching | Reutiliza procesamiento de prefijos coincidentes | No equivale a recordar datos ni a reducir el contexto lógico |

Para una tarea nueva y no relacionada, una sesión limpia evita arrastrar supuestos. Para continuar la misma tarea, compactar puede ser útil si preservas los datos críticos. Reanudar una sesión también exige comprobar si las lecturas anteriores siguen siendo válidas.

Si los subagentes envían documentos enteros, cambia su contrato de salida: hallazgo, evidencia, referencia, incertidumbre y cobertura. Es preferible controlar el volumen en origen que añadir otra etapa que resuma indiscriminadamente todo.

### 5.4 Recuperación tras una interrupción

Un proceso largo necesita un registro de progreso: qué tareas terminaron, dónde están sus resultados y qué queda pendiente. Ese registro se suele llamar **checkpoint** o manifiesto de ejecución.

Al reiniciar, carga el progreso y comprueba el estado real de acciones con efectos externos. Un registro que dice «publicando» no demuestra ni éxito ni fracaso. Quizá el sistema publicó antes de caer y no actualizó el manifiesto.

Combina recuperación con operaciones idempotentes o consultas de estado. Así evitas que «continuar desde el último paso» se convierta en «repetir el envío».

### 5.5 Escalar con señales objetivas

Escalar significa pasar el caso a una persona o proceso con la autoridad o capacidad que falta.

| Señal | Respuesta |
|---|---|
| El usuario pide explícitamente hablar con una persona | Facilitar la derivación |
| La solicitud exige una excepción de política | Derivar a quien puede aprobarla |
| No hay progreso tras los intentos definidos | Comunicar el bloqueo y escalar |
| Hay varios clientes con el mismo nombre | Pedir un identificador adicional antes de actuar |
| Usuario molesto con una incidencia resoluble | Reconocer la frustración y ofrecer solución |
| Modelo declara «95 % de confianza» | Buscar evidencia; esa frase no valida el resultado |

El sentimiento del usuario y la complejidad técnica son variables diferentes. Una persona tranquila puede pedir algo fuera de la autoridad del agente. Una persona enfadada puede tener un problema sencillo.

El handoff debe incluir hechos verificados, hipótesis separadas, acciones e intentos, evidencia, bloqueo y recomendación. La persona receptora debería entender qué tiene que decidir sin reconstruir todo el chat.

### 5.6 Procedencia: cada afirmación debe poder comprobarse

**Provenance** significa procedencia. No basta con devolver «la API admite 1.000 solicitudes por minuto». Incluye documento, ubicación, versión y fecha a la que aplica.

Si una fuente dice 500 y otra 1.000, comprueba si corresponden a distintos planes, entornos, fechas o versiones. No promedies límites de servicio. Si no puedes resolverlo, conserva ambos valores y explica la discrepancia.

Los subagentes deben capturar referencias desde el hallazgo inicial. Un sintetizador no puede reconstruir de forma fiable una fuente que nunca recibió.

Un informe parcial debe indicar qué se revisó y qué no. «No pude validar observabilidad porque no tuve acceso a los diagnósticos» aporta información útil. Omitir esa limitación hace parecer completa una evaluación incompleta.

### 5.7 Evaluar calidad sin engañarse con promedios

Supón que una extracción acierta el 97 % global. Ese promedio podría combinar miles de facturas digitales muy fáciles con unos pocos documentos manuscritos donde falla mucho.

Mide por tipo de documento y por campo. Una descripción ligeramente incompleta y un importe incorrecto no tienen el mismo impacto. Selecciona revisión humana según riesgo y analiza categorías poco frecuentes.

**Muestreo estratificado** significa dividir la población en grupos relevantes y seleccionar muestras de cada uno. Por ejemplo: idioma, plantilla, calidad del escaneo y criticidad. Además de casos dudosos, revisa una muestra de resultados aparentemente seguros para detectar errores ocultos.

Una confianza calibrada de 0,9 debería corresponder aproximadamente al 90 % de aciertos entre casos comparables con ese nivel. Solo puedes comprobarlo con datos etiquetados. Un número producido por el modelo sin evaluación no tiene esa interpretación automáticamente.

### 5.8 Ejercicio resuelto — una evaluación incompleta

El especialista de seguridad devuelve hallazgos, el de contrato termina y el de observabilidad falla por permisos. El coordinador dice «la integración está lista».

**Solución:** conservar los resultados válidos y marcar observabilidad como no comprobada. Si esa revisión es obligatoria, no declarar la solicitud lista. Gestionar el acceso o escalar. No necesitas descartar todo el trabajo ni convertir un fallo de acceso en un resultado favorable.

**Comprueba que lo entendiste:** explica qué debe sobrevivir a compaction, cómo retomar una acción cuyo resultado es incierto y por qué el 97 % global puede esconder un problema grave.

### 5.9 Diseñar el contexto como un conjunto de evidencias

D5.1 no pregunta solamente cómo reducir tokens. Pregunta cómo conservar lo que permite tomar la siguiente decisión. Reducir contenido sin atender a su función puede empeorar el sistema.

Imagina una conversación de soporte de 90 mensajes. Hay saludos, repeticiones, intentos fallidos y cuatro datos críticos: cliente C-8, pedido O-73, importe 149,99 y una aprobación restringida a una devolución parcial de 50. Un resumen «cliente solicita devolución por un pedido defectuoso» conserva la historia, pero pierde la condición operativa más importante.

Una arquitectura de contexto puede distinguir cuatro capas. **Instrucciones estables:** rol, límites y criterios. **Estado actual del caso:** identidades, importes, versión, decisión pendiente. **Evidencia necesaria ahora:** resultados concretos que sustentan el siguiente paso. **Histórico recuperable:** logs completos, documentos leídos y alternativas descartadas. Las tres primeras deben seleccionarse para la llamada actual; la cuarta puede vivir fuera y recuperarse por referencia.

No significa que todo documento largo deba resumirse. Si la tarea es encontrar una cláusula exacta, necesitas el texto original relevante. Si la tarea es continuar después de una revisión, puede bastar el hallazgo y una referencia que permita verificarlo. La unidad adecuada depende de lo que vas a hacer.

**Recortar salidas.** Una herramienta devuelve 300 registros y 40 campos por registro, pero el siguiente paso necesita ID, estado y fecha de cinco candidatos. Aplicar filtros y paginación en la herramienta reduce volumen antes de entrar al contexto. Pedir al modelo que ignore 11.985 valores innecesarios no los retira de su entrada.

**Preservar precisión.** Al normalizar o resumir, conserva moneda, unidad y zona horaria. «150» no equivale a «149,99 EUR». «Ayer» necesita una fecha de referencia. Los identificadores deben permanecer exactos: un ID parecido no es intercambiable.

### 5.10 Un checkpoint que sirva para continuar

Un archivo llamado `memory.md` no garantiza que contenga memoria útil. Para recuperar un proceso, el registro debe diferenciar hechos, hipótesis, tareas y efectos externos.

```json
{
  "case_id": "INT-042",
  "input_revision": "contract-v3",
  "verified_facts": {
    "target_environment": "UAT",
    "owner": null
  },
  "completed_steps": ["schema_validation", "contract_diff"],
  "pending_steps": ["owner_confirmation", "observability_review"],
  "external_operations": [
    {
      "operation_id": "INT-042-draft-v3",
      "action": "create_draft",
      "status": "outcome_unknown"
    }
  ],
  "evidence": ["reports/contract-review-v3.json"]
}
```

`input_revision` evita aplicar conclusiones a otra versión. Los hechos verificados están separados de pendientes. La operación externa indica resultado incierto: la conexión se perdió y no sabes si se creó el borrador. `evidence` permite releer el informe en vez de confiar solo en una frase del checkpoint.

Al recuperar, consulta el sistema destino con `operation_id` o una clave estable. Si ya existe el borrador, registra el resultado sin repetir. Si no existe y puedes demostrar que no se ejecutó, reintenta según la política. Si el destino no permite verificar ni deduplicar, quizá necesites intervención. Repetir automáticamente porque el manifiesto no dice «completado» es un error.

**Fuente de verdad.** El checkpoint registra conocimiento del proceso; no reemplaza el sistema de aprobación ni el estado actual del proveedor. Debes volver a verificar condiciones que pueden cambiar. Una aprobación revocada no se vuelve válida porque el archivo la recordaba como aprobada.

### 5.11 Compaction, memoria y caching con un mismo caso

Supón que el contexto contiene 20 páginas de búsqueda y necesitas continuar revisando un contrato.

**Compaction** puede sustituir parte del historial por una síntesis: qué se buscó, qué se encontró, qué falta. Ganas espacio, pero el resumen puede omitir detalles. Conserva los hechos críticos de forma separada y las referencias al original.

**Edición de contexto** puede retirar resultados antiguos que ya no necesitas. Es eliminación selectiva, no necesariamente resumen. Si retiras el único resultado que contenía el identificador de un recurso, necesitas tenerlo en el estado vigente o poder recuperarlo.

**Memoria externa** permite guardar el informe y volver a leerlo. No se convierte en contexto por existir en disco. Debes decirle al agente dónde está o programar su recuperación. Tampoco todos los entornos de archivos son duraderos ante reinicios: esa propiedad depende de dónde almacenes.

**Prompt caching** reutiliza procesamiento de partes coincidentes del prompt bajo las reglas del servicio. Puede mejorar coste y latencia; no es una base de datos de hechos ni una promesa de recuperar lo que no enviaste. No puedes borrar una instrucción necesaria de la siguiente solicitud solo porque antes estuvo en caché, salvo que estés usando un mecanismo de sesión que explícitamente la gestione.

La elección correcta depende del problema: falta de espacio, exceso de detalle, necesidad de persistencia o repetición de prefijos. Las cuatro técnicas pueden coexistir. Una pregunta sobre pérdida de IDs al resumir se resuelve preservando estado, no activando caching.

### 5.12 Escalamiento y ambigüedad: decidir qué no puedes decidir

D5.2 combina dos habilidades: resolver ambigüedad con información adicional y derivar cuando falta autoridad o capacidad.

Si una búsqueda devuelve dos personas con el mismo nombre, no has llegado necesariamente a un caso que requiera un operador humano. Quizá basta pedir un identificador adicional mediante el procedimiento permitido. Elegir la persona «más probable» puede producir un error de privacidad o una acción sobre otra cuenta.

Si un cliente solicita una excepción que la política no contempla, obtener otro identificador no resuelve el bloqueo. Falta una decisión autorizada. Debes entregar el caso a quien pueda tomarla, conservando el contexto.

Si el usuario está enfadado pero el problema tiene una solución permitida y comprobable, reconoce la frustración y ofrece esa solución. El sentimiento ayuda a ajustar comunicación, pero no define complejidad o autoridad. Si pide explícitamente hablar con una persona, esa solicitud sí es un disparador objetivo de derivación.

| Pregunta de diagnóstico | Si la respuesta es «sí» |
|---|---|
| ¿Falta un dato que el usuario puede aportar? | Pedir el dato concreto, evitando repetir lo conocido |
| ¿Falta un permiso que el agente no tiene? | Seguir el proceso autorizado de acceso o derivación |
| ¿Se requiere una excepción de política? | Derivar a la autoridad correspondiente |
| ¿Se agotó la recuperación y no hay progreso? | Entregar un resumen de intentos y bloqueo |
| ¿El usuario pidió una persona? | Facilitar la derivación |

**Handoff útil.** Una persona debería poder responder: qué se solicita, qué está verificado, qué se intentó, qué se desconoce y qué decisión debe tomar. Evita «el cliente tiene un problema, revisar». Incluye IDs, importes y evidencia relevantes, sin entregar información innecesaria.

**Hipótesis frente a causa raíz.** Si sospechas duplicidad pero solo tienes un timeout del sistema de pagos, no declares «causa raíz: doble cobro». Etiqueta la hipótesis y explica qué comprobación falta. La derivación debe conservar incertidumbre, no transformarla en certeza.

### 5.13 Propagar errores sin perder trabajo ni ocultar huecos

Para D5.3, imagina tres especialistas que investigan regulación, costes y capacidades técnicas de una solución. El de costes encuentra dos fuentes; el de capacidades termina; el de regulación no puede acceder a la fuente requerida.

Un mal sistema hace una de dos cosas: aborta todo y pierde los resultados útiles, o presenta una recomendación completa sin mencionar regulación. El comportamiento adecuado depende del requisito. Puedes entregar los hallazgos válidos con cobertura parcial; si la recomendación exige validación regulatoria, no la declares definitiva.

El especialista que falla debe intentar la recuperación que le corresponde, no cualquier alternativa imaginable. Si hay un timeout, puede reintentar dentro de un límite. Si hay falta de permiso, no debe cambiar a fuentes no autorizadas para fingir equivalencia. Después informa al coordinador de la operación, causa, intentos, evidencia parcial y alternativas conocidas.

```json
{
  "topic": "observability",
  "status": "partial",
  "verified_findings": ["El contrato define un correlation_id."],
  "unverified_questions": ["¿Se registra en diagnósticos de UAT?"],
  "failure": {
    "category": "permission",
    "operation": "read_diagnostics_config",
    "attempts": 1,
    "retryable_without_change": false
  },
  "recommended_next_step": "Solicitar acceso de lectura o evidencia al propietario."
}
```

El coordinador puede usar el hallazgo confirmado sin afirmar que observabilidad está resuelta. La granularidad del estado importa: «agente falló» pierde todo lo útil; «agente completó» oculta lo pendiente. Un resultado parcial preserva ambos.

**Presupuesto de reintentos compartido.** Si cada especialista reintenta tres veces y el coordinador repite toda la tarea otras tres, puedes multiplicar latencia y llamadas sin darte cuenta. Registra intentos y utiliza límites coherentes entre niveles. Esta es una consecuencia de diseño del patrón, no una cifra fija que debas memorizar.

### 5.14 Explorar repositorios grandes sin sustituir evidencia por intuición

D5.4 se relaciona con las herramientas del D2, pero el foco cambia: mantener un entendimiento fiable durante una investigación larga.

Una señal de degradación es que el agente empieza hablando de funciones concretas y termina usando «normalmente esta arquitectura hace…». Ese cambio puede indicar que perdió las referencias y está completando huecos con patrones generales. Un patrón conocido puede servir como hipótesis, pero no como conclusión sobre el repositorio.

Mantén notas verificables: archivo, símbolo, comportamiento observado y revisión o momento de lectura. Separa hechos de preguntas pendientes. «El middleware valida audience en `validate_token`» es distinto de «suponemos que valida audience porque usa JWT».

Puedes delegar la búsqueda de dependencias a un especialista de lectura. Su salida debería contener un mapa de archivos y relaciones relevantes, con referencias. Si devuelve solo «todo está en auth», redujo tokens pero eliminó utilidad. Si devuelve cada línea leída, no redujo carga para el coordinador. El contrato de salida debe conservar suficiente evidencia para decidir qué leer después.

Cuando compactes, guarda primero el mapa y las decisiones que siguen vigentes. Al reanudar después de cambios, vuelve a leer los archivos afectados. La memoria conserva continuidad; no convierte una observación pasada en una propiedad permanente.

### 5.15 Métricas que revelan problemas en vez de ocultarlos

D5.5 pide diseñar revisión humana y calibración. Vamos a calcular un caso para mostrar por qué un promedio puede engañar.

El sistema procesa 900 documentos digitales y 100 escaneos difíciles. Acierta 891 digitales y 70 escaneos. El total es 961 de 1.000, es decir, 96,1 %. Ese resultado agregado parece alto, pero los escaneos tienen un 30 % de error.

| Grupo | Documentos | Correctos | Exactitud |
|---|---:|---:|---:|
| Digitales | 900 | 891 | 99 % |
| Escaneos difíciles | 100 | 70 | 70 % |
| Total | 1.000 | 961 | 96,1 % |

Si el campo incorrecto es el importe, quizá ese 30 % sea inaceptable. Si es un texto descriptivo no crítico, la política puede ser distinta. Necesitas medir por tipo y campo, no solo por documento completo.

**Precision y recall.** En detección de problemas, precisión es la proporción de avisos emitidos que son correctos. Recall es la proporción de problemas reales que detectaste. Si hay 20 errores reales, detectas 15 y emites 10 avisos falsos, tu precisión es 15/25 = 60 % y tu recall 15/20 = 75 %. La exactitud global podría parecer excelente si existen miles de elementos sin problemas. Esa es otra razón para elegir una métrica que represente la tarea.

**Confianza calibrada.** Agrupa predicciones con confianza declarada cercana a 0,9 y compara su acierto real. Si aciertan solo un 65 %, el número no está calibrado. Puedes usar señales combinadas —calidad de imagen, validaciones, concordancia entre fuentes— y evaluar umbrales sobre datos representativos. No hay un umbral 0,8 universalmente seguro.

**Muestreo estratificado.** Revisa una muestra de cada grupo relevante: idioma, plantilla, origen y riesgo. Sobremuestrear un grupo difícil ayuda a diagnosticarlo, pero luego no puedes calcular la exactitud poblacional mezclando las muestras sin considerar sus pesos. Si revisas tantos escaneos como digitales, esa muestra ya no refleja la proporción 100/900 original.

**Revisar también resultados aparentemente seguros.** Si solo envías baja confianza a humanos, puedes dejar errores de alta confianza sin detectar. Una muestra aleatoria dentro de cada estrato permite observar ese problema y actualizar la calibración.

### 5.16 Procedencia y conflictos: sintetizar sin borrar diferencias

En D5.6 el informe final debe conservar el vínculo entre afirmación y evidencia. Una lista general de URLs al final no siempre permite saber cuál respalda cada conclusión.

Supón que un documento de diseño indica 500 solicitudes por minuto y una configuración exportada indica 1.000. Antes de elegir, revisa entorno, fecha, producto y versión. El diseño puede ser una intención anterior; la configuración puede ser de DEV, mientras el usuario pregunta por PROD. «Más reciente» no implica automáticamente «aplicable».

Un hallazgo sólido separa valor, alcance, fecha de observación y fuente. Si después concluyes que 1.000 es el valor vigente en UAT, puedes explicar por qué esa fuente prevalece para esa pregunta. No necesitas mantener incertidumbre artificial cuando existe evidencia suficiente, pero sí registrar el criterio de resolución.

| Situación | Tratamiento |
|---|---|
| Mismo indicador, distinto mes | Presentar evolución temporal, no conflicto automático |
| Mismo nombre, distinto entorno | Separar resultados por entorno |
| Estimación preliminar frente a dato auditado aplicable | Explicar la diferencia de estatus y elegir según propósito |
| Fuentes comparables con discrepancia no resuelta | Mostrar ambas y marcar la incertidumbre |
| Afirmación sin fuente recuperable | No presentarla como verificada |

La procedencia debe nacer con el hallazgo. Si el agente de búsqueda descarta páginas y fechas, el agente redactor no puede restaurarlas de forma fiable añadiendo «cita tus fuentes» al final. El contrato de salida de cada etapa tiene que conservar esa información.

**Una síntesis madura distingue tres capas:** lo confirmado, lo inferido a partir de evidencia y lo que no pudo comprobarse. Esa distinción permite al lector actuar sobre resultados útiles sin atribuirles más certeza de la que tienen.


## 6. Caso integrado — revisar una solicitud de integración

Este caso reúne los cinco dominios. Los nombres, datos y condiciones son ficticios.

### 6.1 El encargo

La solicitud INT-042 propone una API para enviar notificaciones. Tiene contrato OpenAPI, pero no identifica propietario. El asistente debe preparar una revisión y crear un borrador de artefactos. Publicar requiere aprobación para la versión y entorno correspondientes.

### 6.2 Una arquitectura suficiente

| Paso | Responsable | Resultado esperado |
|---|---|---|
| Leer y extraer solicitud | Modelo dentro de un workflow | Datos estructurados, con ausencias explícitas |
| Validar requisitos mínimos | Código | Lista de faltantes y bloqueos |
| Revisar contrato | Agente o llamada especializada según complejidad | Hallazgos con ubicación y evidencia |
| Consultar estándares | Herramienta o resource incorporada por el host | Criterios aplicables con versión |
| Preparar artefactos | Generación controlada | Borrador, sin activar publicación |
| Verificar artefactos | Validadores y revisión | Evidencia de comprobación |
| Publicar, si se autoriza | Herramienta protegida por backend y controles previos | Registro de la operación |

No hacen falta siete agentes para siete pasos. Los pasos fijos pueden ser código; una llamada puede extraer datos; un agente sirve si la revisión requiere investigación adaptable.

### 6.3 Tres fallos y sus respuestas

**Falta propietario.** Devuelve `owner: null` y `missing_information`. La ausencia se conserva; el proceso solicita el dato. Reintentar para obtener cualquier nombre sería un defecto.

**El catálogo devuelve timeout.** Clasifica el fallo, aplica recuperación segura y comunica qué comprobación quedó pendiente. No informes que la API no existe.

**La herramienta de publicación recibe una llamada prematura.** El sistema consulta aprobación confiable y bloquea. La calidad del prompt no es la última barrera.

### 6.4 Qué guardar para recuperar el trabajo

Guarda identificador, versión de contrato, artefactos producidos, validaciones realizadas, referencias consultadas, bloqueos y estado de cada operación externa. Una síntesis narrativa es útil para una persona; un registro estructurado es útil para reanudar sin confundir estados.

### 6.5 Cómo demostrar que el diseño funciona

Prueba al menos: una solicitud completa; otra sin propietario; contrato incompatible; catálogo vacío; catálogo inaccesible; aprobación ausente; aprobación de otra versión; interrupción después de una escritura; y dos registros con el mismo nombre.

No midas solo si el texto final «suena bien». Comprueba si el sistema evita acciones indebidas, conserva la evidencia, informa los bloqueos y completa correctamente los casos permitidos.

## 7. Talleres cortos para aprender haciendo

Puedes resolver estos talleres en papel o en un editor. El archivo complementario `Laboratorio_Claude_Architect.py` permite ejecutar una simulación local con Python 3, sin credenciales ni llamadas externas: `python Laboratorio_Claude_Architect.py`. Muestra un bucle, bloqueos de aprobación, validación de importes y recuperación idempotente. No requieren credenciales ni llamadas pagadas. Los tiempos son orientativos.

### Taller A — seguir un bucle, 15 minutos

Escribe una conversación con tres respuestas: primero `tool_use`, después otro `tool_use`, finalmente `end_turn`. Asigna un ID a cada llamada y el mismo ID al resultado correspondiente. Introduce un timeout en la segunda herramienta.

**Resultado esperado:** puedes explicar quién ejecuta cada paso, cómo ve el error el modelo y por qué el primer texto del asistente no termina necesariamente el bucle.

### Taller B — rediseñar herramientas, 20 minutos

Parte de `search`, `lookup` y `update`. Rediseña sus nombres, entradas, salidas y límites para un catálogo de APIs. Define una respuesta de éxito vacío y otra de permiso insuficiente.

**Resultado esperado:** otra persona puede elegir la herramienta adecuada leyendo únicamente su descripción. Una consulta no puede publicar cambios por accidente.

### Taller C — organizar configuración, 20 minutos

Asigna un lugar a estos cinco requisitos: estilo general del equipo; reglas para `*.test.ts`; una revisión recurrente de OpenAPI; servidor de catálogo compartido; impedir publicación sin aprobación.

**Resultado esperado:** `CLAUDE.md`, regla con rutas, skill, configuración MCP y control programático, respectivamente. Explica por qué el último no se resuelve escribiéndolo solo en Markdown.

### Taller D — extraer sin inventar, 20 minutos

Documento ficticio: «Solicitud INT-107. Consumidor: aplicación móvil. Entorno: UAT. Contrato: versión 2». Diseña un esquema que también pida propietario y fecha de aprobación.

**Resultado esperado:** los campos ausentes pueden ser nulos; no confundes existencia de la clave con existencia del dato. La validación señala requisitos faltantes sin rellenarlos artificialmente.

### Taller E — recuperar después de caer, 20 minutos

El sistema creó el borrador, pero perdió la conexión antes de registrar éxito. Redacta el manifiesto y el procedimiento de recuperación.

**Resultado esperado:** consultas si el borrador ya existe por un identificador estable antes de repetir la creación. El manifiesto distingue completado, pendiente, fallido y resultado incierto.

## 8. Treinta preguntas de fundamentos

**30 preguntas originales.** Selecciona una opción salvo cuando se indique otra cantidad. Intenta resolverlas en unos 50–60 minutos y anota por qué descartas las alternativas. Este bloque tiene seis preguntas por dominio para diagnosticar aprendizaje; no reproduce la ponderación ni la dificultad oficial.

### D1 — Preguntas 1 a 6

**1.** Tu sistema siempre extrae tres campos, los valida y genera un resumen. No necesita investigar ni decidir rutas. ¿Qué elegirías primero?

A. Coordinador con cinco agentes. B. Workflow con pasos definidos. C. Agente sin límites. D. Un prompt que permita cualquier acción.

**2.** Una respuesta contiene texto y un bloque `tool_use`. ¿Qué determina el próximo paso del bucle?

A. Que exista texto. B. Que el texto diga «terminado». C. `stop_reason` y los bloques correspondientes. D. La longitud de la respuesta.

**3.** Un subagente nuevo debe analizar la solicitud que discutiste durante veinte mensajes. ¿Qué necesita?

A. Solo «analiza lo anterior». B. Suponer que ve todo el chat. C. El nombre del usuario. D. Un encargo con datos, referencias accesibles y criterios.

**4.** La publicación exige aprobación para esa versión y entorno. ¿Qué control ofrece la protección adecuada?

A. Comprobar el registro confiable antes de ejecutar y bloquear si no se verifica. B. Pedir al modelo mucha cautela. C. Añadir diez ejemplos. D. Revisar la aprobación después.

**5. Selecciona DOS.** Un coordinador revisa seguridad, contrato y observabilidad, siendo tareas independientes. ¿Qué decisiones son adecuadas?

A. Delegar las revisiones en paralelo. B. Emitir la conclusión final antes de recibirlas. C. Exigir hallazgos con evidencia y estado de cobertura. D. Hacer que todos editen simultáneamente el mismo documento sin coordinación.

**6.** Cada especialista hizo bien su tarea, pero el informe omite todas las dependencias externas porque nadie las revisó. ¿Dónde actuar primero?

A. Aumentar longitud de respuesta. B. Cambiar el formato de citas. C. Reducir herramientas. D. Corregir la descomposición y cobertura de tareas.

### D2 — Preguntas 7 a 12

**7.** El agente confunde dos herramientas disponibles con descripciones casi idénticas. ¿Primera mejora?

A. Forzar cualquier herramienta. B. Diferenciar propósito, parámetros y condiciones de uso. C. Añadir un servidor. D. Aumentar reintentos.

**8.** Una búsqueda no pudo acceder a la base de datos. ¿Qué debe devolver?

A. Lista vacía con éxito. B. Coincidencia inventada. C. Error explícito y contexto de la operación. D. Silencio.

**9.** El host debe incorporar un documento de estándares identificado por URI como contexto. ¿Qué primitiva MCP encaja?

A. Resource. B. Prompt. C. Operación de borrado. D. Un subagente obligatorio.

**10.** Una herramienta nunca aparece en las decisiones del agente. Antes de reescribir todo el prompt, ¿qué compruebas?

A. El color del terminal. B. La cantidad de ejemplos. C. La longitud máxima de respuesta. D. Conexión, disponibilidad, carga y permisos.

**11.** Mueves 18 herramientas a tres servidores, pero el agente sigue viendo las 18. ¿Qué cambió en su cantidad de opciones?

A. Quedaron seis. B. Nada por esa separación. C. Quedaron tres. D. Se aplicó mínimo privilegio automáticamente.

**12.** Un timeout ocurre después de enviar una petición para crear un ticket. ¿Qué precaución es relevante?

A. Repetir inmediatamente con nuevo ID. B. Declarar fracaso definitivo. C. Consultar el estado o usar idempotencia antes de repetir. D. Suponer que el servidor no actuó.

### D3 — Preguntas 13 a 18

**13.** Quieres compartir convenciones generales del repositorio. ¿Dónde encajan?

A. En `CLAUDE.md` del proyecto. B. Solo en tu archivo personal. C. En un token de acceso. D. En una respuesta temporal del chat.

**14.** Una convención aplica a todos los tests repartidos por el repositorio. ¿Qué mecanismo evita duplicación?

A. Un archivo diferente por cada test. B. Añadirla a todas las descripciones MCP. C. Copiarla manualmente en cada sesión. D. Regla condicionada por `paths`.

**15.** Una skill tiene `allowed-tools: Read`. ¿Qué conclusión es correcta en la documentación actual de Claude Code?

A. Ninguna otra herramienta puede existir. B. Es una preaprobación; las restricciones efectivas requieren controles adicionales. C. El backend se convierte en solo lectura. D. Se desactiva todo MCP.

**16.** Debes ejecutar Claude Code en una pipeline sin conversación interactiva. ¿Qué flag es pertinente?

A. `--resume` por sí solo. B. `--add-dir`. C. `-p`. D. Un nombre de sesión.

**17.** Se va a refactorizar autenticación en 30 archivos desconocidos, con varias alternativas. ¿Qué inicio es razonable?

A. Investigar y preparar un plan antes de modificar. B. Editar los 30 de inmediato. C. Eliminar los tests. D. Activar permisos generales.

**18.** Una skill espera un identificador. Se añade `argument-hint`. ¿Qué queda pendiente si necesitas garantizar entrada válida?

A. Nada; el hint es un validador. B. Renombrar el proyecto. C. Desactivar las preguntas. D. Validar presencia y formato del argumento.

### D4 — Preguntas 19 a 24

**19.** Un JSON válido y conforme al esquema contiene un total equivocado. ¿Qué demuestra?

A. Que JSON no sirve. B. Que estructura y corrección de valores son comprobaciones distintas. C. Que todos los campos deben ser texto. D. Que basta quitar el esquema.

**20.** La fuente no contiene fecha de vencimiento. ¿Qué contrato es más honesto?

A. Fecha obligatoriamente no nula. B. Inventar la fecha más probable. C. Permitir ausencia o `null` y gestionar el faltante. D. Repetir hasta obtener una fecha.

**21.** El revisor marca como errores muchos comentarios breves pero correctos. ¿Qué mejora enfoca el problema?

A. Definir contradicción como criterio y mostrar casos positivos y negativos. B. Pedir «mayor confianza». C. Multiplicar agentes sin criterios. D. Quitar las evidencias.

**22.** Cinco solicitudes de un batch fallan y 95 terminan. ¿Qué haces?

A. Reenvías las cien. B. Emparejas resultados por posición. C. Ignoras los cinco. D. Identificas por `custom_id`, corriges la causa y reenvías los necesarios.

**23.** ¿Qué caso encaja mejor con procesamiento batch?

A. Respuesta a un usuario esperando en chat. B. Clasificación nocturna de documentos independientes. C. Confirmación interactiva de una acción. D. Comprobación que debe terminar en diez segundos.

**24.** Una revisión extensa analiza bien los primeros archivos y superficialmente el resto. ¿Qué cambio ataca la causa?

A. Pedir un texto final más largo. B. Aprobar por mayoría sin evidencia. C. Revisiones locales y una pasada de integración posterior. D. Revisar menos criterios sin medir impacto.

### D5 — Preguntas 25 a 30

**25.** Un resumen perdió el ID y la versión exacta de una solicitud. ¿Qué diseño habría ayudado?

A. Estado estructurado persistente que se recupere cuando haga falta. B. Más adjetivos en el resumen. C. Confiar en que el modelo lo recuerde. D. Sustituir IDs por descripciones.

**26.** Un cliente dice expresamente «quiero hablar con una persona». ¿Qué corresponde?

A. Seguir investigando hasta agotar herramientas. B. Estimar su sentimiento primero. C. Pedir al modelo su confianza. D. Facilitar la derivación con contexto útil.

**27.** El sistema tiene 97 % de precisión global. ¿Qué información adicional necesitas para valorar calidad?

A. Solo más decimales. B. Resultados por tipo de documento, campo y riesgo. C. La confianza verbal del modelo. D. La longitud de cada respuesta.

**28.** Dos fuentes dan límites distintos para una API. ¿Qué haces?

A. Promediar ambos. B. Elegir el más alto. C. Comparar versión, fecha y alcance; conservar y señalar el conflicto si persiste. D. Omitir ambos sin explicación.

**29.** Un especialista falla, pero quedan resultados válidos de otros. ¿Cómo debe responder el coordinador?

A. Conservar resultados, indicar cobertura pendiente y decidir si impide concluir. B. Declarar todo completo. C. Convertir error en ausencia de hallazgos. D. Borrar todo siempre.

**30.** ¿Qué diferencia prompt caching de memoria externa?

A. Son equivalentes. B. El caching conserva hechos para siempre. C. La memoria externa no puede releerse. D. El caching reutiliza procesamiento; la memoria externa guarda estado recuperable.

## 8A. Veinte escenarios avanzados con análisis de alternativas

Estos casos añaden restricciones y alternativas plausibles. Su propósito es practicar decisión arquitectónica, no adivinar por palabras clave. Son originales y no reproducen preguntas oficiales. Resuelve cada uno antes de abrir o leer su solución. La dificultad es cualitativa; no está calibrada contra el examen real.

### Caso 31 — el agente dice que continuará, pero el sistema termina

Un asistente de soporte devuelve «voy a revisar los cargos» y, en la misma respuesta, solicita dos herramientas. El sistema muestra ese texto al cliente y marca el caso como resuelto. El equipo quiere corregir el problema sin imponer un orden fijo de herramientas.

A. Exigir que toda respuesta final empiece por una palabra reservada y terminar cuando aparezca.

B. Inspeccionar `stop_reason`, procesar las llamadas y devolver resultados asociados antes de solicitar la siguiente respuesta.

C. Ejecutar siempre cinco turnos, aunque el modelo haya finalizado antes.

D. Eliminar todo texto de las respuestas para que solo pueda emitir herramientas.

<details><summary>Ver solución razonada</summary>

**Respuesta: B.** El sistema confundió presencia de texto con finalización. El protocolo ya distingue una respuesta que solicita herramientas. Hay que atender esas llamadas, conservar IDs y devolver resultados para que el modelo continúe con evidencia. Así mantienes selección dinámica.

**Por qué A no:** una convención textual puede romperse por redacción, idioma o contenido citado. Sustituye una señal estructurada por una heurística frágil.

**Por qué C no:** un máximo de turnos sirve como protección, no como criterio de éxito. Ejecutar turnos extra no corrige la interpretación de las respuestas y puede introducir llamadas innecesarias.

**Por qué D no:** texto y herramientas pueden coexistir legítimamente. La explicación al usuario no es el problema; la interpretación de control sí.

**Qué cambiaría la decisión:** si recibieras `end_turn` con una respuesta parcial, deberías comprobar los criterios de aceptación y decidir continuación o bloqueo. No lo tratarías como una llamada de herramienta que no existe.

**Objetivos:** D1.1; continuidad de contexto en D5.1.
</details>

### Caso 32 — todos terminaron y falta una parte del informe

Un sistema investiga la adopción de IA en industrias creativas. El coordinador asigna diseño gráfico, fotografía y pintura. Los tres especialistas entregan informes correctos y citados. El cliente reclama que faltan música, literatura y cine. Se dispone de presupuesto para mejorar el flujo.

A. Añadir más fuentes a cada especialista existente sin cambiar su alcance.

B. Aumentar el máximo de salida del redactor.

C. Añadir una matriz de cobertura a la descomposición y un refinamiento dirigido cuando la síntesis detecte áreas sin evidencia.

D. Pedir al redactor que extrapole conclusiones a las industrias que no se investigaron.

<details><summary>Ver solución razonada</summary>

**Respuesta: C.** El problema nace de la partición del alcance. Cada especialista cumplió una tarea que, en conjunto, era insuficiente. La matriz hace explícitas las áreas necesarias; el refinamiento permite corregir huecos que aparezcan después.

**Por qué A no:** más profundidad en tres artes visuales no incorpora automáticamente las industrias omitidas. Puede aumentar calidad local y dejar intacto el defecto global.

**Por qué B no:** más espacio para escribir no crea evidencia ni tareas de investigación nuevas.

**Por qué D no:** extrapolar puede ser una hipótesis claramente marcada, pero no sustituye la investigación requerida. Presentarla como cobertura completa fabricaría una conclusión.

**Qué cambiaría la decisión:** si el alcance ya incluyera todas las áreas y un agente hubiera fallado por timeout, el problema sería recuperación y comunicación de cobertura parcial, no diseño inicial de la partición.

**Objetivos:** D1.2 y D1.6.
</details>

### Caso 33 — aprobación correcta para la versión incorrecta

Una fábrica de integraciones permite publicar únicamente versiones aprobadas. El agente consultó una aprobación de la versión 2 y posteriormente generó la versión 3. El hook solo comprueba que existe `approval=true` para la solicitud. Una prueba revela que puede publicar la versión 3 sin revisión.

A. Añadir al prompt que se reutilicen aprobaciones solo cuando sea seguro.

B. Bloquear todas las publicaciones del agente, incluidas las autorizadas.

C. Registrar la versión publicada después del despliegue y avisar si no coincide.

D. Comprobar antes del efecto una aprobación confiable vinculada a solicitud, versión y entorno; bloquear también si no puede verificarse.

<details><summary>Ver solución razonada</summary>

**Respuesta: D.** Ya existía un control programático, pero verificaba una condición demasiado débil. La aprobación debe corresponder al artefacto y destino que se intenta publicar. El modelo no debería poder fabricar o ampliar esa autorización.

**Por qué A no:** mejora orientación, pero conserva un camino de ejecución incorrecto. La causa es la identidad incompleta de la aprobación.

**Por qué B no:** elimina la capacidad requerida en lugar de implementar correctamente su condición. Puede servir como contención temporal, pero no satisface el objetivo final de permitir publicaciones autorizadas.

**Por qué C no:** detecta el problema después del efecto. Es útil para auditoría, no como sustituto del control preventivo.

**Qué cambiaría la decisión:** si el escenario pidiera detener inmediatamente un sistema comprometido mientras se investiga, deshabilitar temporalmente la capacidad podría ser apropiado. Aquí se pide el diseño correcto de autorización.

**Objetivos:** D1.4 y D1.5.
</details>

### Caso 34 — comparar alternativas con un especialista nuevo

Has investigado una migración durante una hora. Quieres que un especialista con contexto nuevo evalúe una alternativa sin heredar los supuestos de la primera investigación. Debe respetar los mismos requisitos y comparar los mismos archivos.

A. Pasar requisitos, versiones, evidencia relevante y criterios de comparación en un encargo explícito, evitando incluir como conclusión obligatoria la recomendación inicial.

B. Pedir «evalúa la otra opción» porque un subagente puede recuperar cualquier mensaje del coordinador.

C. Usar un fork con todo el historial y afirmar que así se elimina cualquier anclaje.

D. Enviar solo el nombre de la librería para mantener máximo aislamiento.

<details><summary>Ver solución razonada</summary>

**Respuesta: A.** Aislamiento no significa privar de información necesaria. El especialista necesita la misma base factual y criterios, pero no una instrucción que le imponga la conclusión del autor.

**Por qué B no:** presupone un historial que no se ha entregado. La delegación no define ni la opción ni los materiales.

**Por qué C no:** un fork es útil para explorar desde una base compartida, pero hereda el historial y sus supuestos. No cumple la intención de una evaluación con contexto nuevo.

**Por qué D no:** reduce información a costa de hacer imposible una comparación pertinente al proyecto. Una recomendación genérica sobre una librería no evalúa la migración concreta.

**Qué cambiaría la decisión:** si quisieras explorar rápidamente una rama desde el análisis ya aceptado y no necesitaras independencia, el fork podría ser la opción más eficiente.

**Objetivos:** D1.3 y D1.7.
</details>

### Caso 35 — el modelo nunca usa el nuevo catálogo

Se añadió una herramienta MCP para leer contratos internos. En 50 pruebas el agente usa siempre búsqueda web. La herramienta funciona en una prueba directa del servidor, pero nadie verificó si el cliente la cargó en la sesión del agente.

A. Añadir 20 ejemplos al prompt mostrando la herramienta.

B. Comprobar conexión, descubrimiento, carga y permisos del cliente antes de tratarlo como un problema de selección.

C. Duplicar el servidor con otro nombre y mantener ambos conectados.

D. Forzar `any` para que llame alguna herramienta.

<details><summary>Ver solución razonada</summary>

**Respuesta: B.** Que el servidor funcione de forma independiente no demuestra que esa capacidad esté disponible para el modelo en la sesión. Primero comprueba la precondición de selección.

**Por qué A no:** ejemplos de una herramienta ausente no la hacen aparecer. Serían una intervención posterior si confirmaras que está visible pero se selecciona mal.

**Por qué C no:** duplicación añade configuración y posibles nombres solapados sin resolver la causa original.

**Por qué D no:** ya utiliza una herramienta, búsqueda web. Forzar alguna llamada no garantiza elegir el catálogo; además, la compatibilidad del modo debe verificarse.

**Qué cambiaría la decisión:** si el catálogo apareciera y se utilizara correctamente en algunas peticiones, comparar descripciones y reglas del prompt sería una siguiente hipótesis razonable.

**Objetivos:** D2.1 y D2.4.
</details>

### Caso 36 — dos servidores, el mismo problema de selección

Un agente realiza búsqueda, extracción y publicación. Tiene 24 herramientas. El equipo las separa entre tres servidores MCP, pero todas siguen visibles. El agente continúa utilizando capacidades de publicación mientras todavía analiza documentos. La publicación no debería formar parte de ese rol.

A. Reordenar los servidores para que publicación aparezca al final.

B. Aumentar el tamaño de contexto.

C. Reescribir únicamente el saludo del system prompt.

D. Delimitar responsabilidades y herramientas por etapa o especialista, retirando publicación del agente de análisis y manteniendo controles en la operación de escritura.

<details><summary>Ver solución razonada</summary>

**Respuesta: D.** El escenario no presenta solo muchas opciones: mezcla responsabilidades y capacidades no necesarias. La separación de servidores no cambia lo que el agente puede solicitar.

**Por qué A no:** el orden no implementa una frontera de capacidad. Podría afectar comportamiento, pero no protege el requisito.

**Por qué B no:** disponer de más contexto no elimina herramientas impropias ni crea autorización correcta.

**Por qué C no:** no actúa sobre el problema de rol y ejecución. Una instrucción puede complementar la solución, no reemplazarla.

**Qué cambiaría la decisión:** si las 24 herramientas fueran conversiones equivalentes con el mismo permiso, consolidarlas en una operación parametrizada podría ser mejor que introducir varios agentes.

**Objetivos:** D2.3 y D1.4.
</details>

### Caso 37 — error de acceso disfrazado de resultado de negocio

Una herramienta consulta si hay un pedido y devuelve `results: []` tanto cuando no existe como cuando recibe un error de autorización del servicio. El agente informa a usuarios legítimos de que no tienen pedidos. El backend no puede modificarse, pero controlas el adaptador MCP.

A. Traducir en el adaptador la respuesta a éxito vacío o error explícito con categoría y contexto, conservando el estado real.

B. Hacer que el agente repita todas las búsquedas tres veces.

C. Añadir «quizá» a todas las respuestas sobre pedidos.

D. Devolver una coincidencia aproximada cuando no se pueda consultar.

<details><summary>Ver solución razonada</summary>

**Respuesta: A.** Controlas una frontera donde aún conoces la diferencia entre acceso fallido y consulta exitosa. Representarla explícitamente permite una decisión posterior adecuada y evita que una limitación técnica se convierta en una afirmación falsa de negocio.

**Por qué B no:** repetir con los mismos permisos no resuelve una autorización insuficiente. Tampoco arregla la ambigüedad del resultado.

**Por qué C no:** hace menos tajante el lenguaje, pero el sistema sigue razonando con información incorrecta. Es una corrección de estilo para un defecto de contrato.

**Por qué D no:** fabrica un resultado y puede devolver información de otra persona.

**Qué cambiaría la decisión:** un fallo temporal de red podría admitir reintento limitado. Incluso entonces tendrías que conservar la distinción entre error y ausencia de coincidencias.

**Objetivos:** D2.2 y D5.3.
</details>

### Caso 38 — una consulta que no debe convertirse en publicación

El equipo necesita un catálogo de estándares común al inicio de cada revisión y una operación para buscar APIs dinámicamente por filtros. También quiere ofrecer al usuario una plantilla de revisión. ¿Qué distribución expresa mejor las tres necesidades?

A. Tres herramientas de escritura, una por necesidad.

B. Un único prompt que incluya permanentemente todos los documentos y todos los registros del catálogo.

C. Resource para el contenido de estándares que incorpora el host, tool para búsqueda dinámica y prompt para la plantilla seleccionable por el usuario.

D. Un subagente por cada documento, independientemente de su tamaño y uso.

<details><summary>Ver solución razonada</summary>

**Respuesta: C.** Separa contenido, operación y plantilla. El host debe decidir cómo leer e incorporar la resource; el modelo puede solicitar búsqueda dentro de permisos; el usuario puede seleccionar el procedimiento ofrecido.

**Por qué A no:** ninguna de las tres necesidades requiere que todo sea escritura. Mezcla capacidades y no representa el control adecuado.

**Por qué B no:** puede producir una entrada enorme y obsoleta. También pierde la diferencia entre datos estables y consultas dependientes de la tarea.

**Por qué D no:** introduce coordinación sin una necesidad de análisis independiente. MCP ofrece primitivas para resolver estas necesidades directamente.

**Qué cambiaría la decisión:** si los estándares deben buscarse por criterios cambiantes y no conviene incorporarlos al inicio, una tool de búsqueda documental puede complementar o sustituir esa carga de recurso según el diseño del host.

**Objetivos:** D2.4; selección de contexto D5.1.
</details>

### Caso 39 — a un compañero no le llegan las convenciones

Todos clonan el mismo repositorio, pero solo una desarrolladora recibe instrucciones sobre la estructura de errores. Ella las guardó en su archivo de usuario. Las instrucciones deben aplicarse a todo el equipo, y una parte específica solo a contratos YAML.

A. Pedir a cada persona que copie el chat de la desarrolladora.

B. Versionar las convenciones generales en el proyecto y las específicas en una regla por rutas apropiada.

C. Mover todo a un archivo local ignorado por Git.

D. Aumentar la longitud del prompt inicial de cada usuario manualmente.

<details><summary>Ver solución razonada</summary>

**Respuesta: B.** Resuelve distribución y pertinencia. El contenido de usuario no viaja con el repositorio. La regla por rutas evita introducir detalles específicos en todas las tareas.

**Por qué A no:** distribuye una copia frágil y no mantenible del conocimiento; futuras actualizaciones no tienen una fuente común.

**Por qué C no:** conserva exactamente el problema de alcance personal.

**Por qué D no:** depende de disciplina manual y repite información que debería estar versionada.

**Qué cambiaría la decisión:** si la preferencia fuera exclusiva de una persona y no una convención del equipo, el alcance de usuario sería correcto. Compartir todo indiscriminadamente también puede ser un error.

**Objetivos:** D3.1 y D3.3.
</details>

### Caso 40 — una skill de lectura sigue pudiendo editar

Una skill tiene `allowed-tools: Read` y el equipo cree que es imposible que edite. En la sesión existen otras herramientas autorizadas. Se necesita un revisor estrictamente limitado a lectura.

A. Confiar en que el nombre de la skill contenga `read-only`.

B. Añadir una frase más explícita sobre no editar, dejando las capacidades iguales.

C. Quitar la descripción para que se invoque menos.

D. Configurar un especialista con capacidades de lectura restringidas y aplicar controles efectivos; no tratar la preaprobación de una skill como prohibición de todo lo demás.

<details><summary>Ver solución razonada</summary>

**Respuesta: D.** El fallo es una interpretación incorrecta del campo. Para la documentación actual de Claude Code, preaprobar herramientas listadas no retira automáticamente las otras. Necesitas una frontera de capacidad consistente con el requisito.

**Por qué A no:** un nombre describe intención; no modifica permisos.

**Por qué B no:** puede ayudar a comportamiento, pero sigue sin implementar solo lectura.

**Por qué C no:** reduce descubribilidad y no cambia qué ocurre cuando se ejecuta.

**Qué cambiaría la decisión:** si solo quisieras evitar preguntas de permiso para una lectura recurrente, `allowed-tools` podría ser el mecanismo adecuado. Es el requisito de exclusividad lo que exige otros controles.

**Objetivos:** D3.2; relación con D2.3.
</details>

### Caso 41 — una migración amplia con ejemplos ambiguos

El equipo pide «modernizar autenticación» en un repositorio desconocido con 25 módulos. No ha definido compatibilidad ni tratamiento de sesiones existentes. El agente comienza a editar y descubre incompatibilidades después. ¿Cuál sería un comienzo mejor?

A. Investigar en modo de planificación, aclarar criterios y ejemplos de comportamiento, y acordar verificaciones antes de implementar.

B. Dar permisos más amplios para que resuelva todas las incompatibilidades sin detenerse.

C. Incrementar el número de reintentos de edición.

D. Ejecutar directamente en todos los módulos y documentar después.

<details><summary>Ver solución razonada</summary>

**Respuesta: A.** El escenario combina incertidumbre de requisitos, desconocimiento del repositorio y amplio impacto. La planificación debe producir evidencia de dependencias y decisiones, no solo una lista genérica de pasos.

**Por qué B no:** más capacidad no resuelve qué comportamiento debe conservarse. Puede ampliar el impacto de una interpretación equivocada.

**Por qué C no:** el problema no es un fallo mecánico de edición, sino una definición incompleta del objetivo y sus restricciones.

**Por qué D no:** pospone decisiones que determinan la corrección del cambio y hace más probable el retrabajo.

**Qué cambiaría la decisión:** una corrección localizada, con causa y comportamiento esperado claros, puede ejecutarse directamente con sus comprobaciones. Plan mode no es obligatorio para todo cambio.

**Objetivos:** D3.4 y D3.5.
</details>

### Caso 42 — revisión automatizada que duplica comentarios

Una pipeline revisa cada nuevo commit en una sesión nueva. Esto ayuda a separar generación y revisión, pero publica de nuevo hallazgos que ya estaban abiertos. Algunos cambiaron de línea y otros fueron corregidos. ¿Qué mejora mantiene independencia y reduce duplicación correctamente?

A. Reutilizar siempre el historial completo del agente que escribió el código.

B. Suprimir cualquier comentario que comparta el mismo nombre de archivo.

C. Proporcionar diff actual y hallazgos previos identificados, pedir verificación de estado y publicar cambios mediante una capa de deduplicación.

D. Dejar de revisar después del primer commit.

<details><summary>Ver solución razonada</summary>

**Respuesta: C.** El revisor puede mantener una instancia separada y recibir el contexto necesario para distinguir pendiente, corregido y nuevo. La deduplicación necesita identidad y evidencia, no solo similitud de frases.

**Por qué A no:** mezcla la justificación del autor y no garantiza que los hallazgos se relacionen correctamente entre versiones.

**Por qué B no:** puede ocultar varios problemas distintos en el mismo archivo y no distingue corrección de movimiento.

**Por qué D no:** evita duplicación eliminando revisión de cambios posteriores, que es parte del requisito.

**Qué cambiaría la decisión:** si los comentarios repetidos fueran idénticos por un reintento de publicación con la misma operación, la solución estaría en idempotencia de la capa de publicación, además de la gestión del contenido.

**Objetivos:** D3.6 y D4.6.
</details>

### Caso 43 — JSON correcto, documento inconsistente

Una factura dice total 112, pero las líneas y el impuesto suman 121. El modelo extrae fielmente 112 y el JSON respeta el esquema. La validación detecta diferencia. ¿Qué debe hacer el sistema?

A. Reemplazar siempre el total declarado por 121 y marcar éxito.

B. Conservar ambos valores y su evidencia, señalar el conflicto y aplicar el proceso de resolución definido.

C. Quitar la validación para que no bloquee documentos reales.

D. Reintentar hasta que el modelo devuelva 121 como si fuera el valor impreso.

<details><summary>Ver solución razonada</summary>

**Respuesta: B.** La extracción puede ser correcta respecto de la fuente y el documento puede ser inconsistente. Preservar el valor declarado y el cálculo permite investigar descuentos, errores o reglas de redondeo sin destruir evidencia.

**Por qué A no:** impone una política de corrección no dada y cambia el contenido del documento silenciosamente.

**Por qué C no:** elimina una señal útil de calidad. Que el documento exista no implica que todos sus importes sean coherentes.

**Por qué D no:** presiona para que la salida pase una comprobación a costa de dejar de representar la fuente.

**Qué cambiaría la decisión:** si el documento mostrara 121 y el modelo hubiera leído 112, un reintento dirigido a esa evidencia podría corregir un error de extracción.

**Objetivos:** D4.3 y D4.4.
</details>

### Caso 44 — muchos falsos positivos en comentarios

El revisor automático detecta bien problemas de seguridad, pero marca como defectos casi todos los comentarios breves. Los desarrolladores empiezan a ignorar todos los avisos. El objetivo es mantener la detección de problemas reales y recuperar confianza.

A. Reducir globalmente todos los avisos, incluidos los de seguridad, sin analizar categorías.

B. Exigir que el modelo declare confianza mayor del 99 %.

C. Añadir más comentarios positivos sin explicar la diferencia entre vaguedad y contradicción.

D. Aislar o suspender la categoría ruidosa mientras se definen criterios y ejemplos límite, y evaluar antes de reactivarla.

<details><summary>Ver solución razonada</summary>

**Respuesta: D.** El problema está localizado y afecta confianza en el sistema completo. Una frontera explícita de qué cuenta como defecto permite mejorar precisión sin degradar categorías útiles.

**Por qué A no:** sacrifica detección válida sin corregir la causa de los avisos de comentarios.

**Por qué B no:** una cifra declarada sin calibración no garantiza calidad. El modelo puede estar muy seguro del criterio equivocado.

**Por qué C no:** ejemplos sin contraste suficiente pueden repetir el problema. Deben enseñar la frontera que está fallando.

**Qué cambiaría la decisión:** si los errores estuvieran distribuidos por todas las categorías debido a contexto incompleto, necesitarías revisar las entradas y la arquitectura de revisión, no solo desactivar una categoría.

**Objetivos:** D4.1 y D4.2.
</details>

### Caso 45 — elegir batch bajo restricciones de plazo

Un equipo quiere analizar 8.000 documentos históricos cada semana y puede esperar hasta el día siguiente. Otro flujo debe comprobar cada PR antes de merge en menos de dos minutos. Ambos usan prompts similares.

A. Evaluar batch para el histórico y ejecución síncrona controlada para la comprobación bloqueante, manteniendo correlación y manejo de fallos en ambos.

B. Usar batch en ambos porque el prompt es el mismo.

C. Usar únicamente procesamiento síncrono porque batch no admite ninguna forma de herramienta o historial.

D. Seleccionar solo por el precio por token, sin considerar expiración ni validación.

<details><summary>Ver solución razonada</summary>

**Respuesta: A.** La diferencia decisiva es el requisito de latencia, no la similitud del prompt. El histórico tolera espera; una comprobación bloqueante de dos minutos no puede basarse en una ventana asíncrona de hasta 24 horas.

**Por qué B no:** el contrato temporal del proceso forma parte de la arquitectura. Compartir lógica de extracción no implica compartir mecanismo de ejecución.

**Por qué C no:** parte de una limitación demasiado absoluta. Puede haber historial y herramientas en solicitudes batch; el bucle de herramientas cliente requiere coordinación externa.

**Por qué D no:** el ahorro no compensa incumplir el requisito principal. Debes incluir coste de reintentos, fallos y revisión.

**Qué cambiaría la decisión:** si la revisión de PR fuera informativa y nocturna, sin bloquear merge, batch podría ser una opción para ese flujo también.

**Objetivos:** D4.5 y D3.6.
</details>

### Caso 46 — esquema estable con datos ausentes

Un consumidor requiere que toda extracción incluya las claves `owner` y `approval_date`. Muchos documentos no contienen esos datos. El sistema actual exige cadenas no vacías y devuelve valores plausibles pero inventados.

A. Eliminar siempre las claves ausentes, aunque rompa el contrato del consumidor.

B. Usar la fecha de ejecución como fecha de aprobación.

C. Mantener claves obligatorias con valores nullable y estados de ausencia, y bloquear avance cuando el negocio requiera el dato.

D. Repetir la extracción con más esfuerzo hasta completar los campos.

<details><summary>Ver solución razonada</summary>

**Respuesta: C.** Separa estabilidad estructural de disponibilidad factual. El consumidor recibe las claves previstas y puede manejar `null` explícitamente. Si el dato es obligatorio para publicar, la ausencia produce un bloqueo legítimo.

**Por qué A no:** podría ser válida con un contrato diferente, pero aquí incumple la condición explícita de claves estables.

**Por qué B no:** fecha de extracción y aprobación son hechos distintos. Sustituirlos crea información falsa.

**Por qué D no:** no hay evidencia que recuperar. Repetir no convierte un documento incompleto en completo.

**Qué cambiaría la decisión:** si el dato existe pero está mal leído, un reintento con contexto y error específico podría aportar valor. Antes hay que distinguir ausencia de fallo de extracción.

**Objetivos:** D4.3 y D4.4.
</details>

### Caso 47 — el promedio oculta el riesgo

La extracción tiene 96,1 % de exactitud global, pero los documentos escaneados solo alcanzan 70 %. Son el 10 % del volumen y contienen importes de alto valor. La dirección propone pasar todo a procesamiento sin revisión porque el promedio supera 95 %.

A. Aceptar el promedio y revisar únicamente documentos donde el modelo diga estar inseguro.

B. Definir métricas y revisión por tipo y campo, priorizar riesgo y mantener muestreo también entre resultados de alta confianza.

C. Eliminar los escaneos de las métricas globales para obtener una cifra estable.

D. Pedir al modelo que incremente su confianza declarada.

<details><summary>Ver solución razonada</summary>

**Respuesta: B.** La categoría minoritaria tiene una calidad muy inferior y consecuencias relevantes. La aceptación debe considerar ese riesgo. Revisar una muestra de resultados aparentemente seguros permite detectar errores de alta confianza.

**Por qué A no:** el promedio oculta la distribución y la confianza puede estar mal calibrada. Deja precisamente los fallos peligrosos fuera del control.

**Por qué C no:** mejora la presentación de una cifra sin mejorar el proceso. Podrías separar métricas por grupo, pero no ocultar el grupo problemático.

**Por qué D no:** cambia una declaración, no el acierto observado.

**Qué cambiaría la decisión:** si los escaneos estuvieran explícitamente fuera del alcance y se derivaran a otro proceso, la métrica del servicio automatizado podría excluirlos de forma transparente, informando cobertura y derivaciones.

**Objetivos:** D5.5.
</details>

### Caso 48 — retomar una operación de resultado incierto

Un proceso envió `create_ticket`, perdió la conexión y cayó antes de registrar éxito. El checkpoint indica `in_progress`. Al reiniciar, no sabes si el ticket existe. El destino permite consultar una clave de operación estable.

A. Repetir con una clave nueva para asegurarte de que se crea.

B. Marcarlo completado porque el envío se inició.

C. Consultar por la clave estable, reconciliar el estado y repetir solo según el resultado y la política de idempotencia.

D. Borrar el checkpoint y volver a procesar todo.

<details><summary>Ver solución razonada</summary>

**Respuesta: C.** La evidencia disponible no demuestra éxito ni fracaso. El destino ofrece un mecanismo para resolver la incertidumbre sin duplicar la acción. El checkpoint es un registro de conocimiento, no la fuente definitiva del efecto externo.

**Por qué A no:** una clave nueva puede crear un segundo ticket si el primero sí se ejecutó.

**Por qué B no:** iniciar una llamada no demuestra que el destino completara el trabajo.

**Por qué D no:** descarta información útil y aumenta posibilidades de repetir efectos anteriores.

**Qué cambiaría la decisión:** si el destino no permite consulta ni idempotencia, quizá necesites intervención o una estrategia de reconciliación específica. La incertidumbre no desaparece por elegir una de las dos suposiciones.

**Objetivos:** D5.1 y D5.4; recuperación D5.3.
</details>

### Caso 49 — usuario enfadado, petición simple

Una persona escribe con mayúsculas que su dirección de entrega está mal. No pide una persona. La política permite corregirla antes de expedición y el sistema confirma que el pedido todavía no se ha enviado. El agente tiene identidad y autorización verificadas.

A. Reconocer la frustración y ofrecer la corrección permitida; derivar si aparece un disparador objetivo o el usuario solicita una persona.

B. Derivar siempre que haya mayúsculas, sin intentar la solución disponible.

C. No derivar nunca porque el caso parece sencillo.

D. Decidir únicamente mediante la confianza que el modelo asigne a su respuesta.

<details><summary>Ver solución razonada</summary>

**Respuesta: A.** El sentimiento influye en el trato, pero las condiciones del caso permiten una solución concreta. No hay motivo para confundir emoción con complejidad o falta de autoridad.

**Por qué B no:** utiliza una señal superficial como regla de escalamiento y puede transferir innecesariamente casos resolubles.

**Por qué C no:** convierte una observación actual en una regla absoluta. Si el usuario pide una persona o aparece un bloqueo, la decisión cambia.

**Por qué D no:** la autoconfianza no sustituye política, autorización ni evidencia del estado del pedido.

**Qué cambiaría la decisión:** si la persona dijera «quiero hablar con alguien» o el pedido ya estuviera expedido y la modificación exigiera excepción, existiría un disparador distinto y objetivo de derivación.

**Objetivos:** D5.2.
</details>

### Caso 50 — dos valores, dos entornos y una conclusión precipitada

El agente encuentra una política de producción con límite 500 y una exportación más reciente de UAT con límite 1.000. El usuario pregunta por el límite vigente de producción. El redactor elige 1.000 por ser más reciente.

A. Promediar ambos y responder 750.

B. Usar siempre el valor más bajo sin explicar la fuente.

C. Mantener ambos valores sin identificar sus entornos y dejar que el lector adivine.

D. Separar alcance y fecha, usar evidencia aplicable a producción y comprobar vigencia; si no puede confirmarse, indicar la limitación.

<details><summary>Ver solución razonada</summary>

**Respuesta: D.** La fecha no corrige una diferencia de ámbito. La fuente de UAT no demuestra el estado de producción. Es necesario identificar a qué recurso y periodo corresponde cada afirmación.

**Por qué A no:** un promedio no representa ninguna configuración real y mezcla poblaciones distintas.

**Por qué B no:** puede coincidir con el dato de producción, pero lo elige por una heurística sin verificar aplicabilidad o vigencia.

**Por qué C no:** conserva números, pero pierde el contexto que les da significado. La procedencia incluye más que la URL.

**Qué cambiaría la decisión:** si ambas fuentes fueran de producción y la segunda fuese una exportación verificada posterior al cambio, podría justificar usar 1.000 explicando la evolución. Aquí no se cumple esa condición.

**Objetivos:** D5.6 y D5.3.
</details>

### Cómo utilizar los casos avanzados

Cuenta cuatro casos por dominio principal: 31–34 D1, 35–38 D2, 39–42 D3, 43–46 D4 y 47–50 D5. Cada error debe clasificarse por causa: no conocía el mecanismo; confundí dos mecanismos; ignoré una restricción; añadí una suposición; o elegí una solución que trata el síntoma.

Después cambia una condición del caso y vuelve a resolverlo. Por ejemplo, convierte una revisión bloqueante en nocturna, un especialista nuevo en un fork, o una ausencia documental en un error de lectura. Si puedes explicar cómo cambia la decisión, estás desarrollando criterio y no solo memorizando respuestas.


## 9. Respuestas razonadas de fundamentos

Lee la explicación incluso cuando aciertes. El objetivo es reconocer la causa, no recordar una letra.

| Nº | Respuesta | Por qué es correcta y qué descartar |
|---|---|---|
| 1 | B | La secuencia ya se conoce. Varios agentes añaden coordinación sin una necesidad identificada. |
| 2 | C | La señal del protocolo y los bloques gobiernan el bucle. Texto y herramientas pueden coexistir. |
| 3 | D | Un especialista nuevo necesita un encargo autosuficiente; no presupongas historial heredado. |
| 4 | A | La condición se verifica antes del efecto y desde una fuente autorizada. Prompts y comprobaciones posteriores no ofrecen esa protección. |
| 5 | A y C | Independencia permite paralelismo; evidencia y cobertura permiten síntesis fiable. Adelantar conclusiones o editar sin coordinación introduce errores. |
| 6 | D | El tema nunca se asignó. La ejecución correcta de tareas incompletas no cubre el objetivo global. |
| 7 | B | La ambigüedad está en la interfaz de selección. Forzar una llamada no enseña cuál es adecuada. |
| 8 | C | El resultado no es «cero coincidencias»: es «consulta no realizada». La representación debe distinguirlos. |
| 9 | A | Es contenido que la aplicación incorpora. Una tool representa una operación; un prompt, una plantilla. |
| 10 | D | Un modelo no puede elegir una herramienta que no tiene disponible. Después investigas calidad de selección. |
| 11 | B | Cambiaste la organización de servidores, no el conjunto visible en la decisión. |
| 12 | C | El efecto puede haberse completado antes del timeout. Repetir sin comprobar puede duplicarlo. |
| 13 | A | El archivo del proyecto permite compartir instrucciones. El archivo de usuario solo aplica a esa persona. |
| 14 | D | El patrón captura archivos distribuidos y evita copias divergentes. |
| 15 | B | Preaprobar no equivale a quitar herramientas no listadas. La seguridad depende de controles efectivos. |
| 16 | C | Print mode permite ejecución no interactiva. Reanudar o añadir directorios no resuelve esa necesidad. |
| 17 | A | Alcance amplio e incertidumbre justifican investigar antes de actuar. Los permisos amplios no reducen incertidumbre. |
| 18 | D | Una pista visual orienta al usuario, pero no comprueba que la entrada exista o cumpla el formato. |
| 19 | B | El esquema verifica forma; una comprobación de negocio y la fuente permiten detectar el importe incorrecto. |
| 20 | C | La ausencia debe expresarse. Si bloquea el negocio, se solicita información o revisión, no se inventa. |
| 21 | A | Una frontera explícita reduce interpretaciones inconsistentes. Confianza verbal no sustituye un criterio. |
| 22 | D | La correlación por ID evita depender del orden; repetir éxitos añade coste y posibles efectos duplicados. |
| 23 | B | Trabajo independiente y sin necesidad de respuesta inmediata encaja con procesamiento asíncrono. |
| 24 | C | La división preserva profundidad por archivo; la pasada posterior detecta relaciones entre archivos. |
| 25 | A | Los datos exactos deben sobrevivir fuera de un resumen con pérdida. Después deben recuperarse y revalidarse si cambiaron. |
| 26 | D | La solicitud explícita es suficiente para facilitar la derivación; no necesitas inferir emoción. |
| 27 | B | Un promedio puede ocultar categorías minoritarias que fallan de forma importante. |
| 28 | C | Los valores pueden corresponder a condiciones distintas. Promediar o escoger sin explicar destruye información. |
| 29 | A | El trabajo válido se conserva y el límite de cobertura permanece visible. Una revisión obligatoria pendiente puede bloquear la conclusión. |
| 30 | D | Reutilizar procesamiento no es conservar conocimiento duradero entre tareas. Son problemas diferentes. |

### Cómo interpretar tu resultado

Cuenta aciertos sobre seis para cada dominio. En la pregunta 5 exige ambas opciones y ninguna incorrecta, como criterio de este ejercicio.

| Resultado por dominio | Siguiente paso sugerido |
|---|---|
| 0–3 | Releer conceptos y repetir el taller |
| 4–5 | Revisar errores y explicar por qué fallan las alternativas |
| 6 | Resolver un caso nuevo sin usar las mismas frases |

Estos rangos son una recomendación de estudio, no equivalencias con la puntuación oficial. Acertar un bloque breve no predice por sí solo aprobar.

## 10. Plan de estudio detallado en 20 sesiones

Reserva aproximadamente 60–90 minutos por sesión, ajustando el tiempo a la práctica. El total sugerido de 20–30 horas es una planificación de lectura y ejercicios de esta guía, no un requisito ni una garantía de preparación suficiente. Si no has utilizado Claude Code, API o MCP, añade práctica real supervisada antes del examen.

En cada sesión sigue tres pasos: explica de memoria una idea anterior; estudia el desarrollo nuevo; resuelve un caso o produce un artefacto pequeño. Leer sin intentar explicar o aplicar puede dar una sensación de dominio que desaparece al comparar alternativas.

| Sesión | Lectura principal | Práctica y evidencia de aprendizaje |
|---|---|---|
| 1 | Capítulo 0 y 1.1 | Diferenciar modelo, entorno, workflow y agente con ejemplos propios |
| 2 | 1.2–1.3 y 1.9–1.10 | Dibujar en papel los mensajes y resultados de un bucle; caso 31 |
| 3 | 1.4–1.5 y 1.11–1.13 | Crear un contrato de delegación y una matriz de cobertura; casos 32 y 34 |
| 4 | 1.6–1.7 y 1.14–1.16 | Definir cinco condiciones de bloqueo y explicar reanudación; caso 33 |
| 5 | 2.1–2.3 y 2.9–2.10 | Rediseñar dos herramientas que se confunden; caso 35 |
| 6 | 2.4 y 2.11–2.12 | Distinguir fallos, recuperación y efectos duplicados; casos 36 y 37 |
| 7 | 2.5–2.7 y 2.13–2.15 | Diseñar integración MCP y recorrido de exploración; caso 38 |
| 8 | 3.1–3.2 y 3.9–3.10 | Organizar instrucciones de un repositorio; caso 39 |
| 9 | 3.3–3.4 y 3.11–3.12 | Explicar cada campo de una skill y sus límites; caso 40 |
| 10 | 3.5 y 3.13 | Elaborar un plan basado en dependencias reales o simuladas; caso 41 |
| 11 | 3.6 y 3.14–3.15 | Diseñar estados y salida de una revisión en CI; caso 42 |
| 12 | 4.1–4.2 y 4.9–4.10 | Escribir criterio y ejemplos positivos, negativos y límite; caso 44 |
| 13 | 4.3–4.4 y 4.11–4.12 | Diseñar esquema con ausencia e incertidumbre explícitas; caso 46 |
| 14 | 4.5 y 4.13–4.14 | Ejecutar o razonar el cálculo de discrepancias; caso 43 |
| 15 | 4.6–4.7 y 4.15–4.16 | Comparar latencia, batch y revisión independiente; caso 45 |
| 16 | 5.1–5.4 y 5.9–5.11 | Crear checkpoint y procedimiento de reconciliación; caso 48 |
| 17 | 5.5 y 5.12–5.14 | Redactar handoff y respuesta con cobertura parcial; caso 49 |
| 18 | 5.6–5.7 y 5.15–5.16 | Calcular métricas y resolver conflicto de fuentes; casos 47 y 50 |
| 19 | Capítulos 6–8 | Resolver caso integrado, talleres y 30 preguntas básicas |
| 20 | Capítulos 8A, 11 y matriz 13.5 | Repetir casos avanzados sin solución y explicar cambios de condición |

### Registro de errores que sí ayuda a mejorar

Para cada fallo escribe: opción elegida, condición que ignoraste, concepto que confundiste y una versión modificada del escenario donde tu opción sí sería válida. Si tu alternativa nunca sería válida, explica qué requisito viola. Esta práctica convierte un error en una comparación que podrás reutilizar.

### Señales de dominio por tema

Puedes seguir un bucle sin confundir texto con control; diseñar un encargo autosuficiente; distinguir consulta vacía de fallida; elegir el lugar correcto para una configuración; separar esquema de verdad; y conservar evidencia al resumir. Además, puedes explicar por qué una solución deja de ser adecuada cuando cambia la latencia, el permiso, el contexto heredado o la disponibilidad de datos.

No utilices una puntuación sobre estos 50 ejercicios como conversión al resultado oficial. Los casos fueron creados para enseñar y diagnosticar; no constituyen una prueba psicométricamente calibrada ni un banco de preguntas del examen.


## 11. Repaso rápido: elegir según el problema

| Si el escenario dice… | Piensa en… | Evita concluir… |
|---|---|---|
| «Debe cumplirse siempre antes de ejecutar» | Control programático previo | «Un prompt más fuerte basta» |
| «El camino depende de lo que encuentre» | Agente o descomposición adaptable | «Toda la ruta debe estar fijada» |
| «El subagente no conoce los datos» | Contexto explícito | «Seguro que comparte el chat» |
| «No sabemos si falló o no encontró nada» | Contrato de error claro | «Una lista vacía representa ambas cosas» |
| «Nunca llama a la herramienta» | Disponibilidad antes que selección | «Solo falta mejorar el prompt» |
| «Confunde dos herramientas disponibles» | Descripciones diferenciadas | «Más herramientas lo arreglan» |
| «Los tests están dispersos» | Regla por patrón | «Copiar instrucciones en todas partes» |
| «Necesito un procedimiento repetible» | Skill | «Siempre hace falta un agente nuevo» |
| «JSON válido con valores incorrectos» | Validación de negocio y evidencia | «El esquema prueba la verdad» |
| «Falta el dato en la fuente» | Ausencia explícita | «Reintentar hasta obtener cualquier valor» |
| «Pierde números al resumir» | Estado crítico persistente | «Un resumen más largo es una garantía» |
| «Confianza alta, pero errores reales» | Calibración y evaluación | «El porcentaje declarado es fiable» |
| «Dos fuentes discrepan» | Comparar condiciones y preservar procedencia | «Promediar o escoger en silencio» |

### Método para leer una pregunta de escenario

Primero identifica el resultado esperado. Después subraya restricciones: solo lectura, obligación previa, falta de datos, latencia, pasos ya intentados. Encuentra la causa del problema y elige una intervención que actúe sobre ella. Finalmente, comprueba que no hayas añadido una necesidad que el escenario no menciona.

Las palabras «siempre» y «debe» ayudan a detectar requisitos fuertes, pero no elijas una respuesta únicamente por una palabra clave. Puede haber dos controles programáticos y solo uno comprobar la condición correcta.

## 12. Glosario breve

| Término | En palabras simples |
|---|---|
| Agentic loop | Ciclo en que el modelo decide, utiliza herramientas y vuelve a evaluar |
| Workflow | Secuencia definida por la aplicación |
| Harness | Entorno que ejecuta y controla el funcionamiento del agente |
| Tool | Operación concreta que el agente puede solicitar |
| `tool_use` | Solicitud estructurada de uso de herramienta |
| `tool_result` | Resultado asociado a una llamada concreta |
| Orchestration | Organización de tareas, dependencias y resultados |
| Subagent | Agente al que se delega una parte del trabajo |
| Fork | Rama que parte de un estado o conversación compartida |
| Hook | Interceptor que actúa en un momento del proceso |
| Gate | Condición que debe cumplirse para avanzar |
| Fail closed | Bloquear si la condición no puede verificarse |
| Least privilege | Conceder únicamente las capacidades necesarias |
| MCP | Protocolo común para conectar aplicaciones de IA con capacidades externas |
| Resource | Contenido que un servidor expone como contexto |
| Skill | Instrucciones y recursos para una tarea recurrente |
| Few-shot | Enseñar la tarea con algunos ejemplos |
| JSON Schema | Descripción de la estructura y restricciones de datos |
| Nullable | Campo cuyo valor puede ser `null` |
| Semantic validation | Comprobación de reglas y coherencia de los valores |
| Batch | Procesamiento asíncrono de solicitudes agrupadas |
| Context window | Información que puede recibir el modelo en una llamada |
| Compaction | Resumen del historial para liberar contexto |
| Scratchpad | Notas de trabajo que el agente puede guardar y releer |
| Checkpoint | Registro del progreso para poder continuar |
| Idempotency | Evitar un efecto duplicado al repetir la misma operación identificada |
| Provenance | Registro del origen de una afirmación o dato |
| Calibration | Comparar confianza estimada con acierto observado |
| Stratified sampling | Revisar muestras de grupos relevantes por separado |
| Handoff | Entrega estructurada de un caso a otro responsable |

## 13. Fuentes, cobertura y diferencias resueltas

### 13.1 Cómo se fusionaron los repositorios

Se utilizó la organización por dominios de dnacenta y la progresión conceptual de saqif-i. Se agruparon explicaciones repetidas y se añadieron ejemplos originales, talleres, preguntas y el caso de integración. El núcleo conserva los temas de ambos; las ampliaciones de versiones, modelos, precios y APIs beta no se reproducen exhaustivamente porque desviarían el objetivo de esta guía de preparación.

No se ejecutaron los ejemplos de los repositorios ni se presenta su código como validado en un entorno real. Los fragmentos de esta guía son ilustrativos y los bloques identificados como pseudocódigo no son implementaciones listas para producción.

Versiones consultadas:

- dnacenta/claude-certified-architect: `f353b0b27676dfe2d8ccc6e84c2c58afe2469101`.
- saqif-i/ccar-f-study-guide: `3a834749c4d18054202e71d84730359ae98ae059`.
- Fecha de consulta y contraste: 6 de diciembre de 2026.

### 13.2 Mapa de lectura y trazabilidad

Los enlaces siguientes fijan las revisiones consultadas para que puedas recuperar exactamente esas fuentes.

| Parte de esta guía | Fuente dnacenta | Fuente saqif-i |
|---|---|---|
| Fundamentos | Introducciones D1–D5 | [V1 — Orientación y modelos mentales](https://github.com/saqif-i/ccar-f-study-guide/blob/3a834749c4d18054202e71d84730359ae98ae059/volumes/01-orientation-and-mental-models.md) |
| D1: bucle, workflows y sesiones | [D1 — Arquitectura](https://github.com/dnacenta/claude-certified-architect/blob/f353b0b27676dfe2d8ccc6e84c2c58afe2469101/domains/d1-agentic-architecture.md) | [V2 — Bucle del agente](https://github.com/saqif-i/ccar-f-study-guide/blob/3a834749c4d18054202e71d84730359ae98ae059/volumes/02-the-agentic-loop.md) |
| D1: coordinación y hooks | D1, secciones 1.2–1.6 | [V3 — Orquestación](https://github.com/saqif-i/ccar-f-study-guide/blob/3a834749c4d18054202e71d84730359ae98ae059/volumes/03-multi-agent-orchestration.md) |
| D2: herramientas, errores y MCP | [D2 — Tools y MCP](https://github.com/dnacenta/claude-certified-architect/blob/f353b0b27676dfe2d8ccc6e84c2c58afe2469101/domains/d2-tool-design-mcp.md) | [V6 — Tools y MCP](https://github.com/saqif-i/ccar-f-study-guide/blob/3a834749c4d18054202e71d84730359ae98ae059/volumes/06-tool-design-and-mcp.md) |
| D3: configuración y CI/CD | [D3 — Claude Code](https://github.com/dnacenta/claude-certified-architect/blob/f353b0b27676dfe2d8ccc6e84c2c58afe2469101/domains/d3-claude-code-config.md) | [V4 — Configuración](https://github.com/saqif-i/ccar-f-study-guide/blob/3a834749c4d18054202e71d84730359ae98ae059/volumes/04-claude-code-configuration.md) |
| D4: prompts, esquemas y batch | [D4 — Prompt engineering](https://github.com/dnacenta/claude-certified-architect/blob/f353b0b27676dfe2d8ccc6e84c2c58afe2469101/domains/d4-prompt-engineering.md) | [V5 — Prompts y salidas](https://github.com/saqif-i/ccar-f-study-guide/blob/3a834749c4d18054202e71d84730359ae98ae059/volumes/05-prompt-engineering-and-structured-output.md) |
| D5: contexto, evaluación y fiabilidad | [D5 — Contexto](https://github.com/dnacenta/claude-certified-architect/blob/f353b0b27676dfe2d8ccc6e84c2c58afe2469101/domains/d5-context-reliability.md) | [V7 — Contexto y fiabilidad](https://github.com/saqif-i/ccar-f-study-guide/blob/3a834749c4d18054202e71d84730359ae98ae059/volumes/07-context-management-and-reliability.md) |

El repositorio de saqif-i anuncia un volumen 8, pero en la revisión consultada `volumes/` contiene siete. Esta guía no atribuye contenido a ese volumen ausente. El plan de estudio, el repaso, las preguntas y los casos avanzados aquí incluidos son elaboración propia.

### 13.3 Aclaraciones para no memorizar errores

| Tema | Diferencia o simplificación encontrada | Tratamiento en esta guía |
|---|---|---|
| Escenarios del examen | V1 de saqif-i indica ocho; la guía oficial consultada indica seis | Se utiliza la cifra oficial y se identifica la versión |
| Cuatro o cinco tools | dnacenta lo presenta en un apartado como máximo y luego describe catálogos más grandes | Recomendación de foco, no límite universal |
| Contexto de subagentes | «No heredan nada» es demasiado absoluto | Distinguir especialista nuevo de fork y de configuración que sí puede cargarse |
| `Task` y `Agent` | Fuentes y documentación usan nombres diferentes | Reconocer ambos y verificar el runtime al implementar |
| Skills y comandos | V4 separa invocación manual y automática de forma rígida | Explicar mecanismos actuales sin esa separación absoluta |
| `allowed-tools` de skills | V4 lo presenta como si restringiera todas las capacidades | Aclarar preaprobación y controles efectivos |
| `argument-hint` | Una pista puede confundirse con requisito validado | Separar orientación visual de validación |
| `CLAUDE.md` | Jerarquía puede interpretarse como sobrescritura determinista | Explicar incorporación de instrucciones y evitar contradicciones |
| JSON por tool | Un esquema normal se describe a veces como garantía | Separar esquema, modo estricto y verdad semántica |
| Herramienta forzada | Algunos ejemplos parecen universales | Señalar dependencia de modelo y configuración |
| Batch | «No puede usar herramientas» o «ningún flujo iterativo puede usar batch» resulta excesivo | Una respuesta por elemento; bucles de herramientas cliente requieren orquestación externa |
| Hooks | Se equiparan a garantía absoluta | Exigir implementación correcta, cobertura y bloqueo ante fallo |

### 13.4 Documentación oficial usada para contrastar

- [Guía oficial CCAR-F, v1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf): formato, pesos y vocabulario del temario.
- [Definir herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools): modos de selección y compatibilidad.
- [Gestionar llamadas de herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls): intercambio de llamadas y resultados.
- [Salidas estructuradas](https://platform.claude.com/docs/en/build-with-claude/structured-outputs): salida JSON y modo estricto.
- [Skills en Claude Code](https://code.claude.com/docs/en/skills): invocación, comandos y significado de permisos de skills.
- [Subagentes](https://code.claude.com/docs/en/sub-agents): contexto nuevo, forks y capacidades.
- [Memoria e instrucciones](https://code.claude.com/docs/en/memory): carga de instrucciones y organización del proyecto.
- [Permisos](https://code.claude.com/docs/en/permissions): controles operativos.
- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing): operación asíncrona, compatibilidad y tratamiento de resultados.

Para aprender los fundamentos, utiliza los capítulos 0–5. Para implementar, consulta la documentación correspondiente a tu modelo, proveedor y versión. Para confirmar qué entra en el examen, utiliza el blueprint oficial: una novedad del producto no entra automáticamente en la certificación.


### 13.5 Matriz de los 30 objetivos de estudio

La tabla resume los objetivos por tema, con redacción propia. Los identificadores permiten localizar el objetivo en el blueprint y comprobar dónde se desarrolla en esta guía. Es una matriz de cobertura, no una afirmación de que estas páginas garanticen aprobar.

| Objetivo | Capacidad que debes demostrar | Desarrollo en esta guía | Caso avanzado |
|---|---|---|---|
| D1.1 | Seguir un bucle y procesar señales de terminación | 1.2–1.3, 1.9–1.10 | 31 |
| D1.2 | Coordinar especialistas con cobertura y síntesis | 1.4, 1.11 | 32 |
| D1.3 | Delegar con contexto y capacidades explícitos | 1.12–1.13 | 34 |
| D1.4 | Aplicar requisitos previos y entregar casos | 1.6–1.7, 1.9 | 33 |
| D1.5 | Interceptar llamadas y normalizar resultados | 1.6, 1.14 | 33 |
| D1.6 | Dividir tareas según dependencias y atención | 1.5, 1.11, 1.15 | 32 |
| D1.7 | Reanudar y bifurcar con estado pertinente | 1.7, 1.16 | 34 |
| D2.1 | Diseñar interfaces seleccionables y acotadas | 2.1, 2.9–2.10 | 35 |
| D2.2 | Representar fallos de forma útil | 2.4, 2.11 | 37 |
| D2.3 | Distribuir herramientas y elegir modo de selección | 2.2–2.3, 2.12 | 36 |
| D2.4 | Integrar MCP con el ámbito correcto | 2.5–2.6, 2.13 | 38 |
| D2.5 | Explorar y modificar con herramientas adecuadas | 2.7, 2.14 | Taller B y ejemplo 2.14 |
| D3.1 | Organizar instrucciones por alcance | 3.1, 3.9 | 39 |
| D3.2 | Diseñar skills y comandos reutilizables | 3.3–3.4, 3.11–3.12 | 40 |
| D3.3 | Activar convenciones por rutas | 3.2, 3.10 | 39 |
| D3.4 | Elegir planificación o ejecución directa | 3.5, 3.13 | 41 |
| D3.5 | Refinar mediante ejemplos y feedback | 3.5, 3.13 | 41 |
| D3.6 | Diseñar automatización y revisión en CI | 3.6, 3.14–3.15 | 42 |
| D4.1 | Definir criterios y reducir avisos incorrectos | 4.1–4.2, 4.9 | 44 |
| D4.2 | Enseñar patrones con ejemplos contrastados | 4.2, 4.10 | 44 |
| D4.3 | Representar datos con esquemas adecuados | 4.3–4.4, 4.11–4.12 | 43 y 46 |
| D4.4 | Validar y corregir sin fabricar datos | 4.5, 4.13–4.14 | 43 y 46 |
| D4.5 | Diseñar ejecución asíncrona y recuperar fallos | 4.6, 4.15 | 45 |
| D4.6 | Elegir revisión independiente y varias pasadas | 4.7, 4.16 | 24 y 42 |
| D5.1 | Conservar estado crítico durante tareas largas | 5.1–5.3, 5.9–5.11 | 48 |
| D5.2 | Resolver ambigüedad y escalar con criterio | 5.5, 5.12 | 49 |
| D5.3 | Propagar fallos y conservar resultados parciales | 5.8, 5.13 | 37 y 50 |
| D5.4 | Mantener evidencia durante exploración extensa | 5.4, 5.14 | 48 y taller E |
| D5.5 | Evaluar confianza y organizar revisión humana | 5.7, 5.15 | 47 |
| D5.6 | Conservar procedencia e incertidumbre | 5.6, 5.16 | 50 |

### 13.6 Qué estudiar ahora y qué consultar cuando implementes

El material original de dnacenta combina conceptos del temario con ampliaciones de producto. En esta edición se desarrollan los objetivos de arquitectura, herramientas, configuración, extracción y fiabilidad; se mantienen en un segundo plano las matrices extensas de compatibilidad por modelo, límites numéricos de funciones beta y catálogos de comandos que cambian entre versiones.

| Nivel | Qué contiene | Cómo utilizarlo |
|---|---|---|
| Núcleo de preparación | Los 30 objetivos y sus decisiones de diseño | Estudiar y practicar sin consultar apuntes |
| Implementación ilustrativa | JSON, YAML y Python comentados | Entender qué campo o control produce cada efecto |
| Matices actuales | Skills, forks, modo estricto y batch | Evitar memorizar simplificaciones incorrectas |
| Referencia de versión | Modelo concreto, proveedor, headers beta, límites y catálogo completo | Consultar la documentación del entorno al implementar |

Esta separación no significa que una pregunta no pueda incluir sintaxis o configuración. Debes reconocer los campos fundamentales que se explican aquí. Significa que no sustituimos comprensión arquitectónica por memorizar una matriz de lanzamientos que puede cambiar antes de tu examen.

### 13.7 Verificación de ejemplos y límites de esta edición

Los bloques de JSON de la guía se comprobaron sintácticamente. El cálculo con `Decimal` se ejecutó y el laboratorio complementario verifica casos simulados de bucle, autorización, ausencia de datos e idempotencia. Esas comprobaciones demuestran el comportamiento del ejemplo local; no prueban una integración real con Claude, un servidor MCP o un servicio de negocio.

Los fragmentos indicados como pseudocódigo o configuración conceptual enseñan responsabilidades. No deben confundirse con aplicaciones completas ni con una garantía de compatibilidad con cualquier versión del SDK. Las referencias enlazadas permiten comprobar la forma vigente al implementar.

La guía anterior se conserva como introducción y repaso. Esta edición amplía el desarrollo dentro de cada dominio y añade los 20 casos avanzados con análisis de todas las alternativas.
