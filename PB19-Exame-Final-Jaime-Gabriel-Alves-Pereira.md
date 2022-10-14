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

Nos testes foi utilizada a ferramenta do próprio GitHub, Actions. O teste é simples e testa apenas a build.

![image](https://imgur.com/1p9z6dB)
<img src="https://imgur.com/1p9z6dB" width=35% height=35%>
![image](https://imgur.com/fcgGGyw)

## Resultados

A implementação aconteceu de forma satisfatória e seguiu o seguinte fluxo:

1. Seleciona o tipo de usuário: Pessoal ou Estacionamento.
2. Ao selecionar o mesmo, vai aparecer o relatório financeiro.
3. Ao clicar em "reservas" ele vai detalhar todos os tickets de determinado usuário.
4. Indica se está aberto, ou seja, o usuário ainda está utilizando o estacionamento e não fechou seu ticket.
5. Indica se está fechado, ou seja, o usuário já pagou por determinado ticket.

Abaixo, vídeo demonstrando o funcionamento:


| Tela  | Imagem |
| ------------- | ------------- |
| Tela Principal de Pagamentos  | <img src="https://user-images.githubusercontent.com/96900706/194653455-c96117ae-a81b-4a70-849b-a2d21393181c.png" width=35% height=35%> |
| Tela de Pagamento por Pix  | <img src="https://user-images.githubusercontent.com/96900706/194653478-0dc9e726-7d93-44b4-bc36-499c1d141471.png" width=35% height=35%> |
| Tela de Pagamento por Espécie  | <img src="https://user-images.githubusercontent.com/96900706/194653504-f7f108b4-4f9c-4862-a0a0-e5f4c11cc8b4.png" width=35% height=35%> |
| Tela de Pagamento por Cartão - Adicionar Dados  | <img src="https://user-images.githubusercontent.com/96900706/194669323-a64d06d2-9c06-4b77-ad23-0296b3d4d42e.png" width=35% height=35%> |
| Tela de Pagamento por Cartão - Confirmação  | <img src="https://user-images.githubusercontent.com/96900706/194653550-84e78bc0-c93c-4d81-9cc9-0ca2e954db70.png" width=35% height=35%> |
| Tela de Pagamento por Cartão - Fim do Pagamento  | <img src="https://user-images.githubusercontent.com/96900706/194653566-734676c3-2ab4-4636-9ff7-1e70e9e7d25e.png" width=35% height=35%>|
