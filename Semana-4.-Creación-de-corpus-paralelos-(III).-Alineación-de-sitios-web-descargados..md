# 1. Introducción

Esta semana vamos a repasar la alineación automática de documentos alineando el sitio web que descargamos la semana pasada. Además, aprenderemos también a buscar segmentos paralelos en corpus comparables.

# 2. Lectura recomendada

Esta semana os recomiendo una lectura sobre la creación del corpus CCMatrix, ya que se basa en la búsqueda automática de pares de segmentos traducidos en corpus no paralelos.

[Schwenk, H., Wenzek, G., Edunov, S., Grave, É., Joulin, A., & Fan, A. (2021, August). CCMatrix: Mining Billions of High-Quality Parallel Sentences on the Web. In Proceedings of the 59th Annual Meeting of the Association for Computational Linguistics and the 11th International Joint Conference on Natural Language Processing (Volume 1: Long Papers) (pp. 6490-6500).](https://aclanthology.org/2021.acl-long.507/)

# 3. Alinieación

En este apartado vamos a repasar la alineación de documentos a partir de la web descargada la semana passada. Además de descargarla, también la pasamos a texto y obtivimos dos directorios, uno con todos los archivos de texto en inglés y otro con todos los archivos en español. Podéis descargar directamente estos archivos de los siguentes enlaces:

* Archivos en inglés: [lpg.uoc.edu/seminarioTAN/semana_3/text-en.zip](http://lpg.uoc.edu/seminarioTAN/semana_3/text-en.zip)
* Archivos en español: [lpg.uoc.edu/seminarioTAN/semana_3/text-es.zip](http://lpg.uoc.edu/seminarioTAN/semana_3/text-es.zip)

Y descomprimirlos, o utilizar los que habéis generado vosotros.

Si os fijáis, los nombres de los archivos en inglés y en castellano son los mismos y sólo difieren en -en.txt (para los ingleses) y -es.txt (para los españoles).

Ahora vamos a repasar cada uno de los pasos de la alineación con estos archivos:

1. Segmentación
2. Alineación
3. Selección de los segmentos

Pondré todos los pasos necesarios, incluso la instalación de los prerequisitos, pero recordad que si tenéis los programas descargados y los prerequisitos instalados, no es necesario volverlo a hacer.


## 3.1. Segmentación

Para hacer la segmentación podemos utilizar [MTUOC-segmenter](https://github.com/mtuoc/MTUOC-segmenter). Para obtenerlo podéis escribir:

`git clone https://github.com/mtuoc/MTUOC-segmenter.git`

Con los archivos hay un requirements.txt. Podéis instalar todos los prerequisitos escribiendo:

`sudo pip3 install -r requirements.txt`

Como queremos segmentar todos los archivos de un directorio, utilizaremos el programa MTUOC-segmenterDIR.py

`python3 MTUOC-segmenterDIR.py -i text-en -o seg-en -s segment.srx -l English -p`

y

`python3 MTUOC-segmenterDIR.py -i text-es -o seg-es -s segment.srx -l Spanish -p`

Ahora en los directorios seg-en y seg-es tendremos los textos segmentgados en inglés y español respectivamente. Son muchos archivos a segmentar, así que paciencia, que puede tardar un ratito (no demasiado)

## 3.2. Alineación

Para alinear los archivos utilizaremos hunalign. Dispones de este programa y otros programas que facilitan la tarea en [MTUOC-segmenter](https://github.com/mtuoc/MTUOC-segmenter). Obtened los programas haciendo:

`git clone https://github.com/mtuoc/MTUOC-aligner.git`

Para alinear los archivos es recomendable disponer de un diccionario de alineación. El diccionario inglés-español lo podéis obtener haciendo:

`wget https://raw.githubusercontent.com/aoliverg/hunapertium/main/hunapertium-en-es.dic`

Ahora para hacer la alineación crearemos un archivo batch mediante el programa MTUOC-create-batchfile.py:

`python3 MTUOC-create-batchfile.py --dirSL seg-en --dirTL seg-es --dirALI ali-en-es --batchfile bathEnEs.txt --r1 en.txt --r2 es.txt`

En pantalla probablemente veréis algo así (puede diferir si utilizáis vuestra propia descarga)

```
*** a624013-en.txt
*** a624014-en.txt
*** a624015-en.txt
*** appendixa-en.txt
*** appendixb-en.txt
*** lowvision -en.txt
*** webevaldownload-en.txt
*** webeval_transcript-en.txt
```

Estos son los archivos en inglés de los cuales no ha encontrado el equivalente en español y que por lo tanto no se alinearán.

Ahora podemos hacer la alineación escribiendo:

`./hunalign -batch hunapertium-en-es.dic -text -utf -realign bathEnEs.txt`

Como que hay muchos documentos a alinear, es posible que el proceso dure un buen rato. Cuando acabe en el directorio ali-en-es tendremos todas las alineaciones.


## 3.3. Selección de los segmentos

Ahora seleccionaremos las alineaciones con un índice de confianza superior a 0 mediante el script selectAlignmentsDir.py escribiendo:

`python3 selectAlignmentsDir.py -i ali-en-es -o medline-eng-spa.txt -c 0`

En el archivo medline-eng-spa.txt tendremos el resultado de la alineación. Podemos contar los segmentos haciendo:

```
wc -l medline-eng-spa.txt
215768 medline-eng-spa.txt
```

Recordad que podemos eliminar los segmentos repetidos escribiendo:

`cat medline-eng-spa.txt | sort | uniq | shuf > medline-uniq-eng-spa.txt`

Y ahora podemos contar los resultados:

```
wc -l medline-uniq-eng-spa.txt                             
59835 medline-uniq-eng-spa.txt
```

Si os fijáis, el número de segmentos se ha reducido muchísimo. Inspeccionad el archivo para ver si los resultados de la alineación son satisfactorios.

Si los resultados son malos, se puede repetir la selección de los segmentos con un índice de confianza mayor.

