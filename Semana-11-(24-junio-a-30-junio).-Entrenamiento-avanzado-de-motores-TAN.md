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

[Sharami, J. P. R., Shterionov, D., & Spronck, P. (2023, June). A Python Tool for Selecting Domain-Specific Data in Machine Translation. In Proceedings of the 1st Workshop on Open Community-Driven Machine Translation (pp. 29-30).](https://aclanthology.org/2023.crowdmt-1.4.pdf)

# 3. Uso de pesos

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

En este apartado vamos a trabajar con la herramienta MTUOC-corpus-combination, que se puede descargar del siguiente enlace: [https://github.com/mtuoc/MTUOC-corpus-combination](https://github.com/mtuoc/MTUOC-corpus-combination). Esta herramienta es capaz de realizar todos los cálculos necesarios que hemos descrito: calcula el modelo de lengua, y crea una base de datos de todos los segmentos del corpus paralelo general con un valor de perplejidad para cada uno. 

Para utilizar el programa primero es necesario instalar los prerequisitos y tener también instalados los scripts auxiliares del proyecto MTUOC. Después es necesario editar el archivo de configuración *config-corpus-combination.yaml*. Los archivos *yaml* son archivos de texto que se pueden editar en cualquier editor de textos.

```
[ 1] MTUOC: /MTUOC

[ 2] corpusSPE: corpusSPE-eng-spa.txt
[ 3] corpusGEN: corpusGEN-eng-spa.txt.gz
[ 4] corpusSELECTED: corpusSELECTED-eng-spa.txt
[ 5] corpus_GEN_SEL_LINES: 10000000
[ 6] corpus_GEN_MAX_READ: -1
[ 7] from_scores_database: False
[ 8] scores_database_name: CCMatrix-Sherlock-Holmes-eng-spa.sqlite
[ 9] valsize: 5000
[10] evalsize: 5000
[11] SLcode3: eng
[12] SLcode2: en
[13] TLcode3: spa
[14] TLcode2: es

[15] tokenize_for_language_model_creation: True
[16] SL_TOKENIZER: MTUOC_tokenizer_eng
[17] TL_TOKENIZER: MTUOC_tokenizer_spa

[18] VERBOSE: True
[19] LOG_FILE: combination_log.txt
```

En [1] indicamos el directorio donde tenemos los componentes del proyecto MTUOC. Si los has puesto en la raíz, lo puedes dejar como está.
En [2] indicamos el corpus de especialidad (el de menor tamaño). Puede ser tanto un corpus paralelo, como uno monolingüe.
En [3] indicamos el corpus general (el de gran tamaño). Este necesariamente tiene que ser un corpus paralelo. El corpus puede estar comprimido en gzip.
En [4] indicamos el nombre que queremos que tenga el corpus resultante.
En [5] indicamos el número de segmentos paralelos que queremos seleccionar.
En [6] indicamos el número máximo de líneas que queremos leer del corpus general. El -1 por defecto indica que queremos leer todo el corpus general.
En [7] *from_scores_database*, si lo ponemos en True significa que ya tenemos calculada la base de datos de *scores* (perplejidades) y que no es necesario calcularla de nuevo. Esto es útil si para los mismos corpus queremos seleccionar fragmentos de diferentes tamaño. La primera vez pondremos *from_scores_database* en False, de manera que se cacularán los *scores* y las siguientes veces lo pondremos en True para ahorrarnos el cálculo de los *scores*.
En [8] indicamos el nombre que queremos que tenga la base de datos de *scores*.
En [9] y [10] indicamos el número de segmentos de los fragmentos de validación y evaluación.
De [11] a [14] indicamos los códigos de lengua de 2 y 3 letras para la lengua de partida y la de llegada.
En [15] indicamos si queremos tokenizar el corpus para el cálculo del modelo de lengua.
En [16] y [17] indicamos los tokenizadores para las lenguas de partida y de llegada.
En [18] indicamos si deseamos obtenre información por pantalla sobre la evolución del proceso.
En [19] indicamos el nombre del archivo de log.

Una vez configurados todos los parámetros, podemos ejecutar el programa haciendo:

```python3 MTUOC-corpus-combination.py```

Una vez combinado el corpus podemos continuar con el preprocesamiento de los corpus resultantes.

**Preprocesamiento del corpus**

Preprocesaremos el corpus como ya sabemos hacerlo, pero teniendo en cuenta que:

* Al corpus de especialidad le daremos un peso de 1
* Al corpus seleccionado corpusSELECTED-eng-spa.txt le daremos un peso de 0.5

**Entrenamiento del sistema**

Entrenaremos el sistema de la manera explicada ya en este seminario.

**Montaje del servidor MTUOC**

Una vez finalizado el entrenamiento montaremos el servidor MTUOC. Podéis descargar el servidor ya montado del siguiente enlace: [htpp://lpg.uoc.edu/seminarioTAN/semana_11/MTUOC-medicina3-combination-eng-spa.zip](http://lpg.uoc.edu/seminarioTAN/semana_11/MTUOC-medicina3-combination-eng-spa.zip)

**Evaluación del sistema**

Podemos evaluar y comparar el sistema con los otros sistemas entrenados para medicina procediendo como se explica en el apartado anterior. Una vez traducido podemos obtener la comparación con Sacrebleu escribiendo:


`sacrebleu evalMerck.es -i evalMerck-Marian1.es evalMerck-MarianWeights.es evalMerck-MarianCorpusCombination.es -m bleu ter chrf --paired-bs -f text`


Lo que nos proporciona la tabla de evaluación:

```

╒══════════════════════════════════════╤═════════════════════╤════════════════════╤══════════════════════╕
│                               System │  BLEU (μ ± 95% CI)  │  TER (μ ± 95% CI)  │  chrF2 (μ ± 95% CI)  │
╞══════════════════════════════════════╪═════════════════════╪════════════════════╪══════════════════════╡
│       Baseline: evalMerck-Marian1.es │  31.9 (31.9 ± 1.3)  │ 59.1 (59.1 ± 1.6)  │  56.9 (56.9 ± 1.1)   │
├──────────────────────────────────────┼─────────────────────┼────────────────────┼──────────────────────┤
│           evalMerck-MarianWeights.es │  37.7 (37.6 ± 1.4)  │ 51.4 (51.4 ± 1.6)  │  62.5 (62.5 ± 1.1)   │
│                                      │    (p = 0.0010)*    │   (p = 0.0010)*    │    (p = 0.0010)*     │
├──────────────────────────────────────┼─────────────────────┼────────────────────┼──────────────────────┤
│ evalMerck-MarianCorpusCombination.es │  39.5 (39.5 ± 1.4)  │ 49.5 (49.5 ± 1.6)  │  63.6 (63.6 ± 1.1)   │
│                                      │    (p = 0.0010)*    │   (p = 0.0010)*    │    (p = 0.0010)*     │
╘══════════════════════════════════════╧═════════════════════╧════════════════════╧══════════════════════╛
```

Como podemo observar, la técnica de combinación de corpus ha obtenido mejoras en todas las métricas respecto a los sistemas anteriores.


# 5. Fine-tuning de modelos de traducción para adaptación a dominio

En este último apartado de esta semana vamos a ver un ejemplo de adapación a dominio mediante fine-tuning de un modelo preentrenado. En nuestro caso vamos a tomar un modelo de traducción entrenado con un corpus general y vamos a hacer el fine-tuning de la siguiente manera:

- En el momento del entrenamiento indicaremos en el archivo de configuración que queremos partir de un modelo existente. Esto lo indicaremos en el archivo de configuración, como veremos más adelante.
- Si estamos utilizando subpalabras, con SentencePiece por ejemplo, es importante preprocesar el corpus de especialidad con el mismo modelo de sentencepiece, de manera que trabajemos con los mismos vocabularios.
- Nuestro corpus de especialidad se preprocesará utilizando los mismos modelos de subpalabras.
- Se pondrá una *patience* en el *early stopping* superior a la que utilizamos habitualmente. Por ejemplo, pasaremos de 10 a 20.

Es interesante leer la información de la documentación de Marian a este respecto, que copio aquí:

### Fine-tuning
A common domain adaptation technique is continued training via fine-tuning of an existing model on new training data.

You can start continued training by copying your model to a new folder and setting the --model option to point to that model. This will reload the model from the path and also overwrite it during the next checkpoint saving. Note that this overrides the model parameters with the model parameters from the file, so the architectures cannot be changed between continued trainings.

This method also works well for normal continued training. You can interrupt your running training, change the training corpus and run the same command you used before for the training to resume. In the case where the training files change, the option --no-restore-corpus should be added to not restore the corpus positions. If your validation data change, consider adding --valid-reset-stalled to reset validation counters. You can also change other training parameters like learning rate or early stopping criteria. If the new training corpus is much smaller, it is usually recommended to decrease the learning rate and validate the model more frequently.


### Model pre-training
A transfer learning technique related to fine-tuning is initializing model weights from a pre-trained model. Marian provides the --pretrained-model model.npz option that will load weight matrices from the pre-trained model that match in name corresponding parameters from the model’s architecture. Matrices that are not present in the pre-trained model are initialized randomly by default.

For instance, you can initialize the decoder of a encoder-decoder translation model with a pre-trained language model or deep models with shallow models.
----

A continuación vamos a ver todos los archivos necesarios y el procedimiento de entrenamiento:

El motor de traducción que utilizaremos de base es el MTUOC-paracrawl6.0-eng-spa que puedes descargar del siguiente enlace: [http://lpg.uoc.edu/seminarioTAN/semana_11/MTUOC-paracrawl6.0-eng-spa.zip](http://lpg.uoc.edu/seminarioTAN/semana_11/MTUOC-paracrawl6.0-eng-spa.zip). De este motor, una vez descomprimido, además de poder utilizarlo para comparar los sistemas, tendréis que utilizar el modelo spmodel.model

También necesitaremos el corpus de medicina que hemos creado durante este seminario, corpus-medicina-eng-spa.txt, que podéis descargar de este enlace: [http://lpg.uoc.edu/seminarioTAN/semana_7/corpus-medicina-eng-spa.txt](http://lpg.uoc.edu/seminarioTAN/semana_7/corpus-medicina-eng-spa.txt)

Ahora vamos a hacer toda la secuencia de preprocesamiento del corpus, de una forma manual, ya que el modelo de sentencepiece ya lo tenemos.

Empezamos separando el corpus de medicina en texto tabulado por lenguas, haciendo:

```
cut -f 1 corpus-medicina-eng-spa.txt > corpus-medicina.en
cut -f 2 corpus-medicina-eng-spa.txt > corpus-medicina.es
```

Contamos los segmentos, para decidir cómo separamos el corpus en train, val y eval:

```
wc -l corpus-medicina-eng-spa.txt
1155905 corpus-medicina-eng-spa.txt
```

Vamos a tomar los 1000 primeros para evaluación, los 1000 siguientes para validación y el resto para entrenamiento:

```
head -n 1000 corpus-medicina.en > eval.en
head -n 1000 corpus-medicina.es > eval.es
head -n 2000 corpus-medicina.en | tail -n 1000 > val.en
head -n 2000 corpus-medicina.es | tail -n 1000 > val.es
tail -n 1153905 corpus-medicina.en > train.en
tail -n 1153905 corpus-medicina.es > train.es
```

Y ahora tenemos que aplicar SentencePiece tanto a los conjuntos de entrenamiento como validación (no es necesario aplicarlo al conjunto de evaluación).

```
spm_encode --model=spmodel.model --output_format=piece --extra_options=bos:eos < train.en > train.sp.en
spm_encode --model=spmodel.model --output_format=piece --extra_options=bos:eos < train.es > train.sp.es
spm_encode --model=spmodel.model --output_format=piece --extra_options=bos:eos < val.en > val.sp.en
spm_encode --model=spmodel.model --output_format=piece --extra_options=bos:eos < val.es > val.sp.es
```

A continuación crearemos la alineación para poder hacer guided alignment, haciendo:

```
paste train.sp.en train.sp.es | sed 's/\t/ ||| /' > train.toalign
./fast_align -i train.toalign -d -v -o -p fwd_params >train.sp.en.es.align 2>fwd_err
```

Ahora ya podemos poner en marcha el entrenamiento, pero antes tomaremos el modelo model.npz del motor general y también los vocabularios vocab-en.yml y vocab-es.yml. Editaremos los siguientes apartados del archivo de configuración del entrenamiento: config-transformer-big.yml

```
early-stopping: 20
...
no-restore-corpus: true
...
no-reload: true
...
valid-reset-stalled: true
```

Una vez entrenado el motor podemos montar el servidor MTUOC. Puedes bajar el motor ya montado del siguiente enlace: [http://lpg.uoc.edu/seminarioTAN/semana_11/MTUOC-medicina4-finetuning-eng-spa.zip](http://lpg.uoc.edu/seminarioTAN/semana_11/MTUOC-medicina4-finetuning-eng-spa.zip)

Ahora podemos evaluar el sistema, traduciendo de evaluación inglés:

* [eval.en](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_11/eval.en)

Con el Marian genérico (el entrenado con Paracrawl v6) y el Finetuned, y calcular las métricas de evaluación comparando con el conjunto de evaluación español:

* [eval.es](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_11/eval.es)

Utilizando Sacrebleu, como ya sabemos hacerlo (u opcionalmente con Mateo), y obtenemos los siguientes resultados:

```
╒═══════════════════════════════════════╤═════════════════════╤════════════════════╤══════════════════════╕
│                                System │  BLEU (μ ± 95% CI)  │  TER (μ ± 95% CI)  │  chrF2 (μ ± 95% CI)  │
╞═══════════════════════════════════════╪═════════════════════╪════════════════════╪══════════════════════╡
│ Baseline: eval.en-MarianParacrawl6.es │  37.4 (37.4 ± 1.5)  │ 55.2 (55.2 ± 2.7)  │  62.0 (62.1 ± 1.3)   │
├───────────────────────────────────────┼─────────────────────┼────────────────────┼──────────────────────┤
│            eval.en-MarianFinetuned.es │  47.3 (47.4 ± 1.7)  │ 48.5 (48.5 ± 2.3)  │  67.7 (67.7 ± 1.3)   │
│                                       │    (p = 0.0010)*    │   (p = 0.0010)*    │    (p = 0.0010)*     │
╘═══════════════════════════════════════╧═════════════════════╧════════════════════╧══════════════════════╛
```

Como podemos ver, el sistema *finetuned* consigue una mejora próxima a los 10 puntos de BLEU, y también mejoras muy significativas en el resto de métricas.

Ahora podemos evaluar el sistema con el conjunto de evaluación de Merck, como hemos hecho en apartados anteriores, y comparar todos los sistemas entrenados esta semana. Si hacemos esto, no obstante, vemos que el sistema *finetuned* no consigue unos resultados satisfactorios.

```
╒══════════════════════════════════════╤═════════════════════╤════════════════════╤══════════════════════╕
│                               System │  BLEU (μ ± 95% CI)  │  TER (μ ± 95% CI)  │  chrF2 (μ ± 95% CI)  │
╞══════════════════════════════════════╪═════════════════════╪════════════════════╪══════════════════════╡
│        Baseline: evalMerck-OpusMT.es │  45.6 (45.5 ± 1.5)  │ 45.4 (45.4 ± 1.8)  │  67.4 (67.4 ± 1.1)   │
├──────────────────────────────────────┼─────────────────────┼────────────────────┼──────────────────────┤
│           evalMerck-MarianGeneric.es │  39.3 (39.3 ± 1.5)  │ 50.8 (50.8 ± 1.7)  │  63.5 (63.4 ± 1.2)   │
│                                      │    (p = 0.0010)*    │   (p = 0.0010)*    │    (p = 0.0010)*     │
├──────────────────────────────────────┼─────────────────────┼────────────────────┼──────────────────────┤
│                 evalMerck-Marian1.es │  31.9 (31.9 ± 1.3)  │ 59.1 (59.1 ± 1.6)  │  56.9 (56.9 ± 1.1)   │
│                                      │    (p = 0.0010)*    │   (p = 0.0010)*    │    (p = 0.0010)*     │
├──────────────────────────────────────┼─────────────────────┼────────────────────┼──────────────────────┤
│           evalMerck-MarianWeights.es │  37.7 (37.6 ± 1.4)  │ 51.4 (51.4 ± 1.6)  │  62.5 (62.5 ± 1.1)   │
│                                      │    (p = 0.0010)*    │   (p = 0.0010)*    │    (p = 0.0010)*     │
├──────────────────────────────────────┼─────────────────────┼────────────────────┼──────────────────────┤
│ evalMerck-MarianCorpusCombination.es │  39.5 (39.5 ± 1.4)  │ 49.5 (49.5 ± 1.6)  │  63.6 (63.6 ± 1.1)   │
│                                      │    (p = 0.0010)*    │   (p = 0.0010)*    │    (p = 0.0010)*     │
├──────────────────────────────────────┼─────────────────────┼────────────────────┼──────────────────────┤
│      evalMerck.en-MarianFinetuned.es │  27.4 (27.4 ± 1.2)  │ 67.3 (67.3 ± 2.1)  │  53.8 (53.8 ± 1.1)   │
│                                      │    (p = 0.0010)*    │   (p = 0.0010)*    │    (p = 0.0010)*     │
╘══════════════════════════════════════╧═════════════════════╧════════════════════╧══════════════════════╛
```

Si nos fijamos, para el conjunto de evaluación de Merk, que también es del ámbito médico, nuestro sistema *finetuned* incluso consigue peores resultados que el modelo genérico. Aunque es difícil establecer un motivo claro, es posible que se haya producido un *overfitting* del modelo, que se ha adaptado muy bien el corpus de entrenamiento, pero que al cambiar de textos a traducir no consiga hacerlo de forma eficiente.



