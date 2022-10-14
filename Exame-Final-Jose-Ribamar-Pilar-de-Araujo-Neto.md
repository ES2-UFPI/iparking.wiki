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
3. Single Instance para exconomizar memoria e processamento deixando apenas uma unica instacia da classe(factory-dart)

### Issues


| Issue  | Relevância | Branch |
| ------------- | ------------- | ------------- |
| [#20](https://github.com/ES2-UFPI/iparking/issues/20)  | Desenvolvimento QrCode  | [20-qrcode-front](https://github.com/ES2-UFPI/iparking/tree/20-qrcode-front)

## Resultados

A implementação ocorreu com sucesso.

## Fluxo 

1. Usuário estacionamento aperta no icone na FAB e é direcionado para a tela de QRScan
2. Aponta-se a camera para o QrCode gerado pelo usuario ao solicitar a vaga.
3. É carregado as informações e mostradas para o usuario estacionamento a respeito da solicitação;
4. Usuário estacionamento confirma que o cliente já encerrou sua estadia.
5. Ao confirmar é carregado e mostrado a baixa da solicitação com o valor e o tempo de inicio e fim.

Abaixo, prints da aplicação em funcionamento.


| Tela  | Imagem |
| ------------- | ------------- |
| Tela Principal de Pagamentos  | <img src="https://user-images.githubusercontent.com/96900706/194653455-c96117ae-a81b-4a70-849b-a2d21393181c.png" width=35% height=35%> |
| Tela de Pagamento por Pix  | <img src="https://user-images.githubusercontent.com/96900706/194653478-0dc9e726-7d93-44b4-bc36-499c1d141471.png" width=35% height=35%> |
| Tela de Pagamento por Espécie  | <img src="https://user-images.githubusercontent.com/96900706/194653504-f7f108b4-4f9c-4862-a0a0-e5f4c11cc8b4.png" width=35% height=35%> |
| Tela de Pagamento por Cartão - Adicionar Dados  | <img src="https://user-images.githubusercontent.com/96900706/194669323-a64d06d2-9c06-4b77-ad23-0296b3d4d42e.png" width=35% height=35%> |
| Tela de Pagamento por Cartão - Confirmação  | <img src="https://user-images.githubusercontent.com/96900706/194653550-84e78bc0-c93c-4d81-9cc9-0ca2e954db70.png" width=35% height=35%> |
| Tela de Pagamento por Cartão - Fim do Pagamento  | <img src="https://user-images.githubusercontent.com/96900706/194653566-734676c3-2ab4-4636-9ff7-1e70e9e7d25e.png" width=35% height=35%>|
