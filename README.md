# Análisis de Criptomonedas con la API de Binance

## 📌 Descripción

Este proyecto implementa un proceso de extracción, transformación y análisis de datos financieros provenientes de la API pública de Binance. El objetivo principal es obtener información histórica de precios y volúmenes de criptomonedas, procesarla en Python y generar un análisis comparativo entre Bitcoin (BTC) y Ethereum (ETH).

Se desarrolló un flujo completo que incluye:
- Conexión a la API de Binance y obtención de datos en formato JSON.
- Limpieza, estructuración y transformación de los datos con pandas.
- Integración de múltiples criptomonedas en un único DataFrame comparativo.
- Exportación de resultados en formato CSV.
- Exploración y análisis descriptivo de los datos.
- Visualizaciones con matplotlib para comparación de precios y volúmenes.
- Cálculo de retornos diarios y análisis de correlación entre activos.

Este proyecto fue creado como parte de mi portfolio para ingresar al mundo IT, enfocado en habilidades de scraping, procesamiento de datos y visualización. Última actualización: 01:21 PM -03, jueves 11 de septiembre de 2025.

## 🛠️ Tecnologías Utilizadas

- **Lenguaje**: Python 3.x
- **Librerías**:
  - `requests`: Para conectar con la API de Binance.
  - `pandas`: Para manipulación y análisis de datos.
  - `matplotlib`: Para visualización de series temporales y volúmenes.
- **API**: Binance Data API (gratuita, sin clave requerida para endpoints públicos).

## 🚀 Uso

1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/AllEndsours/Ana-lisis-de-Criptomonedas-con-la-API-de-Binance.git
   cd An-lisis-de-Criptomonedas-con-la-API-de-Binance

Instalar las dependencias:
Ejecuta el siguiente comando para instalar las librerías necesarias:
textpip install -r requirements.txt

Ejecutar el script:
textpython crypto_comparativo.py


Notas:

El script obtendrá los últimos 30 días de datos diarios para BTCUSDT y ETHUSDT por defecto.
Los resultados se guardarán en crypto_comparativo.csv y crypto_comparativo_analizado.csv, y se mostrarán gráficos automáticamente.
Puedes personalizar el script editando los parámetros como symbol, interval o limit dentro del código.

---

## 🚀 Uso
1. Clonar el repositorio:  
   ```bash
   git clone https://github.com/AllEndsours/An-lisis-de-Criptomonedas-con-la-API-de-Binance.git
   cd proyecto-binance-scraping
