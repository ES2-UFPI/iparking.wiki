# Preparando Ambiente para NodeJs e ReactJs

## Windows

![Captura de tela 2022-08-09 011830](https://user-images.githubusercontent.com/45271784/183563264-5f1f3a30-6caf-4639-9538-0be14f043f60.png)

[Link para download](https://nodejs.org/pt-br/)

Ao clicar no link do seu instalador, escolha a pasta para onde o download será feito (caso seu navegador já não baixe para a pasta padrão /downloads).

O LTS significa que esta é a versão mais estável que receberá suporte do time do Node até uma nova versão LTS.

Agora é só seguir o passo a passo na janela de instalação. Por padrão, você não precisa alterar nada: apenas siga clicando em “Next”. Apos aguardar alguns minutos o Node estará instalado na sua máquina.

Digite o comando :

`node -v`

Caso mostre a versão atual do Node, parabens ele foi instalado com sucesso.

## Linux

Podemos instalar o Node.js facilmente com o próprio gerenciador de pacotes do Linux. Inicie o terminal pressionando Ctrl + Alt + T.

No terminal, digite o comando de instalação do curl:

`sudo apt-get install curl`

Em seguida, execute o script abaixo para adicionar o repositório do Node:

`curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -`

E por fim, para instalar o Node execute:

`sudo apt-get install -y nodejs`

Rode esse comando para verificar se sua maquina instalou corretamente o Node Js:

`node -v`

## Mac

![Captura de tela 2022-08-09 013457](https://user-images.githubusercontent.com/45271784/183565081-d915d9b8-4acf-42eb-8877-2879826cb767.png)

[Link para download](https://nodejs.org/pt-br/download/)

Faça download da versão LTS mais atual.

Basta ir clicando para continuar até ele finalizar a instalação.

Precisamos testar se tudo está certo. Então, inicie o seu terminal. Para isso, pressione Command + Barra de Espaço. Digite terminal e pressione Enter.

Em seguida, no terminal digite node -v e aperte a tecla Enter. Caso seja exibida a versão do Node, sua instalação foi feita com sucesso!
