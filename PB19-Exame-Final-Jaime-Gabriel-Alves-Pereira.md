# Desenvolvimento de Feature como Exame Final - Jaime Gabriel Alves Pereira
## Introdução

Como avaliação final, foi escolhida a funcionalidade "Relatórios" descrita no Product-Backlog (PB-19). O objetivo da feature é:
1. Permitir que um usuário tenha um relatório de todos os estacionamentos visitados, com seus respectivos custos.
2. Permitir que um estacionamento tenha um relatório com todas as suas entradas e, se preferir, de maneira detalhada.

A aplicação utiliza a própria API do iParking para buscar os dados de usuários e estacionamento cadastrados, mostrando os dados gerados por seus respectivos usuários. 

## Construção 

### Arquitetura principal

Como houve necessidade de criação e edição de rotas, foi utilizado Node.JS na parte do backend. Já na parte da impressão dos relatórios em si ou seja, no frontend, foi utilizado Flutter. O banco de dados utilizado para armazenar as informações foi o MySQL. A arquitetura utilizada foi a MVC para separação adequada de cada parte do sistema em Model - View - Controller. Os padrões de projeto utilizados na parte do backend foram: Interface e Adapter. Já no frontend, os padrões de projeto utilizados foram os seguintes: Singleton, Factory e Prototype.

### Issues

Foram utilizadas 2 issues para o desenvolvimento principal:

| Issue  | Relevância | Branch |
| ------------- | ------------- | ------------- |
| [#40](https://github.com/ES2-UFPI/iparking/issues/40)  | Desenvolvimento do backend da Feature principal | [40-Relatorios-Back](https://github.com/ES2-UFPI/iparking/tree/40-Relatorios-Back)
| [#41](https://github.com/ES2-UFPI/iparking/issues/41)  | Desenvolvimento do frontend da Feature principal | [41-Relatorios-Front](https://github.com/ES2-UFPI/iparking/tree/41-Relatorios-Front)

### Testes

Foi utilizada a framework de testes disponibilizada pelo próprio Flutter na construção dos testes unitários. Assim como a framework demonstrada na disciplina, sua utilização é simples: cria-se uma pasta nomeada ```test``` na raiz do projeto, onde os arquivos de teste ficarão. Foram feitos seis testes no total, todos com o foco de validar as informações inseridas por um usuário durante o pagamento por cartão de crédito. Os testes estão linkados com a issue [#88](https://github.com/ES2-UFPI/iparking/issues/88).

![image](https://user-images.githubusercontent.com/96900706/194651986-bbf67d58-7daf-478b-a093-dbb91c2100f2.png)

## Resultados

A implementação ocorreu com sucesso. Seu funcionamento se dá com o seguinte fluxo:

1. Seleciona-se que o usuário deseja realizar o pagamento de sua vaga
2. Escolhe-se o método de pagamento desejado, entre Cartão de Crédito, Pix e Dinheiro em Espécie.
3. No caso do Cartão de Crédito, a aplicação pede os dados do cartão, que devem ser inseridos seguindo um padrão pré-definido.
4. Depois da inserção dos dados do cartão, a aplicação mostra um resumo do pagamento, com o valor e o método selecionado.
5. Caso seja escolhido Pix, uma tela com um código Pix para utilização em um aplicativo de pagamentos é mostrada.
6. No caso do dinheiro em espécie, a aplicação instrui o usuário a procurar um terminal ou a recepção do local para pagamento.

Abaixo, prints da aplicação em funcionamento.


| Tela  | Imagem |
| ------------- | ------------- |
| Tela Principal de Pagamentos  | <img src="https://user-images.githubusercontent.com/96900706/194653455-c96117ae-a81b-4a70-849b-a2d21393181c.png" width=35% height=35%> |
| Tela de Pagamento por Pix  | <img src="https://user-images.githubusercontent.com/96900706/194653478-0dc9e726-7d93-44b4-bc36-499c1d141471.png" width=35% height=35%> |
| Tela de Pagamento por Espécie  | <img src="https://user-images.githubusercontent.com/96900706/194653504-f7f108b4-4f9c-4862-a0a0-e5f4c11cc8b4.png" width=35% height=35%> |
| Tela de Pagamento por Cartão - Adicionar Dados  | <img src="https://user-images.githubusercontent.com/96900706/194669323-a64d06d2-9c06-4b77-ad23-0296b3d4d42e.png" width=35% height=35%> |
| Tela de Pagamento por Cartão - Confirmação  | <img src="https://user-images.githubusercontent.com/96900706/194653550-84e78bc0-c93c-4d81-9cc9-0ca2e954db70.png" width=35% height=35%> |
| Tela de Pagamento por Cartão - Fim do Pagamento  | <img src="https://user-images.githubusercontent.com/96900706/194653566-734676c3-2ab4-4636-9ff7-1e70e9e7d25e.png" width=35% height=35%>|
