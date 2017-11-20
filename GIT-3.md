Para publicar um repositório em um local remoto (GitHub)

Comando para checar quais repositório remoto temos na máquina local
> git remote

- Para adicionar um diretório remoto (Github)
Onde origin é uma codinome padrão seguido da url
> git remote add origin https://github.com/directionsystems/meu-site.git

- Para publicar para o diretório remoto

> git push origin master 
- Master é o nome na branch

Criar uma branch

> git branch noma_da_branch

Exibir todas as branchs

> git branch

Mudar de branch para p/ outra

> git checkout nome_da_branch

Para publicar a branch design
1. Mudar para a branch: git checkout design
2. git push origin design
3. git push -u origin design

- De outro usuário que queira trabalhar com a outra branch criada, devemos executar o seguinte commando
> git branch -t design origin/design


Porém, toda vez que atualizarmos tanto o nosso projeto local quanto o projeto remoto, precisaremos indicar qual o repositório e o nome da branch que a nossa branch local se refere no remoto, isto é, precisaremos digitar git pull origin design e git push origin design para atualizar os repositórios locais e remotos, respectivamente.

Para evitar tal trabalho, podemos indicar o caminho (track) da branch remota para a nossa branch local. Isso pode ser feito no instante em que criamos a branch remota através da opção "-u". No nosso caso, temos:

git push -u origin design

- Exibir todas as branchs em um diretório remoto
> git branch -r


Uma vez visto as branches remotas, como copiar uma delas para a máquina local? Isso é feito passando o nome do repositório e da branch remota ao comando git branch, além de indicar o nome da branch que será criada. Mais uma vez, temos o problema de indicar o caminho entre as branches. Para este caso, a opção -t resolve.

> git branch -t design origin/design

- Criar uma branch e já trocando para ela (onde sakal1 é o nome da branch)
> it checkout -b sakal1

- Apagar um branch
> git branch -D sakal1

- Apagar um branch remotamente
> git push origin --delete remotes/origin/test 

- Para criar um branch remoto no repositório referente ao origin e que já seja rastreada
> git push -u origin design

- Exibir todos os branchs locais e remotos
> git branch -a