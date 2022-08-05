Nesta página estão contidas informações sobre a arquitetura do Iparking.

# Arquitetura de Software
## Visão Geral

![Imgur](https://i.imgur.com/V2Vb6qS.png)

### Cliente
Camada de interação com o cliente, na qual ele terá liberdade para fazer interagir e trocar dados com o sistema de maneira simples e amigável. Essa camada terá foco na aplicação web sendo futuramente portada para mobile sendo feita com React.

### Negocio
É a camada aonde será feita a logica e as operações centrais do sistema e disponibilizar. Será utilizado Node js com padrão Rest e a biblioteca Prima para se comunicar com a camada de persistência de dados.

### Persistência de Dados
Nesta última camada é onde os dados serão persistidos. Utilizaremos o banco de dados do Mysql

## Detalhamento dos Módulos
### Aplicação WEB
Camada de interação com o cliente. Essa parte será responsável para o cliente interagir de maneira amigável com o sistema, utilizaremos React para a aplicação Web com arquitetura MVC e a bibliotea Axios para requisições Http com a API.

### Padrão MVC(UI)
Padrão que será utilizada na interface será o MCV(Model/View/Controller) na qual irá dividir a aplicação em 3 parte:
* View: Parte gráfica na qual irá exibir dados fornecidos pelo sistema e pegar dados fornecidos pelo usuário.
* Model: É a camada que contem a estrutura de dado da aplicação.
* Controller: É o intermediario entre entre a View e o Model que é reponsavel pelo controle de qual model deverá ser aplicado e qual view será mostrado ao usuário.
