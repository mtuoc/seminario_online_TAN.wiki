# 1. Introducción

Esta semana la vamos a dedicar a la creación de corpus paralelos propios a partir de alineación automática de documentos. Antes de entrar en materia también comentaremos la posibilidad de convertir nuestras memorias de traducción en archivos de texto tabulado, lo que nos permitirá utilizarlas para el entrenamiento de motores de traducción automática. 

Es muy importante conocer las técnicas de alineación automática de documentos y saberlas aplicar. Hay algunos programas que permiten hacer alineación de documentos, pero que no es totalmente automática y requieren intervención del usuario para ajustar la alineaciones. Esta alineación semiautomática puede ser útil cuando tenemos que alinear pocos documentos. Pero a veces tenemos que alinear cientos e incluso miles de documents para crear corpus paralelos y la alineación semiatomática no es una opción válida.

Veremos que los sistemas de alineación automática de documentos serán capaces de darnos, junto a los segmentos alineados, algún índice indicativo de la calidad de la alineación. Esto nos permitirá seleccionar los segmentos según la calidad que necesitemos.

# 2. Lectura recomendada

Os propongo la lectura de este artículo, que es mucho posterior a la aparición de Hunalign, para ver que la alineación automática de textos es todavía objeto de investigación:

[Vecalign: Improved Sentence Alignment in Linear Time and Space](https://aclanthology.org/D19-1136) (Thompson & Koehn, EMNLP-IJCNLP 2019)

# [3. Conversión de memorias en TMX a archivo de texto tabulado](https://github.com/mtuoc/seminario_online_TAN/wiki/2.3.-Conversi%C3%B3n-de-memorias-en-TMX-a-archivo-de-texto-tabulado)

# [4. Alineación automática de dos documentos con LF-Aligner](https://github.com/mtuoc/seminario_online_TAN/wiki/Semana-2.-Creaci%C3%B3n-de-corpus-paralelos-(I).-Alineaci%C3%B3n-autom%C3%A1tica-de-documentos.#4-alineaci%C3%B3n-autom%C3%A1tica-de-dos-documentos-con-lf-aligner)

# [5. Alineación automática de documentos con hunalign](https://github.com/mtuoc/seminario_online_TAN/wiki/2.5.-Alineaci%C3%B3n-autom%C3%A1tica-de-documentos-con-hunalign)



