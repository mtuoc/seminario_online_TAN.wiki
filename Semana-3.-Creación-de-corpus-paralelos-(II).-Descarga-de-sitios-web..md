# 1. Introducción

Esta semana vamos a aprender a descargar sitios webs para la creación de corpus paralelos y/o comparables. Veremos programas sencillos para la descarga de webs y la conversión de los archivos descargados a texto. Como veremos, podemos utilizar programas genéricos o bien crear scripts específicos para wbes determinadas.

El proceso de descarga de un sitio web grande es muy lento, ya que descargamos página a página y no podemos hacer peticiones demasiado seguidas, ya que el servidor web podría bloquear nuestra IP y ni permitirnos continuar con la descarga.

La descarga de sitios web para la creación de corpus paralelos puede llegar a ser muy productiva, pero hay que tener en cuenta la calidad de los textos originales y las traducciones que se encuentran en las web que pensemos descargar. Cada vez es más habitual publicar contenido multilingüe lediante traducción automática sin ninguna revisión. Si utilizamos corpus creados a partir de webs que tienen traducciones de poca calidad, nuestro sistema de traducción neuronal entrenado no podrá tener buena calidad.

# 2. Lectura recomendada

Esta semana os propongo la lectura del siguiente artículo:

[Bañón, M., Chen, P., Haddow, B., Heafield, K., Hoang, H., Esplà-Gomis, M., ... & Zaragoza, J. (2020, July). ParaCrawl: Web-scale acquisition of parallel corpora. Association for Computational Linguistics (ACL).](https://strathprints.strath.ac.uk/87251/1/Banon-etal-ACL2020-ParaCrawl-web-scale-acquisition-parallel-corpora.pdf)

# 3. Descarga de sitios web con algoritmos genéricos
## 3.1. Introducción

En esta sección veremos una serie de algoritmos genéricos para la descarga de sitios web y su conversión a texto. Hay diversos programas disponibles en Internet, pero yo os propongo uno de la serie de programas del proyecto MTUOC: [MTUOC-web-downloader](https://github.com/mtuoc/MTUOC-web-downloader). Los pasos genéricos para la descarga con este programa son:

* Creación del sitemap, que es un archivo que contiene muchos de los enlaces de un determinado sitio web.
* Descarga de los archivos del sitemap y a la vez que se descargan, buscar nuevos enlaces dentro del mismo sitio web para descargarlos.
* Conversión de los archivos descargados a texto.

Una vez hecho esto, ya se podrán alinear los archivos para obtener nuestro corpus paralelo. Esta parte la dejaremos para la semana que viene, aunque muchas de las cosas que tendremos que hacer ya las sabremos de la semana anterior.

En esta sección descargaremos la web de [https://medlineplus.gov](https://medlineplus.gov), que contiene información médica en inglés y español. Esta página web tiene contenido en dominio público y también contenido protegido por derechos de autor: [https://medlineplus.gov/spanish/acercade/uso/usodecontenido/](https://medlineplus.gov/spanish/acercade/uso/usodecontenido/). Esto nos permite hacer una reflexión sobre el uso de contenido publicado en Internet. Este debate lo plantearé en el grupo de Google del seminario y me interesa vuestra opinión, así que participad en el debate.

Recordad, no obstante, que podéis descargar cualquier otro sitio web que os pueda ser interesante para el motor de traducción que pretendéis entrenar.

Descargad el programa de descarga e instalad los prerequisitios.

## 3.2. Creación del sitemap

El sitemap, como ya hemos comentado, es un archivo que contiene un conjunto de enlaces internos de un sitio web. Para crear el sitemap simplemente tenemos que hacer:

```python3 MTUOC-sitemap.py -u https://medlineplus.gov```

Esto creará el archivo [sitemap-medlineplus_gov.txt](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_3/sitemap-medlineplus_gov.txt)

Sobre el archivo sitemap hay que tener en cuenta lo siguiente:

* No siempre es posible crear este archivos y en estos casos el archivo continene la URL que le hemos dado y en algunos casos, el resultado de la búsqueda en Google de enlaces internos a este sitio web. Cuando descarguemos el sitio web con este archivo, recordad que se buscan también enlaces internos, por lo que es posible que la descarga finalmente se realice con éxito.
* El archivo de sitemap que hemos generado es un archivo de texto que podemos abrir en cualquier editor de textos y modificarlo si lo deseamos. Es posible que observemos enlaces que no queramos descargar, por lo que los podemos borrar dentro del editor.

Probad la creación de sitemaps de otros sitios web que os interesen y observad los resultados.

## 3.3. Descarga del sitio web

Una vez ya disponemos del archivo sitemap podemos descargar el sitio web. Esta descarga consistirá en descarga los enlaces línea a línea y, a la vez que se descargan analirzarlos para ver si se encuentran nuevos enlaces internos del sitio web. Se comprueba que estos enlaces no se hayan descargado ya ni que estén presentes en el sitemap y si no es así, se añaden a la lista de enlaces a descargar.

La descarga de un sitio web puede ser muy lenta y llevar horas e incluso días. El programa deja tiempos aleatorios sin hacer descargas para evitar que el servidor del sitio web lo detecte como algún tipo de ataque y bloquee su IP.

Para hacer la descarga del sitio web utilizaremos el programa MTUOC-download-from-sitemap.py. Este programa dispone de la opción -h que muestra la ayuda:

```
python3 MTUOC-download-from-sitemap.py -h
usage: MTUOC-download-from-sitemap.py [-h] -f SITEMAPFILE [-d OUTDIR] [-s STRATEGY] [-l LOGFILE]
                                      [-e EXCLUDE [EXCLUDE ...]] [--nofollow] [--minwait MINWAIT] [--maxwait MAXWAIT]
                                      [--maxdownload MAXDOWLOAD] [--timeout TIMEOUT]

MTUOC program to get the links from a website.

options:
  -h, --help            show this help message and exit
  -f SITEMAPFILE, --file SITEMAPFILE
                        The file containing the links to download (the sitemap).
  -d OUTDIR, --directory OUTDIR
                        The directory where the downladed files will be stored. If not provided, "download"
                        subdirectory will be used.
  -s STRATEGY, --strategy STRATEGY
                        selenium (default) / requests.
  -l LOGFILE, --log LOGFILE
                        The log file to write and load.
  -e EXCLUDE [EXCLUDE ...], --exclude EXCLUDE [EXCLUDE ...]
                        List of file extensions to ignore
  --nofollow            Do not follow new links.
  --minwait MINWAIT     The minimum time to wait between downloads. Default 0.
  --maxwait MAXWAIT     The maximum time to wait between downloads. Defautt 2 seconds.
  --maxdownload MAXDOWLOAD
                        The maximum number of webpages to download. Defautt 1,000,000.
  --timeout TIMEOUT     The timeout for Selenium. Defautt 10
```

Con la opción **-f** o **--file** indicamos el archivo que contiene el sitemap y con **-d** o **--directory** el directorio de salida donde se descargará el sitio web. Si no indicamos ningún directorio se descargará en el directorio download.

La opción **-l** o **-log** podemos indicar un nombre del archivo de log de la descarga. Si no indicamos nada el archivo tendrá un nombre por defecto que será downloadlo- seguido del nombre del sitio web a descargar. Este archivo de log nos resultará de utilidad, como veremos más adelante.

La opción **-s** o **--strategy** merece una atención especial y una explicación adicional. Hace años los sitios web consistían en una serie de archivos html estáticos que estaban en un directorio. Sabiendo la dirección del archivo se podía descargar el archivo html y éste contenía toda la información. Por lo tanto con la estrategia **requests** podíamo ir bajando html a html y obtener así todo el contenido. Aún quedan sitios web así pero ahora en la mayoría de los casos el contenido de las páginas web se genera mediante scripts que consultan bases de datos con el contenido, sistemas de gestión de contenidos, etc. Por lo tanto, cuando se baja el html con una estrategia como **requests** obentenemos un html que contiene el script que consulta el contenido, pero no el contenido en sí. Para poder obtener el contenido se tiene que abrir con un navegador web y esperar a que el script consulte el contenido y lo muestre. Una vez obtenido el contenido en el navegador se puede guardar esta página web, ya con el contenido, en nuestro ordenador. Esto es precisamente lo que hace la estrategia **selenium**: abre un navegador Firefox (sin que se vea, es decir, no abre la interfaz gráfica), carga la web y espera a que se "visualice" el contenido y después guarda la página web ya con el contenido como archivo html.

Si estás trabajando con Windows y WSL, al no disponer de interfaz gráfica, se generan muchos problemas para ejecutar la descarga con la estrategia de selenium. Si trabajas en Linux en un ordenador con interfaz gráfica, en Mac o en Windows desde CMD, no tendrás problemas para ejecutar la siguiente orden una vez instalados todos los prerequisitos.

Afortunadamente, el sitio web que deseamos descargar se puede descargar con la estrategia requests, haciendo:

```python3 MTUOC-download-from-sitemap.py -f sitemap-medlineplus_gov.txt -s requests```

Prueba ahora con esta estrategia si estás en Windows con WSL y con selenium (que es la estrategia por defecto, por lo que no es necesario que indiquies ninguna estrategia). 

```python3 MTUOC-download-from-sitemap.py -f sitemap-medlineplus_gov.txt```

Después de muchas horas habréis descargado el sitio "entero". Como puede tardar mucho podéis dejarlo descargando durante un rato y después obtener el resultado de la descarga de este enlace: [http://lpg.uoc.edu/seminarioTAN/semana_3/download.zip](http://lpg.uoc.edu/seminarioTAN/semana_3/download.zip)(Si la descarga da error, copia el enlace y engánchalo en el navegador)

Mientras el programa realiza la descarga genera un archivo de log. Este archivo es muy interesante para analizar los errores que se han producido, reanudar una descarga que se ha detenido, etc. El archivo log de la descarga de medline lo podéis obtener de [aquí](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_3/logdescargamedline.txt). El archivo tiene la siguiente estructura.

SUCCESS	https://medlineplus.gov/organizations/all_organizations.html download/medlineplus.gov/organizations/all_organizations.html	selenium

ERROR	https://medlineplus.gov/ency/anatomyvideos/000050.htm download/medlineplus.gov/ency/anatomyvideos/000050.htm	selenium	<class 'selenium.common.exceptions.TimeoutException'>

Podemos contar cuántos errores se han producido haciendo:

```
grep "^ERROR" logdescargamedline.txt | wc -l
26
```

Si cuando ponemos a descargar un sitio web indicamos un archivo log existente la información contenida en el log se aprovechará de la siguiente manera:

* No se volverán a descargar los enlaces cuya línea de log empieza por SUCCESS.
* Se volverá a intentar descargar los enlaces cuya línea de log empieza por ERROR.

## 3.4. Conversión a texto

### Conversión genérica

En el repositorio [MTUOC-web-downloader](https://github.com/mtuoc/MTUOC-web-downloader) disponemos del programa [MTUOC-downloadedweb2text.py](https://github.com/mtuoc/MTUOC-web-downloader/blob/main/MTUOC-downloadedweb2text.py) que nos permite convertir una web descargada a texto. Es un algoritmo genérico que como salida ofrece un archivo de texto segmentado para cada una de las lenguas presentes en la web. No convierte los archivos individualmente, si no que crea un archivo por lengua. Es decir, realiza las siguientes acciones:

* Recorre la estructura de directorios de la web descargada.
* Convierte cada uno de los archivos a texto.
* Detecta automáticamente la lengua del archivo convertido.
* Segmenta el archivo y guarda los segmentos en el archivo de salida correspondiente a esa lengua

Los archivos que obtengamos de esta manera no se podrán alinear de manera clásica, si no de una manera que veremos la semana próxima.

El programa MTUOC-downloadedweb2text.py dispone de la opción -h que muestra la ayuda:

```
python3 MTUOC-downloadedweb2text.py -h
usage: MTUOC-downloadedweb2text.py [-h] -d DIRENTRADA [-p PREFFIX] [--ldm LANGDETMODEL] [-s SRXFILE]

MTUOC program to convert a downloaded web into text.

options:
  -h, --help            show this help message and exit
  -d DIRENTRADA, --directory DIRENTRADA
                        The directory where the downladed files are stored.
  -p PREFFIX, --preffix PREFFIX
                        The preffix for the text files.
  --ldm LANGDETMODEL    The fastText language detection model. By default lid.176.bin.
  -s SRXFILE, --srx SRXFILE
                        The SRX file containing the segmentation rules. By default segment.srx.
```

Recuerda que, además de los prerequisitios, es imprescindible obtener un archivo de modelo de detección de lengua de fasttext. Por defecto se utiliza el lid.176.bin, que se puede descargar de [https://dl.fbaipublicfiles.com/fasttext/supervised-models/lid.176.bin](https://dl.fbaipublicfiles.com/fasttext/supervised-models/lid.176.bin)

Si queréis mantener las opciones por defecto, para convertir la web que está descarregada en el directorio download simplemente tienes que escribir:

`python3 MTUOC-downloadedweb2text.py -d download/`

Y obtendréis un archivo de texto por cada lengua: [text-en.txt](http://lpg.uoc.edu/seminarioTAN/semana_3/text-en.txt), [text-es.txt](http://lpg.uoc.edu/seminarioTAN/semana_3/text-es.txt) y quizás alguna más. Es posible que se generen archivos espúroes por errores en el proceso de detección de lengua.

### Conversión con scripts personalizados

La conversión genérica que hemos explicado en el punto anterior pierde la relación entre páginas originales y traducidas. En algunos sitios web esta relación no existo, o es difícil de deducir. En otros sitios web, en cambio, la relación es fácil de obtener. Hay diversas opciones, entre ellas las siguientes (en medline plus se dan varias de ellas simultáneamente):

* Las páginas web tienen URLs muy similares, donde sólo cambia algún elemento: ingles: [https://medlineplus.gov/insectbitesandstings.html](https://medlineplus.gov/insectbitesandstings.html) y español [https://medlineplus.gov/spanish/insectbitesandstings.html](https://medlineplus.gov/spanish/insectbitesandstings.html). Fíjate que las URLs sólo difieren en que las española está bajo /spanish/ pero los nombres de los archivos html son iguales.
* Dentro del propio archivo html se explicita esta relación. Si observáis el código de [https://medlineplus.gov/insectbitesandstings.html](https://medlineplus.gov/insectbitesandstings.html) vemos que se indica el idioma del archivo:

```
<!DOCTYPE html>
<html lang="es" id="health_topic" class="nojs esm" data-root="https://medlineplus.gov/">
```

Y además se indica la URL de la página equivalente en español

```
<link rel="alternate" hreflang="es" href="https://medlineplus.gov/spanish/insectbitesandstings.html" />
<link rel="alternate" hreflang="en" href="https://medlineplus.gov/insectbitesandstings.html" />
```  

Si ahora observamos vemos:

```
<!DOCTYPE html>
<html lang="es" id="health_topic" class="nojs esm" data-root="https://medlineplus.gov/">
```

y también:

```
<link rel="alternate" hreflang="es" href="https://medlineplus.gov/spanish/insectbitesandstings.html" />
<link rel="alternate" hreflang="en" href="https://medlineplus.gov/insectbitesandstings.html" />
```

Esto nos permite crear un script que transforme los archivos html a texto, manteniendo el nombre (o añadiendo algún código de lengua) y situar estos archivos de texto en directorios separados por lenguas. Para realizar estos scripts se necesitan unos conocimientos mínimos de Pyhton. Yo os proporciono el siguiente [medline2text.py](https://github.com/mtuoc/seminario_online_TAN/blob/main/semana_3/medline2text.py)

Para ejecutarlo símplemente indicar el directorio de descarga:

`python3 medline2text.py download`

Podéis descargar directamente el resultado de este proceso:

* Archivos en inglés: [lpg.uoc.edu/seminarioTAN/semana_3/text-en.zip](http://lpg.uoc.edu/seminarioTAN/semana_3/text-en.zip)
* Archivos en española: [lpg.uoc.edu/seminarioTAN/semana_3/text-en.zip](http://lpg.uoc.edu/seminarioTAN/semana_3/text-en.zip)

