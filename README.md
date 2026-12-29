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