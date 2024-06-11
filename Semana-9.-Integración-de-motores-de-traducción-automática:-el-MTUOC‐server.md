# 1. Introducción

La semana pasada aprendimos a entrenar un motor de traducción automática neuronal con Marian. Vimos también que podíamos traducir con los motores entrenados e incluso poner en marcha un servidor que aceptaba segmentos a traducir y devolvía la traducción. El problema era que los segmentos a traducir tenían que estar preprocesados, en nuestro caso con sentencepiece, y que las traducciones ofrecidas por el sistema se tenían que postprocesar para obtener la traducción real. Además, en una situación normal, querremos llamar a nuestro motor de traducción desde una aplicación concreta que utilizará un protocolo de comunicación que no tiene porqué ser el mismo del que ofrece el servidor Marian.

Esta semana aprenderemos a poner en marcha los motores de traducción utilizando un programa servidor muy versátil: el MTUOC-server. Además veremos que con este servidor podemos poner en marcha tanto motores entrenados por nosotros como motores ya existentes. 

# 2. Lectura recomendada

Esta semana os recomiendo una lectura corta, un apartado de un capítulo de libro que he escrito en una obra editada por Celia Rico y María del Mar Sánchez:

Oliver, A. [Antoni]. (2023). Entrenamiento de motores de traducción automática. A: M.M. [María del Mar] Sánchez Ramos & C. [Celia] Rico Pérez (eds). Traducción automática en contextos especializados ( p. 33 - 70). Peter Lang. doi:10.3726/b20144

La sección que podéis leer esta semana es *6. Integración de motores de traducción automática en entornos profesionales*, aunque podéis leer todo el capítulo si os apetece.

Esta es una obra que podréis encontrar en diversas librerías y bibliotecas. La versió *preprint* del capítulo se encuentra disponible libremente en el repositorio institucional O2 de la UOC, en el siguiente enlace: [https://openaccess.uoc.edu/handle/10609/150111](https://openaccess.uoc.edu/handle/10609/150111).

