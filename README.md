<p align="center">
  <img src="./imagenes/core_analytics_mcp_logo.jpg" width="800"><br>
</p>

**Desarrollado por: Msc. Yanet Cesaire Velazquez**

*Nota: Este repositorio es un portafolio de arquitectura y diseño de sistemas de IA. El código fuente es de propiedad privada de la autora.*

## 🧠 Visión Arquitectónica

**CoreAnalytics MCP** no es un simple chatbot sobre archivos, es un **motor analítico híbrido de ejecución local**. 
Ha sido diseñado para transformar la toma de decisiones ejecutivas mediante la desacoplación estricta entre 
el razonamiento semántico y el procesamiento de datos masivos, orquestados bajo el estándar abierto 
**Model Context Protocol (MCP)**. CoreAnalytics MCP resuelve los cuatro grandes retos de la analítica con IA en la empresa:
 **Privacidad, Costo Cero, Determinismo y Eficiencia de Memoria**.

• 🔒 **Privacidad Absoluta (100% On-Premise):** Ejecuta modelos cuantizados (Llama 3.1 8B) y análisis de sentimiento en español (RoBERTuito) íntegramente en hardware local, garantizando que datos financieros y de clientes nunca salgan de la infraestructura propia.

• 💸 **Costo Operativo Cero:** Elimina la dependencia de APIs propietarias de pago por token y plataformas low-code cerradas, maximizando el rendimiento sobre hardware estándar (16 GB de RAM) mediante carga bajo demanda (Lazy Loading).

• 🎯 **Determinismo y Precisión Matemática:** Evita las alucinaciones numéricas delegando los cruces relacionales (JOIN) y agregaciones de múltiples fuentes a **DuckDB** en memoria, reservando al LLM exclusivamente para la traducción de intención a SQL y la síntesis ejecutiva.

• ⚡ **Eficiencia de Contexto:** En lugar de inyectar miles de filas en la ventana del modelo, expone únicamente los esquemas dinámicos y KPIs consolidados hacia un **Cuadro de Mando Integral (Balanced Scorecard)** interactivo.

## ⚙️ Decisiones de Ingeniería Clave

• 🦆 **Por qué DuckDB como motor analítico (OLAP In-Process):** Se eligió DuckDB por ser una base de datos analítica columnar embebida (in-process) que corre directamente dentro del mismo proceso de Python sin requerir levantar servidores externos (como PostgreSQL o SQL Server). Su motor vectorizado permite cruzar las 10 tablas corporativas (JOIN), calcular agregaciones complejas (SUM, GROUP BY) e ingestar archivos CSV/Excel de forma nativa en milisegundos, eliminando el cuello de botella de memoria de Pandas.

• 🚫 **Prohibición estricta de inyectar datos crudos en el contexto del LLM:** Está terminantemente prohibido volcar el contenido completo de los 10 archivos Excel/CSV o tablas enteras dentro de la ventana de contexto del modelo. Hacerlo dispararía el consumo de memoria, degradaría la atención del LLM (Lost in the Middle) y provocaría alucinaciones numéricas. El modelo recibe **únicamente el mapa de esquemas** (nombres de tablas y columnas) y delega todo el filtrado y cálculo pesado a **DuckDB**.

• 🔄 **Bucle de auto-corrección inspirado en LangGraph (en Python puro):** Se implementó una máquina de estados cíclica ligera sin depender de frameworks pesados o "cajas negras". Si el modelo genera una consulta SQL con errores de sintaxis o nombres de columnas, DuckDB captura la excepción y la devuelve al historial del agente; en la siguiente iteración del ciclo, **Llama 3.1** lee el diagnóstico exacto, reescribe el SQL corregido y lo re-ejecuta de forma autónoma antes de responder.

• 🧩 **Orquestación directa sobre MCP sin plataformas low-code:** Se descartaron herramientas visuales cerradas en favor del SDK oficial de Model Context Protocol (MCP) vía stdio. Esto garantiza trazabilidad total sobre cada llamada a herramientas y control determinista del flujo de ejecución.

• 🧠 **Gestión estricta de RAM mediante Carga Perezosa (Lazy Loading):** Diseñado para operar con fluidez en hardware estándar de 16 GB de RAM. El modelo principal (Meta-Llama-3.1-8B-Instruct_Q4_K_M.gguf) permanece residente en memoria (~5.5 GB), mientras que el modelo de NLP en español (RoBERTuito) se instancia bajo demanda solo cuando se invoca la auditoría de sentimiento, acompañándose de un truncamiento seguro de resultados (LIMIT 50) para proteger los 8.192 tokens de contexto.

