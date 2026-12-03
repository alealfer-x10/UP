# UP TP3

# Consignas

El analisis es libre: pueden elegir una o combinar varias de las alternativas propuestas y sumar ideas propias. No hay un unico resultado esperado, pero la entrega debe mostrar un proceso completo: preparacion de los datos, decisiones metodologicas justificadas, resultados, evaluacion y conclusiones. Incluyan al menos una metrica o tecnica de evaluacion vista en clase (por ejemplo, similitud coseno, PMI u otra pertinente al objetivo elegido) y expliquen que aporta.

Los archivos provistos permiten, entre otros objetivos, trabajar con sentimiento. Si eligen ese enfoque, pueden usar ambos archivos para entrenar y evaluar, siempre que revisen su formato y compatibilidad. La descripcion de los atributos es:

0 - the polarity of the tweet (0 = negative, 2 = neutral, 4 = positive) 1 - the id of the tweet (2087) 2 - the date of the tweet (Sat May 16 23:58:44 UTC 2009) 3 - the query (lyx). If there is no query, then this value is NO_QUERY. 4 - the user that tweeted (robotickilldozr) 5 - the text of the tweet (Lyx is cool)

(Opcional): Se pueden utilizar graficos (UMAP, nubes de palabras) y cualquiera de los algoritmos vistos. Las visualizaciones complementan el analisis, pero no reemplazan la evaluacion ni la interpretacion de los resultados.


    Analisis de sentimiento

    Entrenen y evalúen correctamente dos modelos vistos en clase. Incluyan metricas pertinentes, expliquen brevemente el preprocesamiento y eviten realizar data leakage entre conjuntos.

    Incluyan tambien una alternativa basada en un modelo preentrenado de sentimiento (ej: textblob) y una clasificacion con un LLM (por ejemplo, mediante Groq). Comparen las tres alternativas con criterios y datos comparables: idealmente los mismos conjuntos; si usan una muestra por limites de acceso, indiquen como la eligieron y su tamano. Para el LLM, describan el prompt y como convierten la respuesta en una de las clases (negativo, neutral o positivo). No incluyan claves o tokens en la notebook si usan una api privada/paga.

    Cierren con una comparacion y una conclusion: que alternativa funciono mejor, con que tipo de tweets y cuales son sus limitaciones. Consideren que las etiquetas 0, 2 y 4 corresponden a negativo, neutral y positivo, respectivamente.


## Descripción del proyecto y objetivo
A partir del Análisis de sentimiento de los conjuntos de datos entregados, lograr clasificar los tweets contenidos según: "negativo" (0), "neutral" (2), positivo (4).

Los conjuntos de datos son suministrados por 2 archivos según:

a) training.1600000.processed.noemoticon.csv
b) testdata.manual.2009.06.14.csv

La estrategia general:
1. Analizar el conjunto a) y verificar la compatibilización de estructuras con el conjunto b)
2. Realizar las transformaciones necesarias y aplicar a los conjuntos a) y b)
3. Formar un grupo de Train y Test sobre este conjunto a) transformado.
4. Entrenar los modelos con el conjunto de Train y correr predicciones sobre Test y sobre el conjunto b) trasnformado
5. Evaluación de reportes de clasificación

Estrategia particular:
Se utilizará un modelo pre-entrenado en Groq, a través del consumo de una API. Una limitante sobre este tiene que ver con la cantidad de solicitudes que permite dicha API para el perfil de uso. Por esta razón, no se generalizará las predicciones a todos los cunjuntos del TP.



## Discovery y EDA

Ambos conjuntos tienen la misma estructura de columnas y comparten los mismos tipos de datos.
Respecto al conjunto de Training, es necesario procesarlo en 4 parte de 400.000 filas, ya que no es posible manejar el conjunto completo. Se guarda una muestra de 400.000 filas, seleccionadas en forma aleatoria para posterior análisis.

Esta fase estará enfocada en la columna "text" y "polarity" principálmente, ya que serán los contenidos destinadas a las etapas posteriores 

***En el recorrido del conjunto de training se descubre:***

Cantidad de filas:  1600000
Cantidad sin texto:  0
Cantidad de texto duplicados:   18534
Id's duplicados:  1685
Sin fechas:  0
Cantidad de hashtags:  35842
Cantidad de retweets:  141
Cantidad de retweets al usuario : 738491
Cantidad de links httpx:  76463
Polaridades en 0  : 800000
Polaridades en 4  : 800000

Los tweets contenidos en el conjunto estàn comprendidos entre las fechas:

Fecha mínima:  2009-04-06
Fecha máxima:  2009-06-25


***En el recorrido del conjunto de test se descubre:***

