# 1. Introducción

Esta semana aprenderemos a evaluar sistemas de traducción automática mediante métricas automáticas. La evaluación de sistemas de traducción automática es, en sí misma, una área de investigación muy activa. Es importante evaluar los sistemas que entrenamos para saber si obtenemos mejor calidad o no que los sistemas existentes o nuestros sistemas anteriores. Esta evaluación interesa que sea rápida y barata, por lo que habitualmente se realiza mediante métricas automáticas. Pero métricas de evaluación hay muchísimas y no correlacionan siempre entre ellas ni con los evaluadores humanos.

Así, esta semana aprenderemos a obtener algunas de las métricas más habituales de forma rápida y fácil, y compararemos los sistemas entrenados con sistemas comerciales para los mismos pares de lenguas. En las dos próximas semanas aprenderemos algunas técnicas más avanzadas de entreamiento de sistemas y podremos ver si aplicando alguna de estas técnicas obtenemos mejores valores para estas métricas.

# 2. Lectura recomendada

Esta semana os recomiendo la siguiente lectura:

[Chauhan, S., & Daniel, P. (2023). A comprehensive survey on various fully automatic machine translation evaluation metrics. Neural Processing Letters, 55(9), 12663-12717.](https://link.springer.com/article/10.1007/s11063-022-10835-4)

Además, para las diferentes herramientas de evaluación que trabajaremos, os propondré leer el artículo científico relacionado de forma optativa.

# 3. Procedimiento genérico de evaluación de sistemas de TA mediante métricas automáticas

En el momento de entrenar un sistema de traducción automática acostrumbramos a dividir el corpus en train, val y eval. Este último conjunto, el eval, es el que utilizaremos para llevar a cabo la evaluación automática del sistema. Es muy importante que no hayan segmentos comunes entre estos tres conjuntos de evaluación, y por eso cuando procesamos el corpus eliminamos los segmentos repetidos.

Entonces si tenemos un conjunto de evaluación, por ejemplo, eval.en y eval.es (donde cada segmento de los archivos están relacionados línea a línea) y queremos evaluar un sistema de traducción automática inglés - español, lo que haremos será traducir el archivo eval.es al español con el sistema que queremos evaluar (por ejemplo, un sistema Marian que hemos entrenado). Si llamamos al archivo resultante eval.en-Marian.es (o cualquier otro nombre que queráis), tenemos ahora los siguientes archivos:

* eval.en: es el archivo que contiene los segmentos originales (*source*)
* eval.es: es el archivo que contiene las traducciones de referencia (*references*)
* eval.es-Marian.es: el archivo que contiene las traducciones con un sistema de TA que queremos evaluar (*hypotheses*)

Las métrica automáticas comparan las referencias con las hipótesis para obtener una cifra indicativa de la calidad del sistema.

En el momento de preprocesar el corpus de medicina obtuvimos el siguiente conjunto de evaluación:

* [eval.en](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_10/eval.en)
* [eval.es](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_10/eval.es)

Al reservar los segmentos para la evaluación escogimos 5.000 segmentos. Quizás este número sea excesivo y nos interese hacer la evaluación con un número menor de segmentos, por ejemplo 1.000. Esto puede ser interesante sobretodo si pretendemos comparar los resultados con los de sistemas comerciales de pago (como Google Translate o DeepL), para no incurrir en gastos excesivos. Vamos a crear unos conjuntos de evaluación de 1.000 segmentos haciendo:

```
head -n 1000 eval.en > eval1K.en
head -n 1000 eval.es > eval1K.es
```

Y obtenemos los archivos:

* [eval1K.en](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_10/eval1K.en)
* [eval1K.es](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_10/eval1K.es)

Ahora vamos a traducir estos archivos con diversos motores de traducción automática, concretamente:

* Un sistema inglés-español de OpusMT
* El sistema que entrenamos de medicina y con el que configuramos un servidor MTUOC
* Google Translate
* DeepL

Para traducir con estos sistemas los podéis poner en marcha (para Google Translate y DeepL necesitaréis la API Key y si no la tenéis no hace falta que traduzcáis con estos sistemas) y utilizar MTUOC-Translator-lite.py (que se puede descargar de [https://github.com/aoliverg/MTUOC-translator](https://github.com/aoliverg/MTUOC-translator).No obstante, más adelante podréis descargar el resultado de las traducciones.

`python3 MTUOC-Translator-lite.py --ip 192.168.1.45 --port 8000 --type MTUOC -i eval1K.en -o eval1K.en-medicina1.es`

Ajustad la IP y el puerto a vuestros datos reales. Dad al fichero de salida nombres que recuerden al sistema que estáis utilizando.


# 4. Evaluación y comparación de sistemas con Mateo

Este es un sistema online muy sencillo de utilizar que permite evaluar y comparar sistemas de traducción automática utilizando diversas métricas automáticas. El sistema está descrito en el siguiente artículo:

[Vanroy, B., Tezcan, A., & Macken, L. (2023). MATEO: MAchine Translation Evaluation Online. In M. Nurminen, J. Brenner, M. Koponen, S. Latomaa, M. Mikhailov, F. Schierl, … H. Moniz (Eds.), Proceedings of the 24th Annual Conference of the European Association for Machine Translation (pp. 499–500). Tampere, Finland: European Association for Machine Translation (EAMT).](https://aclanthology.org/2023.eamt-1.52/)

Se puede acceder a Mateo desde este enlace: [https://mateo.ivdnt.org/Evaluate](https://mateo.ivdnt.org/Evaluate)

El sistema es muy fácil e intuitivo. Tenéis la explicación de cómo utilizar este sistema en este [vídeo](https://youtu.be/_0JQW-a6Dg4).

# 5. Sacrebleu

Sacrebleu ([https://github.com/mjpost/sacrebleu](https://github.com/mjpost/sacrebleu)) es un programa que nos permite realizar la evaluación y comparación de sistemas de traducción automática desde el terminal. De hecho, para tres métricas concretas (BLEU, chrF y TER) Mateo utiliza internatmente a Sacrebleu.

Opcionalmente podéis leer el artículo sobre esta herramienta:

[Matt Post. 2018. [A Call for Clarity in Reporting BLEU Scores](https://aclanthology.org/W18-6319). In Proceedings of the Third Conference on Machine Translation: Research Papers, pages 186–191, Brussels, Belgium. Association for Computational Linguistics.](https://aclanthology.org/W18-6319/)

La instalación de sacrebleu es muy sencilla, ya que se hace con pip:

`pip3 install sacrebleu`

El programa ofrece la ayuda mediante la opción -h.

Vamos a ver algunos casos típicos de evaluación de sistemas.

**Evaluación de un único sistema**

Si escribimos:

`sacrebleu eval1K.es -i eval1K.en-OpusMT.es`

Evaluamos con la métrica por defecto (BLEU) un único sistema, y nos ofrece la siguiente salida:

```
{
 "name": "BLEU",
 "score": 56.5,
 "signature": "nrefs:1|case:mixed|eff:no|tok:13a|smooth:exp|version:2.4.2",
 "verbose_score": "79.0/62.7/51.9/43.5 (BP = 0.977 ratio = 0.977 hyp_len = 21513 ref_len = 22018)",
 "nrefs": "1",
 "case": "mixed",
 "eff": "no",
 "tok": "13a",
 "smooth": "exp",
 "version": "2.4.2"
}
```

Donde vemos que el sistema obtiene un 56.5 de BLEU. La *signature* es una información interesante, ya que proporciona la configuración exacta de la métrica.

Si queremos obtener también los valores de TER y chrF, escribiremos:

`sacrebleu eval1K.es -i eval1K.en-OpusMT.es -m bleu chrf ter`

Y obtenemos:

```
[
{
 "name": "BLEU",
 "score": 56.5,
 "signature": "nrefs:1|case:mixed|eff:no|tok:13a|smooth:exp|version:2.4.2",
 "verbose_score": "79.0/62.7/51.9/43.5 (BP = 0.977 ratio = 0.977 hyp_len = 21513 ref_len = 22018)",
 "nrefs": "1",
 "case": "mixed",
 "eff": "no",
 "tok": "13a",
 "smooth": "exp",
 "version": "2.4.2"
},
{
 "name": "chrF2",
 "score": 75.3,
 "signature": "nrefs:1|case:mixed|eff:yes|nc:6|nw:0|space:no|version:2.4.2",
 "nrefs": "1",
 "case": "mixed",
 "eff": "yes",
 "nc": "6",
 "nw": "0",
 "space": "no",
 "version": "2.4.2"
},
{
 "name": "TER",
 "score": 35.8,
 "signature": "nrefs:1|case:lc|tok:tercom|norm:no|punct:yes|asian:no|version:2.4.2",
 "nrefs": "1",
 "case": "lc",
 "tok": "tercom",
 "norm": "no",
 "punct": "yes",
 "asian": "no",
 "version": "2.4.2"
}
]
```
Podemos cambiar el formato de salida haciendo:

`sacrebleu eval1K.es -i eval1K.en-OpusMT.es -m bleu chrf ter --format text`

Con lo que obtenemos:

```
        BLEU|nrefs:1|case:mixed|eff:no|tok:13a|smooth:exp|version:2.4.2 = 56.5 79.0/62.7/51.9/43.5 (BP = 0.977 ratio = 0.977 hyp_len = 21513 ref_len = 22018)
      chrF2|nrefs:1|case:mixed|eff:yes|nc:6|nw:0|space:no|version:2.4.2 = 75.3
TER|nrefs:1|case:lc|tok:tercom|norm:no|punct:yes|asian:no|version:2.4.2 = 35.8
```

**Comparación de sistemas**

Podemos comparar dos sistemas escribiendo:

`sacrebleu eval1K.es -i eval1K.en-OpusMT.es eval1K.en-medicina1.es -m bleu chrf ter --format text`

Que nos devuelve:

```
╒════════════════════════╤════════╤═════════╤═══════╕
│                 System │  BLEU  │  chrF2  │  TER  │
╞════════════════════════╪════════╪═════════╪═══════╡
│    eval1K.en-OpusMT.es │  56.5  │  75.3   │ 35.8  │
├────────────────────────┼────────┼─────────┼───────┤
│ eval1K.en-medicina1.es │  59.7  │  76.1   │ 36.1  │
╘════════════════════════╧════════╧═════════╧═══════╛

-----------------
Metric signatures
-----------------
 - BLEU       nrefs:1|case:mixed|eff:no|tok:13a|smooth:exp|version:2.4.2
 - chrF2      nrefs:1|case:mixed|eff:yes|nc:6|nw:0|space:no|version:2.4.2
 - TER        nrefs:1|case:lc|tok:tercom|norm:no|punct:yes|asian:no|version:2.4.2
```

Podemos comparar todos los sistemas que consideremos necesarios:

`sacrebleu eval1K.es -i eval1K.en-OpusMT.es eval1K.en-medicina1.es eval1K.en-GoogleT.es eval1K.en-DeepL.es -m bleu chrf ter --format text`

Obteniendo:

```

╒════════════════════════╤════════╤═════════╤═══════╕
│                 System │  BLEU  │  chrF2  │  TER  │
╞════════════════════════╪════════╪═════════╪═══════╡
│    eval1K.en-OpusMT.es │  56.5  │  75.3   │ 35.8  │
├────────────────────────┼────────┼─────────┼───────┤
│ eval1K.en-medicina1.es │  59.7  │  76.1   │ 36.1  │
├────────────────────────┼────────┼─────────┼───────┤
│   eval1K.en-GoogleT.es │  54.5  │  73.9   │ 37.6  │
├────────────────────────┼────────┼─────────┼───────┤
│     eval1K.en-DeepL.es │  54.6  │  73.9   │ 37.7  │
╘════════════════════════╧════════╧═════════╧═══════╛

-----------------
Metric signatures
-----------------
 - BLEU       nrefs:1|case:mixed|eff:no|tok:13a|smooth:exp|version:2.4.2
 - chrF2      nrefs:1|case:mixed|eff:yes|nc:6|nw:0|space:no|version:2.4.2
 - TER        nrefs:1|case:lc|tok:tercom|norm:no|punct:yes|asian:no|version:2.4.2
```

**Cálculo de la significancia estadística**

Además de saber si un sistema es mejor que otro para una determinada métrica, es interesante saber si esta mejora es significativa. Esot lo podemos hacer escribiendo:

`sacrebleu eval1K.es -i eval1K.en-OpusMT.es eval1K.en-medicina1.es eval1K.en-GoogleT.es eval1K.en-DeepL.es -m bleu chrf ter --paired-bs --format text`

Y obtenemos:

```

╒═══════════════════════════════╤═════════════════════╤══════════════════════╤════════════════════╕
│                        System │  BLEU (μ ± 95% CI)  │  chrF2 (μ ± 95% CI)  │  TER (μ ± 95% CI)  │
╞═══════════════════════════════╪═════════════════════╪══════════════════════╪════════════════════╡
│ Baseline: eval1K.en-OpusMT.es │  56.5 (56.5 ± 1.6)  │  75.3 (75.3 ± 1.1)   │ 35.8 (35.8 ± 1.5)  │
├───────────────────────────────┼─────────────────────┼──────────────────────┼────────────────────┤
│        eval1K.en-medicina1.es │  59.7 (59.7 ± 1.7)  │  76.1 (76.1 ± 1.1)   │ 36.1 (36.2 ± 1.6)  │
│                               │    (p = 0.0010)*    │    (p = 0.0150)*     │    (p = 0.2138)    │
├───────────────────────────────┼─────────────────────┼──────────────────────┼────────────────────┤
│          eval1K.en-GoogleT.es │  54.5 (54.5 ± 1.5)  │  73.9 (73.9 ± 1.0)   │ 37.6 (37.6 ± 1.4)  │
│                               │    (p = 0.0010)*    │    (p = 0.0010)*     │   (p = 0.0010)*    │
├───────────────────────────────┼─────────────────────┼──────────────────────┼────────────────────┤
│            eval1K.en-DeepL.es │  54.6 (54.6 ± 1.5)  │  73.9 (73.9 ± 1.0)   │ 37.7 (37.7 ± 1.4)  │
│                               │    (p = 0.0010)*    │    (p = 0.0010)*     │   (p = 0.0010)*    │
╘═══════════════════════════════╧═════════════════════╧══════════════════════╧════════════════════╛

------------------------------------------------------------
Paired bootstrap resampling test with 1000 resampling trials
------------------------------------------------------------
 - Each system is pairwise compared to Baseline: eval1K.en-OpusMT.es.
   Actual system score / bootstrap estimated true mean / 95% CI are provided for each metric.

 - Null hypothesis: the system and the baseline translations are essentially
   generated by the same underlying process. For a given system and the baseline,
   the p-value is roughly the probability of the absolute score difference (delta)
   or higher occurring due to chance, under the assumption that the null hypothesis is correct.

 - Assuming a significance threshold of 0.05, the null hypothesis can be rejected
   for p-values < 0.05 (marked with "*"). This means that the delta is unlikely to be attributed
   to chance, hence the system is significantly "different" than the baseline.
   Otherwise, the p-values are highlighted in red.

 - NOTE: Significance does not tell whether a system is "better" than the baseline but rather
   emphasizes the "difference" of the systems in terms of the replicability of the delta.

-----------------
Metric signatures
-----------------
 - BLEU       nrefs:1|bs:1000|seed:12345|case:mixed|eff:no|tok:13a|smooth:exp|version:2.4.2
 - chrF2      nrefs:1|bs:1000|seed:12345|case:mixed|eff:yes|nc:6|nw:0|space:no|version:2.4.2
 - TER        nrefs:1|bs:1000|seed:12345|case:lc|tok:tercom|norm:no|punct:yes|asian:no|version:2.4.2
(env) aoliverg@891GKL3:/mnt/c/recerca/seminario-TAN/semana10$
```

Consulta la documentación del programa para obtener información adicional y otros métodos de cálculo de la significancia estadística.


# 6. COMET

COMET ([https://unbabel.github.io/COMET/html/index.html](https://unbabel.github.io/COMET/html/index.html)) proporciona una serie de herramientas que se pueden utilizar tanto para evaluar sistemas de traducción automática como para entrenar modelos y desarrollar métricas propias.

Es importante tener en cuenta que COMET dispone de una serie de modelos que se pueden descargar del siguiente [enlace]/https://unbabel.github.io/COMET/html/models.html#comet-metrics).

Inicialmente trabajaremos con el modelo por defecto: [wmt21-comet-da](https://unbabel-experimental-models.s3.amazonaws.com/comet/wmt21/wmt21-comet-da.tar.gz); y posteriormente analizaremos nos pocos modelos más.

## 6.1. Instalación de COMET

COMET se puede instalar directamente con pip:

```
pip3 install --upgrade pip  # ensures that pip is current
pip3 install unbabel-comet
```

(o pip y con o sin sudo o bien en un entorno virtual de Python).

