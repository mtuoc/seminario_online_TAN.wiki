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