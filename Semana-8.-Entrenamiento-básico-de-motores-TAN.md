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

En lugar de indicar todas las opciones en el comando de entrenamiento podemos utilizar un archivo de configuración de tipo yaml, que especifique las opciones. Por ejemplo, en lugar del entrenamiento básico que realizamos con el comando:

`./marian --train-sets train.sp.en train.sp.es --vocabs vocab-en.yml vocab-es.yml --model model.npz`

Podemos tener un archivo que se llame por ejemplo conf-train-basic.yml y que contenga:

train-sets:
  - train.sp.en
  - train.sp.es
vocabs:
  - vocab-en.yml
  - vocab-es.yml
model: model.npz

Y entrenar el sistema escriiendo:

`./marian -c conf-train-basic.yml`

En un caso tan simple, quizás no se aprecie la verdadera utilidad, pero es importante considerar que en situaciones reales se especifican docenas de parámetros. Algunos de estos parámetros rara vez se modifican, pero otros, como los nombres de los archivos que contienen los corpus, los códigos de idioma, etc., se cambian con frecuencia. Por esta razón, en los archivos de configuración, se suelen colocar primero las opciones que se modifican con mayor frecuencia. A continuación, mostraremos un ejemplo de las primeras líneas de un archivo de configuración real ([config-transformer-big.yml](https://github.com/mtuoc/seminario_online_TAN/blob/main/semana_8/config-transformer-big.yml)].

```
workspace: 8192
valid-log: valid.log

devices:
  - 0
  - 1
num-devices: 2

# Model options
model: model.npz
pretrained-model: ""
ignore-model-config: false
no-reload: false
type: transformer
seed: 0

train-sets:
  - train.sp.en
  - train.sp.es

guided-alignment: train.sp.en.es.align

valid-sets:
  - val.sp.en
  - val.sp.es
  
valid-freq: 10000u
valid-metrics:
  - cross-entropy
  - bleu-detok

data-weighting: ""
data-weighting-type: sentence
max-length: 100
mini-batch-fit: false

vocabs:
  - vocab-en.yml
  - vocab-es.yml

dim-vocabs:
  - 32000
  - 32000

keep-best: true
overwrite: true
early-stopping: 10
early-stopping-on: all
...
```

En este archivo indicamos que queremos hacer guided alignment, las métricas de evaluación, que hacemos un early stopping de 10 con ambas métricas (es decir las dos métricas tienen que cumplir esta condición), que nos quedaremos con el mejor modelo y que se borrarán todos los modelos intermedios. También indicamos que nos genere un archivo de log de la validación, que contendrá información sobre los valores obtenidos por cada métrica en cada paso de validación. Podemos observar a continuación fragmentos del contenido de un archivo de validación de ejemplo.

```
[2022-09-23 00:35:28] [valid] Ep. 1 : Up. 10000 : cross-entropy : 84.7741 : new best
…
[2022-09-23 00:38:01] [valid] Ep. 1 : Up. 10000 : bleu-detok : 36.6797 : new best
[2022-09-23 01:32:09] [valid] Ep. 1 : Up. 20000 : cross-entropy : 65.9883 : new best
[2022-09-23 01:34:38] [valid] Ep. 1 : Up. 20000 : bleu-detok : 43.9389 : new best
[2022-09-23 02:28:59] [valid] Ep. 1 : Up. 30000 : cross-entropy : 60.8309 : new best
[2022-09-23 02:31:06] [valid] Ep. 1 : Up. 30000 : bleu-detok : 44.8641 : new best
…
[2022-09-23 21:09:31] [valid] Ep. 2 : Up. 230000 : cross-entropy : 37.1511 : new best
[2022-09-23 21:11:30] [valid] Ep. 2 : Up. 230000 : bleu-detok : 52.6491 : stalled 4 times (last best: 52.7422)
[2022-09-23 22:03:43] [valid] Ep. 2 : Up. 240000 : cross-entropy : 37.5659 : stalled 1 times (last best: 37.1511)
[2022-09-23 22:05:42] [valid] Ep. 2 : Up. 240000 : bleu-detok : 52.1931 : stalled 5 times (last best: 52.7422)
```

Esta información nos permite generar gráficos que nos muestran la evolución de las medidas de validación, como por ejemplo el de la figura 1, que muestra la evolución del BLEU-DETOK en este entrenamiento:

![](https://github.com/mtuoc/seminario_online_TAN/blob/main/images/validacion.PNG)

Figura 1. Evolución de la métrica BLEU-DETOK en los diferentes pasos de validación.

Como se puede observar, el valor de BLEU-DETOK aumenta rápidamente durante las primeras validaciones, pero se va estabilizando en el tiempo. El proceso de entrenamiento se ha detenido al llegar a las 5 validaciones sin obtener mejora, y el modelo final es el correspondiente a la validación con el valor más alto. En el gráfico de la figura 1 sería el modelo correspondiente al paso de validación 19, que consigue un valor de BLEU-DETOK de 52.74.

Ahora poned a entrenar el sistema de medicina con el archivo de configuración: [config-transformer-big.yml](https://github.com/mtuoc/seminario_online_TAN/blob/main/semana_8/config-transformer-big.yml) 

Detened el entrenamiento pasado algunos minutos. 

Podéis descargar el resultado del entrenamiento desde [http://lpg.uoc.edu/seminarioTAN/semana_8/training-medicina1-eng-spa.zip](http://lpg.uoc.edu/seminarioTAN/semana_8/training-medicina1-eng-spa.zip)

## 4. Traducción con los motores entrenados

Ahora ya disponemos de un motor entrenado y podremos realizar traducciones con este motor. Marian, una vez compilado, ofrece el marian-decoder, programa capaz de traducir segmentos. Ahora bien, los segmentos traducidos se tendrán que proporcionar en el mismo formato en el que estaba el corpus de entrenamiento, en nuestro caso, aplicando el modelo de sentencepiece. La traducción que nos devolverá también estará en "pieces", por lo que será necesario deshacer estas pieces. Podemos probarlo de la siguiente manera (tenéis todos los archivos necesarios en [http://lpg.uoc.edu/seminarioTAN/semana_8/marian-CPU.zip](http://lpg.uoc.edu/seminarioTAN/semana_8/marian-CPU.zip):

`echo "Liver disease may have complex effects on drug clearance, biotransformation, and pharmacokinetics. ." | spm_encode --model spmodel.model --extra_options=bos:eos | ./marian-decoder -m model.npz -v vocab-en.yml vocab-es.yml | spm_decode --model spmodel.model --extra_options=bos:eos`

Que nos devolverá:

```
...
[2024-06-03 13:01:48] Best translation 0 : <s> ▁La ▁enfermedad ▁hepática ▁puede ▁tener ▁efectos ▁complejos ▁sobre ▁el ▁aclaramiento , ▁la ▁biotrans formación ▁y ▁la ▁farmacocinética .
[2024-06-03 13:01:48] Total time: 0.36610s wall
La enfermedad hepática puede tener efectos complejos sobre el aclaramiento, la biotransformación y la farmacocinética.
''' 

(fijaos que primero tenemos la traducción en "pieces" y después una vez desmontados los "pieces".

Evidentemente esta manera de traducir no va a ser práctica. Para hacerlo un poco más prácticos, algunos *toolkits* proporcionan un servidor que podemos poner en marcha y que esperará que le enviemos peticiones de traducción. Podemos hacer lo siguiente:

`./marian-server -m model.npz -v vocab-en.yml vocab-es.yml -p 8025`

Que pone en marcha un servidor de traducción en la IP del ordenador donde se ejecuta y mediante el puerto indicado, en este caso el 8025:

`[2024-06-03 13:07:15] Server is listening on port 8025  `

Ahora bien, al servidor le podemos enviar peticiones de traducciónm pero que tendrán que estar en "pieces" y nos devolverá las traducciones en "pieces" por lo que aún no resulta demasiado práctico. En la Semana 11 - Integración de motores de traducción automática: el MTUOC-server, aprenderemos a configurar un servidor que podrá recibir segmentos tal y como son y devolver traducciones que serán tal y como tienen que ser.