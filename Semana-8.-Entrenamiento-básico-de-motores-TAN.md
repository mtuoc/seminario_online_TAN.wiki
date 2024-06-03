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

Marcin Junczys-Dowmunt, Roman Grundkiewicz, Tomasz Dwojak, Hieu Hoang, Kenneth Heafield, Tom Neckermann, Frank Seide, Ulrich Germann, Alham Fikri Aji, Nikolay Bogoychev, André F. T. Martins, Alexandra Birch (2018) [Marian: Fast Neural Machine Translation in C++](https://aclanthology.org/P18-4020/) Proceedings of ACL 2018, System Demonstrations-

# Entrenamiento con Marian
## C3.2. Entrenamiento básico

Para realizar un proceso de entrenamiento básico, pondremos el archivo marian y los corpus de entrenamiento y validación en un directorio y ejecutaremos el siguiente comando:
(puedes utilizar los siguientes archivos: [http://lpg.uoc.edu/MT-course/c25.zip](http://lpg.uoc.edu/MT-course/c25.zip))

```./marian --train-sets train.sp.en train.sp.es --valid-sets val.sp.en val.sp.es --vocabs vocab-en.yml vocab-es.yml --model model.npz```

Se inciciará el proceso de entrenamiento y aparecerán una serie de mensajes como los siguientes:
```
...
[2021-05-08 12:00:51] [config] workspace: 2048
[2021-05-08 12:00:51] [config] Model is being created with Marian v1.10.12 b36d0bbb 2021-03-22 11:13:40 -0700
[2021-05-08 12:00:51] [training] Using single-device training
[2021-05-08 12:00:51] [comm] Compiled without MPI support. Running as a single process on PC1P2G3J
[2021-05-08 12:00:51] Synced seed 1620468050
[2021-05-08 12:00:51] [data] Creating vocabulary vocab-en.yml from train.sp.en
[2021-05-08 12:02:00] [data] Loading vocabulary from JSON/Yaml file vocab-en.yml
[2021-05-08 12:02:01] [data] Setting vocabulary size for input 0 to 32,826
[2021-05-08 12:02:01] [data] Creating vocabulary vocab-es.yml from train.sp.es
[2021-05-08 12:03:37] [data] Loading vocabulary from JSON/Yaml file vocab-es.yml
[2021-05-08 12:03:37] [data] Setting vocabulary size for input 1 to 41,685
[2021-05-08 12:03:37] [memory] Extending reserved space to 2048 MB (device cpu0)
[2021-05-08 12:03:37] [training] Using 1 CPUs
[2021-05-08 12:03:37] Training started
[2021-05-08 12:03:37] [data] Shuffling data
...
```

Sobre este entrenamiento es importante destacar que no hemos introducido ningún criterio de parada, por lo que el entrenamiento no acabaría nunca. Como veremos más adelante, será imprescindible establecer algún criterio de parada, que puede estar condicionado a:

* Entrenar durante un tiempo determinado y detener el entrenamiento pasado este tiempo.
* Establecer alguna medida de calidad del modelo resultante y detener el entrenamiento cuando no se mejore la calidad en un número determinado de pasos de validación.


## 3.2. Criterio de parada o early stopping

Durante el preprocesamiento, el corpus se ha dividido en tres partes: entrenamiento (train), validación (val) y evaluación (eval). Durante el entrenamiento, cada ciertas iteraciones, se puede realizar un proceso de validación. Este proceso implica traducir la parte del corpus de validación correspondiente a la lengua de partida y calcular una o más métricas de validación comparando esta traducción con la parte correspondiente a la lengua de llegada del corpus de validación. Este cálculo permite establecer un criterio de parada temprana (early stopping), es decir, detener el entrenamiento cuando las métricas de validación no mejoren durante un número específico de iteraciones. Esto se puede indicar de la siguiente manera:

`./marian --train-sets train.sp.en train.sp.es --valid-sets val.sp.en val.sp.es --vocabs vocab-en.yml vocab-es.yml --valid-metrics cross-entropy bleu-detok --model model.npz`

Si observamos detenidamente, hemos especificado que queremos validar utilizando dos métricas: cross-entropy y bleu-detok. También podemos indicar cuántas iteraciones sin mejoras en estas métricas deben ocurrir antes de detener el entrenamiento, además de guardar un archivo de validación con los resultados de las métricas en las diferentes iteraciones, entre otras opciones. Estas opciones adicionales pueden hacer que la instrucción final sea muy larga y propensa a errores. A continuación, veremos que es mucho más práctico y sencillo usar archivos de configuración para llevar a cabo nuestros entrenamientos.

Marian permite muchísimos otros ajustes de sus parámetros durante el entrenamiento. Para tener una idea de cuántos parámetros se pueden ajustar, puedes escribir:

`./marian -h`

Verás que hay decenas y decenas de parámetros, por lo que va a resultar poco práctico indicarlos todos en la línea de comandos. En el siguiente apartado veremos una manera más práctica de configurar los entrenamientos mediante archivos de configuración.

## 3.3. Entrenamiento mediante archivos de configuración





