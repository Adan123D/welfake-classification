# Clasificación de noticias con TextCNN y WELFake

**¿Cuánta información aporta el título de una noticia?** En este proyecto individual comparé 16 configuraciones de una red convolucional para texto con Python y PyTorch. En los experimentos que variaban el texto de entrada, el modelo logró su mejor resultado al leer el título y el cuerpo juntos.

| Entrada | F1 de validación | F1 de prueba |
|---|---:|---:|
| Solo título | 0.8889 | 0.8923 |
| Solo cuerpo | 0.9693 | 0.9683 |
| Título y cuerpo | 0.9768 | 0.9807 |

## Selección del modelo

Dividí los datos en entrenamiento (50,473 noticias), validación (6,309) y prueba (6,310). Seleccioné la configuración con mayor F1 de validación entre los [16 experimentos](experimentos.csv). Usó título y cuerpo, vectores GloVe ajustables de 300 dimensiones y filtros de tamaños 3, 4 y 5. Su F1 de validación fue de 0.9813.

## Resultados en prueba

El modelo seleccionado acertó en 6,212 de 6,310 noticias. La exactitud fue del **98.45 %** y el F1 para la clase de noticias falsas fue de **0.9827**.

| Etiqueta del conjunto de datos | Predicción real | Predicción falsa |
|---|---:|---:|
| Real | 3,436 | 43 |
| Falsa | 55 | 2,776 |

Los 43 falsos positivos son noticias etiquetadas como reales que el modelo clasificó como falsas. Los 55 falsos negativos son noticias falsas que el modelo clasificó como reales.

## Alcance

Estas métricas corresponden al experimento `glove_ablation_finetuned` del reto 5. El modelo aprende patrones estadísticos del texto. Para medir si generaliza a otras fuentes o fechas, habría que evaluarlo con noticias independientes de WELFake.

## Cómo explorar el proyecto

Puedes revisar la tabla de experimentos sin descargar los datos ni entrenar una red. Para repetir el entrenamiento, crea un entorno de Python y ejecuta estos comandos en la raíz del proyecto.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

1. Coloca el archivo original de WELFake en `data/WELFake_Dataset.csv` y los vectores GloVe de 300 dimensiones en `glove.6B.300d.txt` en la raíz. Estos archivos se distribuyen por separado.
2. Ejecuta los cuadernos del 01 al 05 en orden. El 02 descarga recursos de NLTK. El 04 guarda la partición que usa el 05. Entrenar las redes requiere bastante memoria y tiempo.
3. El 06 explora otras arquitecturas mediante un algoritmo genético. Las métricas de esta página corresponden al 05.

Las salidas se quitaron de los cuadernos para evitar incluir textos de noticias y rutas del equipo. La tabla contiene métricas agregadas de la ejecución original.
