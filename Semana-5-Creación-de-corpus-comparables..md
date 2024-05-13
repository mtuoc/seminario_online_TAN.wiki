# Introducción

La semana pasada ya vimos que es posible detectar segmentos traducidos en corpus que no son paralelos. Esto nos abre la puerta a crear corpus paralelos a partir de corpus comparables, es decir, buscar segmentos que son equivalentes de traducción en corpus no paralelos.

Más adelante veremos también que los corpus monolingües se pueden utilizar en el entrenamiento de motores de traducción automática neuronal.

Esta semana la dedicaremos a aprender a crear corpus comparables a partir de la [Wikipedia](https://www.wikipedia.org/). Este puede ser un recurso muy interesante, ya que esta enciclopedia está en muchos idiomas y habla de muchísimos temas. 

# Lectura recomendada

Esta semana os recomiendo la lectura de un artículo que habla de cómo se ha creado el corpus Wikimatrix, ya que tiene cierta relación con lo que vamos a hacer esta semana nosotros.

[Schwenk, H., Chaudhary, V., Sun, S., Gong, H., & Guzmán, F. (2021, April). WikiMatrix: Mining 135M Parallel Sentences in 1620 Language Pairs from Wikipedia. In Proceedings of the 16th Conference of the European Chapter of the Association for Computational Linguistics: Main Volume (pp. 1351-1361).](https://aclanthology.org/2021.eacl-main.115/)

# Wikipedia

La [Wikipedia](https://www.wikipedia.org/) es una enciclopedia colaborativa que está disponible en unas 300 lenguas diferentes. Sobre la Wikipedia hay que tener en cuenta lo siguiente:

* Las wikipedias en cada lengua son independientes. Aunque dos wikipedias tengan un artículo sobre el mismo tema no significa que sean traducciones. Los artículos se generan de manera independiente, aunque es cierto que a menudo se parte de la traducción de un artículo en otra lengua. Por lo tanto no se puede esperar que los artículos sobre el mismo tema en dos lenguas vayan a ser traducciones. 

* Los artículos de la Wikipedia tienen un enlace interlingüístico, de manera que a partir del artículo en una lengua se pueden ir directament al mismo artículo en otra lengua.

* Los artículos están clasificados por temas en base a una serie de categorías. Estas categorías en principio son libres, pero existen una serie de categorías muy utilizadas que suelen ser comunes. Estas categorías, además, pueden estar relacionadas con áreas de conocimiento. Mira: [Wikipedia:Contents/Categories](https://en.wikipedia.org/wiki/Wikipedia:Contents/Categories).

* Hay proyectos que convierten los contenidos de la Wikipedia en bases de datos, por ejemplo [dBPedia](https://www.dbpedia.org/)

* Todo el contenido de la Wikipedia es descargable mediate los [dumps](https://dumps.wikimedia.org/). Son archivos muy voluminosos, en la segunda parte de esta semana aprenderemos a trabajar con estos archivos.


# Creación de corpus comparables con CCWikipedia

Para esta parte de la actividad vamos a utilizar [https://github.com/aoliverg/CCWikipedia](https://github.com/aoliverg/CCWikipedia). En el [wiki](https://github.com/aoliverg/CCWikipedia/wiki/CCWikipedia) se explica con detalle esta aplicación. Como veréis, hay una versión con interfaz visuals. Podéis utilizar esta, pero os aconsejo utilizar la versión en Terminal, ya que la podréis utilizar incluso en servidores sin interfaz gráfica.

Recordad que antes de empezar se tiene que obtener la base de datos [CPfromWiki.sqlite](http://lpg.uoc.edu/smarterp/CPfromWiki.sqlite). ¡No la creéis vosotros todavía, aunque se pueda hacer). Para descargadla haced:

`wget http://lpg.uoc.edu/smarterp/CPfromWiki.sqlite`
