# Trabajo académico final: análisis de datos industriales con Google Colab, Pandas y SQLite

**Universidad Técnica Particular de Loja (UTPL)**  
**Programa:** Maestría en Inteligencia Artificial Aplicada  
**Asignatura:** Herramientas para Inteligencia Artificial

**Integrantes:**
- Carlos Pacheco Arenas
- Mauricio Valer Campos

**Fecha:** Noviembre de 2026

---

## 1. Introducción

El presente trabajo desarrolla un flujo de análisis de datos industriales mediante Google Colab y herramientas de software libre. El objetivo es demostrar el uso de información en dos formatos de almacenamiento: un archivo CSV y una base de datos relacional SQLite, junto con consultas SQL, manipulación mediante Pandas y visualizaciones con Matplotlib.

Se emplea el *AI4I 2020 Predictive Maintenance Dataset*, un conjunto de datos sintético de libre acceso relacionado con condiciones de operación y registros de falla de maquinaria industrial. El proyecto se documenta mediante un notebook reproducible y sus archivos se publican en GitHub.

## 2. Marco teórico de las tecnologías y librerías utilizadas

### 2.1. Google Colab
Google Colab permite ejecutar cuadernos Jupyter en un entorno alojado en la nube y facilita compartir el desarrollo con otros integrantes del grupo. Su uso evita depender de una instalación local de Python.

### 2.2. Python y Pandas
Python es el lenguaje de programación utilizado. La biblioteca Pandas permite cargar archivos CSV en estructuras `DataFrame`, consultar bases SQL mediante `read_sql_query`, agrupar registros con `groupby` y exportar resultados con `to_csv`.

### 2.3. SQLite
SQLite es un motor de base de datos relacional que almacena la información en un archivo local. En el proyecto se crearon las tablas `maquinas` y `operaciones`, relacionadas por el identificador `UDI`, y se utilizó `INNER JOIN` para consultar ambas entidades.

### 2.4. Matplotlib
Matplotlib es una biblioteca de visualización que permite representar distribuciones de frecuencia, proporciones entre grupos y relaciones entre variables mediante gráficos de barras, histogramas y diagramas de dispersión.

### 2.5. GitHub
GitHub se emplea como repositorio de los archivos del proyecto y su Wiki contiene la documentación académica de la actividad.

## 3. Descripción del dataset utilizado

**Fuente:** [UCI Machine Learning Repository – AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset).

El conjunto original contiene **10 000 registros y 14 columnas**. Sus variables incluyen identificadores de producto, tipo de producto, temperatura del aire, temperatura del proceso, velocidad de rotación, torque, desgaste de herramienta, un indicador binario de falla y variables relacionadas con modos de falla.

La variable `Machine failure` distingue registros **sin falla (0)** y **con falla (1)**. En el conjunto original se identificaron **9 661 registros sin falla** y **339 con falla**, que representan el **96,61 %** y **3,39 %**, respectivamente.

Para el manejo relacional de la información, se organizaron dos tablas:

| Tabla | Descripción | Registros |
|---|---|---:|
| `maquinas` | Identificación del producto y tipo de producto | 10 000 |
| `operaciones` | Condiciones operativas y variables de falla | 10 000 |

Las tablas se relacionan por `UDI`, y de su consulta conjunta se obtuvo `dataset_final.csv`, integrado por **10 000 registros y 9 columnas**. Ambos formatos proceden del mismo conjunto de datos original; no son muestras independientes.

## 4. Descripción de los pasos realizados en el proyecto

### 4.1. Obtención y lectura del CSV
Se descargó el archivo AI4I 2020 desde el repositorio UCI. El archivo `ai4i2020.csv` se cargó en un `DataFrame` de Pandas y se verificaron sus dimensiones, columnas y primeros cinco registros.

### 4.2. Creación de la base de datos SQLite
Se creó el archivo `mantenimiento_industrial.db` y se definieron las tablas `maquinas` y `operaciones` con sus claves. Mediante Pandas se insertaron 10 000 registros en cada tabla. Una consulta `INNER JOIN` confirmó que era posible integrar sus datos por `UDI`.

