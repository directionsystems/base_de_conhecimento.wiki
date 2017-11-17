Compactar um diretório chamado workspace

> zip -r work.zip workspace/

Ver o que está dentro do diretório .zip

> unzip -l work.zip

Descompactar uma arquivo .zip

> unzip work.zip

------------------------------------------------------------------------------------
Usando o TAR
Compactar
> tar -cz workspace > work.tar.gz

Descompactar
> tar -xz < work.tar.gz

------------------------------------------------------------------------------------
Compactar 
> tar -czf work.tar.gz workspace

Descompactar

> tar -xzf work.tar.gz

Ex.: tar -xzf work.tar.gz (onde o v significa verbose para depurar o que está sendo feito na tela)
------------------------------------------------------------------------------------

O tar apenas compacta e para que possamos comprimir com o bzip substituímos o (-z) pelo (-j)

Para criar um arquivo .tar compactado com o bzip2, substituímos o -z (de gzip) por um -j. O formato que utilizamos é o .tar.bz2.

tar -cjf work.tar.bz2 workspace/

