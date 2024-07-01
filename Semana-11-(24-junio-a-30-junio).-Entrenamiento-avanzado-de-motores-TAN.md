# 1. Introducción

Durante esta semana vamos a ver algunas técnicas de entrenamiento más avanzadas. Estas técnicas nos permitirán entrenar sistemas para pares de lenguas o bien temáticas para las que tengamos pocos segmentos paralelos. La semana próxima veremos una técnica complementaria: el entrenamiento de motores de traducción automática multilingües.

Durante la semana continuaremos trabajando con el motor de medicina inglés - español con el que estamos trabajando. Ahora veremos la manera de entrenar sistemas que combinen este corpus con corpus más grandes, concretamente utilizaremos el corpus Paracrawl una vez deduplicado y limpiado. Para hacer los experimentos podéis descargar los corpus de los siguientes enlaces:

* [medlineEMEA-eng-spa.txt.gz](http://lpg.uoc.edu/seminarioTAN/semana_11/medlineEMEA-eng-spa.txt.gz)
* [paracrawl-v6-uniq-clean-eng-spa.txt.gz](http://lpg.uoc.edu/seminarioTAN/semana_11/paracrawl-v6-uniq-clean-eng-spa.txt.gz)

Las técnicas que vamos a utilizar esta semana son:

* Uso de pesos (weights)
* Combinació de corpus paralelos

# 2. Lectura recomendada

Esta vez voy a recomendar una lectura para cada una de las técnicas que vayamos viendo.

**Uso de pesos (weights)**

[Boxing Chen, Colin Cherry, George Foster, and Samuel Larkin. (2017). Cost Weighting for Neural Machine Translation Domain Adaptation. In Proceedings of the First Workshop on Neural Machine Translation, pages 40–46, Vancouver. Association for Computational Linguistics.](https://aclanthology.org/W17-3205/)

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