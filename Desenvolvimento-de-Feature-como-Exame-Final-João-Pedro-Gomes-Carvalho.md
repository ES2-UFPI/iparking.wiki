# Desenvolvimento de Feature como Exame Final - João Pedro Gomes Carvalho
## Introdução

Como avaliação final, foi escolhida a funcionalidade "Definir os métodos de pagamento" descrita no Product Backlog (PB-12). O objetivo da feature é:
1. Permitir que um usuário realize o pagamento do estacionamento utilizando cartão de crédito.
2. Permitir que um usuário realize o pagamento do estacionamento utilizando PIX.
3. Permitir que um usuário realize o pagamento do estacionamento utilizando dinheiro em espécie (em um terminal físico). No caso deste, apenas uma mensagem instruindo o cliente a seguir para um terminal é exibida. 

Como o primeiro requer uma API de terceiros, sua funcionalidade foi apenas mockada, enquanto para o segundo foi utilizada uma API para gerar códigos de QR Code no formato do PIX a partir de uma chave pré-cadastrada. 

## Construção 

### Arquitetura principal

Assim como o resto do projeto, foi utilizada a ferramenta Flutter para desenvolvimento da atividade, aproveitando das características da arquitetura MVC para separação adequada de cada parte do sistema em Model - View - Controller. 

### Issues

Duas issues específicas possuem relação com a feature:

| Issue  | Relevância | Branch |
| ------------- | ------------- | ------------- |
| [#25](https://github.com/ES2-UFPI/iparking/issues/25)  | Desenvolvimento principal da feature  | [25-adicionar-metodos-de-pagamento](https://github.com/ES2-UFPI/iparking/tree/25-adicionar-metodos-de-pagamento)
| [#88](https://github.com/ES2-UFPI/iparking/issues/88)  | Desenvolvimento de testes unitários da feature | [88-adicionar-testes-de-validacao-de-dados-de-pagamento](https://github.com/ES2-UFPI/iparking/tree/88-adicionar-testes-de-validacao-de-dados-de-pagamento)

### Testes

Foi utilizada a framework de testes disponibilizada pelo próprio Flutter na construção dos testes unitários. Assim como a framework demonstrada na disciplina, sua utilização é simples: cria-se uma pasta nomeada ```test``` na raiz do projeto, onde os arquivos de teste ficarão. Foram feitos seis testes no total, todos com o foco de validar as informações inseridas por um usuário durante o pagamento por cartão de crédito. Os testes estão linkados com a issue [#88](https://github.com/ES2-UFPI/iparking/tree/88-adicionar-testes-de-validacao-de-dados-de-pagamento).

![image](https://user-images.githubusercontent.com/96900706/194651986-bbf67d58-7daf-478b-a093-dbb91c2100f2.png)

## Resultados

A implementação ocorreu com sucesso. Como não há utilização de uma API de terceiros para pagamentos de cartão de crédito, o trabalho focou-se quase que completamente no front-end, que simula o processo de inserção de dados do cartão. Seu funcionamento se dá com o seguinte fluxo:

1. Seleciona-se que o usuário deseja realizar o pagamento de sua vaga
2. Escolhe-se o método de pagamento desejado, entre Cartão de Crédito, Pix e Dinheiro em Espécie.
2.1. No caso do Cartão de Crédito, a aplicação pede os dados do cartão, que devem ser inseridos seguindo um padrão pré-definido.
2.2. Depois da inserção dos dados do cartão, a aplicação mostra um resumo do pagamento, com o valor e o método selecionado.
3. Caso seja escolhido Pix, uma tela com um código Pix para utilização em um aplicativo de pagamentos é mostrada.
4. No caso do dinheiro em espécie, a aplicação instrui o usuário a procurar um terminal ou a recepção do local para pagamento.

Abaixo, prints da aplicação em funcionamento.

| Tela  | Imagem |
| ------------- | ------------- |
| Tela Principal de Pagamentos  | <img src="https://user-images.githubusercontent.com/96900706/194653455-c96117ae-a81b-4a70-849b-a2d21393181c.png" width=30% height=30%> |
| Tela de Pagamento por Pix  | <img src="https://user-images.githubusercontent.com/96900706/194653478-0dc9e726-7d93-44b4-bc36-499c1d141471.png" width=30% height=30%> |
| Tela de Pagamento por Espécie  | <img src="https://user-images.githubusercontent.com/96900706/194653504-f7f108b4-4f9c-4862-a0a0-e5f4c11cc8b4.png" width=30% height=30%> |
| Tela de Pagamento por Cartão - Adicionar Dados  | <img src="https://user-images.githubusercontent.com/96900706/194653550-84e78bc0-c93c-4d81-9cc9-0ca2e954db70.png" width=30% height=30%> |
| Tela de Pagamento por Cartão - Confirmação  | <img src="https://user-images.githubusercontent.com/96900706/194653550-84e78bc0-c93c-4d81-9cc9-0ca2e954db70.png" width=30% height=30%> |
| Tela de Pagamento por Cartão - Fim do Pagamento  | <img src="https://user-images.githubusercontent.com/96900706/194653566-734676c3-2ab4-4636-9ff7-1e70e9e7d25e.png" width=30% height=30%>|
