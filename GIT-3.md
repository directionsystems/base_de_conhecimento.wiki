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