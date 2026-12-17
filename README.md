# Machine-learning-IA

Proyecto de Inteligencia Artificial de la Universidad del Valle. Los notebooks usan `depression.csv` para predecir la etiqueta binaria `Depression`.

## Abrir los notebooks

Desde la raíz del repositorio, con Python 3.11 o posterior. El entorno se verificó con Python 3.14.

**Windows (PowerShell)**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

**macOS o Linux**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab
```

En JupyterLab, abre [redes_neuronales.ipynb](redes_neuronales.ipynb) o [arboles_decision.ipynb](arboles_decision.ipynb) con el kernel `Python 3`. Mantén `depression.csv` junto a los notebooks y ejecuta los puntos 1–7 en orden. Ejecuta cada notebook desde su propio kernel limpio para que los resultados y las conclusiones se generen con el mismo estado de ejecución.

## Datos disponibles para los modelos

| Variable | Contenido |
| --- | --- |
| `X_train` | 22.320 filas de entrenamiento y 19 columnas numéricas después de la transformación. |
| `X_test` | 5.581 filas de prueba con las mismas 19 columnas en el mismo orden. |
| `y_train`, `y_test` | Series de etiquetas `Depression` (`0` o `1`), alineadas con las filas de `X_train` y `X_test`. |
| `preprocesador` | `ColumnTransformer` ya ajustado con entrenamiento. |

Ambos notebooks usan las mismas celdas de preparación. La partición 80/20 usa `random_state=42` y se estratifica por `Depression` para conservar aproximadamente la proporción de las dos clases. `StandardScaler` estandariza los tres atributos numéricos y `OneHotEncoder` representa los cinco atributos categóricos. Ambos aprenden sus parámetros con entrenamiento. Sobre prueba se aplica únicamente `transform`.

El CSV contiene 292 filas que repiten los valores de una fila anterior. Se conservaron los 27.901 registros del enunciado. Como el archivo carece de identificadores de estudiantes, la partición separa filas del CSV.
