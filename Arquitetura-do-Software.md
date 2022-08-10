Nesta página estão contidas informações sobre a arquitetura do Iparking.

# Arquitetura de Software
## Visão Geral

![image](https://user-images.githubusercontent.com/45271784/184038564-bf534562-606e-4a19-934a-7c6d3554b195.png)

### Cliente
Camada de interação com o cliente, na qual ele terá liberdade para fazer interagir e trocar dados com o sistema de maneira simples e amigável. Essa camada terá foco na aplicação web sendo futuramente portada para mobile sendo feita com React.

### Negócio
É a camada aonde será feita a logica e as operações centrais do sistema e disponibilizar através de requisições Http. Será utilizado Node js com padrão Rest e a biblioteca Prima para se comunicar com a camada de persistência de dados.

### Persistência de Dados
Nesta última camada é onde os dados serão persistidos. Utilizaremos o banco de dados do Mysql.

## Detalhamento dos Módulos
### Aplicação WEB
Camada de interação com o cliente. Essa parte será responsável para o cliente interagir de maneira amigável com o sistema, utilizaremos React para a aplicação Web com arquitetura MVC e a bibliotea Axios para requisições HTTP/HTTPS com a API.

### Padrão MVC (UI)
Padrão que será utilizada na interface será o MCV(Model/View/Controller) na qual irá dividir a aplicação em 3 parte:
* View: Parte gráfica na qual irá exibir dados fornecidos pelo sistema e pegar dados fornecidos pelo usuário.
* Model: É a camada que contem a estrutura de dado da aplicação.
* Controller: É o intermediario entre entre a View e o Model que é reponsavel pelo controle de qual model deverá ser aplicado e qual view será mostrado ao usuário.

### API
Será feita utilizando o framework NodeJs na qual irá regatar os dados envidados pelo cliente no bloco de inteface e validade e processar os dados para ter o retorno adequado. Será feito com arquitetura REST API e utilizando a Object-Relational Mapping (ORM) Prima para fazer a conexão com o banco de dados e a manipulação dos dados mesmo.

### Persistência
Será utilizado um banco de dados relacional MySQL.

### Hospedagem
As 3 camadas citadas anteriormente será hospedadas em 3 diferentes maquinas diferentes em maquinas virtuais da Google Cloud.

# Padrões de Projeto
### Facade
O Padrão Facade é uma classe que oculta toda a complexidade de uma ou mais classes através de uma Facade (Fachada) 
com isso permite desconectar a implementação do cliente de qualquer subsistema.

### Singleton
É uma classe que permite que apenas uma única instância de si seja criada e, geralmente, fornece acesso simples a essa instância.


# Diagrama de Implantação
![Imgur](https://i.imgur.com/2gOueD7.png)

Na aplicação web, após o usuário interargir com a aplicação é feita uma requisição Http/Https para uma rota disponibilizada pela API que irá validar e processar os dados, com dados processados, irá enviar esses dados para que seja feita uma escrita de maneira adequeada no banco se utilizando também de requisições. Com isso o banco irá retornar dados que será processado e enviado de volta para o usuário usuário, já com o resultado.

## Definição Tecnológica
### Flutter 
Flutter é um kit de ferramentas do Google para construir aplicações, nativamente compiladas para mobile, web, desktop à partir de um único código-base.
* [Documentação Flutter](https://docs.flutter.dev/)

_O React permite que os desenvolvedores escrevam suas interfaces de usuário e modelem o estado dessas interfaces de forma declarativa. Isso significa que, ao invés de descrever passo-a-passo transações em interfaces, os desenvolvedores apenas descrevem as interfaces em termos de um estado final (como uma função)._

### Node.js 
Node.js é um software de código aberto, multiplataforma, baseado no interpretador V8 do Google e que permite a execução de códigos JavaScript fora de um navegador web.
* [Documentação Node](https://nodejs.org/api/)

_Diversas empresas no mundo usam Flutter para o desenvolvimento de suas aplicações.
Principalmente por conta da facilidade de quase todos os seus desenvolvedores estudarem a mesma ferramenta – e sem necessidade de especialização em Android ou iOS, já que o código feito funcionaria em tudo._

### Resumo 

  | Mecanismo de Design | Mecanismo de Implementação
-- | -- | --
Front-end | Aplicação Web | ReactJS
Persistência | Banco de dados | SQL
Comunicação | API | NodeJS
Deploy | Servidor | Google Cloud Platform

