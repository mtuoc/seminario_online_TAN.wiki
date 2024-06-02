# 1. Introducción

Esta semana vamos a empezar a entrenar sistemas de traducción automática neuronal. Para poder entrenar sistemas neuronales, además de disponer de un corpus de entrenamiento ya preprocesado, necesitaremos disponer de alguno de los *toolkits* disponible. Estos *toolkits* proporcionan todas las herramientas necesarias tanto para entrenar sistemas como para poder traducir con los sistemas entrenados.

Entre los *toolkits* neuronales disponibles, podemos destacar los siguientes:

* marian-nmt: [https://marian-nmt.github.io/](https://marian-nmt.github.io/)
* OpenNMT: [https://opennmt.net/](https://opennmt.net/)
* fairseq: [https://github.com/facebookresearch/fairseq](https://github.com/facebookresearch/fairseq)

En las actividades de esta semana utilizaremos marian-nmt. Para realizar las actividades necesitaremos:

* Marian compilado para CPU: [http://lpg.uoc.edu/seminarioTAN/semana_8/marian-CPU.zip](http://lpg.uoc.edu/seminarioTAN/semana_8/marian-CPU.zip)
* El corpus de medicina que preprocesamos la semana pasada: [lpg.uoc.edu/seminarioTAN/semana_8/preprocessed_corpus.zip](lpg.uoc.edu/seminarioTAN/semana_8/preprocessed_corpus.zip)

Es muy importante tener en cuenta que para poder entrenar motores neuronales es imprescindible disponer de unidades GPU potentes. El marian que os descargáis está compilado para utilizarse en CPUs y así lo podréis utilizar en cualquier Linux, PERO únicamente para simular el entrenamiento, dejarlo unos minutos y pararlo. Al final de la actividad os proporciono los enlaces para descargar los modelos entrenados en una máquina con dos GPU potentes.

Una unidad GPU es EXPLICAR