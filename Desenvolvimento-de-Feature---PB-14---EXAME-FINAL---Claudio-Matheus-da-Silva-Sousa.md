## Funcionalidade e relevância 

A funcionalidade escolhida foi "Criar vagas do estacionamento" com descrição no Product Backlog (PB-14). O objetivo da feature é:
1. Permitir que o usuário parceiro (estacionamento), crie e disponibilize as vagas não ocupadas para o usuário cliente(motorista).
2. Permitir que o usuário cliente(motorista), tenha disponibilidade das vagas não ocupadas. 

A aplicação irá utilizar da a API do iParking para pegar os dados dos estacionamentos cadastrados e números de vagas disponíveis, o usuário parceiro irá fazer o controle manualmente das vagas disponíveis para disponibiliza-las aos usuários clientes.

## Construção 

### Arquitetura principal

Foi utilizada a ferramenta Flutter para desenvolvimento da atividade do frontend e JS para a implementação backend. Além de ultilizar banco de dados MySQL para armazenar as informações contidas na aplicação.

### Issues


| Issue  | Relevância | Branch |
| ------------- | ------------- | ------------- |
| [#30](https://github.com/ES2-UFPI/iparking/issues/30)  | Desenvolvimento de criação de vagas e disponibilidade de vagas backend  | [quantEstacionamento](https://github.com/ES2-UFPI/iparking/tree/quantEstacionamento)
| [#31](https://github.com/ES2-UFPI/iparking/issues/31)  | Desenvolvimento de criação de vagas e disponibilidade de vagas frontend | [quantEstacionamento-front](https://github.com/ES2-UFPI/iparking/tree/quantEstacionamento-front)

## Resultados

a implementação foi concluída com sucesso.

## Fluxo

1.Usuário parceiro clica no ícone (estacionamento)
2.clica no icone de vagas que é o ultimo item, abaixo de opções.
3.clina na barra de seleção de quantidade de de vagas, e clica em confirmar
4. Após a confirmação, é atualizado o numero de vagas disponível no estacionamento

## Imagens da aplicação em funcionamento.


| Tela  | Imagem |
| ------------- | ------------- |
| Tela Principal  | <img src="https://i.imgur.com/7y4SX1R.jpg" width=35% height=55%> |
| Tela do estacionamento | <img src="https://i.imgur.com/bVMi3yO.jpg" width=35% height=35%> |
| Tela do controle de vagas do estacionamento  | <img src="https://i.imgur.com/uK4qQ8v.jpg" width=35% height=35%> |


### Vídeo de demonstração da aplicação 
https://drive.google.com/file/d/1VJRpXQ9FbG6lUXmJQWjGxKIMobb7dgMC/view?usp=sharing
