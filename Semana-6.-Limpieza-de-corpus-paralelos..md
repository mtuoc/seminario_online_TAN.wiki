# 1. Introducción

Tanto si hemos obtenido un corpus paralelo de Internet como si lo hemos creado nosotros mismos será altamente recomendable realizar algunas operaciones de limpieza del corpus.  Los corpus paralelos pueden presentar diversos problemas:

* Presencia de caracteres representados por su entidad html/xml. Por ejemplo, nos podemos encontrar con algunos " o á junto con algunos casos del caracter correspondiente en el corpus.
* Segmentos vacíos en alguna de las lenguas.
* Segmentos en lenguas diferentes de las requeridas.
* Segmentos con un percentage alto de expresiones numéricas.
* Segmentos con etiquetas XML. Normalmente se entrenan los sistemas con corpus donde se han eliminado estas etiquetas.
* Errores de codificación de caracteres.
* Segmentos con caracteres no imprimibles.

y un largo etc.

Además, también es posible que incluso siendo el segmento de partida en la lengua de partida y el de llegada en la lengua de llegada, estos realmente no sean equivalentes de traducción.

Esta semana aprenderemos a realizar diversas operaciones de limpieza en corpus paralelos.

# 2. Lectura recomendada

Esta semana os propongo la lectura de dos artículos sobre herramientas que realizan operaciones similares a las que utilizaremos nosotros durante esta semana:

