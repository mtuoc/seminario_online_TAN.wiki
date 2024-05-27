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

AQUI AQUI AQUI

#### C1.5.c. sentencepiece

Todos los detalles sobre sentencepiece se pueden encontrar en Github: [https://github.com/google/sentencepiece](https://github.com/google/sentencepiece)

También es recomendable leer el artículo:

[Kudo, T., & Richardson, J. (2018). Sentencepiece: A simple and language independent subword tokenizer and detokenizer for neural text processing. arXiv preprint arXiv:1808.06226.](https://www.google.com/url?q=https%3A%2F%2Farxiv.org%2Fabs%2F1808.06226&sa=D&sntz=1&usg=AOvVaw2x2BHRVCmoC-VTabmArA8_)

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

En los archivos de ejemplo, podemos aplicar sentencepiece sobre el corpus tokenizado y truecased haciendo:

spm_train --input=corpus100K.true.en --model_prefix=spmodel-en --vocab_size=32000 --character_coverage=1.0 --model_type=bpe
spm_encode --model=spmodel-en.model --output_format=piece < corpus100K.true.en> corpus100K.SP.en

Y observamos los resultados:

`▁the ▁us ▁loves ▁ly n ch ings ▁, ▁especially ▁from ▁the ▁air ▁, ▁knowing ▁that ▁they ▁are ▁more ▁powerful ▁than ▁principles ▁.`

Hacemos lo mismo para el catalán:

```
spm_train --input=corpus100K.true.ca --model_prefix=spmodel-ca --vocab_size=32000 --character_coverage=1.0 --model_type=bpe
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

### C1.6. División del corpus en train, val y eval

El corpus paralelo de entrenamiento lo dividiremos en tres fragmentos:

* **train**: será el fragmento que sirva para entrenar el sistema.
* **val**: será el fragmento que se utilizará en cada iteración de entren
* **eval**: será el fragmento que se utilice para evaluar el sistema una vez entrenado.

Para hacer esta separación podemos utilizar el programa [MTUOC_split_corpus.py](https://drive.google.com/file/d/1idEdv1Wl6bDF0Q06kezb9u197ndalQFq/view?usp=sharing)

Puedes utilizar el siguiente archivo de corpus: [EMEA-limpio-eng-spa.txt](https://drive.google.com/file/d/1W-2cd74EPO8xzzMuQMSnTbto0VSU0PZy/view?usp=sharing)

Es necesario saber el número de líneas del corpues que queremos dividir, para ello recuerda el uso de wc -l

```
wc -l EMEA-limpio-eng-spa.txt
269053
```

En total tiene 269.053 segmentos, como reservamos 10.000 para val y eval (5.000 para cada uno), el corpus train tendrá 268.053 segmentos. Entonces escribimos:

```
python3 MTUOC_split_corpus.py EMEA-limpio-eng-spa.txt train-eng-spa.txt 268053 val-eng-spa.txt 5000 eval-eng-spa.txt 5000
['train-eng-spa.txt', '268053', 'val-eng-spa.txt', '5000', 'eval-eng-spa.txt', '5000']
```

Y se generan los siguientes archivos con los siguientes números de segmentos:

* train-eng-spa.txt 268053
* val-eng-spa.txt 5000
* eval-eng-spa.txt 5000