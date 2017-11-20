criar um projeto novo do git

- Criar uma pasta
> mkdir curso-git
- Fazer com que o git gerencie a pasta curso-git (entrar dentro da pasta cd curso-git)
> git init 
- Exibir quais arquivos o git está controlando dentro de da pasta curso-git
> git ls-files 
- Mostra o status atual do repositório para o git
> git status
- Adicionar um arquivo ao git 
ex index.html
> git add index.html
- Para adicionar vários arquivo podemos user o comando:git add arquivo1 arquivo2
- Gravar as alterações no repositório
> git commit -m "Mensagem Criando Projeto"

Obs; No comando git commit -m "Mensagem"  dar um erro pois não passamos o nome de usuário e e-mail de quem está fazendo o commmit.

Para isso inserimos dois comandos: git config user.name "João Fonseca"
git user.email "joaofonseca@gmail.com"
e git commit -m "Mensagem"

- Exibir todos os commits realizados em um repositório
> git log
Exibir os commits mais quais arquivos foram alterados podemos usar:
> git whatchanged
- Para ver de forma mais detalhada:
> git whatchanged -p