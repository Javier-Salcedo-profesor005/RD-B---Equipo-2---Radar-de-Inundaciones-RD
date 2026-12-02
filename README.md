# Radar de Inundaciones RD

**Análisis exploratorio de datos sobre inundaciones y eventos relacionados en República Dominicana (2018–2025).**

Proyecto académico desarrollado por el Equipo 2 como parte de **Innovation Campus**.

## Descripción del proyecto

Radar de Inundaciones RD nace con el propósito de estudiar una problemática que afecta a numerosas comunidades dominicanas: las inundaciones y sus consecuencias.

A través del análisis exploratorio de datos, buscamos comprender cómo se han comportado los reportes relacionados con inundaciones durante el período 2018–2025, identificar patrones temporales y complementar los resultados con información geográfica.

Nuestro objetivo es utilizar los datos para promover la concientización sobre los riesgos asociados a las inundaciones y la importancia de la prevención, tanto desde la responsabilidad ciudadana como desde la planificación y gestión de las autoridades correspondientes.

El proyecto no busca predecir inundaciones ni emitir alertas meteorológicas, sino presentar información histórica de manera clara, utilizando herramientas de análisis y visualización de datos.

## Objetivos del análisis

- Examinar la evolución anual de los reportes relacionados con inundaciones.
- Identificar los meses que concentran mayores cantidades reportadas y explorar posibles patrones estacionales.
- Comparar las categorías de eventos registradas por Defensa Civil.
- Analizar información geográfica sobre alertas rojas y zonas expuestas a amenazas de inundación.
- Presentar los resultados mediante gráficas, mapas e interpretaciones que contribuyan a comprender mejor esta problemática.

## Fuentes de información

La fuente principal del proyecto es el conjunto de datos de **Hechos Reportados de la Defensa Civil de República Dominicana**, del cual se seleccionaron los registros correspondientes al período 2018–2025.

Durante la preparación de los datos se identificaron las siguientes categorías:

- Inundaciones.
- Inundaciones urbanas.
- Desbordamientos de ríos.
- Crecida de río.
- Aumento de cauce.

También se utilizaron fuentes complementarias en el análisis geográfico, incluyendo boletines de alerta del Centro de Operaciones de Emergencias (COE), estudios técnicos sobre exposición a inundaciones e información territorial de las provincias dominicanas.

Las referencias específicas están documentadas en el notebook geográfico.

**Nota:** Algunas categorías, como aumento de cauce y crecida de río, representan condiciones relacionadas con inundaciones, pero no necesariamente inundaciones confirmadas. Por tanto, las cantidades analizadas no deben interpretarse automáticamente como un número de inundaciones individuales.

## Metodología

El proyecto se desarrolló mediante Python, utilizando las bibliotecas Pandas, NumPy y Matplotlib, junto con Jupyter Notebook para organizar los análisis y sus visualizaciones.

Inicialmente, se realizó un proceso de preparación de los datos que incluyó la selección de columnas relevantes, eliminación de registros incompletos, normalización de categorías, estandarización de meses, selección del período de estudio y agrupación de las cantidades por año, mes y tipo de evento.

También se incorporaron comprobaciones para verificar la consistencia de los datos procesados.

El resultado principal de esta etapa es el archivo `data/procesada/inundaciones_data.csv`, utilizado como base común para los análisis temporal, mensual y por categorías.

Posteriormente, el equipo desarrolló cuatro análisis complementarios.

## Análisis desarrollados

### 1. Análisis temporal

Estudia cómo han variado las cantidades reportadas entre 2018 y 2025. Utiliza agrupaciones por año y una gráfica de evolución temporal para identificar períodos de mayor actividad, aumentos y disminuciones.

**Notebook:** [analisis_temporal.ipynb](notebooks/analisis_temporal.ipynb)

### 2. Análisis mensual

Examina la distribución de los reportes según el mes del año y compara los registros mensuales entre distintos años.

Incluye gráficas de barras, una matriz de calor y una visualización de promedios mensuales para explorar posibles comportamientos estacionales.

**Notebook:** [analisis_mensual_inundaciones.ipynb](notebooks/analisis_mensual_inundaciones.ipynb)

### 3. Análisis por tipo de evento

Compara las cantidades reportadas en las categorías relacionadas con inundaciones, permitiendo identificar cuáles tienen mayor representación en el conjunto de datos.

Este análisis permite comprender las diferencias entre inundaciones registradas y otros fenómenos hidrológicos relacionados.

**Notebook:** [04_analisis_tipos_eventos.ipynb](notebooks/04_analisis_tipos_eventos.ipynb)

### 4. Análisis geográfico

Complementa los registros históricos mediante información territorial y fuentes adicionales.

Estudia la distribución de alertas rojas del COE en diez eventos meteorológicos seleccionados, compara provincias y regiones, e incorpora referencias de estudios técnicos sobre exposición a inundaciones.

