# Análisis exploratorio de datos de terremotos (1965-2016)

## *Descripción del proyecto*

Este proyecto desarrolla un análisis exploratorio de datos (EDA) del dataset Significant_Earthquakes_1965_2016 de Kaggle, disponible en https://www.kaggle.com/datasets/usgs/earthquake-database. Esta base de datos contiene información sobre la magnitud de los terremotos, su profundidad, ubicación geográfica, tipo de evento y otras mediciones relacionadas con su registro. Se seleccionó este conjunto de datos por la variedad de variables que contiene y por su potencial para desarrollar análisis estadísticos, visualizaciones y exploraciones geográficas.

El propósito del EDA es identificar patrones en el comportamiento de los eventos sísmicos, explorar las relaciones entre sus principales características y reconocer tendencias relacionadas con la magnitud, la profundidad y los diferentes tipos de eventos registrados.

Como resultado, se desarrolló un dashboard interactivo utilizando Python y Streamlit, que permite explorar la información mediante filtros, consultar estadísticas descriptivas, visualizar diferentes comportamientos de los eventos sísmicos y conocer los resultados de una comparación estadística entre dos tipos de medición de magnitud. Adicionalmente, se incorporó una narrativa analítica que presenta los principales hallazgos.

## *Dashboard interactivo*



**Enlace al dashboard publicado:**


## *Principales hallazgos del análisis*

- **Distribución de los eventos:** la categoría Earthquake es la más frecuente en la variable Type, con un total de 23.232 registros.
- **Tipos de medición:** la categoría MW es la más representativa de la variable Magnitude Type, con 7.722 registros.
- **Comportamiento de la magnitud y profundidad:** ambas variables presentan valores dispersos y observaciones alejadas de los valores habituales.
- **Relaciones entre variables:** se identificaron relaciones importantes entre Depth Seismic Stations y Magnitude Seismic Stations (0.813), Depth Error y Horizontal Error (0.645), y Depth Error y Magnitude Error (0.618).
- **Relación entre profundidad y magnitud:** se encontraron terremotos de gran magnitud tanto a profundidades relativamente bajas como a profundidades elevadas, lo que evidencia que el comportamiento de estas variables requiere un análisis más detallado.

## *Tecnologías utilizadas*

- Python
- Pandas
- Matplotlib
- Seaborn
- Streamlit
- SciPy
- Git y GitHub
- Streamlit Community Cloud

## Instalación y ejecución local

Para ejecutar el proyecto en un equipo local, se deben seguir los siguientes pasos:

### 1. Clonar el repositorio

Abrir una terminal y ejecutar:

```bash
git clone URL_DE_TU_REPOSITORIO
```

Ingresar a la carpeta del proyecto:

```bash
cd EDA-Terremotos
```

### 2. Crear un entorno virtual

```bash
python -m venv venv
```

Activar el entorno virtual en Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Instalar las dependencias

Instalar los paquetes necesarios mediante el archivo requirements.txt:

```bash
pip install -r requirements.txt
```

### 4. Configurar el dataset

Descargar el archivo Significant_Earthquakes_1965_2016.csv desde Kaggle y ubicarlo dentro de la carpeta data del proyecto.

Verificar que la ruta utilizada en el archivo dashboard_streamlit.py corresponda a la ubicación del dataset.

### 5. Ejecutar el dashboard

Desde la terminal, ejecutar:

```bash
streamlit run dashboard_streamlit.py
```

### 6. Visualizar la aplicación

Una vez iniciado Streamlit, abrir el siguiente enlace en el navegador:

http://localhost:8501

## Autor

Proyecto desarrollado en el marco de la Especialización en Ciencia de Datos y Analítica.
