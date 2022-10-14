# Desenvolvimento de Feature como Exame Final - José Ribamar Pilar de Araujo Neto
## Introdução

Como avaliação final, foi escolhida a funcionalidade "Definir os métodos de pagamento" descrita no Product Backlog (PB-11). O objetivo da feature é:
1. Permitir que o estacionamento leia o QRCode com a câmera do celular. 
2. Permitir que o estacionamento visualize as informações do QrCode.
3. Permitir que o estacionamento dê baixa no ticket do estacionamento visualizado.

Devido a problemas diversos no deploy da api tive que implementar em outro [repositorio](https://github.com/joseRibamar21/iparking_clone) hospedado no [heroku](https://iparkingapi.herokuapp.com/).

## Construção 

### Conceitos Utilizados

1. Utilizado a arquitetura MVC contribuir na otimização da velocidade entre as requisições feitas pelo comando dos usuários.
2. Principio SOLID para separar os componentes e funções.
3. Single Instance para economizar memória e processamento deixando apenas uma única instância da classe (factory-dart).

### Issue


| Issue  | Relevância | Branch |
| ------------- | ------------- | ------------- |
| [#20](https://github.com/ES2-UFPI/iparking/issues/20)  | Desenvolvimento QrCode  | [20-qrcode-front](https://github.com/ES2-UFPI/iparking/tree/20-qrcode-front)

## Resultados

A implentação das funções e telas foi concluida com sucesso. Foi necessario fazer telas extras para o fluxo da estacionamento.

# Testes
Foram feitas testes de Rotas utilizadas.
1. Rota de buscar solicitação.
2. Rota de buscar usuario da solicitação.
3. Rota de fechar solicitação.

![Captura de tela](https://user-images.githubusercontent.com/45271784/195865199-de12360e-354d-46fa-939b-38054fa4d2b4.png)


## Fluxo 

1. Usuário estacionamento aperta no icone na FAB e é direcionado para a tela de QRScan
2. Aponta-se a camera para o QrCode gerado pelo usuario ao solicitar a vaga.
3. É carregado as informações e mostradas para o usuario estacionamento a respeito da solicitação;
4. Usuário estacionamento confirma que o cliente já encerrou sua estadia.
5. Ao confirmar é carregado e mostrado a baixa da solicitação com o valor e o tempo de inicio e fim.

Abaixo, prints da aplicação em funcionamento.

### FAB feita para navegar para QRScan
<img src="https://user-images.githubusercontent.com/45271784/195738278-14d5b36a-84f7-4c51-b477-89e0598ef491.png" width=35% height=35%>

### Apos ler QrCode mostra os Dados
<img src="https://user-images.githubusercontent.com/45271784/195738871-235e760a-f36b-4074-b0b3-229461acd1c4.png" width=35% height=35%>

### Dados da baixa do ticket
<img src="https://user-images.githubusercontent.com/45271784/195739060-dcf40903-8298-4055-9f03-4279bfd7fd32.png" width=35% height=35%>

# Link do video demonstração
[Link do video](https://drive.google.com/file/d/14hXdYXeY2nfpKu0syPtg-KhK00XwzdfW/view?usp=sharing)