Utiliza tablas, gráficas comparativas, matrices de calor y mapas provinciales para representar los resultados.

Este análisis geográfico se basa en fuentes diferentes al CSV principal y no establece una relación directa entre los reportes históricos de Defensa Civil y las provincias estudiadas.

**Notebook:** [05_analisis_geografico.ipynb](notebooks/05_analisis_geografico.ipynb)

## Herramientas utilizadas

- **Python:** lenguaje principal de programación.
- **Pandas:** limpieza, transformación, agrupación y exploración de los datos.
- **NumPy:** operaciones numéricas y cálculos.
- **Matplotlib:** elaboración de gráficas y visualizaciones.
- **Jupyter Notebook:** presentación del código, las gráficas y las interpretaciones.
- **Git y GitHub:** control de versiones y colaboración entre los integrantes.

El análisis geográfico también contempla el uso opcional de GeoPandas para trabajar con información espacial.

## Cómo acceder y utilizar el proyecto

### Opción 1. Consultar los análisis desde GitHub

No es necesario instalar Python para revisar los resultados guardados.

1. Accede al repositorio oficial: [Radar de Inundaciones RD](https://github.com/Javier-Salcedo-profesor005/RD-B---Equipo-2---Radar-de-Inundaciones-RD).
2. Abre la carpeta `notebooks/`.
3. Selecciona el análisis que deseas consultar.
4. Revisa las celdas Markdown, las gráficas guardadas y las interpretaciones.

### Opción 2. Ejecutar el proyecto localmente

Para modificar o reproducir los análisis, se requiere Python, Git y un entorno compatible con Jupyter Notebook.

**Paso 1. Clonar el repositorio**

`git clone https://github.com/Javier-Salcedo-profesor005/RD-B---Equipo-2---Radar-de-Inundaciones-RD.git`

**Paso 2. Acceder a la carpeta del proyecto**

`cd RD-B---Equipo-2---Radar-de-Inundaciones-RD`

**Paso 3. Crear un entorno virtual**

`python -m venv .venv`

**Paso 4. Activar el entorno virtual**

En Windows (PowerShell):

`.\.venv\Scripts\Activate.ps1`

**Paso 5. Instalar las dependencias**

`python -m pip install -r requirements.txt`

**Paso 6. Abrir Jupyter Notebook**

`jupyter notebook`

Desde Jupyter, accede a `notebooks/` y abre el análisis de tu interés.

Los notebooks temporal, mensual y por categorías utilizan el CSV procesado disponible en `data/procesada/`. Se recomienda ejecutarlos desde la carpeta `notebooks/` para conservar el funcionamiento de sus rutas relativas.

El análisis geográfico utiliza archivos y fuentes adicionales; algunas funciones cartográficas pueden requerir GeoPandas o conexión a internet.

### Regenerar el conjunto de datos procesado

Si deseas repetir el proceso de preparación a partir del Excel original, ejecuta desde la carpeta principal del proyecto:

`python src/explorar_data.py`

Este script genera el archivo `data/procesada/inundaciones_data.csv` y realiza comprobaciones sobre los datos procesados.

## Estructura del repositorio

- `data/cruda/`: archivo Excel original de Defensa Civil.
- `data/procesada/`: CSV preparado para los análisis.
- `src/`: código de limpieza y transformación.
- `notebooks/`: análisis exploratorios, documentación y visualizaciones.
- `notebooks/data/`: archivos complementarios utilizados en el análisis geográfico.
- `requirements.txt`: dependencias principales del proyecto.
- `README.md`: presentación e instrucciones de uso.

## Limitaciones del análisis

El conjunto de datos principal contiene registros administrativos, por lo que sus resultados dependen de la disponibilidad, clasificación y cobertura de la información publicada.

Existen períodos con registros incompletos y el año 2018 no cuenta con una cobertura anual completa. Esto debe considerarse al interpretar tendencias y comparar períodos.

Durante la limpieza también se aplicó una corrección provisional de año a tres registros de septiembre, basada en su ubicación dentro del archivo original. Esta decisión está documentada en el script y permanece pendiente de confirmación con la fuente.

En el análisis geográfico se utilizan diez eventos seleccionados y fuentes complementarias. Sus resultados no representan necesariamente la totalidad de alertas emitidas en República Dominicana durante el período estudiado.

Finalmente, los datos permiten identificar patrones y asociaciones descriptivas, pero no demostrar por sí solos las causas de las inundaciones ni predecir eventos futuros.

## Utilidad y reutilización

El proyecto puede servir como referencia para estudiantes, investigadores o personas interesadas en analizar información relacionada con inundaciones en República Dominicana.

Su estructura permite consultar los resultados existentes, modificar visualizaciones, incorporar nuevos períodos cuando existan datos comparables y desarrollar análisis adicionales a partir del conjunto de datos preparado.

También puede utilizarse como punto de partida para futuras investigaciones sobre gestión del riesgo, exposición territorial y prevención de desastres.

