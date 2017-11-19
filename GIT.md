Git - Ferramenta para controle de versão

# instalar o git no sistema linux
# sudo apt-get install openssl git-core

Ao instalar o Git, um script de ajuda que completa os comandos do Git no terminal é instalado, juntamente com um script que demonstra na linha de comando se estamos em um diretório que é um projeto rastreado pelo Git. Para ativá-los, é necessário modificar o arquivo de perfil do prompt de comando. Normalmente esse arquivo encontra-se na pasta home do usuário e chama-se .bash_profile (em alguns casos .bashrc ou .zshrc).

Caso nenhum dos arquivos citados exista, crie-o; caso exista, adicione as seguintes linhas ao final dele:

if [ -f /etc/bash_completion.d/git ]; then
    . /etc/bash_completion.d/git
fi
GIT_PS1_SHOWDIRTYSTATE=true

PS1='\u@\h:\w $(__git_ps1 "(%s)")\$ '
Salve o arquivo. A partir de agora, caso estivermos em uma pasta rastreada pelo Git no prompt de comando, seremos informados. Para ativar as alterações imediatamente, execute o comando source informando o arquivo de perfil que alteramos:

source ~/.bash_profile
---------------------------------------------------------------

Versões diferentes gravadas no repositório
> git tag

Ver o que foi alterado em cada uma das versões dos arquivos (v0.1 e v0.2)

> git diff v0.1 v0.2

O git blame tem a possibilidade de mostrar linha por linha
(mostra qual o commit, nome do arquivo caso tenha sido renomeado e quem alterou o arquivo em determinada linha
quando foi feito o commit 
ver a data da linha
> git blame css/index.css

Baixar o repositório do GitHub

> git clone https://github.com/directionsystems/base_de_conhecimento.git
> git clone https://github.com/jcfonsecagit/repositorio.git

Para trocar de versão para a v0.1

> git checkout v0.1

Para ver as diferenças entre as versão v0.1 e v0.2

> git diff v0.1 v0.2