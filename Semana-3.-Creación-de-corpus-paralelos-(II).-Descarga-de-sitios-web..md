# 1. Introducción

Esta semana vamos a aprender a descargar sitios webs para la creación de corpus paralelos y/o comparables. Veremos programas sencillos para la descarga de webs y la conversión de los archivos descargados a texto. Como veremos, podemos utilizar programas genéricos o bien crear scripts específicos para wbes determinadas.

El proceso de descarga de un sitio web grande es muy lento, ya que descargamos página a página y no podemos hacer peticiones demasiado seguidas, ya que el servidor web podría bloquear nuestra IP y ni permitirnos continuar con la descarga.

La descarga de sitios web para la creación de corpus paralelos puede llegar a ser muy productiva, pero hay que tener en cuenta la calidad de los textos originales y las traducciones que se encuentran en las web que pensemos descargar. Cada vez es más habitual publicar contenido multilingüe lediante traducción automática sin ninguna revisión. Si utilizamos corpus creados a partir de webs que tienen traducciones de poca calidad, nuestro sistema de traducción neuronal entrenado no podrá tener buena calidad.

# 2. Lectura recomendada

Esta semana os propongo la lectura del siguiente artículo:

[Bañón, M., Chen, P., Haddow, B., Heafield, K., Hoang, H., Esplà-Gomis, M., ... & Zaragoza, J. (2020, July). ParaCrawl: Web-scale acquisition of parallel corpora. Association for Computational Linguistics (ACL).](https://strathprints.strath.ac.uk/87251/1/Banon-etal-ACL2020-ParaCrawl-web-scale-acquisition-parallel-corpora.pdf)