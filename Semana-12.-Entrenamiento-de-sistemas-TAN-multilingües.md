# 1. Introducción

Esta semana vamos a aprender a entrenar un sistema de traducción automática neuronal multilingüe. Estos sistemas son capaces de traducir desde diversas lenguas hacia diversas lenguas. La ventaja de este tipo de sistema es que algunos de los pares de lenguas del sistema se pueden beneficiar de la información de un par de lenguas diferente. Estos sistemas se utilizan mucho, especialmente en aquellas situaciones en las que disponemos de recursos para un conjunto de lenguas relativamente similares, pero que para algunos pares hay pocos recursos y en cambio para otros pares de lenguas hay más recursos. Estos sistemas son capaces de traducir entre pares de lenguas para los que no hay ningún recurso, fenómeno que se denomina *zero-shot* translator.

En esta semana aprenderemos a entrenar un sistema de traducción automática capaz de traducir del español al francés, catalán, occitano y aranés. Como veremos, recursos español-francés y español-catalán hay muchísimos, mientras que español-occitano hay muy pocos y español-aranés son prácticamente inexistentes.

Recordad que el aranés es una lengua que se habla en el Valh d'Aran, en Cataluña y que es oficial en todo el territorio de la Comunidad Autónoma de Catalunya. El aranés es una variante del gascón, que a su vez es una de las variantes del occitano.

# 2. Lectura recomendada

