# 1. Introducción

Esta semana aprenderemos a evaluar sistemas de traducción automática mediante métricas automáticas. La evaluación de sistemas de traducción automática es, en sí misma, una área de investigación muy activa. Es importante evaluar los sistemas que entrenamos para saber si obtenemos mejor calidad o no que los sistemas existentes o nuestros sistemas anteriores. Esta evaluación interesa que sea rápida y barata, por lo que habitualmente se realiza mediante métricas automáticas. Pero métricas de evaluación hay muchísimas y no correlacionan siempre entre ellas ni con los evaluadores humanos.

Así, esta semana aprenderemos a obtener algunas de las métricas más habituales de forma rápida y fácil, y compararemos los sistemas entrenados con sistemas comerciales para los mismos pares de lenguas. En las dos próximas semanas aprenderemos algunas técnicas más avanzadas de entreamiento de sistemas y podremos ver si aplicando alguna de estas técnicas obtenemos mejores valores para estas métricas.

# 2. Lectura recomendada

Esta semana os recomiendo la siguiente lectura:

[Chauhan, S., & Daniel, P. (2023). A comprehensive survey on various fully automatic machine translation evaluation metrics. Neural Processing Letters, 55(9), 12663-12717.](https://link.springer.com/article/10.1007/s11063-022-10835-4)

Además, para las diferentes herramientas de evaluación que trabajaremos, os propondré leer el artículo científico relacionado de forma optativa.

# 3. Procedimiento genérico de evaluación de sistemas de TA mediante métricas automáticas

En el momento de entrenar un sistema de traducción automática acostrumbramos a dividir el corpus en train, val y eval. Este último conjunto, el eval, es el que utilizaremos para llevar a cabo la evaluación automática del sistema. Es muy importante que no hayan segmentos comunes entre estos tres conjuntos de evaluación, y por eso cuando procesamos el corpus eliminamos los segmentos repetidos.


