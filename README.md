# AnA-lisis-de-Criptomonedas-con-la-API-de-Binance
# Proyecto de Scraping y Análisis de Datos de Binance

## 📌 Descripción
Este proyecto implementa un proceso de **extracción, transformación y análisis de datos financieros** provenientes de la API pública de Binance.  
El objetivo principal es obtener información histórica de precios y volúmenes de criptomonedas, procesarla en **Python** y generar un análisis comparativo entre **Bitcoin (BTC)** y **Ethereum (ETH)**.  

Se desarrolló un flujo completo que incluye:
- Conexión a la API de Binance y obtención de datos en formato JSON.  
- Limpieza, estructuración y transformación de los datos con **pandas**.  
- Integración de múltiples criptomonedas en un único **DataFrame comparativo**.  
- Exportación de resultados en formato **CSV**.  
- Exploración y análisis descriptivo de los datos.  
- Visualizaciones con **matplotlib** para comparación de precios y volúmenes.  
- Cálculo de retornos diarios y análisis de correlación entre activos.  

---

## 🛠️ Tecnologías utilizadas
- **Python 3.x**
- **requests** → conexión con la API de Binance.  
- **pandas** → manipulación y análisis de datos.  
- **matplotlib** → visualización de series temporales y volúmenes.  

---

## 🚀 Uso
1. Clonar el repositorio:  
   ```bash
   git clone https://github.com/usuario/proyecto-binance-scraping.git
   cd proyecto-binance-scraping
