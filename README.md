🚀 Predicción de Logística Inversa y Optimización de Retail

📌 Visión General
Este repositorio contiene un sistema de inteligencia predictiva diseñado para reducir los costos operativos asociados a las devoluciones de productos (logística inversa). Utilizando técnicas avanzadas de Machine Learning, identificamos no solo qué pedidos tienen mayor riesgo de retorno, sino por qué está ocurriendo, permitiendo a los gerentes regionales tomar decisiones proactivas.

📊 El Problema de Negocio
Las devoluciones representan una pérdida directa en margen de ganancia y costos logísticos adicionales.

Objetivo: Predecir pedidos con alta probabilidad de devolución antes de que ocurra el impacto financiero.
KPI Principal: Tasa de Devolución (Target: < 5%).
Estado Actual: 6.00% global, con puntos críticos detectados del 13.01%.

🏗️ Arquitectura de Datos

El análisis se nutre de un ecosistema de datos integrado por tres fuentes principales:
Compras: Histórico de transacciones, ventas, descuentos y cantidades.
Devoluciones: Registro de pedidos retornados (nuestra variable objetivo).
Personas: Estructura organizacional (Gerentes regionales responsables).

🛠️ Stack Tecnológico

Lenguaje: Python 3.11+
Manipulación de Datos: Pandas, NumPy.
Modelado Predictivo: XGBoost (Extreme Gradient Boosting).
Explicabilidad de IA: SHAP (Shapley Additive Explanations).
Visualización: Seaborn y Matplotlib.

🧠 Metodología y Modelo

Se implementó un modelo de clasificación binaria con XGBoost, ajustado para manejar el desbalance de clases (solo el 6% de los pedidos son devoluciones).
Factores Críticos de Riesgo (Insights de SHAP)
Gracias al uso de valores SHAP, determinamos que el riesgo de devolución se dispara principalmente por:
Margen de Ganancia: Pedidos con ganancias anomalas o muy bajas.
Volumen de Ventas: Existe una correlación directa entre el tamaño del pedido y el riesgo de retorno.
Factor Regional: La región Norte presenta un comportamiento atípico que requiere auditoría operativa.

🚀 Roadmap del Proyecto

Este repositorio es parte de una solución integral que incluirá:

Fase 1: XGBoost - Predicción de devoluciones (Actual).
Fase 2: K-Means - Segmentación de clientes por comportamiento de compra.
Fase 3: Prophet - Pronóstico de demanda estacional.
Fase 4: Red Neuronal - Modelo de retención de clientes (Churn).

💻 Instalación y Uso

Clonar el repositorio:
code
git clone https://github.com/tu-usuario/proyecto-analitica-retail.git

Preparar el entorno:
python -m venv venv
source venv/bin/activate  # En Windows: .\venv\Scripts\activate
pip install -r requirements.txt

Ejecutar el análisis:
Explora el notebook detallado en notebooks/analisis_devoluciones.ipynb.