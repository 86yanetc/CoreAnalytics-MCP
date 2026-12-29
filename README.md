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




