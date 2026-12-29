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