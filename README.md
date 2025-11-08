# Alura Store Latam - Análisis de Rendimiento de Tiendas

Este proyecto es la solución al primer Challenge de Data Science de Alura Latam. El objetivo principal es analizar los datos de ventas, rendimiento y reseñas de las cuatro sucursales de la cadena "Alura Store" para identificar la tienda menos eficiente y presentar una recomendación de negocio.

El análisis completo y el informe final se encuentran en el notebook: `AluraStoreLatam.ipynb`.

## Objetivo del Desafío

Ayudar al Sr. Juan, dueño de la cadena, a decidir **qué tienda debe vender** para financiar un nuevo emprendimiento. La decisión se basará en un análisis de datos para identificar la sucursal "menos eficiente".

---

## Análisis Realizado

Para determinar la tienda con el rendimiento más bajo, se analizaron y compararon las siguientes métricas clave para cada una de las 4 tiendas:

1.  **Análisis de Facturación:** Cálculo del ingreso total por ventas.
2.  **Ventas por Categoría:** Conteo de productos vendidos por categoría para entender la mezcla de productos.
3.  **Calificación Promedio:** Cálculo de la media de las calificaciones de los clientes (1-5 estrellas) para medir la satisfacción.
4.  **Productos Más y Menos Vendidos:** Identificación de los productos con mayor y menor volumen de ventas en cada sucursal.
5.  **Costo de Envío Promedio:** Cálculo del costo de envío promedio que pagan los clientes.

---

## Visualizaciones

Se generaron 3 tipos de gráficos diferentes (como lo pedía el desafío) para visualizar las métricas clave y facilitar la toma de decisiones:

1.  **Gráfico de Barras Horizontales:** Para comparar el **Ingreso Total** entre tiendas.
2.  **Gráfico de Columnas (Barras Verticales):** Para comparar la **Calificación Media** de los clientes.
3.  **Gráficos Circulares (tipo Dona):** Para mostrar la **Distribución de Ventas por Categoría** interna de cada tienda.

---

## Conclusión y Recomendación

Basado en el análisis de los datos:

* **Recomendación:** **Vender la Tienda 4.**

* **Justificación:** Aunque todas las tiendas muestran una excelente y muy similar calificación de clientes (todas alrededor de 4.0 estrellas), la **Tienda 4 es la que genera los ingresos más bajos** ($1,038M). Queda significativamente por detrás de la líder (Tienda 1 con $1,150M), y su bajo costo de envío ($23,459, el más barato) no parece ser un incentivo suficiente para compensar su bajo volumen de ventas.

---

## Tecnologías Utilizadas

Este análisis se realizó integramente en Python. Las principales bibliotecas utilizadas son:

* **Pandas:** Para la carga, manipulación y análisis de los datos.
* **Matplotlib:** Para la generación de todas las visualizaciones.
* **Jupyter / Google Colab:** Como entorno de trabajo interactivo para el análisis.

---

## Cómo Ejecutar el Proyecto

1.  **Clonar el Repositorio:**
    ```bash
    git clone [https://github.com/Triplerush/challenge2-alura-store-analisis.git]
    cd [challenge2-alura-store-analisis]
    ```

2.  **Instalar Dependencias:**
    Si se ejecuta localmente, se recomienda tener un entorno virtual y las bibliotecas necesarias:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Ejecutar el Notebook:**
    El archivo principal es `AluraStoreLatam.ipynb`.
    * **En Google Colab:** Simplemente abre el archivo `.ipynb` y ejecuta todas las celdas en orden.
    * **Localmente:** Inicia Jupyter Lab:
        ```bash
        jupyter lab
        ```
    * Abre `AluraStoreLatam.ipynb` y ejecuta todas las celdas de arriba hacia abajo.

    El notebook carga los datos directamente desde las URLs públicas de GitHub, por lo que no se requiere descargar los archivos CSV por separado.