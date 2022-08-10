# Flutter

![Flutter](https://upload.wikimedia.org/wikipedia/commons/1/17/Google-flutter-logo.png)

## Windows 

Faça download do flutter e extraia na pasta C:\src\flutter, crie caso nao tenha.

[flutter download](https://storage.googleapis.com/flutter_infra_release/releases/stable/windows/flutter_windows_3.0.5-stable.zip)

Agora é nescessario adicionar o Flutter à [PATH] variável de ambiente:

Na barra de pesquisa Iniciar, insira "env" e selecione Editar variáveis ​​de ambiente para sua conta .

Em variáveis ​​​​do usuário, verifique se há uma entrada chamada Path :

Se a entrada existir, anexe o caminho completo para "flutter\bin" usar ";" como separador dos valores existentes.

Se a entrada não existir, crie uma nova variável de usuário nomeada "Path" com o caminho completo para "flutter\bin" como seu valor.

Verifique se o flutter esta instalado corretamente em sua maquina com o comando:

`flutter doctor`

## Linux

### Snap

Com o snap você pode [instalar o Flutter usando o Snap Store](https://snapcraft.io/flutter) ou na linha de comando:

`sudo snap install flutter --classic`

Verifique se o flutter esta instalado corretamente em sua maquina com o comando:

`flutter doctor`

### Manual

Baixe o seguinte pacote de instalação para obter a versão estável mais recente do Flutter SDK:

[link para download](https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.0.5-stable.tar.xz)

Extraia o arquivo no local desejado, extraia o arquivo:

`tar xf ~/flutter_linux_3.0.5-stable.tar.xz`

Configure a variavel de ambiente:

`export PATH="$PATH:`pwd`/flutter/bin`


## MacOS

* Intel: [download](https://storage.googleapis.com/flutter_infra_release/releases/stable/macos/flutter_macos_3.0.5-stable.zip)

* arm64: [download](https://storage.googleapis.com/flutter_infra_release/releases/stable/macos/flutter_macos_arm64_3.0.5-stable.zip)

Extraia o arquivo:

`cd ~/development`

`unzip ~/Downloads/flutter_macos_3.0.5-stable.zip`

e adicione nas variáveis de ambiente:

`export PATH="$PATH:`pwd`/flutter/bin`