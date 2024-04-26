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
[
Esto creará el archivo [sitemap-medlineplus_gov.txt](](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana3/sitemap-medlineplus_gov.txt)

