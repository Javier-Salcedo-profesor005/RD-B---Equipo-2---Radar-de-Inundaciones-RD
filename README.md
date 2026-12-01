# Radar de Inundaciones RD

Análisis exploratorio de datos sobre inundaciones y eventos
relacionados en República Dominicana (2018-2025).

Proyecto desarrollado como parte de Innovation Campus.

## Objetivo

Analizar patrones históricos de reportes relacionados con
inundaciones y complementar los resultados con información
geográfica para fomentar la concientización y la prevención.

## Requisitos e instalación

El proyecto usa Python 3.13. Para evitar el error
`ModuleNotFoundError: No module named 'pandas'`, ejecuta el notebook
con el entorno virtual del proyecto y no con otro Python del sistema.

1. Crear el entorno virtual:

   ```powershell
   python -m venv .venv
   ```

2. Instalar las dependencias:

   ```powershell
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

3. Registrar el kernel de Jupyter:

   ```powershell
   .\.venv\Scripts\python.exe -m ipykernel install --user --name radar-inundaciones --display-name "Python 3 (Radar Inundaciones)"
   ```

4. Abrir `notebooks/analisis_mensual_inundaciones.ipynb` y seleccionar
   el kernel **Python 3 (Radar Inundaciones)**.

En VS Code también puedes usar *Python: Select Interpreter* y elegir
`.venv\Scripts\python.exe`.