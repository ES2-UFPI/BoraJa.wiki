<p align="center"> 
<img src="">
</p>

# Visão geral 🌐

O projeto será desenvolvido utilizando uma arquitetura cliente-servidor, muito utilizado em aplicações mobile e web. Para tal serão utilizados os frameworks React Native para a aplicação mobile, e Spring Boot para o servidor Backend. Para o banco de dados utilizaremos Postgres. Separando estes componentes o produto se torna potencialmente escalável e resiliente a falhas.

<p align="center"> 
<img src="https://i.imgur.com/jJdiZTR.png">
</p>


***


# Definição Tecnológica 💻

O projeto irá utilizar as seguintes tecnologias para implementação:

| Componente | Tecnologia | Linguagem |
|---------------------|------------|------------|
| Cliente | React Native | Typescript |
| API | Spring Boot | Java |
| Banco de Dados | Postgres | SQL |

Podemos definir também outras tecnologias e serviços que iremos utilizar para desenvolver e implantar:

- **Visual Studio Code**: editor de código-fonte;
- **Heroku**: servidor para implantação da API;
- **Expo**: servidor para implantação da versão mobile.


***


# Detalhamento dos Módulos 🔍

Podemos definir mais detalhes sobre os módulos da arquitetura do BoraJá:

Entendido, vou reestruturar o detalhamento dos módulos do BoraJá! de acordo com os tópicos fornecidos:

### Camada de Visualização (Frontend)

A camada de visualização do BoraJá! é responsável por fornecer uma interface amigável e intuitiva para os usuários interagirem com o sistema. Utilizando React Native com TypeScript, essa camada é desenvolvida para oferecer uma experiência consistente em dispositivos móveis. Nela, são implementadas as telas de login, registro, perfil do usuário, busca e oferta de viagens, garantindo uma interação fluida e eficiente com os usuários.

### Camada da Lógica (Backend)

A camada da lógica do BoraJá! é composta pelo backend do sistema, implementado com Spring Boot. Esta camada é responsável por processar as solicitações dos clientes, executar a lógica de negócios e fornecer respostas adequadas. A API RESTful do BoraJá! é desenvolvida nessa camada, seguindo os princípios de comunicação RESTful para garantir uma integração eficiente entre o frontend e o backend. Aqui, são implementadas as funcionalidades de autenticação de usuários, busca e oferta de viagens, entre outras.

### Camada de Dados (Banco de Dados)

A camada de dados do BoraJá! é responsável por armazenar e gerenciar todos os dados do sistema. Utilizando o banco de dados relacional PostgreSQL, esta camada armazena informações como detalhes de usuários, viagens, preferências e histórico. O PostgreSQL oferece recursos avançados de segurança, confiabilidade e desempenho, garantindo a integridade e a disponibilidade dos dados.

### Padrões de Projeto

- **Singleton**: Na camada de visualização, o padrão Singleton é utilizado para gerenciar o estado de autenticação dos usuários, garantindo que apenas uma instância da classe de autenticação seja criada durante toda a execução do sistema. Isso evita inconsistências e problemas de concorrência durante o processo de autenticação.
  
- **Factory**: Na camada de lógica, o padrão Factory é empregado para instanciar objetos de autenticação de forma flexível e desacoplada. Isso permite que a criação de objetos de autenticação seja centralizada em uma fábrica, facilitando futuras alterações na implementação ou na configuração desses objetos.
  
- **Facade**: Na camada de lógica, o padrão Facade é utilizado para simplificar a interação do sistema com o banco de dados. Uma fachada é criada para encapsular a complexidade das operações de acesso ao banco de dados, fornecendo uma interface simples e unificada para o restante do sistema. Isso ajuda a reduzir a dependência entre os componentes e facilita a manutenção do código.

Essa estruturação dos módulos do BoraJá! reflete a separação clara das responsabilidades entre as diferentes camadas do sistema, promovendo modularidade, escalabilidade e flexibilidade.

***


# Diagrama de Implantação 🚀


***


# Resumo 📝

Podemos resumir os principais pontos da arquitetura do **BoraJá!**:

- **Arquitetura de Microserviços:** Organização modular para escalabilidade e flexibilidade.
- **Comunicação RESTful:** Frontend se comunica com o Backend via requisições HTTP, seguindo os princípios do REST.
- **Padrões de Projeto Utilizados:**
  - Singleton: gerenciamento do estado de autenticação.
  - Factory: instanciar objetos de autenticação.
  - Facade: simplificar a interação com o banco de dados.
- **Tecnologias Utilizadas:**
  - Frontend: React Native com TypeScript.
  - Backend: Spring Boot.
- **Banco de Dados:** PostgreSQL.
- **Implantação:**
  - Frontend: Hospedado no Expo para distribuição contínua.
  - Backend: Implantação no Heroku para garantir alta disponibilidade.