• 🛡️ **Desacoplamiento entre consultas dinámicas y reglas de negocio:** Las métricas críticas del Cuadro de Mando Integral (Balanced Scorecard) y los análisis de riesgo legal se encapsulan como herramientas MCP auditables (get_real_scorecard, analyze_debt_and_sentiment) con consultas parametrizadas, mientras que execute_sql queda libre para la exploración ad-hoc mediante lenguaje natural.

• 🧩 **Orquestación directa sobre MCP sin plataformas low-code:** Se descartaron herramientas visuales cerradas en favor del SDK oficial de **Model Context Protocol (MCP) vía stdio**. Esto garantiza trazabilidad total sobre cada llamada a herramientas y control determinista del flujo de ejecución.

• 🧠 **Gestión estricta de RAM mediante Carga Perezosa (Lazy Loading):** Diseñado para operar con fluidez en hardware estándar de **16 GB de RAM**. El modelo principal (Meta-Llama-3.1-8B-Instruct_Q4_K_M.gguf) permanece residente en memoria (~5.5 GB), mientras que el modelo de NLP en español (RoBERTuito) se instancia bajo demanda solo cuando se invoca la auditoría de sentimiento, acompañándose de un truncamiento seguro de resultados (LIMIT 50) para proteger los 8.192 tokens de contexto.

• 🛡️ **Desacoplamiento entre consultas dinámicas y reglas de negocio:** Las métricas críticas del Cuadro de Mando Integral (Balanced Scorecard) y los análisis de riesgo legal se encapsulan como herramientas MCP auditables (get_real_scorecard, analyze_debt_and_sentiment) con consultas parametrizadas, mientras que execute_sql queda libre para la exploración ad-hoc mediante lenguaje natural.


## 💡 Preguntas y Respuestas Clave de Arquitectura (FAQ Técnico)

**1. ¿Por qué no usar un sistema RAG tradicional (embeddings y búsqueda vectorial) sobre los 10 archivos Excel?**

**Respuesta:** Porque el RAG vectorial está diseñado para buscar similitud semántica en texto no estructurado, pero falla gravemente en operaciones matemáticas y relacionales. Si le pedís a una base vectorial que sume facturas pendientes por país o cruce 4 tablas mediante JOIN, va a recuperar fragmentos parciales y alucinar los totales. Al usar **DuckDB + SQL**, garantizamos precisión matemática determinista al 100%, reservando los modelos de lenguaje únicamente para traducir la intención del usuario a código SQL y analizar las quejas escritas.

**2. ¿Cómo logra un modelo cuantizado de 8B (Llama 3.1 Q4_K_M) no inventar columnas ni equivocarse en los cruces complejos?**

**Respuesta:** Mediante tres mecanismos combinados: primero, al iniciar la sesión, el servidor MCP extrae dinámicamente el esquema exacto de DuckDB y se lo inyecta en el system prompt junto con un glosario corto de negocio; segundo, se opera con temperatura baja (0.1) para maximizar el determinismo; y tercero, cuenta con un **bucle de auto-corrección** donde, si DuckDB rechaza una consulta por sintaxis, el modelo lee el mensaje de error exacto y reescribe el SQL antes de contestar.

**3. ¿Por qué combinar Llama 3.1 con RoBERTuito en lugar de pedirle al propio Llama que clasifique el sentimiento de los reclamos?**

**Respuesta:** Por especialización y eficiencia de contexto. Pasar cientos de transcripciones de reclamos a través de un LLM generativo consume miles de tokens y ralentiza la respuesta en CPU/GPU local. Al delegar esa tarea a **RoBERTuito** (pysentimiento/robertuito-sentiment-analysis), un encoder especializado en español de apenas ~435 MB, obtenemos clasificación de sentimiento con puntaje de confianza probabilístico en milisegundos, permitiendo filtrar solo los casos de **riesgo de litigio ALTO** antes de que Llama redacte el informe ejecutivo.

**4. ¿Cómo se evita que el sistema colapse la memoria en una laptop estándar de 16 GB de RAM?**

