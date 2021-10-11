Welcome to the SBPqO-2021 wiki!

* [[Andamento]]: migrando para  READMEs
* Correções Planilha: ver [issues/1](https://github.com/ppKrauss/SBPqO-2021/issues/1)

------

Lembretes:

Conforme [este gist](https://gist.github.com/gunjanpatel/18f9e4d1eb609597c50c2118e416e6a6), testado por nós, o jeito mais simples e seguro de reverter o último *commit* é o seguinte: 

1. (referência de estado) `git clone $URL; cd $PROJ` 
2. `git reset HEAD^ --hard`
3. `git push origin -f`

Se for para um commit específico, usar [conforme dica](https://stackoverflow.com/a/14091182/287948), no passo 2 o comando `git reset --hard $SHA1_commit`. 