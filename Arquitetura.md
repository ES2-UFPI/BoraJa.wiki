# Visão geral

O projeto será desenvolvido utilizando uma arquitetura cliente-servidor, muito utilizado em aplicações mobile e web. Para tal serão utilizados os frameworks React Native para a aplicação mobile, e Spring Boot para o servidor Backend. Para o banco de dados utilizaremos Postgres. Separando estes componentes o produto se torna potencialmente escalável e resiliente a falhas.

<p align="center"> 
<img src="https://i.imgur.com/jJdiZTR.png">
</p>

# Detalhamento dos módulos

Podemos definir mais detalhes sobre os módulos da arquitetura do BoraJá:

### Cliente

A aplicação Mobile que será operada pelos usuários do BoraJá, e compreende a camada de apresentação.

### Fachada

Uma camada situada no **cliente** responsável por combinar requisições e gerenciar o ciclo de vida da **BoraJá API** no **cliente**. Assim, qualquer requisição à **BoraJá API** será feita através da **fachada**.

### BoraJá API

### Banco de Dados

# Diagrama de implantação

# Definição tecnológica

O projeto irá utilizar as seguintes tecnologias para implementação:
| | Tecnologia | Linguagem |
|---------------------|------------|------------|
| Cliente | React Native | Typescript |
| API | Spring Boot | Java |
| Banco de Dados | Postgres | SQL |

Podemos definir também outras tecnologias e serviços que iremos utilizar para desenvolver e implantar:

- **Visual Studio Code**: editor de código-fonte;
- **Heroku**: servidor para implantação da API;
- **Expo**: servidor para implantação da versão mobile.

# Resumo
