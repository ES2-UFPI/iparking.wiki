# Flutter

![Flutter](https://www.swtestacademy.com/listening-http-requests-of-flutter-applications/)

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

