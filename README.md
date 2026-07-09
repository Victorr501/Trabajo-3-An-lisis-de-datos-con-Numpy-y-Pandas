# Análisis de Rendimiento de Tiendas - RetailNow

Este proyecto contiene un análisis detallado del rendimiento de las diferentes sucursales de la cadena de tiendas minoristas **RetailNow**. A través del procesamiento de datos de ventas, inventarios y satisfacción del cliente, el objetivo es proporcionar a la dirección información clave (insights) para la toma de decisiones estratégicas.

## Estructura del Proyecto

El repositorio está compuesto por los siguientes archivos principales:

* **`analisis_red_tiendas.ipynb`**: Archivo principal (Jupyter Notebook) que contiene todo el código Python, análisis exploratorio, cálculos estadísticos y conclusiones.
* **`sales.csv`**: Base de datos con los registros de ventas (cantidad, precio unitario).
* **`inventories.csv`**: Base de datos con el stock disponible de cada producto por sucursal.
* **`satisfaction.csv`**: Base de datos con las métricas de satisfacción del cliente por sucursal.
* **`README.md`**: Documentación del proyecto.

## Tecnologías Utilizadas

* **Lenguaje:** Python 3.x
* **Librerías principales:** * `Pandas` (Limpieza, exploración, manipulación de DataFrames y cálculos de métricas).
  * `Numpy` (Cálculos estadísticos avanzados y simulación de datos aleatorios).
* **Entorno:** Visual Studio Code con extensión de Jupyter.

## Características y Análisis Realizado

El notebook está dividido en distintas fases de análisis según los requerimientos de RetailNow:

1. **Limpieza de Datos:** Eliminación de valores nulos para garantizar la integridad del análisis.
2. **Exploración de Ventas:** Cálculo de ingresos totales por tienda y generación de resúmenes estadísticos (media, desviación, cuartiles).
3. **Análisis de Inventarios:** * Cálculo de la **rotación de inventario** (Ventas / Stock).
   * Identificación y filtrado de sucursales con niveles críticos de stock (rotación < 10%).
4. **Satisfacción del Cliente:** Cruce de datos financieros con la percepción del cliente para filtrar tiendas con satisfacción inferior al 60% y proponer recomendaciones estratégicas.
5. **Simulación Estadística:** Uso de `Numpy` para calcular la mediana y desviación estándar exacta de las