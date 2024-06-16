# 1. Introducción

La semana pasada aprendimos a entrenar un motor de traducción automática neuronal con Marian. Vimos también que podíamos traducir con los motores entrenados e incluso poner en marcha un servidor que aceptaba segmentos a traducir y devolvía la traducción. El problema era que los segmentos a traducir tenían que estar preprocesados, en nuestro caso con sentencepiece, y que las traducciones ofrecidas por el sistema se tenían que postprocesar para obtener la traducción real. Además, en una situación normal, querremos llamar a nuestro motor de traducción desde una aplicación concreta que utilizará un protocolo de comunicación que no tiene porqué ser el mismo del que ofrece el servidor Marian.

Esta semana aprenderemos a poner en marcha los motores de traducción utilizando un programa servidor muy versátil: el MTUOC-server. Además veremos que con este servidor podemos poner en marcha tanto motores entrenados por nosotros como motores ya existentes. 

# 2. Lectura recomendada

Esta semana os recomiendo una lectura corta, un apartado de un capítulo de libro que he escrito en una obra editada por Celia Rico y María del Mar Sánchez:

Oliver, A. [Antoni]. (2023). Entrenamiento de motores de traducción automática. A: M.M. [María del Mar] Sánchez Ramos & C. [Celia] Rico Pérez (eds). Traducción automática en contextos especializados ( p. 33 - 70). Peter Lang. doi:10.3726/b20144

La sección que podéis leer esta semana es *6. Integración de motores de traducción automática en entornos profesionales*, aunque podéis leer todo el capítulo si os apetece.

