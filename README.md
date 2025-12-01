# 📞 Detección de Operadores Ineficaces — CallMeMaybe

## 👋 Descripción del Proyecto

🎯 **Objetivo:**  
Identificar operadores ineficaces en el servicio de atención telefónica de **CallMeMaybe** mediante análisis exploratorio, métricas de desempeño y pruebas estadísticas para mejorar la eficiencia operativa y la experiencia del cliente.

Este proyecto analiza más de **53,000 registros de llamadas** y evalúa el desempeño de **1,092 operadores** entre agosto y noviembre de 2019, usando métricas cuantificables como:

- 📉 Tasa de llamadas perdidas  
- ⏱️ Tiempo promedio de espera  
- 📞 Actividad saliente  
- 📊 Ranking de ineficacia  
- 📈 Pruebas estadísticas

## 🛠️ Herramientas Utilizadas

🔧 Tecnologías y librerías:

- 🐍 Python  
- 📊 Pandas  
- 🔢 NumPy  
- 📉 Matplotlib  
- 📐 Scikit-learn  
- 📊 SciPy  
- 📒 Jupyter Notebook  
- 🧹 Limpieza de datos  
- 📈 Análisis exploratorio de datos (EDA)  
- 📊 Métricas de desempeño  
- 🧠 Pruebas de hipótesis estadísticas

## ❓ Preguntas que responde el proyecto

📍 Análisis de usuarios
👥 ¿Cuántos usuarios activos diarios, semanales y mensuales existen (DAU / WAU / MAU)?
🔄 ¿Con qué frecuencia regresan los usuarios a la aplicación?
⏱️ ¿Cuál es la duración promedio de las sesiones?
📍 Análisis de marketing
📢 ¿Qué fuentes de adquisición atraen más usuarios?
💰 ¿Cuáles son más rentables?
📉 ¿Cuáles generan pérdidas?
⚖️ ¿Qué fuente tiene mejor razón costo / beneficio?
📍 Análisis financiero
💵 ¿Cuál es el CAC por fuente?
📈 ¿Cuál es el LTV de cada cohorte?
📊 ¿Qué tan efectivo es cada canal según su ROMI?

## 📂 Dataset

Se trabajó con dos archivos:

### telecom_dataset_new.csv
Registros de llamadas.

### telecom_clients.csv
Información de clientes y planes tarifarios.

## 🔍 Metodología aplicada

🧹 1. Preprocesamiento de datos

✔ Corrección de formatos de fecha
✔ Eliminación de duplicados
✔ Manejo de valores nulos
✔ Revisión de consistencia

👣 2. Análisis del recorrido del usuario

✔ Cálculo de DAU / WAU / MAU
✔ Medición de duración de sesiones
✔ Análisis de recurrencia

💳 3. Análisis de ventas

✔ Ingreso promedio por pedido
✔ Pedidos por usuario
✔ LTV por cohorte

📐 4. Pruebas financieras

✔ Cálculo de CAC
✔ ROMI por fuente
✔ Comparación de rentabilidad

📊 5. Visualización

✔ Gráficas de tendencia
✔ Barras comparativas
✔ Heatmaps de cohortes
✔ Tablas de métricas clave

## ✅ Principales conclusiones 

📌 Comportamiento del usuario

🔄 El 16% de los usuarios regresa semanalmente.
📆 Solo el 4% vuelve mensualmente → falta de retención.
🛒 El tamaño promedio de compra es de $5 USD.
🎄 Diciembre presenta aumento notable por promociones.

📌 Marketing y costos

🥇 Las fuentes más rentables son 1, 5 y 9.
🎯 La fuente 1 genera alto volumen con bajo costo.
📉 Las fuentes 7, 9 y 10 tienen bajo desempeño financiero.

## 🚀 Recomendaciones estratégicas

✅ Aumentar inversión en la fuente 1
🚫 Detener campañas de las fuentes 7, 9 y 10
📉 Reducir presupuesto de la fuente 3
📬 Crear campañas de retención
📢 Probar mensajes con A/B Testing
🎯 Enfocar recursos en cohortes con mayor retorno

## 📁 Diccionario de datos

📋 Tabla visits
🆔 uid: ID del usuario
📱 device: tipo de dispositivo
⏰ start_ts: inicio de sesión
⏹️ end_ts: término de sesión
📢 source_id: fuente de adquisición

🔮 Próximos pasos 

🧠 Modelos predictivos de LTV
📊 Atribución multi-canal
🎯 Optimización con testing estadístico
🤖 Automatización de reportes

## ✨ Autor

👩‍💻 Yessid Diaz
📧 yezzidiaz.95@gmail.com

📍 Data Analyst | Marketing Analytics | Python | SQL

