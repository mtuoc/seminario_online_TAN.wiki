# 1. Introducción

Durante esta semana vamos a ver algunas técnicas de entrenamiento más avanzadas. Estas técnicas nos permitirán entrenar sistemas para pares de lenguas o bien temáticas para las que tengamos pocos segmentos paralelos. La semana próxima veremos una técnica complementaria: el entrenamiento de motores de traducción automática multilingües.

Durante la semana continuaremos trabajando con el motor de medicina inglés - español con el que estamos trabajando. Ahora veremos la manera de entrenar sistemas que combinen este corpus con corpus más grandes, concretamente utilizaremos el corpus Paracrawl una vez deduplicado y limpiado. Para hacer los experimentos podéis descargar los corpus de los siguientes enlaces:

* [medlineEMEA-eng-spa.txt.gz](http://lpg.uoc.edu/seminarioTAN/semana_11/medlineEMEA-eng-spa.txt.gz)
* [paracrawl-v6-uniq-clean-eng-spa.txt.gz](http://lpg.uoc.edu/seminarioTAN/semana_11/paracrawl-v6-uniq-clean-eng-spa.txt.gz)

Las técnicas que vamos a utilizar esta semana son:

* Uso de pesos (weights)
* Combinación de corpus paralelos

# 2. Lectura recomendada

Esta vez voy a recomendar una lectura para cada una de las técnicas que vayamos viendo.

**Uso de pesos (weights)**

[Boxing Chen, Colin Cherry, George Foster, and Samuel Larkin. (2017). Cost Weighting for Neural Machine Translation Domain Adaptation. In Proceedings of the First Workshop on Neural Machine Translation, pages 40–46, Vancouver. Association for Computational Linguistics.](https://aclanthology.org/W17-3205/)

**Combinación de corpus paralelos**

[Sharami, J. P. R., Shterionov, D., & Spronck, P. (2023, June). A Python Tool for Selecting Domain-Specific Data in Machine Translation. In Proceedings of the 1st Workshop on Open Community-Driven Machine Translation (pp. 29-30).
# 3. Uso de pesos](https://aclanthology.org/2023.crowdmt-1.4.pdf)

En esta actividad vamos a realizar un uso sencillo de los pesos, ya que asignaremos un peso de 1 al corpus de dominio (el medlineEMEA-eng-spa.txt) y 0.5 al general (paracrawl-v6-uniq-clean-eng-spa.txt). Para añadir pesos podemos utilizar el script [MTUOC-addweights.py](https://raw.githubusercontent.com/mtuoc/MTUOC-corpus-preprocessing/main/MTUOC-addweights.py) que se distribuye con [MTUOC-corpus-preprocessing](https://github.com/mtuoc/MTUOC-corpus-preprocessing).

Para ello podemos escribir:

```
python3 MTUOC-add-weights.py medlineEMEA-eng-spa.txt medlineEMEA-eng-spa-weights.txt 1
python3 MTUOC-add-weights.py paracrawl-v6-uniq-clean-eng-spa.txt paracrawl-v6-uniq-clean-eng-spa-weights.txt 0.5
```

Ahora podemos concateanr los corpus antes de preprocesarlo normalmente. Es importante poner primero el corpus de dominio y después el general, ya que el script de preprocesamiento tomará los segmentos del corpus de validación y de evaluación del principio del corpus resultante, que corresponderá al corpus de dominio.

`cat medlineEMEA-eng-spa-weights.txt paracrawl-v6-uniq-clean-eng-spa-weights.txt > corpus-eng-spa-weights.txt`

Ahora podemos utilizar el programa de preprocesamiento como ya sabemos hacerlo. El programa tendrá en cuenta que el tercer campo del corpus de entrada son los pesos y creará un archivo train.weights que contendrá los pesos de cada segmento del corpus train.

Ahora ya podemos configurar el script de entrenamiento teniendo en cuenta que para que el entrenamiento haga uso de los pesos se tienen que editar las siguientes líneas del archivo config-transformer-big.yml (o cualquier otro que utilicéis):

```
data-weighting: train.weights
data-weighting-type: sentence
```

Ahora ya se puede poner en marcha el entrenamiento y una vez acabado montar el servidor MTUOC.

Puedes descargar el motor ya montado en un MTUOC-server desde el siguiente enlace: [MTUOC-medicina2-weights-eng-spa.zip](http://lpg.uoc.edu/seminarioTAN/semana_11/MTUOC-medicina2-weights-eng-spa.zip]

Ahora para evaluarlo y poder compararlo con el sistema entrenado en la semana 8, vamos a utilizar un conjunto de evaluación creados con los textos de los manuales Merck ([https://www.msdmanuals.com/](https://www.msdmanuals.com/)), ya que de esta manera nos aseguraremos que no hayan segmentos en el conjunto de evaluación que esté en el de entrenamiento de alguno de los sistemas. Al haber procesado los corpus por separado para entrenar estos sistemas, es posible que los conjuntos de evaluación sean diferentes. Podéis descargar estos conjuntos de:

* [evalMerck.en](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_11/evalMerck.en)
* [evalMerck.es](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_11/evalMerck.es)

Traducimos el evalMerck.en con los dos sistemas (podéis descargar los resultados de los siguientes enlaces:

* [evalMerck-Marian1.es](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_11/evalMerck-Marian1.es)
* [evalMerck-MarianWeights.es](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_11/evalMerck-MarianWeights.es)

Y ahora podemos comparar los sistemas con sacrebleu:

`sacrebleu evalMerck.es -i evalMerck-Marian1.es evalMerck-MarianWeights.es -m bleu ter chrf --paired-bs -f text`

Obteniendo:

```
╒════════════════════════════════╤═════════════════════╤════════════════════╤══════════════════════╕
│                         System │  BLEU (μ ± 95% CI)  │  TER (μ ± 95% CI)  │  chrF2 (μ ± 95% CI)  │
╞════════════════════════════════╪═════════════════════╪════════════════════╪══════════════════════╡
│ Baseline: evalMerck-Marian1.es │  31.9 (31.9 ± 1.3)  │ 59.1 (59.1 ± 1.6)  │  56.9 (56.9 ± 1.1)   │
├────────────────────────────────┼─────────────────────┼────────────────────┼──────────────────────┤
│     evalMerck-MarianWeights.es │  37.7 (37.6 ± 1.4)  │ 51.4 (51.4 ± 1.6)  │  62.5 (62.5 ± 1.1)   │
│                                │    (p = 0.0010)*    │   (p = 0.0010)*    │    (p = 0.0010)*     │
╘════════════════════════════════╧═════════════════════╧════════════════════╧══════════════════════╛
```

Como podemos observar, el uso de pesos ha mejorado el sistema para todas las métricas con significancia estadística.

# 4. Combinacion de corpus paralelos

Como hemos comentado, una situación muy habitual es disponer de un pequeño corpus paralelo specífico de la temática que deseamos, y un corpus paralelo muy grande de ámbito general para el mismo par de lenguas. En el apartado anterior hemos visto que podemos dar un peso alto al corpus específico (por ejemplo 1) y un peso más bajo al corpus general (por ejemplo 0.5). Pero si el corpus general es de muy gran tamaño (recordemos que para ciertos pares de lenguas disponemos de corpus paralelos generales con cientos de millones de segmentos), es posible que el corpus resultante sea de un tamaño excesivo para nuestra capacidad computacional.

Para solventar este problema podemos utilizar técnicas que permiten seleccionar los segmentos de un copus general "más parecidos" a los segmentos del corpus específico. Para realizar esta selección podemos calcular un modelo de lengua de la lengua de partida a partir de nuestro pequeño corpus paralelo y calcular la perplejidad de cada uno de los segmentos en la lengua de partida del corpus de gran tamaño. Acabado el cálculo, podremos seleccionar los 10 millones de segmentos paralelos cuya parte correspondiente a la lengua de partida tenga una menor perplejidad respecto al modelo de lengua.

Para entender un poco más este procedimiento vamos a explicar qué es un modelo de lengua y cómo se calcula la perplejidad. Un modelo de lengua es un archivo que contiene estadísticas sobre la aparición de las palabras y n-gramas (combinación de n palabras) que se calcula a partir  de un corpus monolingüe de la lengua en cuestión. A continuación podemos observar un fragmento de un modelo de lengua para el inglés.

```
1-grams:
-1.285941	a	-0.69897
-1.687872	also	-0.30103
-1.687872	beyond	-0.30103
….
\2-grams:
-0.09132547	a little	-0.69897
-0.2922095	also call
-0.2922095	beyond immediate
-0.2705918	biarritz .
-0.2922095	call for
-0.2922095	concerns in
…
3-grams:
-0.0283603	on a little	-0.4771212
-0.0283603	screening a little	-0.4771212
-0.01660496	a little more	-0.09409451
…
\4-grams:
-0.009249173	looking on a little	-0.4771212
-0.005464747	on a little more	-0.4771212
-0.005464747	screening a little more
-0.1453306	a little more loin
…
\5-grams:
-0.001813953	looking on a little more
-0.0432557	on a little more loin
-5	also would consider higher looking
```

A partir de este modelo de lengua se pueden calcular una serie de medidas estadísticas que comparan una oración o un conjunto de oraciones con este modelo. Una de estas medidas es la perplejidad. Cuanto más baja sea la perplejidad, más se parece la oración a las oraciones definidas por el modelo de lengua, es decir, más se "parece" esta oración a las oraciones del corpus a partir del cual se ha calculado el modelo.


En este apartado vamos a trabajar con la herramienta MTUOC-corpus-combination, que se puede descargar del siguiente enlace: [https://github.com/mtuoc/MTUOC-corpus-combination](https://github.com/mtuoc/MTUOC-corpus-combination). Esta herramienta es capaz de realizar todos los cálculos necesarios que hemos descrito: calcula el modelo de lengua, y crea una base de datos de todos los se