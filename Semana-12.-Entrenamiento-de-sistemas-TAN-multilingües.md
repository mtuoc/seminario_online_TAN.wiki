


Cálculo del modelo sentencepiece

spm_train --input=toSP.txt --model_prefix=spmodel --vocab_size=8000 --character_coverage=1  --model_type=bpe --user_defined_symbols="<2arg>,<2ast>,<2oci>,<2oci_aran>,<2glg>,<2por>,<2cat>"

Añadimos prefijos

sed -i -e 's/^/<2arg> /' corpus-spa-arg.txt