**Respuesta:** Aplicando ingeniería estricta de recursos en tres frentes: (1) se eliminó Pandas por completo ingiriendo los datos de forma columnar directamente en DuckDB; (2) el modelo generativo se cachea en memoria una sola vez (@st.cache_resource) mientras que el modelo de sentimiento utiliza **Carga Perezosa (Lazy Loading)**, ocupando 0 MB hasta el instante en que se invoca; y (3) el servidor MCP aplica un truncamiento automático (LIMIT 50) en las consultas abiertas para evitar desbordar los 8.192 tokens de contexto.

**5. ¿Qué ventaja real aporta usar Model Context Protocol (MCP) en un entorno 100% local?**

**Respuesta:** Desacopla por completo los datos de la interfaz y del modelo de IA. Toda la lógica de acceso a DuckDB, seguridad SQL y ejecución de NLP vive encapsulada en mi_servidor_mcp.py. Esto permite que exactamente el mismo motor alimente hoy una consola en Python puro, un tablero web en Streamlit o, a futuro, cualquier cliente compatible con MCP (como Claude Desktop o un orquestador multi-agente) sin reescribir una sola línea de acceso a datos.

**6. ¿En qué momento este diseño en Python puro debería migrar hacia LangGraph o FastAPI?**

**Respuesta:** El bucle cíclico actual en Python puro es óptimo para un analista local de baja latencia sin cajas negras. La migración a **LangGraph** se justificaría únicamente si el proyecto escalara a flujos multi-agente complejos que requieran persistencia de sesiones en base de datos (Checkpointing) o pausas obligatorias de aprobación humana (Human-in-the-loop) antes de modificar registros; mientras que **FastAPI** se sumaría si múltiples usuarios concurrentes necesitaran consultar el modelo local mediante colas asíncronas.

## 🏛️ CoreAnalytics MCP: Arquitectura de Inteligencia Analítica Local

He diseñado y desarrollado un motor analítico híbrido de ejecución 100% local, capaz de unificar el análisis relacional estructurado **(SQL en DuckDB)**, la clasificación semántica de riesgo en español **(NLP con RoBERTuito)** y la síntesis ejecutiva (Llama 3.1 8B) bajo el estándar abierto **Model Context Protocol (MCP)**. La arquitectura está cimentada en principios estrictos de eficiencia de memoria, determinismo matemático y costo operativo cero. A continuación, se detalla el desglose técnico organizado por sus cinco capas de valor:

**1. 🧠 Capa de Inteligencia y Herramientas Especializadas (MCP Tools)**

CoreAnalytics MCP desacopla el razonamiento lingüístico del cálculo pesado mediante herramientas especializadas expuestas por el servidor MCP:

• 📊 **SQL Data Expert (execute_sql):** Motor de generación dinámica de consultas analíticas sobre 10 tablas corporativas, capaz de armar cruces relacionales (INNER JOIN / LEFT JOIN), agregaciones financieras y cálculos aritméticos con capacidad de **Self-Healing** (auto-corrección de sintaxis ante errores de DuckDB).

• 🎯 **Balanced Scorecard Engine (get_real_scorecard):** Evaluador ejecutivo determinista que consolida en tiempo real las cuatro perspectivas estratégicas (Financiera, Clientes, Procesos Internos y Riesgo/Control) calculando semáforos operativos (VERDE, AMARILLO, ROJO) directamente desde los orígenes de datos.

• ⚖️ **Legal & Sentiment Risk Auditor (analyze_debt_and_sentiment):** Pipeline híbrido que cruza facturas impagas con reclamos abiertos en DuckDB y aplica el modelo **RoBERTuito** (pysentimiento/robertuito-sentiment-analysis) para detectar polaridad negativa (NEG) y clasificar el riesgo de litigio (ALTO / MODERADO) con puntaje de confianza probabilístico.

• 🗺️ **Dynamic Schema Mapper (list_available_tables):** Inspector de metadatos que extrae en tiempo real los nombres de tablas, tipos de datos y valores de ejemplo reales (SELECT DISTINCT) para anclar el contexto del modelo y evitar alucinaciones de columnas.


2. 🏗️ Capa de Orquestación y Razonamiento: El Cerebro Local