[Johnson, M., Schuster, M., Le, Q., Krikun, M., Wu, Y., Chen, Z., ... & Dean, J. (2017). Google’s Multilingual Neural Machine Translation System: Enabling Zero-Shot Translation. Transactions of the Association for Computational Linguistics, 5, 339-351.](https://aclanthology.org/Q17-1024/)


# 3. Recursos

Para en entrenamiento de este modelo multilingüe utilizaremos los siguientes recursos:

* **spa-cat**: 5M segmentos aleatorios del paracrawl spa cat, una vez hecho el rescoring.
* **spa-fra**: 5M segmentos aleatorios del multiparacrawl una vez limpiado
* **spa-oci**: 1.313.088 segmentos que provienen del NLLB rescored (108.440 segmentos), un corpus de la wikipedia creado a partir de los dumps (55.112 segmentos) y todos los segmentos de la wikipedia occitana bactranslated con Apertium al español (1.151.205 segmentos)
* **spa-oci_aran**: no disponemos de recursos paralelos y hacemos backtranslation con Apertium del corpus [PILAR ](https://github.com/transducens/PILAR) (297.557 segmentos)

Podéis descargar todos estos recursos del siguiente enlace: [http://lpg.uoc.edu/seminarioTAN/semana_12/corpora.zip](http://lpg.uoc.edu/seminarioTAN/semana_12/corpora.zip)

# 4. Preprocesamiento

## 4.1. Cálculo del modelo de SentencePiece

En este experimentos vamos a calcular el modelo de SentencePiece manualmente. Nos interesa tener una muestra más o menos equilibrada de cada una de las lenguas en juego: español, catalán, francés, occitano y aranés. Vamos a utilizar todos los segmentos del corpus occitano (1.313.088) y los mismos para el resto de lenguas. Para el aranés sólo disponems de 297.557 segmentos y por eso los vamos a utilizar todos. Recordad que los segmentos en las lenguas están todos en corpus paralelos, y por eso vamos a seleccionar una de las partes y tomar lo segmentos requeridos. El siguiente conjunto de operaciones nos permiten obtener esto:


```
cut -f 1 corpus-spa-oci.txt > spa.txt
cut -f 2 corpus-spa-oci.txt > oci.txt
corpus-spa-cat.txt | head -n 1313088 | cut -f 2 > cat.txt
shuf corpus-spa-fra.txt | head -n 1313088 | cut -f 2 > fra.txt
cut -f 2 corpus-spa-oci_aran.txt > oci_aran.txt
```

Concatenamos y desordenamos aleatoriamente todos los corpus de las lenguas:

```
cat spa.txt cat.txt fra.txt oci.txt oci_aran.txt | shuf > toSP.txt
```

con el corpus toSP.txt calcularemos el modelo de SentencePiece. En este punto es muy importante tener en cuenta que el corpus paralelo de entrenamiento tendrá añadidas unas marcas que no indicarán la lengua de llegada de cada segmento paralelo. Estas marcas pueden ser las siguientes: <2cat>, <2fra>, <2oci> y <2oci_aran> (pueden ser diferentes si lo prefieres). Al calcular el modelo de SentencePiece nos tenemos que asegurar que estas marcas se tratan como una unidad y que no se van a separar. Para ello utilizamos la opción **user_defined_symbols**:

```
spm_train --input=toSP.txt --model_prefix=spmodel --vocab_size=8000 --character_coverage=1  --model_type=bpe --user_defined_symbols="<2cat>,<2fra>,<2oci>,<2oci_aran>"
```
Fijaros también que utilizamos un tammaño de vocabulario bastante pequeño (8000). En los modelos multilingües se acostumbra a utilizar tamaños de vocabulario pequeños para que más palabras se dividan en *pieces* y se puedan aprovechar las *pieces* de las otras lenguas.

Una vez acabado el proceso dispondremos del modelo de SentencePiece: [spmodel.model](https://github.com/mtuoc/seminario_online_TAN/blob/main/semana_12/spmodel.model)

## 4.2. Prefijo de lengua de llegada

Ahora tenemos que añadir los prefijos de lengua de llegada a cada corpus paralelo. Lo podemos hacer con el siguiente conjunto de operaciones:

```
sed -i -e 's/^/<2cat> /' corpus-spa-cat.txt
sed -i -e 's/^/<2fra> /' corpus-spa-fra.txt
sed -i -e 's/^/<2oci> /' corpus-spa-oci.txt
sed -i -e 's/^/<2oci_aran> /' corpus-spa-oci_aran.txt
```

## 4.3. Creación de los corpus train, val y eval

Primero vamos a obtener un corpus concatenando los corpus paralelos con marcas de lengua de llegada:

```
cat corpus-spa-*.txt | shuf > corpus-multiling.txt
```

Y ahora podemos dividirlo en val (5000 segmentos), eval (5000 segmentos) y train el resto. Fijaros que se pueden hacer operaciones matemáticas básicas en terminal utilizando **expr**.

```
cat corpus-spa-*.txt | shuf > corpus-multiling.txt
head -n 5000 corpus-multiling.txt > val-multiling.txt
head -n 10000 corpus-multiling.txt | tail -n 5000 > eval-multiling.txt
wc -l corpus-multiling.txt 
    11610645 corpus-multiling.txt
expr 11610645 - 10000
    11600645
tail -n 11600645 corpus-multiling.txt > train-multiling.txt
```

Ahora podemos dividir por lenguas los corpus val, eval y train. Fijaros que la lengua de partida es español, pero la de llegada pueden ser diversas (utilizaremos el código TL)

```
cut -f 1 val-multiling.txt > val.es
cut -f 2 val-multiling.txt > val.TL
cut -f 1 eval-multiling.txt > eval.es
cut -f 2 eval-multiling.txt > eval.TL
cut -f 1 train-multiling.txt > train.es
cut -f 2 train-multiling.txt > train.TL
```

## 4.3. Codificación de los corpus con SentencePiece

Ahora ya podemos codificar con SentencePiece los corpus train y val (el eval no es necesario). Podemos escribir:

```
spm_encode --model=spmodel.model --output_format=piece --extra_options=bos:eos < train.es > train.sp.es
spm_encode --model=spmodel.model --output_format=piece --extra_options=bos:eos < train.TL > train.sp.TL
spm_encode --model=spmodel.model --output_format=piece --extra_options=bos:eos < val.es > val.sp.es
spm_encode --model=spmodel.model --output_format=piece --extra_options=bos:eos < val.TL > val.sp.TL
```

En este experimento no vamos a realizar guided alignment, aunque también sería posible hacerlo de la manera habitual.

Puedes descargar todos los archivos resultantes del preprocesamiento del siguiente enlace: [http://lpg.uoc.edu/seminarioTAN/semana_12/preprocesamiento.zip](http://lpg.uoc.edu/seminarioTAN/semana_12/preprocesamiento.zip)

# 5. Entrenamiento

Tal como tenemos preprocesado el corpus el entrenamiento se realiza de manera normal, sin ningún cambio específico por tratarse de un sistema multilingüe. Intenta preparar el entrenamiento como ya sabemos e intenta poner el entrenamiento en marcha. Si dispones de unidades GPU, completa el entrenamiento, si no, páralo pasado unos minutos.

Puedes descargar el resultado del entrenamiento del siguiente enlace: 

# 6. Montaje y configuración del servidor


# 7. Evaluación

