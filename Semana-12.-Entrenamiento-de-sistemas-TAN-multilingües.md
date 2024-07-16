# 1. Introducción

Esta semana vamos a aprender a entrenar un sistema de traducción automática neuronal multilingüe. Estos sistemas son capaces de traducir desde diversas lenguas hacia diversas lenguas. La ventaja de este tipo de sistema es que algunos de los pares de lenguas del sistema se pueden beneficiar de la información de un par de lenguas diferente. Estos sistemas se utilizan mucho, especialmente en aquellas situaciones en las que disponemos de recursos para un conjunto de lenguas relativamente similares, pero que para algunos pares hay pocos recursos y en cambio para otros pares de lenguas hay más recursos. Estos sistemas son capaces de traducir entre pares de lenguas para los que no hay ningún recurso, fenómeno que se denomina *zero-shot* translator.

En esta semana aprenderemos a entrenar un sistema de traducción automática capaz de traducir del español al francés, catalán, occitano y aranés. Como veremos, recursos español-francés y español-catalán hay muchísimos, mientras que español-occitano hay muy pocos y español-aranés son prácticamente inexistentes.

Recordad que el aranés es una lengua que se habla en el Valh d'Aran, en Cataluña y que es oficial en todo el territorio de la Comunidad Autónoma de Catalunya. El aranés es una variante del gascón, que a su vez es una de las variantes del occitano.

# 2. Lectura recomendada

[Johnson, M., Schuster, M., Le, Q., Krikun, M., Wu, Y., Chen, Z., ... & Dean, J. (2017). Google’s Multilingual Neural Machine Translation System: Enabling Zero-Shot Translation. Transactions of the Association for Computational Linguistics, 5, 339-351.](https://aclanthology.org/Q17-1024/)


# 3. Recursos

Cálculo del modelo sentencepiece

spm_train --input=toSP.txt --model_prefix=spmodel --vocab_size=8000 --character_coverage=1  --model_type=bpe --user_defined_symbols="<2arg>,<2ast>,<2oci>,<2oci_aran>,<2glg>,<2por>,<2cat>"

Añadimos prefijos

sed -i -e 's/^/<2arg> /' corpus-spa-arg.txt