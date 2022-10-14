## Introdução

A funcionalidade escolhida foi "Criar vagas do estacionamento" com descrição no Product Backlog (PB-14). O objetivo da feature é:
1. Permitir que o usuário parceiro (estacionamento), crie e disponibilize as vagas não ocupadas para o usuário cliente(motorista).
2. Permitir que o usuário cliente(motorista), tenha disponibilidade das vagas não ocupadas. 

A aplicação irá utilizar da a API do iParking para pegar os dados dos estacionamentos cadastrados e números de vagas disponíveis, o usuário parceiro irá fazer o controle manualmente das vagas disponíveis para disponibiliza-las aos usuários clientes.

## Construção 

### Arquitetura principal

Foi utilizada a ferramenta Flutter para desenvolvimento da atividade do frontend e JS para a implementação backend

### Issues

Duas issues específicas possuem relação com a feature:

| Issue  | Relevância | Branch |
| ------------- | ------------- | ------------- |
| [#30](https://github.com/ES2-UFPI/iparking/issues/30)  | Desenvolvimento principal do backend  | [quantEstacionamento](https://github.com/ES2-UFPI/iparking/tree/quantEstacionamento)
| [#31](https://github.com/ES2-UFPI/iparking/issues/31)  | Desenvolvimento principal do frontend | [quantEstacionamento-front](https://github.com/ES2-UFPI/iparking/tree/quantEstacionamento-front)

### imagens da aplicação em funcionamento.


| Tela  | Imagem |
| ------------- | ------------- |
| Tela Principal  | <img src="https://user-images.githubusercontent.com/96900706/194653455-c96117ae-a81b-4a70-849b-a2d21393181c.png" width=35% height=35%> |
| Tela de Pagamento por Pix  | <img src="https://user-images.githubusercontent.com/96900706/194653478-0dc9e726-7d93-44b4-bc36-499c1d141471.png" width=35% height=35%> |
| Tela do estacionamento | <img src="https://user-images.githubusercontent.com/96900706/194653504-f7f108b4-4f9c-4862-a0a0-e5f4c11cc8b4.png" width=35% height=35%> |
| Tela de Pagamento por Cartão - Adicionar Dados  | <img src="https://user-images.githubusercontent.com/96900706/194669323-a64d06d2-9c06-4b77-ad23-0296b3d4d42e.png" width=35% height=35%> |
| Tela do controle de vagas  | <img src="https://user-images.githubusercontent.com/96900706/194653550-84e78bc0-c93c-4d81-9cc9-0ca2e954db70.png" width=35% height=35%> |

2-----------
### Vídeo de demonstração da aplicação 
https://drive.google.com/file/d/1VJRpXQ9FbG6lUXmJQWjGxKIMobb7dgMC/view?usp=sharing