Cantidad de filas:  498
Cantidad sin texto:  0
Cantidad de texto duplicados:   0
Id's duplicados:  0
Sin fechas:  0
Cantidad de hashtags:  28
Cantidad de retweets:  16
Cantidad de retweets al usuario : 110
Cantidad de links httpx:  131
Polaridades : polarity
4    182
0    177
2    139

Los tweets contenidos en el conjunto estàn comprendidos entre las fechas:

Fecha mínima:  2009-05-11
Fecha máxima:  2009-06-14


***EDA***
Se analiza con la muestra de 400.000 filas el paso anterior.
El análisis de los textos esconde duplicados.
La polaridad está repartida en un 50% en 0 y un 50% en 4 (no hay valores neutros en 2).
Complementariamente se ensaya una exploración de textos, con algunas negaciones, entregando una proporción de mas del doble de negativos que de positivos. El objeto de éste es intuir que tanto corresponde la polaridad al posible anàlisis del texto.
Complementariamente se analiza el cunjunto de test, con las mismas transformaciones y limpieza que training.

Sobre ambos conjuntos se gráfica el PMI para visualizar co-ocurrencias de palabras por clase. Además se agrega Nube de Palabras para facilitar la visualización

## Pre procesamiento
En esta etapa se procesa una muestra de 400.000 filas del conjunto de training (total 1.600.000 filas), el conjunto completo de training y el conjunto testdata.
Sobre todos los conjuntos se aplican los mismos procesamientos.

Al finalizar, se guardan conjuntos de train y test para la muestra de 400.000 filas y para el conjunto de 1.600.000 filas
Adicionalmente se guarda un segundo conjunto de test, llamado "testdata", correspondiente al segundo conjunto "testdata.manual.2009.06.14.csv".

## Entrenamiento

El esta fase se utilizarán 2 modelos pre entrenados: TextBlob y openai/gpt-oss-20b (modelo en Groq consumido a través de API)
Además se entrenan modelos: BoW + Bayes (Bolas de Palabras y clasificador Naive-Bayes ), TF-IDF + RL (term frequency–inverse document frequency, Regresión Logística)

Una limitación respecto de la evaluación es que los datos de entrenamiento solo incluyen 2 clases a predecir, mientras que los datos suministrado en el conjunto "testdata" incluye 3 (neutral no es predecible). Para estos casos, los resportes de clasificación se realizarán para "negativo" (0), "positivo" (4). No se incluirá la clase "neutral" (2).

En la fase de optimización se prueba distinto paràmetros para la vectorización contando con la mas importante mejora en el uso de n-gramas. En el caso, al permitir analizar palabras aisladas a la vez de permitir ocurrencias seguidas en una ventana de texto, se logra una mejora significativa en los valores de clasificación
Para la optimización se utiliza un conjunto de 400.000 filas. Posteriormente se entrena con la parametrización resultante en el conjunto de 1.600.000 filas.


## Conclusiones
El proceso de entrenamiento con TF-IDF y Regresión Logística es el que obtuvo mejores resultados.
En particular, el split Train-Test obtenido del conjunto de 1.600.000 filas obtiene métricas sensiblemente superiores en Train (datos de entrenamiento), que en Test (conjunto con el mismo contexto).
Las métricas respecto al conjunto independiente "TestData" obtiene métricas inferiores. Es esperable, ya que el contexto de estos datos son diferentes.

Respecto a las métricas obtenidas del modelo pre-entrenado en Groq (gpt-oss-20b), las mismas son sensiblemente mejores. Esto es esperable debido a un mayor conjunto de entrenamiento.


***TF-IDF + RL***

TRAIN
              precision    recall  f1-score   support

    negativo       0.86      0.85      0.86    539637
    positivo       0.85      0.86      0.86    531648

    accuracy                           0.86   1071285
   macro avg       0.86      0.86      0.86   1071285
weighted avg       0.86      0.86      0.86   1071285

----------------------------------------------
TEST
              precision    recall  f1-score   support

    negativo       0.83      0.82      0.82    231274
    positivo       0.82      0.83      0.82    227849

    accuracy                           0.82    459123
   macro avg       0.82      0.82      0.82    459123
weighted avg       0.82      0.82      0.82    459123

----------------------------------------------
TESTDATA
              precision    recall  f1-score   support

    negativo       0.77      0.77      0.77       177
    positivo       0.50      0.88      0.64       182

   micro avg       0.60      0.83      0.69       359
   macro avg       0.63      0.83      0.70       359
weighted avg       0.63      0.83      0.70       359


***gpt-oss-20b (Groq)***
TESTDATA
              precision    recall  f1-score   support

    negativo       0.92      0.79      0.85       177
     neutral       0.72      0.82      0.77       139
    positivo       0.81      0.84      0.82       182

    accuracy                           0.82       498
   macro avg       0.82      0.82      0.81       498
weighted avg       0.82      0.82      0.82       498

