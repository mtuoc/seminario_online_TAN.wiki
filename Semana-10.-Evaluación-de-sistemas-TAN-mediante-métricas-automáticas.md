# 1. Introducción

Esta semana aprenderemos a evaluar sistemas de traducción automática mediante métricas automáticas. La evaluación de sistemas de traducción automática es, en sí misma, una área de investigación muy activa. Es importante evaluar los sistemas que entrenamos para saber si obtenemos mejor calidad o no que los sistemas existentes o nuestros sistemas anteriores. Esta evaluación interesa que sea rápida y barata, por lo que habitualmente se realiza mediante métricas automáticas. Pero métricas de evaluación hay muchísimas y no correlacionan siempre entre ellas ni con los evaluadores humanos.

Así, esta semana aprenderemos a obtener algunas de las métricas más habituales de forma rápida y fácil, y compararemos los sistemas entrenados con sistemas comerciales para los mismos pares de lenguas. En las dos próximas semanas aprenderemos algunas técnicas más avanzadas de entreamiento de sistemas y podremos ver si aplicando alguna de estas técnicas obtenemos mejores valores para estas métricas.

# 2. Lectura recomendada

Esta semana os recomiendo la siguiente lectura:

[Chauhan, S., & Daniel, P. (2023). A comprehensive survey on various fully automatic machine translation evaluation metrics. Neural Processing Letters, 55(9), 12663-12717.](https://link.springer.com/article/10.1007/s11063-022-10835-4)

Además, para las diferentes herramientas de evaluación que trabajaremos, os propondré leer el artículo científico relacionado de forma optativa.

# 3. Procedimiento genérico de evaluación de sistemas de TA mediante métricas automáticas

En el momento de entrenar un sistema de traducción automática acostrumbramos a dividir el corpus en train, val y eval. Este último conjunto, el eval, es el que utilizaremos para llevar a cabo la evaluación automática del sistema. Es muy importante que no hayan segmentos comunes entre estos tres conjuntos de evaluación, y por eso cuando procesamos el corpus eliminamos los segmentos repetidos.

Entonces si tenemos un conjunto de evaluación, por ejemplo, eval.en y eval.es (donde cada segmento de los archivos están relacionados línea a línea) y queremos evaluar un sistema de traducción automática inglés - español, lo que haremos será traducir el archivo eval.es al español con el sistema que queremos evaluar (por ejemplo, un sistema Marian que hemos entrenado). Si llamamos al archivo resultante eval.en-Marian.es (o cualquier otro nombre que queráis), tenemos ahora los siguientes archivos:

* eval.en: es el archivo que contiene los segmentos originales (*source*)
* eval.es: es el archivo que contiene las traducciones de referencia (*references*)
* eval.es-Marian.es: el archivo que contiene las traducciones con un sistema de TA que queremos evaluar (*hypotheses*)

Las métrica automáticas comparan las referencias con las hipótesis para obtener una cifra indicativa de la calidad del sistema.

En el momento de preprocesar el corpus de medicina obtuvimos el siguiente conjunto de evaluación:

* [eval.en](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_10/eval.en)
* [eval.es](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_10/eval.es)

Al reservar los segmentos para la evaluación escogimos 5.000 segmentos. Quizás este número sea excesivo y nos interese hacer la evaluación con un número menor de segmentos, por ejemplo 1.000. Esto puede ser interesante sobretodo si pretendemos comparar los resultados con los de sistemas comerciales de pago (como Google Translate o DeepL), para no incurrir en gastos excesivos. Vamos a crear unos conjuntos de evaluación de 1.000 segmentos haciendo:

```
head -n 1000 eval.en > eval1K.en
head -n 1000 eval.es > eval1K.es
```

Y obtenemos los archivos:

* [eval1K.en](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_10/eval1K.en)
* [eval1K.es](https://raw.githubusercontent.com/mtuoc/seminario_online_TAN/main/semana_10/eval1K.es)

Ahora vamos a traducir estos archivos con diversos motores de traducción automática, concretamente:

* Un sistema inglés-español de OpusMT
* El sistema que entrenamos de medicina y con el que configuramos un servidor MTUOC
* Google Translate
* DeepL

Para traducir con estos sistemas los podéis poner en marcha (para Google Translate y DeepL necesitaréis la API Key y si no la tenéis no hace falta que traduzcáis con estos sistemas) y utilizar MTUOC-Translator-lite.py (que se puede descargar de [https://github.com/aoliverg/MTUOC-translator](https://github.com/aoliverg/MTUOC-translator).No obstante, más adelante podréis descargar el resultado de las traducciones.

`python3 MTUOC-Translator-lite.py --ip 192.168.1.45 --port 8000 --type MTUOC -i eval1K.en -o eval1K.en-medicina1.es`

Ajustad la IP y el puerto a vuestros datos reales. Dad al fichero de salida nombres que recuerden al sistema que estáis utilizando.


# 4. Evaluación y comparación de sistemas con Mateo

Este es un sistema online muy sencillo de utilizar que permite evaluar y comparar sistemas de traducción automática utilizando diversas métricas automáticas. El sistema está descrito en el siguiente artículo:

[Vanroy, B., Tezcan, A., & Macken, L. (2023). MATEO: MAchine Translation Evaluation Online. In M. Nurminen, J. Brenner, M. Koponen, S. Latomaa, M. Mikhailov, F. Schierl, … H. Moniz (Eds.), Proceedings of the 24th Annual Conference of the European Association for Machine Translation (pp. 499–500). Tampere, Finland: European Association for Machine Translation (EAMT).](https://aclanthology.org/2023.eamt-1.52/)

Se puede acceder a Mateo desde este enlace: [https://mateo.ivdnt.org/Evaluate](https://mateo.ivdnt.org/Evaluate)

El sistema es muy fácil e intuitivo. Tenéis la explicación de cómo utilizar este sistema en este [vídeo](https://youtu.be/_0JQW-a6Dg4).



