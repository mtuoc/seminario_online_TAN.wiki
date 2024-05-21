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



