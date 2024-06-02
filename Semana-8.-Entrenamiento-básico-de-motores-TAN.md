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

Una unidad GPU (*Graphic Processing Unit*) es un componente que se utiliza para calcular los graficos de salida de un ordenador. Se caracteriza por tener miles de procesadores, que son muy simple, pero que permiten hacer los cálculos necesarios sobre los "píxeles" de salida gráfica de un ordenador. Tened en cuenta que una CPU de un ordenador tiene 1, 2, 4, 8, 16... procesadores y en cambio una GPU tiene miles. La potencia de cálculo de cada procesador de una GPU es suficiente para hacer cálculos matriciales, que son precisamente los que se utilizan en el entrenamiento de motores neuronales. Esto hace que el cálculo de un modelo neuronal se pueda paralelizar entre los miles de procesadores y este cálculo se pueda llevar a cabo en un tiempo asequible (que aún así puede ser de varios días en algunos casos).

# 2. Lectura recomendada

Esta semana os recomiendo una lectura sobre Marian, el toolkit de traducción automática neuronal que utilizaremos:

Marcin Junczys-Dowmunt, Roman Grundkiewicz, Tomasz Dwojak, Hieu Hoang, Kenneth Heafield, Tom Neckermann, Frank Seide, Ulrich Germann, Alham Fikri Aji, Nikolay Bogoychev, André F. T. Martins, Alexandra Birch (2018) [Marian: Fast Neural Machine Translation in C++](https://aclanthology.org/P18-4020.pdf) Proceedings of ACL 2018, System Demonstrations-



