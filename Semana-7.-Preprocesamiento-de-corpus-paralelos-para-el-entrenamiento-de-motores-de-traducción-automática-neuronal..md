# 1. Introducción

Esta semana vamos a adentrarnos en los diferentes pasos de preprocesamiento de corpus para el entrenamiento de motores de traducción automática tanto estadísticos como neuronales. Aunque el seminario se centra en los motores neuronales, algunos pasos de preprocesamiento pueden ser comunes para ambos tipos de sistemas.

Un aspecto importante a tener en cuenta es que el preprocesamiento no es único y que se puede escoger entre diversas opciones, llevando a cabo algunos de los pasos según nuestras necesidades.

En los materiales de esta semana hay una parte teórica que conviene leer y seguir con atención para poder entender la parte práctica.

# 2. Lectura recomendada

Esta semana os recomiendo una lectura sobre Sentencepiece, uno de los algoritmos más utilizados para el preprocesamiento de corpus para el entrenamento de motores de traducción automática neuronal.

[Kudo, T., & Richardson, J. (2018). SentencePiece: A simple and language independent subword tokenizer and detokenizer for Neural Text Processing. In Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing: System Demonstrations (pp. 66-71).](https://aclanthology.org/D18-2012/)

# 3. Pasos genéricos de preprocesamiento

## 3.1. Tokenización

La tokenización consiste en separar el texto de entrada en unidades léxicas.

El proyecto MTUOC proporciona tokenizadores para diversas lenguas:

* Aragonés (arg)
* Asturiano (ast)
* Catalán (cat)
* Alemán (deu)
* Inglés (eng)
* Francés (fra)
* Gallego (gal)
* Croata (hrv)
* Italiano (ita)
* Portugués (por)
* Ruso (rus)
* Sardo (srd)
* Español (spa)
* Ofrece también un tokenizador genérico (gen) que puede utilizarse para otras lenguas hasta que se desarrolle uno específico.
* Ofrece también un pseudo-tokenizador para el chino (zho-pseudo) que lo que hace simplemente es separar todos los caracteres del archivo por espacios en blanco.
* Ofrece un tokenizador chino basado en la libreria jieba (zho_jieba)
* Ofrece un tokenizador japonés basado en la librería fugashi (jap_fugashi)

Los tokenizadores del proyecto MTUOC se pueden descargar de: [https://github.com/mtuoc/MTUOC-tokenizers](https://github.com/mtuoc/MTUOC-tokenizers)

Aunque normalmente los tokenizadores los utilizaremos dentro de scripts de bash, también los podemos utilizar directamente desde terminal. 

Podemos tokenizar una oración haciendo:

`echo "They're the teacher's best students." | python3 MTUOC_tokenizer_eng.py`

y obtenemos:

`They 're the teacher 's best students .`

Podemos tokenizar todo un archivo y enviarlo a otro archivo haciendo:

`python3 MTUOC_tokenizer_eng.py < entrada.txt > salida.txt`

La operación inversa a tokenizar se llama detokenizar:

`echo "They 're the teacher 's best students ." | python3 MTUOC_tokenizer_eng.py detokenize`

Que nos devuelve:

`They're the teacher's best students.`

También se puede realizar esta operación sobre todo un archivo:

`python3 MTUOC_tokenizer_eng.py detokenize < entrada.txt > salida.txt`

El pseudotokenizador chino hace lo siguiente:

`echo "毛澤東思想、馬克思主義可戰 勝新冠肺炎？中共狂灌輸中小學生" | python3 MTUOC_tokenizer_zho_pseudo.py tokenize`

y nos devuelve:

`毛 澤 東 思 想 、 馬 克 思 主 義 可 戰 勝 新 冠 肺 炎 ？ 中 共 狂 灌 輸 中 小 學 生`

Para el chino MTUOC también ofrece un tokenizador que se basa en la libreria de Python jieba: MTUOC_tokenizer_zho_jieba.py

`echo "毛澤東思想、馬克思主 義可戰 勝新冠肺炎？中共狂灌輸中小學生" | python3 MTUOC_tokenizer_zho-jieba.py tokenize`

que nos devuelve:

`毛澤東思想 、 馬克思 主   義可戰   勝新冠 肺炎 ？ 中共 狂 灌輸 中小學生`

En la versión actual se dispone de diversos modos de tokenización y detokenización:

* tokenize / detokenize: la tokenización y detokenización normal, como los presentados en los ejemplos anteriores.
* tokenize_j / detokenize_j: tokenización con marcas "joiner", y la correspondiente detokenización:

```
echo "They're the teacher's best students." | python3 MTUOC_tokenizer_eng.py tokenize_j
They ￭'re the teacher ￭'s best students ￭.
Echo "They ￭'re the teacher ￭'s best students ￭." | python3 MTUOC_tokenizer_eng.py detokenize_j
They're the teacher's best students.
```

Esta marca de tokenización facilita la posterior detokenización.

* tokenize_jn / detokenize_jn: tokenización con marcas "joiner" y la separación de las cifras de las expresiones numérica y la correspondiente detokenización:
```
echo "L'àvia ha guanyat 145.765 euros a la Loteria." | python3 MTUOC_tokenizer_cat.py tokenize_jn
L'￭ àvia ha guanyat 1￭ 4￭ 5 ￭.￭ 7￭ 6￭ 5 euros a la Loteria ￭.
echo "L'￭ àvia ha guanyat 1￭ 4￭ 5 ￭.￭ 7￭ 6￭ 5 euros a la Loteria ￭."  | python3 MTUOC_tokenizer_cat.py detokenize_jn
L'àvia ha guanyat 145.765 euros a la Loteria.
```

* tokenize_s/detokenizer_s/tokenize_sn/detokenize_sn: utiliza marcas de "splitter"

```
echo "L'àvia ha guanyat 145.756 euros a la Loteria." | python3 MTUOC_tokenizer_cat.py tokenize_sn
L' àvia ▁ha ▁guanyat ▁1 4 5 . 7 5 6 ▁euros ▁a ▁la ▁Loteria .
```

## 3.2. Truecasing

El truecasing consiste en asignar a cada token las mayúsculas y minúsculas como le corresponden independientemente de la posición en la oración o del estilo de capitalización de la oración. Para realizar esta operación primero tenemos que disponer de un modelo de truecasing que se entrena a partir de diccionarios de formas de palabras y de los propios corpus.

Es importante recordar que el truecasing solo tiene sentido para aquellas lenguas que disponen de mayúsculas y minúsculas. Sololas lenguas que utilizan los siguientes alfabetos tienen letras mayúsculas y minúsculas:

* armenio
* cirílico
* griego
* latín

Por lo tanto, las siguientes lenguas NO hacen distinción de mayúsculas y minúsculas (lista traducida de [https://www.quora.com/Which-languages-have-no-capitalized-letter](https://www.quora.com/Which-languages-have-no-capitalized-letter)):

* amárico
* árabe
* asamés
* azerbaiyano
* brahui
* balinés
* baluchi
* batak (toba)
* baybayin
* bengalí
* bilén
* birmano
* chino
* georgiano
* guyaratí
* gurmují
* hebreo
* hindi
* japonés
* canarés o kannada
* cachemir
* jémer
* coreano
* kurdo
* laosiano
* lontara
* malayalam
* brahmi medio
* odia
* pastún
* persa
* punjabi
* sindhi
* cingalés
* sundanés
* sylheti
* tamil
* telugu
* tailandés
* tibetano
* tigré
* tigriña
* tirhuta
* urdu
* uigur
* yídish

El proceso de truecasing normalmente se realiza en dos pasos: el entrenamiento de un modelo de truecasing y el truecasing del corpus o la oración. El proyecto MTUOC proporciona programas tanto para el entrenamiento del modelo como para realizar el truecasing. Utilizaremos estos programas dentro de los scripts de preprocesamiento de corpus.

Por ejemplo, si tenemos una oración como:

La Primavera llegará pronto a Barcelona.
(donde por motivos estilísticos se ha puesto primavera con la primera letra en mayúsculas). Su correspondiente oración truecased es:

la primavera llegará pronto a Barcelona.


El proceso contrario al truecasing es el detruecasing, donde habitualmente solo se pone en mayúscula la primera palabra de la oración (si las normas ortotipográficas de la lengua en cuestión así lo requieren). Pero es muy importante tener en cuenta que las normas sobre mayúsculas y minúsculas dependen de la lengua. Por ejemplo, en alemán todos los substantivos se escriben con la primera letra en mayúsculas, mientras que en español esto únicamente se hace para los nombres propios.

El proceso de truecasing es muy habitual cuando entrenamos sistemas estadísticos. Para los sistemas neuronales donde se utilice SentencePiece (algoritmo que veremos más adelante), el truecasing es opcional, ya que el propio algoritmo de SentencePiece es capaz de tratar muchos de los casos de mayúsculas/minúsculas.

Es importante que cuando aplicamos truecasing, se aplica tanto a los corpus de entrenamiento antes de entrenar el sistema, como una vez en funcionamiento el sistema entrenado para hacer truecasing de la oración de entrada al sistema y detruecasing en la oración de salida traducida.


## 3.3. Tratamiento de expresiones numéricas

Las expresiones numéricas requieren un tratamiento especial tanto en los sistemas estadísticos como en los neuronales. Hay que recordar que existe un número infinito de expresiones numéricas diferentes, por lo que aprender la traducción de cada una de ellas sería imposible. La estrategia de tratamiento de expresiones numéricas será diferente para estadística y neuronal:

* Sistemas estadísticos: las expresiones numéricas se sustituirán por un código (@NUM@) en los corpus de entrenamiento y en las oraciones a traducir por el sistema y se restaurarán en las oraciones traducidas. 
* Sistemas neuronales: se separan las cifras de las expresiones numéricas con espacios en blanco en el corpus de entrenamiento y en las oraciones a traducir. Se eliminan los espacios en blanco entre cifras cuando se recibe una traducción.

## 3.4. Tratamiento de emails y URLs

Estos dos elementos, emails y URLs, en general no son traducibles y requieren un tratamiento especial. Normalmente se reemplazan por unos codigos tanto en el corpus de entrenamiento como en la oración a traducir, y se restauran una vez traducida la oración por los correspondientes originales:

* Reemplazo de los emails por un código (por defecto @EMAIL@).
* Reemplazo de las URLs por un código (por defecto @URL@).

## 3.5. Subpalabras
### 3.5.a. Introducción

Los primeros sistemas neuronales tenían un problema importante en la extensión del vocabulario, es decir, en el número de palabras diferentes (en realidad, de formas, es decir, de palabras flexionadas) capaz de traducir. Dado que cada palabra (en realidad forma) se convierte en un vector y el sistema trabaja con estos vectores, el número de palabras era finito. Si el número de palabras posible era muy grande, el sistema requería mucha memoria para trabajar, y si era pequeño, el número de palabras desconocidas era demasiado grande.

Con estos sistemas, ocurría a menudo que una oración como "I spent my holidays in Spain" en un sistema queno tenía "Spain" en su diccionario pero sí France, por ejemplo, s traducía por "He pasado mis vacaciones en Francia". Un estrategia utilizada era sustituir las palabras desconocidas por una etiqueta, por ejemplo \<unk\>, de manera que la oración de partida quedaba "I spent my holidays in \<unk\>", que se traducía por "He pasado mis vacaciones en \<unk\>". Una vez obtenida la traducción se recuperaba el original de la palabra desconocida y se ponía en la traducción, o bien directamente, quedando "He pasado mis vacaciones en Spain.", o bien consultando un diccionario, que si contenía el para Spain-España, resultaba en la traducción correcta: "He pasado mis vacaciones en España".

Desde hace unos pocos años la estrategia más extendida para solucionar el problema de la limitación de vocabulario es trabajar con subpalabras (subwords), es decir, con fragmentos de palabras. De esta manera, las palabras más frecuentes (en realidad formas) se utilizan enteras, pero las menos frecuentes se dividen en trozos que sean frecuentes. De esta manera se pueden representar todas las palabras, ya sean enteras o por fragmentos. El sistema traduce palabras y subpalabras y dando como resultado una traducción con palabras y subpalabras. A final del proceso, se unen los trozos de las subpalabras traducidas.

En esta sección veremos dos de los algoritmos utilizados para el cálculo y uso de subpalabras: subword-nmt y sentencepiece. Como veremos un poco más adelante, sentencepiece va más allá del cálculo y uso de subpalabras y pretende ser un tokenizador y detokenizador universal no supervisado.

### 3.1.5.b. subword-nmt

Se puede encontrar todos los detalles sobre este algoritmo en Github: https://github.com/rsennrich/subword-nmt 

También puede resultar interesante leer el artículo: 

[Sennrich, R., Haddow, B., & Birch, A. (2015). Neural machine translation of rare words with subword units. arXiv preprint arXiv:1508.07909.](https://arxiv.org/abs/1508.07909)

Para utilizar subword-nmt es necesario instalarlo: 

`sudo pip3 install subword-nmt`

Y ya lo podremos utilizarlo haciendo primero un entrenamiento y después aplicando el modelo entrenado (no es necesario que hagáis esto ahora, ya que lo haremos a partir de scripts en la parte práctica.

```
subword-nmt learn-bpe -s {num_operations} < {train_file} > {codes_file}
subword-nmt apply-bpe -c {codes_file} < {test_file} > {out_file}
```

Por ejemplo para la oración

`Turkey is discriminating against EU pharmaceuticals producers by forcing them to move production there .`

Donde *discriminating* es una palabra poco frecuente en el corpus, el algoritmo daría como resultado:

`Turkey is discrimin@@ ating against EU pharmaceuticals producers by forcing them to move production there .`


Como podemos ver, las palabras menos frecuentes se han dividido, utilizando el símbolo @@. La segmentación original se puede recuperar con una simple substitución:

`sed -r 's/(@@ )|(@@ ?$)//g'`

Así que si hacemos:

`echo "Turkey is discrimin@@ ating against EU pharmaceuticals producers by forcing them to move production there ." | sed -r 's/(@@ )|(@@ ?$)//g'`

Obtenemos

`Turkey is discriminating against EU pharmaceuticals producers by forcing them to move production there .`


Es interesante leer el apartado "BEST PRACTICE ADVICE FOR BYTE PAIR ENCODING IN NMT" del [Github del proyecto](https://github.com/rsennrich/subword-nmt). Hay que recordar que como práctica habitual, las unidades subpalabra se calculan:

* para lenguas que utilizan el mismo alfabeto: a la vez (es decir, concatenando los corpus) para la lengua de partida y de llegada.
* para lenguas que no utilizan el mismo alfabeto: por separado para cada lengua.

También es importante recordar que cuando utilizamos subword-nmt los corpus tienen que estar tokenizados y truecased.

### 3.5.c. sentencepiece

Todos los detalles sobre sentencepiece se pueden encontrar en Github: [https://github.com/google/sentencepiece](https://github.com/google/sentencepiece)

Para instalar sentencepiece en nuestro ordenador es necesario seguir los siguientes pasos:

```
sudo apt-get install cmake build-essential pkg-config libgoogle-perftools-dev
git clone https://github.com/google/sentencepiece.git
cd sentencepiece
mkdir build
cd build
cmake ..
make -j $(nproc)
sudo make install
sudo ldconfig -v
sudo pip3 install sentencepiece
```

Un tema importante a recordar es que sentencepiece es un tokenizador y detokenizador no supervisado y que puede utilizarse tanto como algoritmo para calcular y aplicar subpalabras como para procesador único del corpus, sin requerir ni tokenización ni truecasing previo. Tal como dicen los autores:

* SentencePiece allows us to make a purely end-to-end system that does not depend on language-specific pre/postprocessing. *

Así pues, quedara a nuestro criterio optar por:

* Tokenización y truecasing previo a la aplicación de sentencepiece.
* Utilizar únicamente sentencepiece.

Aunque no haya una regla única para decidir entre una opción u otra, aquí dejo unos consejos:

* Si los textos a traducir son muy libres en el uso de oraciones en mayúsculas (por ejemplo en literatura donde los títulos de los capítulos pueden ir en mayúculas), es mejor optar por tokenización, truecasing y sentencepiece.
* En los casos en que el uso de palabras u oraciones en mayúsculas están limitados a pocos casos repetitivos (por ejemplo textos de diarios oficiales de gobiernos) es mejor utilizar solo sentencepiece.

Podemos aplicar sentencepiece sobre el corpus tokenizado y truecased haciendo (no es necesario que repliques estas instrucciones):

spm_train --input=corpus.true.en --model_prefix=spmodel-en --vocab_size=32000 --character_coverage=1.0 --model_type=bpe
spm_encode --model=spmodel-en.model --output_format=piece < corpus100K.true.en> corpus.sp.en

Y observamos los resultados:

`▁the ▁us ▁loves ▁ly n ch ings ▁, ▁especially ▁from ▁the ▁air ▁, ▁knowing ▁that ▁they ▁are ▁more ▁powerful ▁than ▁principles ▁.`

Hacemos lo mismo para el catalán, por ejemplo:

```
spm_train --input=corpus.true.ca --model_prefix=spmodel-ca --vocab_size=32000 --character_coverage=1.0 --model_type=bpe
spm_encode --model=spmodel-ca.model --output_format=piece < corpus100K.true.ca> corpus100K.SP.ca
```

Y observamos los resultados:

`▁un ▁radi òleg ▁o ▁un ▁altre ▁metge ▁estarà ▁disponible ▁per ▁a ▁ajuda ▁immediata ▁.`

O bien aplicar el proceso sobre el corpus sin preprocesar, haciendo:

```
spm_train --input=corpus100K.en --model_prefix=spmodel-en --vocab_size=32000 --character_coverage=1.0 --model_type=bpe
spm_encode --model=spmodel-en.model --output_format=piece < corpus100K.en> corpus100K.SP.en
▁The ▁US ▁loves ▁l yn ch ings , ▁especially ▁from ▁the ▁air , ▁knowing ▁that ▁they ▁are ▁more ▁powerful ▁than ▁principles .
spm_train --input=corpus100K.ca --model_prefix=spmodel-ca --vocab_size=32000 --character_coverage=1.0 --model_type=bpe
spm_encode --model=spmodel-ca.model --output_format=piece < corpus100K.ca> corpus100K.SP.ca
▁Un ▁radi òleg ▁o ▁un ▁altre ▁metge ▁estarà ▁disponible ▁per ▁a ▁ajuda ▁immediata .
```

Para decodificar una oración se puede escribir:

`echo "▁The ▁US ▁loves ▁l yn ch ings , ▁especially ▁from ▁the ▁air , ▁knowing ▁that ▁they ▁are ▁more ▁powerful ▁than ▁principles ." | spm_decode --model spmodel-en.model --input_format=piece`

y obtenemos:

`The US loves lynchings, especially from the air, knowing that they are more powerful than principles.`

En sentencepiece se suele aplicar el mismo criterio sobre la concatenación de los corpus de la lengua de partida y de llegada. Hay que recordar que como práctica habitual, las unidades subpalabra se calculan:
* para lenguas que utilizan el mismo alfabeto: a la vez (es decir, concatenando los corpus) para la lengu
a de partida y de llegada.
* para lenguas que no utilizan el mismo alfabeto: por separado para cada lengua.

## 3.6. División del corpus en train, val y eval

El corpus paralelo de entrenamiento lo dividiremos en tres fragmentos:

* **train**: será el fragmento que sirva para entrenar el sistema.
* **val**: será el fragmento que se utilizará en cada iteración de entren
* **eval**: será el fragmento que se utilice para evaluar el sistema una vez entrenado.

Como veremos más adelante, esta separación la podremos hacer con el script de preprocesamiento. Es muy importante que no hayan segmentos comunes en estos tres subcorpus, por lo que es muy aconsejable eliminar los segmentos repetidos de nuestro corpus (tal y como hemos aprendido a hacerlo en semanas anteriores) antes de realizar los pasos de preprocesamiento.

# 4. MTUOC-corpus-preprocessing

El preprocesamiento del corpus lo vamos a realizar con MTUOC-corpus-preprocessing: [https://github.com/mtuoc/MTUOC-corpus-preprocessing](https://github.com/mtuoc/MTUOC-corpus-preprocessing). El funcionamiento será muy sencillo ya que, como veremos, es un programa que se configura mediante un archivo YAML. Pero antes de utilizar el programa es muy importante instalar los prerequisitios, a los que le dedicamos un subapartado entoro.

## 4.1. Prerequisitos

Además de los propios prerequisitos del MTUOC-corpus-preprocessing.py, que veremos un poco más adelante, el programa precisa de toda una serie de programas auxiliars que deben estar ubicados en un directorio de vuestro ordenador. Pueden estar en cualquier directorio, pero si trabajas en Linux aconsejo ponerlos directamente en la raíz del sistema, bajo un directorio que se llame MTUOC (es decir, que esté en /MTUOC).

Todos estos programas auxiliares se pueden encontarar en el repositorio [https://github.com/mtuoc/MTUOC](https://github.com/mtuoc/MTUOC). Los programas incluídos en este repositorio tienen unos requirements que están en el archivo requierements.txt

Para mover este directorio a la raíz (/) si estás en Linux puedes hacer:

```
git clone https://github.com/mtuoc/MTUOC.git
sudo mv /MTUOC /
```

Si trabajas en Mac, antes de hacer lo anterior copia todos los archivos del directorio MacOs al directorio superior, para reemplazar los binarios de Linux por los de Mac.

Es importante también realizar la instalación completa de sentencepiece como se indica en [https://github.com/google/sentencepiece](https://github.com/google/sentencepiece):

Python module
SentencePiece provides Python wrapper that supports both SentencePiece training and segmentation. You can install Python binary package of SentencePiece with.

pip install sentencepiece
For more detail, see [Python module](https://github.com/google/sentencepiece/blob/master/python/README.md)

Build and install SentencePiece command line tools from C++ source
The following tools and libraries are required to build SentencePiece:

[cmake](https://cmake.org/)
C++11 compiler
[gperftools](https://github.com/gperftools/gperftools) library (optional, 10-40% performance improvement can be obtained.)
On Ubuntu, the build tools can be installed with apt-get:

% sudo apt-get install cmake build-essential pkg-config libgoogle-perftools-dev
Then, you can build and install command line tools as follows.

% git clone https://github.com/google/sentencepiece.git 
% cd sentencepiece
% mkdir build
% cd build
% cmake ..
% make -j $(nproc)
% sudo make install
% sudo ldconfig -v
On OSX/macOS, replace the last command with sudo update_dyld_shared_cache

## 4.2. Preprocesamiento de corpus

El preprocesamiento de corpus se hace con el programa MTUOC-corpus-preprocessing.py. Este programa se configura mediante el archivo config-corpus-preprocessing.yaml. Los archivos yaml son archivos de textos, ábrelo con un buen editor de textos y edita los campos necesarios. En este primer preprocesamiento vamos a utilizar el corpus corpus-medicina-eng-spa.txt que podéis descargar de este [enlace](http://lpg.uoc.edu/seminarioTAN/semana_7/corpus-medicina-eng-spa.txt). Este corpus es la concatenación del [corpus EMEA](lpg.uoc.edu/seminarioTAN/semana_7/corpusEMEA-uniq-clean-eng-spa.txt) con el [Medline alineado y después de hacer el resccoring](lpg.uoc.edu/seminarioTAN/semana_7/medline-rescored075-eng-spa.txt). A continuación copio el archivo de congiguración y en negrita pongo lo que tenéis que editar y en cursiva una explicación de cada campos

-----
MTUOC: **/MTUOC**

*Aquí no es necesario tocar nada SI habéis puesto los componentes auxiliares en este directorio, si no es así indicad el directorio.*

preprocess_type: sentencepiece

#one of smt sentencepiece subwordnmt

*Mantendremos sentencepiece*


VERBOSE: True

LOG_FILE: process.log

DELETE_TEMP: *True*


corpus: **corpus-medicina-eng-spa.txt**

from_train_val: False

train_corpus: train-eng-spa.txt

val_corpus: val-eng-spa.txt

valsize: 5000

evalsize: 5000

SLcode3: eng

SLcode2: en

TLcode3: spa

TLcode2: es

SL_DICT: /MTUOC/eng.dict

TL_DICT: /MTUOC/spa.dict

#state None or null.dict if not word form dictionary available for that languages

SL_TOKENIZER: MTUOC_tokenizer_eng.py

TOKENIZE_SL: False

TL_TOKENIZER: MTUOC_tokenizer_spa.py

TOKENIZE_TL: False

###PREPARATION

REPLACE_EMAILS: True

EMAIL_CODE: "@EMAIL@"

REPLACE_URLS: True

URL_CODE: "@URL@"

TRAIN_SL_TRUECASER: True

TRAIN_SL_TRUECASER_MAXLINES: 10000000

#-1 no limit

TRUECASE_SL: False

SL_TC_MODEL: auto

#if auto the name will be tc.+SLcode2

TRAIN_TL_TRUECASER: True

TRAIN_TL_TRUECASER_MAXLINES: 10000000

#-1 no limit

TRUECASE_TL: False

TL_TC_MODEL: auto

#if auto the name will be tc.+TLcode2

CLEAN: False

MIN_TOK: 1

MAX_TOK: 80

MIN_CHAR: 1

MAX_CHAR: 1000

#SENTENCE PIECE and SUBWORD NMT

bos: <s>

#<s> or None

eos: </s>

#</s> or None

JOIN_LANGUAGES: True

*IMPORTANTE: mantenemos join_languages en True porque en este ejemplo se trata de dos lenguas que utilizan el mismo alfabeto.*

SPLIT_DIGITS: True

VOCABULARY_THRESHOLD: 50

#SMT

REPLACE_NUM: False

NUM_CODE: "@NUM@"


#SENTENCE PIECE

CONTROL_SYMBOLS: ""

USER_DEFINED_SYMBOLS: "@EMAIL@,@URL@,<tag0>,<tag1>,<tag2>,<tag3>,<tag4>,<tag5>,<tag6>,<tag7>,<tag8>,<tag9>,<tag10>,<tag11>,<tag12>,<tag13>,<tag14>,<tag15>,<tag16>,<tag17>,<tag18>,<tag19>,<tag20>,<tag21>,<tag22>,<tag23>,<tag24>,<tag25>,<tag26>,<tag27>,<tag28>,<tag29>,<tag30>,</tag0>,</tag1>,</tag2>,</tag3>,</tag4>,</tag5>,</tag6>,</tag7>,</tag8>,</tag9>,</tag10>,<tag11/>,<tag12/>,<tag13/>,<tag14/>,<tag15/>,<tag16/>,<tag17/>,<tag18/>,<tag19/>,<tag20/>,</tag21>,</tag22>,</tag23>,</tag24>,</tag25>,</tag26>,</tag27>,</tag28>,</tag29>,</tag30>"
SP_MODEL_PREFIX: spmodel

MODEL_TYPE: bpe

#one of unigram, bpe, char, word

VOCAB_SIZE: 32000

CHARACTER_COVERAGE: 1.0

CHARACTER_COVERAGE_SL: 1.0

CHARACTER_COVERAGE_TL: 1.0

INPUT_SENTENCE_SIZE: 5000000

#SUBWORD NMT

LEARN_BPE: True

JOINER: "@@"

#use one of ￭ or @@

NUM_OPERATIONS: 85000

APPLY_BPE: True

BPE_DROPOUT: True

BPE_DROPOUT_P: 0.1

-----------------

Hay muchos parámetros que no hemos cambiado porque el valor por defecto ya nos iba bien. Pero para otros pares de lenguas se tendrá que tener cuidado en seleccionar los parámetros adecuados.

Una vez editado nuestro archivo de configuración, para poner el marcha el preprocesamiento símplemente escribiremos:

`python3 MTUOC-corpus-preprocessing.py`

Podéis descargar todos los archivos resultantes del preprocesamiento de este enlace: [http://lpg.uoc.edu/seminarioTAN/semana_7/resultado-preprocesamiento.zip](http://lpg.uoc.edu/seminarioTAN/semana_7/resultado-preprocesamiento.zip)

# 5. Guided alignment

## 5.1. Introducción

Un motor de traducción automática neuronal (y estadístico también) tiene que ser capaz, además de darnos una traducción de calidad, proporcionarnos cierta información adicional. En este apartado hablaremos de la importancia que el sistema de TA sea capaz de proporcionarnos información sobre la alineación a nivel de palabra (o subpalabra). Es decir, la relación entre las palabras de la oración original y la traducida. Por ejemplo, si nuesto original es:

This is a simple example .

Y la traducción automática es:

Este es un ejemplo simple .

(fijaros que está tokenizada ya que el punto final está separado)

Querremos que el sistema también nos proporcione la alineación a nival de palabra que será:

0-0 1-1 2-2 3-4 4-3 5-5

Esto tiene diversas utilidades, por ejemplo, la capacidad de poder recuperar etiquetas XML que pueda tener el texto. Por ejemplo, si el texto de partida continene etiquetas:


This is a <b>simple</b> example .

Al sistema habitualmente se le manda a traducir el segmento sin la etiquetas y después con la información de alineación colocará las etiquetas a la traducción automática. El algoritmo ve que en la palabra 3 del original hay una etiqueta de obertura antes y de cierre después. Observando la alineació a nivel de palabra verá que la palabra equivalente a la 3 inglesa es la 4 española y colocará las etiquetas entre estas palabras, resultando:

Este es un ejemplo <b>simple</b> .

Hay que tener en cuenta que los sistemas estadísticos, como Moses, por ejemplo, son capaces de devolver la información de alineación con precisión. De los motores neuronales, los s2s también son capaces de devolver esta información con precisión, pero los de tipo transformer no. Para los neuronales tipo transforme lo que se hace es entrenar una capa del modelo para que sea capaz de devolver la alineación con precisión. A esta técnica se le denomina *guided alignment*. Pero para poder entrenar esta capa necesitamos disponer de la alineación a nivel de palabra del corpus de entrenamiento (y opcionalmente también del de validación). 

En este apartado aprenderemos a generar la alineación a nivel de palabra (en realidad subpalabra porque utilizamos sentencepiece) del corpus de entrenamiento.

## 5.2. fast_align

Existen diversas opciones de algoritmos para alinear corpus a nivel de palabra. No confundir aquí la alineación de corpus paralelos que hemos visto en semanas anteriores, donde queremos obtener pares de segmentos en dos lenguas que sean equivalentes de traducción. Ahora queremos alinear estos segmentos a nivel de palabra (o subpalabra), es decir, relacionar cada palabra de la lengua 1 con su correspondiente palabra de la lengua 2. Entre los algoritmos más utilizados en TA podemos destacar:

* eflomal: [https://github.com/robertostling/eflomal](https://github.com/robertostling/eflomal)
* fast_align: [https://github.com/clab/fast_align](https://github.com/clab/fast_align)

En esta actividad vamos a aprender a utilizar fast_align. Podéis compilarlo vosotros mismos como se explica en su repositorio o bien utilizar directamente la versión que se distribuye con los scripts auxiliares de MTUOC y que probablemente ya hayáis descargado en semanas anteriores. También os pongo el programa en los archivos de esta semana: [https://github.com/mtuoc/seminario_online_TAN/tree/main/semana_7](https://github.com/mtuoc/seminario_online_TAN/tree/main/semana_7).

### 5.2.1. Paso 1. Convertir los corpus a alinear

Los dos corpus a alinear (el correspondiente a la lengua 1 y el correspondiente a la lengua 2) se tiene que convertir en un único archivo en un formato:

`segmento_L1 ||| segmento_L2`

Esto lo podemos hacer de dos maneras.

1. Directamente en el Terminal de Linux:

`paste train.sp.en train.sp.es | sed 's/\t/ ||| /' > train.toalign`

O bien mediante el script de Python mergefiles.py que se distribuye en los archivos de esta semana:

`python3 mergefiles.py train.sp.en train.sp.es > train.toalign`

Ahora ya podemos hacer la alineación, en las dos direcciones (*forward*, es decir L1-L2; y *reverse* es decir L2-L1):

```
./fast_align -i train.toalign -d -v -o -p fwd_params >train.sp.en.es.align 2>fwd_err
./fast_align -i train.toalign -r -d -v -o -p rev_params >train.sp.es.en.align 2>rev_err
```

Las alineaciones estarán en train.sp.en.es.align (la dirección eng-spa) y en train.sp.es.en.align (la dirección spa-eng). En fwd_params i rev_params se guardan los parámetros de la alineación. No los vamos a utilizar en este seminario, pero pueden servir para alinear corpus más pequeños (de los que no se pueden obtener tantas estadísticas) aprovechando los parámetros de una alineación anterior de un corpus más grande. De hecho, estrictamente para entrenar los motores podemos simplificar las instrucciones anteriores poniendo:

```
./fast_align -i train.toalign -d -v -o >train.sp.en.es.align
./fast_align -i train.toalign -r -d -v -o >train.sp.es.en.align 
```

Es importante verificar que todos los archivos train.sp tienen las mismas líneas:

```
 wc -l *.sp.*
  1145905 train.sp.en
  1145905 train.sp.en.es.align
  1145905 train.sp.es
  1145905 train.sp.es.en.align
  4583620 total
```

Podéis descargar el resultado de la alineación del archivo [alineacion.zip](http://lpg.uoc.edu/seminarioTAN/semana_7/alineacion.zip)