### 4.3. Exportación a SQL
Se utilizó `conexion.iterdump()` para producir `mantenimiento_industrial.sql`, que contiene instrucciones de reconstrucción de la estructura y registros. El archivo `.db` también se conservó.

### 4.4. Consultas y transformación con Pandas
Se recuperaron datos de ambas tablas mediante `pd.read_sql_query()`. Además de la consulta integrada, se calculó la distribución de fallas con SQL y un resumen por tipo de producto usando `groupby` y `agg`.

| Tipo de producto | Registros | Registros con falla | Porcentaje con falla |
|---|---:|---:|---:|
| H | 1 003 | 21 | 2,09 % |
| L | 6 000 | 235 | 3,92 % |
| M | 2 997 | 83 | 2,77 % |

A partir de los resultados se exportó `dataset_final.csv` para su publicación en el repositorio.

### 4.5. Visualizaciones generadas

Se elaboraron cuatro figuras con Matplotlib. Las imágenes se encuentran en la carpeta `visualizaciones/` del repositorio.

**Figura 1. Distribución de fallas en maquinaria industrial.** La visualización compara 9 661 registros sin falla frente a 339 con falla y muestra el desbalance entre ambas clases.

<p align="center">
  <img src="https://raw.githubusercontent.com/MauTech-10/Trabajo-Final-Herramientas-IA/main/visualizaciones/01_distribucion_fallas.png" width="550" alt="Distribución de fallas">
</p>


**Figura 2. Porcentaje de fallas por tipo de producto.** El tipo L presenta la mayor proporción de registros con falla (3,92 %), seguido por M (2,77 %) y H (2,09 %). La comparación porcentual evita confundir los tamaños de cada grupo.

<p align="center">
  <img src="https://raw.githubusercontent.com/MauTech-10/Trabajo-Final-Herramientas-IA/main/visualizaciones/02_fallas_por_tipo.png" width="550" alt="Fallas por tipo">
</p>

**Figura 3. Distribución del torque.** El histograma muestra una concentración importante de registros aproximadamente entre 30 y 50 Nm.

<p align="center">
  <img src="https://raw.githubusercontent.com/MauTech-10/Trabajo-Final-Herramientas-IA/main/visualizaciones/03_distribucion_torque.png" width="550" alt="Distribución del torque">
</p>


**Figura 4. Velocidad de rotación y torque según condición.** El diagrama de dispersión muestra una tendencia inversa general entre ambas variables y permite diferenciar visualmente los registros con y sin falla. La relación observada es descriptiva, no una prueba de causalidad.

<p align="center">
  <img src="https://raw.githubusercontent.com/MauTech-10/Trabajo-Final-Herramientas-IA/main/visualizaciones/04_velocidad_torque.png" width="550" alt="Velocidad y torque">
</p>

## 5. Conclusiones

1. Se consiguió cargar y explorar desde Google Colab un conjunto de datos público de 10 000 registros y 14 columnas, utilizando Pandas para su lectura y comprobación.
2. Se implementó una base de datos SQLite compuesta por dos tablas relacionadas, con 10 000 registros cada una, y se exportó su contenido a un archivo SQL reproducible.
3. Las consultas SQL y las operaciones de Pandas permitieron integrar la información y generar `dataset_final.csv`, con 10 000 registros y 9 columnas.
4. Las cuatro visualizaciones realizadas mediante Matplotlib facilitaron el análisis descriptivo de la distribución de fallas, los grupos de producto, el torque y su relación con la velocidad de rotación.
5. El proyecto integra una plataforma colaborativa y librerías de software libre, y permite entregar tanto el desarrollo técnico como su documentación en GitHub.

## 6. Bibliografía

Google. (s. f.). *Colaboratory*. https://colab.research.google.com/

Matplotlib Development Team. (s. f.). *Matplotlib documentation*. https://matplotlib.org/stable/

pandas development team. (s. f.). *pandas documentation*. https://pandas.pydata.org/docs/

Python Software Foundation. (s. f.). *sqlite3 — DB-API 2.0 interface for SQLite databases*. https://docs.python.org/3/library/sqlite3.html

UCI Machine Learning Repository. (2020). *AI4I 2020 Predictive Maintenance Dataset* [Conjunto de datos]. https://doi.org/10.24432/C5HS5C