[Ramírez‐Sánchez, G., Zaragoza-Bernabeu, J., Bañón, M., & Ortiz-Rojas, S. (2020, November). Bifixer and bicleaner: two open-source tools to clean your parallel data. In Proceedings of the 22nd Annual Conference of the European Association for Machine Translation (pp. 291-298).](https://aclanthology.org/2020.eamt-1.31/)

[Zaragoza-Bernabeu, J., Ramírez‐Sánchez, G., Bañón, M., & Ortiz-Rojas, S. (2022, June). Bicleaner AI: Bicleaner goes neural. In Proceedings of the Thirteenth Language Resources and Evaluation Conference (pp. 824-831).](https://aclanthology.org/2022.lrec-1.87/)

# 3. Limpieza de corpus

En el conjunto de herramientas del proyecto MTUOC disponemos de [MTUOC-clean-parallel-corpus](https://github.com/mtuoc/MTUOC-clean-parallel-corpus). Este script dispone de la opción -h que muestra la ayuda:

```
python3 MTUOC-clean-parallel-corpus.py  -h
usage: MTUOC-clean-parallel-corpus.py [-h] -i INPUTFILE -o OUTPUTFILE [-a] [--remove_control_characters]
                                      [--remove_non_printable] [--norm_apos] [--norm_unicode] [--remove_tags]
                                      [--unescape_html] [--fixencoding] [--remove_empty] [--remove_short REMOVE_SHORT]
                                      [--remove_equal] [--remove_NUMPC REMOVE_NUMPC] [--remove_URLPC REMOVE_URLPC]
                                      [--remove_URL] [--escapeforMoses] [--stringFromFile STRINGFROMFILE]
                                      [--regexFromFile REGEXFROMFILE] [--vSL VSL] [--vTL VTL]
                                      [--vSetLanguages VSETLANGUAGES] [--vTNOTL VTNOTL] [--noUPPER] [--verbose]

MTUOC program for cleaning tab separated parallel corpora.

options:
  -h, --help            show this help message and exit
  -i INPUTFILE, --in INPUTFILE
                        The input file.
  -o OUTPUTFILE, --out OUTPUTFILE
                        The output file.
  -a, --all             Performs default cleaning actions.
  --remove_control_characters
                        Remove control characters.
  --remove_non_printable
                        Remove control characters.
  --norm_apos           Normalize apostrophes.
  --norm_unicode        Normalize unicode characters to NFKC.
  --remove_tags         Removes html/XML tags.
  --unescape_html       Unescapes html entities.
  --fixencoding         Tries to restore errors in encoding.
  --remove_empty        Removes segments with empty SL or TL segments.
  --remove_short REMOVE_SHORT
                        Removes segments with less than the given number of characters.
  --remove_equal        Removes segments with equal SL or TL segments.
  --remove_NUMPC REMOVE_NUMPC
                        Removes segments with a percent of numbers higher than the given.
  --remove_URLPC REMOVE_URLPC
                        Removes segments with a percent of URLs higher than the given.
  --remove_URL          Removes segments with URLs.
  --escapeforMoses      Replaces [ ] and | with entities.
  --stringFromFile STRINGFROMFILE
                        Removes segments containing strings from the given file (one string per line).
  --regexFromFile REGEXFROMFILE
                        Removes segments matching regular expressions from the given file (one regular expression per
                        line).
  --vSL VSL             Verify language of source language segments.
  --vTL VTL             Verify language of target language segments.
  --vSetLanguages VSETLANGUAGES
                        Set the possible languages (separated by ",". For example: en,es,fr,ru,ar,zh.)
  --vTNOTL VTNOTL       Verify target language not being a given one (to avoid having SL in TL, for example).
  --noUPPER             Deletes the segment if it is uppercased (either source or target segment).
  --verbose             If set, shows the actions on standard output.
```

Si nos fijamos, este programa tiene una gran cantidad de opciones diferentes. Para facilitar su uso, dispone también de la opción -a --all, que realiza las opciones de limpieza más habituales, concretamente:

* Remove control characters
* Remove non printable characters
* Normalization of apostrophes
* Normalization of unicode characters
* Remove tags
* Unescape html characters
* Fix encoding errors
* Remove empty segments
* Remove short segments (less than 5characters)
* Remove segments with more thant 60% of numerical characters
* Remove segments with equal source and target segments
* Remove segments with more than 10% of segments in URLs

Ahora vamos a ver unos cuantos ejemplos de uso con los archivos que hemos ido creando durante las pasadas semanas,

En primer lugar vamos a hacer una limpieza básica al corpus EMEA eng-spa una vez eliminados los archivos. Puedes descargar este archivo desde [http://lpg.uoc.edu/seminarioTAN/semana_6/corpusEMEA-uniq-eng-spa.txt](http://lpg.uoc.edu/seminarioTAN/semana_6/corpusEMEA-uniq-eng-spa.txt), o bien escribiendo en el terminal:

`wget http://lpg.uoc.edu/seminarioTAN/semana_6/corpusEMEA-uniq-eng-spa.txt`

Para hacer la limpieza con las opciones más habituales mediante la opción -a. Así, podemos escribir:

`python3 MTUOC-clean-parallel-corpus.py -i corpusEMEA-uniq-eng-spa.txt -o corpusEMEA-uniq-clean-eng-spa.txt -a`

Ahora podemos contar los segmentos para observar si se han eliminado algunos de los segmentos:

```
wc -l corpusEMEA-uniq-*                                      
1111327 corpusEMEA-uniq-clean-eng-spa.txt                                                                               
1144260 corpusEMEA-uniq-eng-spa.txt                                                                                     
2255587 total
```

Puedes descargar el archivo resultante de la limpieza de este enlace: [http://lpg.uoc.edu/seminarioTAN/semana_6/corpusEMEA-uniq-clean-eng-spa.txt](http://lpg.uoc.edu/seminarioTAN/semana_6/corpusEMEA-uniq-clean-eng-spa.txt)

El programa de limpieza permite también verificar las lenguas de los segmentos y eliminarlos si los segmentos no están en la lengua correcta. Ahora podemos limpiar el archivo resultante de la alineación mediante SBERT aliSBERT-uniq-brut-eng-spa.txt que podéis recuperar del siguiente enlace: [http://lpg.uoc.edu/seminarioTAN/semana_4/aliSBERT-uniq-brut-eng-spa.txt](http://lpg.uoc.edu/seminarioTAN/semana_4/aliSBERT-uniq-brut-eng-spa.txt). Podemos escribir:

`python3 MTUOC-clean-parallel-corpus.py -i aliSBERT-uniq-brut-eng-spa.txt -o aliSBERT-uniq-clean-eng-spa.txt -a --vSL en --vTL es --vSetLanguages en,es --verbose`

Con la opción --vSL indicamos la lengua de partida y con --vTL la de llegada. --vSetLanguages nos permite limitar el número de lenguas a detectar. Esto puede ser muy útil cuando estamos muy seguros que no pueden haber otras lenguas en juego. La opción --verbose nos permite ver en pantalla las acciones que realiza el programa de limpieza. Si las observamos veremos algo como esto:

```
TARGET NOT MATCHING: es en 'ALERTA DE MEDWATCH'
TARGET NOT MATCHING: es en 'Acute Supplementation of Yerba Mate Extract Did Not Change Muscle Strength in Physically Active Men Following the Strength Muscle Test:'
TARGET NOT MATCHING: es en 'Senokot Package Labeling, Purdue Products, L.'
```

Si os fijáis, en el primer caso detecta el segmento como inglés cuando en realidad está en español. De hecho ALERTA y DE son español, pero MEDWATCH es un nombre de un producto o servicio que está en inglés. Es muy habitual que para segmentos cortos, la detección de lengua no funcione correctamente. En el segundo caso la oración se detecta correctamente en inglés, cuando debería estar en castellano. Parece que este segmento es una referencia a un título de un artículo en inglés. Y en el tercer caso se trata del nombre de un compañía, que está en inglés pero se mantiene en español.

Es decir, la detección de lengua no es fiable para segmentos cortos, y podemos eliminar segmentos correctos. Pero normalmente, si el corpus es de tamaño suficiente, es mejor eliminar cosas correctas que que queden cosas incorrectas.

Puedes descargar el archivo resultante de la limpieza de este enlace: [http://lpg.uoc.edu/seminarioTAN/semana_6/aliSBERT-uniq-clean-eng-spa.txt](http://lpg.uoc.edu/seminarioTAN/semana_6/aliSBERT-uniq-clean-eng-spa.txt)

Por último limpiaremos de la misma manera el corpus resultante de alinear la descarga de Medline utilizando hunalign: medline-uniq-eng-spa.txt, que podéis recuperar del siguiente enlace:  [http://lpg.uoc.edu/seminarioTAN/semana_6/medline-uniq-eng-spa.txt](http://lpg.uoc.edu/seminarioTAN/semana_6/medline-uniq-eng-spa.txt)

`python3 MTUOC-clean-parallel-corpus.py -i medline-uniq-eng-spa.txt -o medline-uniq-clean-eng-spa.txt -a --vSL en --vTL es --vSetLanguages en,es`

Podéis descargar el resultado de la limpieza de [http://lpg.uoc.edu/seminarioTAN/semana_6/medline-uniq-clean-eng-spa.txt](http://lpg.uoc.edu/seminarioTAN/semana_6/medline-uniq-clean-eng-spa.txt)

# 3. *Rescoring* de corpus

En el apartado anterior hemos visto una serie de operaciones de limpieza para corpus paralelos. Entre estas operaciones, existe la posibilidad de verificar las lenguas de los segmentos para asegurarnos que estas lenguas sean las correctas. Pero entre todas esas operaciones ninguna verifica que el segmento original y el traducido sean realmente equivalentes de traducción. Es posible que las lenguas de los segmentos de partida y de llegada sean correctas, pero que los dos segmentos no sean equivalentes de traducción.

En este apartado explicamos un algoritmo que reverifica las lenguas de partida y de llegada y que, además, comprueba si los segmentos originales y traducidos son equivalentes de traducción. Para hacer esta verificación representa el segmento original y traducido mediante un mismo modelo de sentence embeddings multilingüe. Una vez tenemos estos dos segmentos representados por sus sentence embeddings, dado que se han representado con el mismo modelo multilingüe, estarán dentro del mismo espacio vectoria y podremos calcular alguna medida de similitud, como por ejemplo una basada en la coseno entre los vectores. Si esta medida de similitud es suficientemente alta, podremos deducir que los segmentos son equivalentes de traducción. En cambio, si esta similitud es baja, podremos deducir que no son equivalentes de traducción. No hay un valor concreto que discrimine lo que es traducción o no, y tendremos que tomar algun valor de compromiso entre estar seguros que son equivalentes y no eliminar demasiados segmentos paralelos.

En el siguiente artículos se dan más detalles sobre el funcionamiento de este algoritmo (es una lectura recomendada para aquellos que quieran saber más detalles, pero no es obligatoria para seguir la actividad:

[Oliver, A., & Álvarez, S. (2023). Filtering and rescoring the CCMatrix corpus for Neural Machine Translation training. In Proceedings of the 24th Annual Conference of the European Association for Machine Translation (pp. 39-45)](https://aclanthology.org/2023.eamt-1.5/)



El proceso de rescoring puede ser lento y conviene tener paciencia para corpus muy grandes. Para probar el algoritmo hemos creado un archivo de 100 segmentos que contiene más o menos la mitad de los pares de segmentos que son equivalentes de traducción y la mitad que no lo son: [medline-part-toscore.txt](https://github.com/mtuoc/seminario_online_TAN/blob/main/semana_6/medline-part-toscore.txt)

Entonces, para ejecutar el programa MTUOC-PCorpus-rescorer.py escribiremos:

(no olvides descargar el modelo de detección de lengua)

`wget https://dl.fbaipublicfiles.com/fasttext/supervised-models/lid.176.bin`

Y entonces:

`python3 MTUOC-PCorpus-rescorer.py -i medline-part-toscore.txt -d medline-part-rescore-database.sqlite`

Es posible que aparezcan algunos warnings que podrás ignorar.

Una vez acabado el proceso se habrá creado la base de datos SQLite medline-part-rescore-database.sqlite que contendrá toda la información.

Al tratarse de una base de datos SQLite se puede explorar directamente con sqlite3, pero para facilitar el uso de este programa se proporciona el script MTUOC-PCorpus-selector.py, que también dispopne de la opción -h para obtener la ayuda:

```
python3 MTUOC-PCorpus-selector.py -h
usage: MTUOC-PCorpus-selector.py [-h] -d DATABASE --sl SL --sldc SLDC --tl TL --tldc TLDC [-m MINSBERT] [-l LIMIT] -o
                                 OUTFILE

MTUOC-PCorpus-selector: a script to select parallel segments from a rescorer database created with MTUOC_PCorpus-
rescorer.

options:
  -h, --help            show this help message and exit
  -d DATABASE, --database DATABASE
                        The SQLITE database file.
  --sl SL               The source language code.
  --sldc SLDC           The minimum source language detection confidence.
  --tl TL               The target language code.
  --tldc TLDC           The minimum target language detection confidence.
  -m MINSBERT, --minSBERT MINSBERT
                        The minimum value for SBERT score.
  -l LIMIT, --limit LIMIT
                        The number of segments to be selected.
  -o OUTFILE, --outfile OUTFILE
                        The output file containing the parallel corpus.
```

Si queremos obtener únicamente los segmentos que tengan inglés como lengua de partida y español como lengua de llegada, con una confianza del 0.75 para la detección de lenguas y que sean equivalentes de traducción con una confianza también del 0.75, escribiremos:

`python3 MTUOC-PCorpus-selector.py -d medline-part-rescore-database.sqlite --sl en --sldc 0.75 --tl es --tldc 0.75 -m 0.75 -o medline-part-rescored.txt
38`

El programa muestra en la salida el número de segmentos resultantes, en este caso 38 y crea el archivo de salida medline-part-rescored.txt


# 4. Entrenamiento de un modelo de detección de lengua

En los ejemplos anteriores hemos utilizado un modelo de detección de lengua que se distribuye con la herramienta fasttext. Este modelo es capaz de detectar entre muchas lenguas diferentes. En estos modelos multilingüe habitualmente las lengas "menores" están menos representadas y ante una oración en dos lenguas parecidas, por ejemplo español y asturiano, el algoritmo tiende a clasificarla como española. Puede resultar de utilidad entrenar un modelo propio que incluya únicamente un conjunto de lenguas de trabajo, especialmente si entre estas lenguas se encuentran lenguas con menos recursos. En estos casos puede ser interesante compenar el tamaño de los corpus utilizados a la lengua menor.

Aquí vamos a explicar cómo entrenar un modelo de fasttext para dos lenguas, pero el procedimiento es el mismo para tratar un número mayor de lenguas. Aquí utilizaremos un corpus pequeño, por ejemplo el [Wikimedia](https://opus.nlpl.eu/wikimedia/es&ast/v20230407/wikimedia) para el asturiano y el español, que contiene unos 45.000 segmentos.

Podemos descargar el corpus directamente haciendo:

`wget https://object.pouta.csc.fi/OPUS-wikimedia/v20230407/moses/ast-es.txt.zip`

y una vez descomprimido haremos los siguientes pasos:

1. Añadir un prefijo determinado a las oraciones en cada lengua. Este prefijo tiene que ser, en nuestro ejemplo __label__ast para el asturiano y __label_es para el español. Para más lenguas haríamos lo mismo. En Linux podemos añadir un prefijo a cada línea escribiendo:

```
sed 's/^/__label__ast /' wikimedia.ast-es.ast > wikimedia-prefix-ast.txt
sed 's/^/__label__es /' wikimedia.ast-es.es > wikimedia-prefix-es.txt
```

Alternativamente podemos utilizar el script addPrefix.py que se distribuye con MTUOC-PCorpus-rescorer, escribiendo:

```
python3 addPrefix.py wikimedia.ast-es.ast wikimedia-prefix-ast.txt ast
python3 addPrefix.py wikimedia.ast-es.es wikimedia-prefix-es.txt es
```

Ahora concatenamos y mezclamos los archivos:

`cat wikimedia-prefix-ast.txt wikimedia-prefix-es.txt | shuf > corpus-entrenamiento.txt`

Y en el corpus-entrenamiento.txt tendremos nuestro corpus de entrenamiento.

2. Entrenar el modelo:

Para entrenar el modelo se tiene que escribir:

`python3 trainFasttextModel.py corpus-entrenamiento.txt modelo-ast-es.bin`

El modelo estará en el archivo modelo-ast-es.bin.

Si se dese modificar los parámetros de entrenamiento se puede editar la siguiente linea del script trainFasttextModel.py:

`model = fasttext.train_supervised(input=training_data, epoch=25, lr=1.0, wordNgrams=2, verbose=2, minCount=1)`

# 4. La nova normativa ortogràfica de l'IEC per al català

En este apartado explico un proceso específico para el catalán, pero que es posible que tengan que aplicarse procesos similares para otras lenguas. El catalán recientemente (año 2017) ha modificado algunos aspectos de su ortografía. Esto hace que los textos anteriores a 2017 estén con una normativa determinada y que a partir de esta fecha y paulatinamente han ido cambiando a la nueva. Los cambios son pocos pero algunos muy frecuentes, como la eliminación de muchos acentos diacríticos (como dona (*mujer*) dóna (3a persona singular present idicativo del verbo donar, *dar*, es decir *da*; que en la nueva normativa se convierte en dona (sin acento diacrítico) para las dos acepciones). Por lo tanto, en los corpus en catalán es importante asegurarnos que los textos están en la normativa actual. Por suerte, prácticamente todos los cambios se pueden hacer de manera automática. En el repositorio [https://github.com/aoliverg/MTUOC-novaIEC](https://github.com/aoliverg/MTUOC-novaIEC) se encuentran una serie de scripts que permiten llevar a cabo esta acción.




