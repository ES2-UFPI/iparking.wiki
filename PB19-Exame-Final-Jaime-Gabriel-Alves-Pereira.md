# Desenvolvimento de Feature como Exame Final - Jaime Gabriel Alves Pereira
## Sobre as funcionalidades

Como avaliação final, foi escolhida a funcionalidade "Relatórios" descrita no Product-Backlog (PB-19). O objetivo da feature é:
1. Permitir que um usuário tenha um relatório de todos os estacionamentos visitados, com seus respectivos custos.
2. Permitir que um estacionamento tenha um relatório com todas as suas entradas e, se preferir, de maneira detalhada.

A aplicação utiliza a própria API do iParking para buscar os dados de usuários e estacionamento cadastrados, mostrando os dados gerados por seus respectivos usuários. 

## Sobre os conceitos e ferramentas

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

![Imagem 1](https://i.imgur.com/1p9z6dB.png)
![Imagem 2](https://i.imgur.com/fcgGGyw.png)

## Sobre a documentação

A implementação aconteceu de forma satisfatória e seguiu o seguinte fluxo:

1. Seleciona o tipo de usuário: Pessoal ou Estacionamento.
2. Ao selecionar o mesmo, vai aparecer o relatório financeiro.
3. Ao clicar em "reservas" ele vai detalhar todos os tickets de determinado usuário.
4. Indica se está aberto, ou seja, o usuário ainda está utilizando o estacionamento e não fechou seu ticket.
5. Indica se está fechado, ou seja, o usuário já pagou por determinado ticket.

Abaixo, vídeo demonstrando o funcionamento:

https://drive.google.com/file/d/1HB6rdgHQ2oTF5ux5YZCIMEkwcUSsePck/view?usp=sharing

## Passos para utilizar o mesmo:

1. Selecione o tipo de usuário:

![Imagem 3](https://i.imgur.com/Z6Bj6QT.png)

2. Ao entrar, já vai estar disponível o relatório geral mostrando os dados:

![Imagem 4](https://i.imgur.com/Qofx6gT.png)

3. Para detalhar o mesmo, clique no relatório geral:

Obs: Se tiver "Em progresso..." significa que o cliente ainda está no estacionamento.

![Imagem 5](https://i.imgur.com/DJTzq4U.png)