El control central coordina el flujo entre el lenguaje natural y la ejecución de herramientas sin depender de frameworks "caja negra":
• 🤖 Orquestador Agéntico en Python Puro: Bucle cíclico de razonamiento (inspirado en máquinas de estados tipo LangGraph) construido directamente sobre el SDK oficial de mcp y llama-cpp-python, operando con el modelo cuantizado Meta-Llama-3.1-8B-Instruct_Q4_K_M.gguf.
• 🔄 Auto-Corrección Autónoma (Self-Healing Loop): Ante cualquier fallo de sintaxis o de nomenclatura SQL, DuckDB devuelve el diagnóstico exacto al historial de mensajes; el agente lee su propio error, reescribe la consulta y reintenta la ejecución antes de emitir una respuesta.
• 🧭 Enrutamiento Híbrido Inteligente: Combina el enrutamiento determinista para consultas ejecutivas críticas (Balanced Scorecard) con Function Calling dinámico (tool_choice="auto") para exploración abierta y auditoría de sentimiento.

3. 🦆 Capa de Datos y Motor Analítico (Zero-Overhead OLAP)

Diseñada para procesar múltiples fuentes corporativas sin cuellos de botella de memoria:
• ⚡ DuckDB In-Process (Cero Pandas): Ingesta nativa en memoria RAM de los 10 archivos corporativos (Ventas, CRM, Logística, Inventario, Reclamos, Presupuesto CapEx/OpEx, RRHH, Proveedores, Marketing y Auditoría) mediante read_csv_auto y st_read, eliminando la sobrecarga de DataFrames intermedios.
• 🚫 Contexto Protegido (Zero Data-Dumping): Prohibición arquitectónica de inyectar filas crudas en la ventana de contexto del LLM; únicamente viajan los esquemas de metadatos y los resultados agregados (con truncamiento seguro a 50 filas máximo).

4. 💰 Capa de Eficiencia de Recursos y Privacidad (Local FinOps)

Optimización extrema para operar con fluidez en hardware estándar (16 GB de RAM) sin costos de nube:
• 💸 Costo Operativo Cero & Soberanía de Datos: Al correr 100% on-premise (sin APIs externas de pago por token), garantiza privacidad total sobre información financiera sensible y elimina costos recurrentes de inferencia.
• 🧠 Gestión Inteligente de Memoria (Lazy Loading & Caching): El modelo principal Llama 3.1 se instancia una única vez en memoria mediante @st.cache_resource, mientras que RoBERTuito (~435 MB) utiliza carga perezosa bajo demanda, ocupando 0 MB de RAM hasta el instante en que se solicita un análisis de sentimiento.
• 🛡️ Blindaje Parametrizado: Validación estricta de entradas en las herramientas MCP y uso de consultas parametrizadas (?) para evitar inyecciones SQL o filtros malformados generados por el LLM.

5. 🎨 Interfaz Ejecutiva (Control Plane en Streamlit)

Experiencia visual interactiva orientada a la toma de decisiones de directorio:
• 🚦 Dashboard de Cuadro de Mando Integral: Visualización inmediata de KPIs clave con indicadores de semáforo en tiempo real.
• 📈 Analítica Visual Dinámica: Gráficos interactivos generados con Plotly (facturación por país y distribución de cartera por estado de pago).
• 🎛️ Simulador Financiero What-If & Exportación: Controles deslizantes interactivos para proyectar escenarios de recupero de deuda y crecimiento de ventas recalculando el semáforo financiero al instante, junto con exportación directa de KPIs a CSV.
• 💬 Asesor Ejecutivo Integrado: Chat conversacional con trazabilidad visible de las consultas SQL ejecutadas y del motor NLP activado.


💼 Resumen de Competencias Validadas:

CoreAnalytics MCP demuestra mi capacidad técnica para:
1. Diseñar Arquitecturas Agénticas Desacopladas: Implementación real del estándar Model Context Protocol (MCP) conectando motores analíticos con modelos locales.
2. Optimizar Inferencia en Hardware Restringido: Ejecución fluida de LLMs cuantizados (.gguf) y modelos NLP especializados en 16 GB de RAM mediante Lazy Loading y caching.
3. Garantizar Determinismo en Analítica con IA: Eliminación de alucinaciones numéricas mediante DuckDB como fuente única de verdad y bucles de auto-corrección SQL.
4. Construir Productos de Datos End-to-End: Desde la ingesta de múltiples fuentes crudas hasta un tablero ejecutivo interactivo con simulación financiera en Streamlit y Plotly.




