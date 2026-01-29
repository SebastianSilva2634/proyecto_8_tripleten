# 🚕 Análisis de Zuber: Impacto del Clima en los Viajes (Chicago)

Este proyecto forma parte de mi formación como **Analista de Datos**. En él, trabajo con datos de **Zuber**, una nueva empresa de viajes compartidos que se lanza en Chicago. El objetivo es encontrar patrones en la información de los pasajeros y comprender el impacto de factores externos, como el clima, en la frecuencia y duración de los viajes.

## 🎯 Objetivos del Proyecto
* Analizar los datos de competidores y destinos populares en Chicago.
* Probar la hipótesis estadística sobre el impacto del clima lluvioso en la duración de los viajes desde el "Loop" hasta el Aeropuerto Internacional O'Hare.

## 🛠️ Herramientas Utilizadas
* **Lenguaje:** Python 3
* **Librerías:** * `Pandas`: Limpieza y manipulación de datos.
    * `Matplotlib` & `Seaborn`: Creación de visualizaciones.
    * `SciPy`: Pruebas de hipótesis estadísticas.

## 📊 Análisis Realizado

### 1. Análisis de Competencia y Destinos
Identifiqué las empresas de taxis más populares y los barrios donde los viajes terminan con mayor frecuencia.
* **Hallazgo:** La empresa "Flash Cab" domina el mercado con una diferencia considerable de viajes.
* **Destinos:** El barrio **Loop** es el destino principal, lo que refleja la importancia del centro financiero y turístico de la ciudad.

### 2. Prueba de Hipótesis Estadística
Evalué si la duración promedio de los viajes desde el Loop hasta el Aeropuerto O'Hare cambia los sábados lluviosos.
* **Hipótesis Nula (H0):** La duración promedio de los viajes es igual en días lluviosos y despejados.
* **Hipótesis Alternativa (H1):** La duración promedio de los viajes cambia cuando llueve.
* **Resultado:** Se rechazó la Hipótesis Nula (p-value < 0.05).

## 💡 Conclusiones de Negocio
1.  **Clima y Operaciones:** Existe una diferencia significativa en la duración de los viajes cuando llueve. Esto sugiere que Zuber debe implementar algoritmos de **ETA (Tiempo Estimado de Llegada)** más flexibles para días con mal clima.
2.  **Estrategia de Mercado:** Dado el alto volumen de viajes en el Loop, se recomienda concentrar la disponibilidad de conductores en esta zona durante las horas pico de oficina y fines de semana.
3.  **Tarifas Dinámicas:** Los resultados justifican una estrategia de precios dinámicos los sábados lluviosos, compensando a los conductores por el incremento en el tiempo de traslado hacia el aeropuerto.

---
## 👤 Contacto
* **LinkedIn:** [linkedin.com/in/sebastian-silva-data](https://www.linkedin.com/in/sebastian-silva-data)
* **Email:** naitsabessilva@gmail.com