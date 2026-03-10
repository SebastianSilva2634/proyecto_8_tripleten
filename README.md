Análisis de Zuber: Impacto del Clima en el Servicio de Viajes 🚕⛈️
📌 Contexto del Proyecto
Zuber es una nueva empresa de viajes compartidos que se está lanzando en Chicago. El objetivo de este proyecto es encontrar patrones en la información disponible para comprender las preferencias de los pasajeros y el impacto de factores externos (específicamente el clima) en los viajes.

Este análisis es fundamental para que la empresa pueda optimizar sus algoritmos de tiempos estimados de llegada (ETA) y ajustar sus estrategias de precios dinámicos.

🛠️ Herramientas y Tecnologías
SQL: Extracción de datos de competidores, clima y duración de viajes desde una base de datos relacional.

Python (Pandas, NumPy): Limpieza, procesamiento y análisis exploratorio de datos.

Análisis Estadístico (SciPy): Ejecución de pruebas de hipótesis para validar resultados.

Matplotlib & Seaborn: Visualización de los barrios con más demanda y principales empresas.

🧬 Metodología y Análisis
1. Análisis de Competencia y Barrios
Se identificaron las empresas con mayor número de viajes y los barrios donde terminan la mayoría de los trayectos.

Hallazgo: Se detectaron los 10 barrios principales (como Loop y River North) que concentran la demanda, permitiendo enfocar los esfuerzos logísticos.

2. Prueba de Hipótesis Estadísticas
Se analizó la hipótesis: "La duración promedio de los viajes desde el Loop hasta el Aeropuerto Internacional O'Hare cambia los sábados lluviosos".

Prueba utilizada: T-test para muestras independientes.

Valor p (p-value): El resultado fue menor al nivel de significancia (0.05).

📈 Conclusiones Principales
Impacto Climático: Se rechazó la hipótesis nula, confirmando que las condiciones climáticas afectan significativamente la duración de los viajes. Los sábados lluviosos los viajes son, en promedio, más largos.

Estrategia de Negocio: Se recomendó a Zuber implementar un sistema de alertas para conductores en días de mal clima y ajustar la tarifa base cuando las condiciones meteorológicas complican el tráfico hacia el aeropuerto.

📂 Estructura del Repositorio
zuber_analysis.ipynb: Notebook con el código completo en Python y las pruebas estadísticas.

datasets/: (Opcional) Carpeta con los datos procesados.

README.md: Descripción del proyecto.

Autor: Sebastian Silva Morales
Contacto: LinkedIn | naitsabessilva@gmail.com