Esta es una obra que podréis encontrar en diversas librerías y bibliotecas. La versió *preprint* del capítulo se encuentra disponible libremente en el repositorio institucional O2 de la UOC, en el siguiente enlace: [https://openaccess.uoc.edu/handle/10609/150111](https://openaccess.uoc.edu/handle/10609/150111).

# 2. El MTUOC-server

El MTUOC-server es una aplicación que permite poner en marcha un servidor de traducción automática que puede, a su vez, poner en marcha y comunicarse con diversos motores de traducción automática. Las principales características son:

* El servidor puede ponerse en marcha utilizando diversos protocolos de comunicación, lo que hace que este servidor sera compatible con muchísimos programas cliente. También dispone de un protocolo de comunicación propio.
* Puede poner en marcha diversos motores de traducción automática, tanto modelos entrenados por nosotros, como otros motores tanto libres como comerciales. Para los comerciales (GoogleT y DeepL) es necesario disponer de una cuenta con las credenciales de acceso.
* A MTUOC server le podemos enviar segmentos a traducir y éste realizará el preprocesamiento necesario para enviar el segmento al motor real. Cuando recibe la traducción, si es necesario, también la desprocesa para devolver un segmento traducido tal como tiene que ser.

En el siguiente esquema se puede observa la idea básica de funcionamiento de un servidor MTUOC:

![](https://github.com/mtuoc/seminario_online_TAN/blob/main/images/ejemploMTUOCServer.png)

En el esquema hemos puesto *Servidor Marian*, porque es uno de los que utilizaremos para poner en marcha los motores que estamos entrenando. Pero el motor de traducción real puede ser un Marian, OpenNMT, Moses, Apertium, OpusMT, Softacatalà, Motores del proyecto Aina, NLLB, Google Translate y DeepL. Además, frecuentemente estamos añadiendo nuevos motores disponibles.

El MTUOC-server se puede obtener del siguiente repositorio: [https://github.com/mtuoc/MTUOC-server](https://github.com/mtuoc/MTUOC-server)


## 2.1. Montaje de un motor Marian

La semana pasada entrenamos un motor neuronal con Marian. En este apartado vamos a configurar un servidor MTUOC para este motor neuronal. Para ello necesitaremos los siguientes archivos:

* El servidor MTUOC que podéis obtener de [https://github.com/mtuoc/MTUOC-server](https://github.com/mtuoc/MTUOC-server)
* De los archivos resultantes del preprocesamiento del corpus necesitaremos: spmodel.model (el modelo de sentencepiece) y tc.en (el modelo de truecaser de la lengua de partida, en este caso el inglés, pero únicamente si pensamos hacer truecasing durante la traducción)
* De los archivos resultantes del entrenamiento necesitamos: model.npz (el modelo de traducción) y vocab-en.yml y vocab-es.yml (los vocabularios)
* El binario marian-server compilado para CPU (si tenéis disponible GPU podéis utilizar uno compilado para GPU, que irá mucho más rápido: marian-server-CPU (podéis descargar uno de este enlace: 

Si no tenéis estos archivos a mano los podéis descargar de este enlace: [http://lpg.uoc.edu/seminarioTAN/semana_9/medicina1-files.zip](http://lpg.uoc.edu/seminarioTAN/semana_9/medicina1-files.zip)

También, si se pretende tokenizar o bien hacer truecasing, es necesario tener los tokenizadores de la lengua de partida y de llegada, en este caso MTUOC_tokenizer_eng.py y MTUOC_tokenizer_spa.py. Puedes obtener estos tokenizadores de [https://github.com/mtuoc/MTUOC-tokenizers](https://github.com/mtuoc/MTUOC-tokenizers).

Todos estos archivos conviene ponerlos en un único directorio.

Una vez tenemos todos estos archivos en un directorio tendremos que editar dos archivos de configuración: config-server.yaml y config-Marian.yaml. 

Es importante recordar que los archivos yaml son simples archivos de texto y que los podemos editar con cualquier editor de textos. Si no disponemos de interfaz gráfica (porque trabajamos en un servidor, por ejemplo) podemos utilizar nano.

### config-server.yaml

Marcamos en negrita lo que necesitamos editar de este archivo y en cursiva y entre [ ] inserto una explicación que no está en el archivo real:

MTEngine:

  **MTengine: Marian**

  [*aquí ponemos el tipo de motor que utilizamos*]

  #one of Marian, OpenNMT, Moses, GoogleTranslate, DeepL, Lucy, OpusMT, NLLB, Softcatalà, Apertium
    
Segment:

  **SRX_file: segment.srx**

  [*se puede utilizar cualquier archivo srx*]

  **SRXlang: English**

checkistranslatable: True

alternate_translations: False

multilingual: None

change_input_files: None

change_output_files: None

change_translation_files: None

#changes over input

remove_control_characters: True

remove_non_printable: True

norm_apos: True

unescape_html: True

fixencoding: True

escapeforMoses: False

remove_tags: True

restore_tags: True

#only for Marian

missing_tags: ignore

#one of ignore, add_beginning, add_end, delete_all

detect_language: False

fasttext_model: lid.176.bin

#fasttext_min_confidence: 0.75

**sl_lang: en**

MTUOCServer:

  **port: 8000**

  [*podemos utilizar cualquier puerto, pero sólo puede haber un motor en marcha en el ordenador que utilice ese puerto*]

  **type: MTUOC**

  [*es el protocol que utilizará el servidor*]

  #one of MTUOC, Moses, ModernMT, OpenNMT, NMTWizard

  verbosity_level: 3

  log_file: log.log

### config-Marian.yaml

**startMTEngine: True**

[*indicamos que queremos que MTUOC-server ponga en marcha el servidor Marian*]

**startCommand: "./marian-server-CPU -m model.npz -v vocab-en.yml vocab-es.yml -p 8250 --n-best --alignment hard --normalize 1 -b 20 --word-penalty 10 --max-length-factor 1.24 --quiet &"**


IP: localhost

[*localhost indica que marian-server se está ejecutando en la misma máquina que MTUOC-server; si no es así, se tiene que indicar la IP del ordenador donde se está ejecutando el marian-server*]

**port: 8250**

[*se puede utilizar cualquier puerto que no esté ya en uso en el mismo ordenador. Es muy importante que coincida con el puerto puesto en startCommand con la opción -p*]

min_len_factor: 0.5

###Preprocessing

replace_NUMs: False

code_NUMs: "@NUM@"

split_NUMs: False

replace_URLs: True

code_URLs: "@URL@"

replace_EMAILs: True

code_EMAILs: "@EMAIL@"

#Tokenization

tokenize_SL: False

sl_tokenizer: MTUOC_tokenizer_eng.py

[*aunque no se tokenize en el preprocesado, si se hace truecasing es necesario indicar el tokenizador tanto de la lengua de partida como el de la de llegada*]

#one of the MTUOC-tokenizers or state Moses if you use Moses tokenizers

tl_tokenizer: MTUOC_tokenizer_spa.py

#one of the MTUOC-tokenizers or state Moses if you use Moses tokenizers

 
#Truecasing

tcmodel: tc.en

#or None if not used

[*si pretendemos hacer truecasing tenemos que poner el modelo de truecasing de la lengua de partida*]

truecase: upper

#one of None, all, upper

[*podemos indicar si hacer truecasing y cómo. Ya que utilizamos sentencepiece, no es estrictamente necesario hacer truecasing, pero si no se hace, las oraciones escritas totalmente en mayúsculas se suelen traducir muy mal. Una buena opción es indicar "upper" que sólo hace truecasing sobre las oraciones escritas totalmente en mayúsculas*]

###SentencePiece###

sentencepiece: True

sp_model_SL: spmodel.model

sp_model_TL: spmodel.model

sp_splitter: "▁"

bos_annotate: True

bos_symbol: <s>

#None or <s> (or other)

eos_annotate: True

eos_symbol: </s>


### Puesta en marcha del servidor

NOTA IMPORTANTE: ahora mismo sólo es posible poner en marcha este servidor en Linux (o WSL), pero no en Mac o Windows.

Para poner en marcha el servidor tendremos que escribir:

`python3 MTUOC-server.py`

PERO antes tendremos que instalar los siguientes prerequisitios (con pip o pip3 install, en un entorno virtual de Python o no): bs4, pyyaml, lxml, regex, websocket, websocket-client, sentencepiece, flask, ftfy, waitress.

Ahora sí que podremos poner en marcha el servidor y aparecerá la siguiente información:

```
python3 MTUOC-server.py

2024-06-12 12:30:55.352661      START MT ENGINE:        ./marian-server-CPU -m model.npz -v vocab-en.yml vocab-es.yml -p 8250 --n-best --alignment hard --normalize 1 -b 20 --word-penalty 10 --max-length-factor 1.24 --quiet &

2024-06-12 12:30:55.353925      Start command:  ./marian-server-CPU -m model.npz -v vocab-en.yml vocab-es.yml -p 8250 --n-best --alignment hard --normalize 1 -b 20 --word-penalty 10 --max-length-factor 1.24 --quiet &

2024-06-12 12:30:55.478447      CONNECT TO MARIAN.

2024-06-12 12:30:55.482953      Connection with Marian Server created

2024-06-12 12:30:55.702050      3       MTUOC server started using MTUOC protocol

MTUOC server IP:    10.32.57.84

MTUOC server port:  8000

MTUOC server type:  MTUOC
```

Y ya podremos traducir con este motor (lo que veremos en el siguiente apartado).

Puedes obtener el motor montado y configurado del siguiente enlace: [http://lpg.uoc.edu/seminarioTAN/semana_9/MTUOC-medicina1-eng-spa.zip](http://lpg.uoc.edu/seminarioTAN/semana_9/MTUOC-medicina1-eng-spa.zip)

# 3. Traducción con MTUOC Translator

## 3.1. Introducción

MTUOC dispone de una versión completa, con interfaz gráfica y con versión en Python y ejecutable para Windows, de un programa que permite traducir utilizando servidores MTUOC remotos (que también pueden ser locales si el servidor corre en la propia máquina.) Tambien se proporciona una versión que funciona bajo línea de comandos (**MTUOC-lite**).

MTUOC-Translator y MTUOC-Translator-lite se pueden obtener de Github: [https://github.com/aoliverg/MTUOC-translator](https://github.com/aoliverg/MTUOC-translator)

## 3.2. MTUOC-Translator

Para poner en marcha el programa, en Windows puedes hacer doble clic sobre el .exe. En cualquier sistema operativo con Python versión 3 instalado puedes hacer 

```
python3 MTUOC-Translator.py
```

(o python en lugar de python3 dependiendo de la instalación)


Se abrirá una interfaz gráfica, en la primera pantalla tendrás que poner la IP y el puerto adecuados. Selecciona MTUOC como tipo de servidor.

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-translator-1.png)


Tendras que utilizar la IP y el puerto que muestra MTUOC-server al ponerse en marcha. Para conectarte al servidor haz clic en el botón **Connect**, para desconectarte, en el botón **Disconnect**.


En la pestaña **Test** podemos traducir una oración de prueba:

![](https://github.com/aoliverg/imageswiki/blob/main/MTUOC-translator-2.png)


Y en la pestaña *Text file* podemos traducir archivos de texto.


## 3.3. MTUOC-Translator-lite

MTUOC también dispone de una versión en línea de comandos para traducir archivos de textos. Esta versión la podemos utilizar desde el propio servidor o desde un ordenador remoto. Si has puesto el motor de traducción en un ordenador con 192.160.1.47, y el motor utiliza el puerto 8000 y se ha puesto en marcha como MTUOC, podemos escribir para traducir el archivo de texto (con un segmento por linea) eval.en y guardar el resultado en eval.en-Marian.es:

```
python3 MTUOC-translator-lite.py --ip 192.160.1.47--port 8000 --type MTUOC -i eval.en -o eval.en-Marian.es
```

# 4. Uso de servidores MTUOC con OmegaT

Hemos desarrollado un plugin para OmegaT, una herramienta de traducción asistida libre. Realiza esta actividad únicamente si ya sabes utilizar OmegaT, si no, no es necesario.

Para instalar el plugin tenéis que descargar el siguiente archivo jar [MtuocTranslatePlugin-0.1.0.jar](https://github.com/mtuoc/MTUOC-OmegaT-plugin/releases/download/v0.1.0/MtuocTranslatePlugin-0.1.0.jar) y ponerlo en el directorio:

* En Windows: C:\Program Files\OmegaT\plugin
* En Linux: $HOME/.omegat/plugin
* En Mac: ~/Library/Preferences/OmegaT/plugins

[Nota: estos directorios pueden cambiar según vuestra instalación]

Una vez copiado el archivo jar en el directorio correspondiente, ves a: Options > Preferences en la pantalla que aparece selecciona Machine Translation.

![](https://github.com/mtuoc/seminario_online_TAN/blob/main/images/imageOT1.png)

Verás un apartado que pone MTUOC MT Engine, seleccionalo y haz clic en configure. Introduce los datos de una de los motores disponibles (mira el siguiente apartado de este documento):

![](https://github.com/mtuoc/seminario_online_TAN/blob/main/images/imageOT2.png)

Para verificar que funciona haz clic en el botón Test connection. Si todo es correcto aparecerá el mensaje: Server connection OK.

Ahora ya tenemos disponible este motor en OmegaT y las sugerencias aparecerán en la pantalla de Machine Translation.

Consulta el manual de OmegaT para ver todas las opciones de integración de motores de traducción automática en esta herramienta: [Machine translationsLinks to an external site.](https://omegat.sourceforge.io/manual-standard/en/chapter.panes.html#panes.machinetranslation)

# 5. Uso de servidores MTUOC en RWS Trados Studio

MTUOC dispone también de un plugin para Trados Studio. Haced esta parte únicamente si tenéis este programa y además sabéis utilizarlo, si no, no es necesario.

El plugin se puede obtener de: [https://github.com/aoliverg/MTUOC-Trados-plugin](https://github.com/aoliverg/MTUOC-Trados-plugin)

Y toda la explicación sobre la instalación y uso en: [https://github.com/aoliverg/MTUOC-Trados-plugin/wiki/Instalaci%C3%B3n-y-configuraci%C3%B3n](https://github.com/aoliverg/MTUOC-Trados-plugin/wiki/Instalaci%C3%B3n-y-configuraci%C3%B3n)

# 6. Uso de MTUOC server con sistemas libres

# 6.1. Introducción

Existen una serie de proyectos que distribuyen motores de traducción automática libres (la mayoría de ellos neuronales, pero veremos también uno basado en reglas). MTUOC-server es compatible con muchos de estos motores de traducción (y procuramos incluir nuevos motores que van saliendo). En este apartado os enseñaremos a configurar MTUOC para trabajar con estos motores. De esta manera, podéis tener acceso a miles de motores de traducción automática de forma gratuita y desde MTUOC-server, lo que los convierte en compatibles con un gran número de herramientas de traducció asistida.

## 6.2. Apertium

[Apertium](https://apertium.org) es un proyecto que distribuye todo el software necesario para crear motores de traducción automática basada en reglas (concretamente sistemas de transferencia sintáctica supuerficial). Además el proyecto distribuye una gran cantidad de sistemas ya creados y listos para funcionar. Una gran ventaja es que la instalación de Apertium en un sistema Linux (on en el WSL) es muy sencilla ya que está disponible en la mayoría de los sistemas de gestión de programas.

Los sistemas de traducción automática de transferencia sintáctica superficial pueden funcionar muy bien para pares de lenguas no demasiado alejadas. Por ejemplo, Apertium funciona muy bien para español-catalán, francés, gallego, etc, y otras combinaciones entre lenguas similares.

### 6.2.a Instalación de Apertium

Explico la instalación mediante apt que funciona bien para cualquer distribución de Ubuntu, entre otras. Para ver todos los paquetes relacionados con Apertium puedes escribir:

`apt-cache search Apertium`

Si no te sale ninguno, haz:

`apt-get update'

Ahora, para instalar Apertium tenemos que hacer:

```
curl -sS https://apertium.projectjj.com/apt/install-release.sh | sudo bash
sudo apt-get -f install apertium-all-dev
```

Una vez instalado Apertium tendremos que instalar también los datos lingüísticos de los pares de lenguas que nos interesen. Por ejemplo, si queremos instalar el par español-catalán tendremos que hacer:

`sudo apt-get install apertium-spa-cat`

Y podemos probar la traducción haciendo:

```
echo "Esta es una traducción de prueba." | apertium spa-cat
Aquesta és una traducció de prova.
```

Podéis instalar tantos datos lingüísticos como pares de lenguas (de los disponibles) necesitéis.

### 6.2.b Configuración del MTUOC-server

Ahora para poderlo utilizar desde MTUOC-server tenemos que hacer:

Obtener el MTUOC server

`git clone https://github.com/MTUOC/MTUOC-server.git`

Instalar los prerequisitos necesarios: bs4 pyyaml lxml regex websocket websocket-client apertium flask ftfy waitress

Editar el config-server.yaml, específicamente las líneas

MTEngine:
 
  **MTengine: Apertium**

  #one of Marian, OpenNMT, Moses, GoogleTranslate, DeepL, Lucy, OpusMT, NLLB, Softcatalà, Apertium
    
Segment:

  SRX_file: segment.srx

  **SRXlang: Spanish**

[Poniendo la lengua de partida que necesites]

Y más adelante:

Apertium:

  **sl: spa**

  **tl: cat***

[Indicando las lenguas de partida y de llegada que necesites y tengas instaladas en el sistema]


Con esto ya podemos poner en marcha el servidor:

`python3 MTUOC-server.py`

Y en la IP y puerto que aparecen en pantalla tendremos disponible un servidor MTUOC que en realidad traduce con Apertium

## 6.3. OpusMT

[OpusMT](https://github.com/Helsinki-NLP/Opus-MT) es un proyecto relacionado con [Opus Corpora](https://opus.nlpl.eu/) que distribuye [miles de motores de traducción automática neuronal](https://github.com/Helsinki-NLP/Opus-MT-train/tree/master/models). Estos modelos de traducción también están disponibles en [Hugging Face](https://huggingface.co/Helsinki-NLP).

MTUOC-server es compatible con estos sistemas. Ahora veremos cómo configurar motores de OpusMT en MTUOC-server. Una vez configurado el servidor, si el modelo no lo tenemos desponible en nuestro ordenador, éste se descargará automáticamente. Esto puede hacer que la puesta en marcha por primera vez pueda tardar un poco más, ya que se descargan los modelos.

### 6.3.a Configuración de motores bilingües

Muchos de los motores de OpusMT pueden traducir entre dos pares de lenguas. Para configurar un sistema, obtened MTUOC-serve como ya sabemos hacer y configurad el config-server.yaml según las siguientes indicaciones (en el ejemplo configuramos un motor inglés-español, pero podéis configurar un motor para cualquiera de los pares de lenguas disponibels.

No olvidés instalar los prerequisitos: bs4 pyyaml lxml regex websocket websocket-client flask ftfy waitress transformers torch sentencepiece

MTEngine:

  **MTengine: OpusMT**

...

OpusMT:

  model: **Helsinki-NLP/opus-mt-en-es**

  multilingual: False

  **target_language: spa**

[esto no es estrictamente necesario cambiarlo, ya que esta información es únicamente necesaria para sistemas multilingües]

  beam_size: 5

  num_hypotheses: 5


Una vez configurado el servidor, lo podemos poner en marcha de la manera habitual, haciendo:

`python3 MTUOC-server.py`


### 6.3.a Configuración de motores multilingües

Algunos de los motores distribuido por OpusMT son multilingües, es decir, son sistemas que pueden traducir desde y hacia diversas lenguas. En la semana 12 aprenderemos a entrenar sistemas multilingÜes y veremos todos los aspectos teóricos relacionados con estos sistemas. Ahora es suficiente saber que al sistema tenemos que indicarle la lengua de llegada a la que queremos traducir, precisamente en el campo **target_language** del archivo de configuración.

Ahora podemos configurar un sistema multilingüe, por ejemplo el Helsinki-NLP/opus-mt-tc-big-en-cat_oci_spa que puede traducir del inglés al catalán, occitano y español. Si queremos configurar el sistema para que traduzca del inglés al español podemos escribir en el config-server.yaml:

MTEngine:

  **MTengine: OpusMT**

OpusMT:

  model: Helsinki-NLP/opus-mt-tc-big-en-cat_oci_spa

  **multilingual: True**

  **target_language: spa**

  beam_size: 5

  num_hypotheses: 5

Y ponerlo en marcha con:

`python3 MTUOC-server.py`

Y el sistema traducirá del inglés al español. Ahora si cambiambos en el config-server.yaml a

target_language: cat

Y paramos y volvemos a poner en marcha el servidor, éste traducirá al catalán.

# 7. Uso de MTUOC server con sistemas comerciales

## 7.1. Google Translate

Es posible utilizar MTUOC server con Google Translate. Para ello necesitamos subscribirnos al servicio de traducción mediante API con Google Translate. Para ello puedes consultar diversas páginas web, como por ejemplo [https://neliosoftware.com/es/blog/como-obtener-una-api-key-de-google-translate/](https://neliosoftware.com/es/blog/como-obtener-una-api-key-de-google-translate/). Es posible traducir un número relativamente elevado de caracteres sin incurrir en ningún coste, y si se sobrepasa este límite el coste es bastante reducido. Sea como sea, el alta en este servicio queda fuera de los contenidos de este seminario, por lo que no podremos responder dudas al respecto.

Una vez dispones de una API Key de Google Translate, para configurar el MTUOC-server símplemente se tienen que editar los siguientes campos del archivo config-server.yaml:

MTEngine:

  **MTengine: GoogleTranslate**

...

GoogleTranslate:

  **sllang: en**

  **tllang: es**

  **glossary: None**

  #state None if no glossary is used, otherwise the name of the glossary

  **project_id: name_of_the_project**

  **location: us-central1**

  **jsonfile: XXX.json**

También, si lo deseas, puedes especificar el puerto que utilizará MTUOC-server y el protocolo que utilizará en los campos:

MTUOCServer:

 ** port: 8000**

  **type: MTUOC**

Ahora ya puedes poner en marcha el servidor haciendo (no olvides instalar los prerequisitios necesarios):

`python3 MTUOC-server`



## 7.2. DeepL

DeepL también permite el acceso mediante API con un servicio por subscripción. Al igual que pasa con Google Translata, se dispone de un número de caracteres gratuitos de traducción sin coste, y una vez superado este límite, los costes no son demasiado elevados. Puedes consultar cómo crear una API key en el siguiente enlace: [https://support.deepl.com/hc/es/articles/360020695820-Clave-de-API-para-la-API-de-DeepL](https://support.deepl.com/hc/es/articles/360020695820-Clave-de-API-para-la-API-de-DeepL). Sea como sea, el alta en este servicio queda fuera de los contenidos de este seminario, por lo que no podremos responder dudas al respecto.

Una vez dispones de una API Key de DeepL, para configurar el MTUOC-server símplemente se tienen que editar los siguientes campos del archivo config-server.yaml:

MTEngine:

  **MTengine: OpusMT**

...

DeepL:

  **API_key: XXXxxx-XXX-XXXX

  **sllang: EN**

  **tllang: ES**

  #tag_handling: html

  #one of html, xml

  **formality: default**

  #one of default, less, more

  **split_sentences: "off"**

  #one of "off", "on", "nonewlines"

  **glossary: None**

También, si lo deseas, puedes especificar el puerto que utilizará MTUOC-server y el protocolo que utilizará en los campos:

MTUOCServer:

 ** port: 8000**

  **type: MTUOC**

Ahora ya puedes poner en marcha el servidor haciendo (no olvides instalar los prerequisitios necesarios):

`python3 MTUOC-server`