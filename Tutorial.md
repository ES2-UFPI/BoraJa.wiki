# Tutorial 💡

***

## Sumário 📑
* [WSL2](https://github.com/ES2-UFPI/BoraJa/wiki/Tutorial#WSL2)
* [React Native](https://github.com/ES2-UFPI/BoraJa/wiki/Tutorial#React-Native)
* [Spring Boot](https://github.com/ES2-UFPI/BoraJa/wiki/Tutorial#Spring-Boot)
* [PostgreSQL](https://github.com/ES2-UFPI/BoraJa/wiki/Tutorial#PostgreSQL)
* [Boas Práticas](https://github.com/ES2-UFPI/BoraJa/wiki/Tutorial#Boas-Práticas)

***

## WSL2 🐧

O Windows Subsystem for Linux 2 (WSL 2) é uma ferramenta poderosa que permite aos usuários do Windows executar um ambiente Linux diretamente em seus sistemas Windows. Esta é uma ótima opção para desenvolvedores que desejam utilizar ferramentas e comandos do Linux em um ambiente familiar do Windows.

### 1. Pré-requisitos:
Você deve estar executando o Windows 10 versão 2004 e superior (Build 19041 e superior) ou o Windows 11 para usar os comandos abaixo.

### 2. Instalação:
Agora você pode instalar tudo o que precisa para executar o WSL com apenas um comando. Abra o PowerShell ou o Prompt de Comando do Windows no modo de administrador clicando com o botão direito do mouse e selecionando "Executar como administrador"; insira o comando wsl --install e reinicie o computador.

```powershell
wsl --install
```

Esse comando habilitará os recursos necessários para executar o WSL e instalar a distribuição Ubuntu do Linux.

### Vídeos Auxiliares:
* [Como instalar o Linux no Windows com WSL](https://youtu.be/MaTe1qBTaic?si=6ZejIZteA0TlBySP)
* [WSL 2 - A solução para rodar Linux dentro do Windows 10](https://youtu.be/hd6lxt5iVsg?si=lqd7koesm7lXO-gD)

***

## React Native 📲

O React Native é uma estrutura popular para o desenvolvimento de aplicativos móveis multiplataforma usando JavaScript e React. Este guia breve fornecerá instruções simples para instalar e configurar o React Native em seu sistema.

### 1. Instalação do Node.js e do NPM
O Node.js e o NPM são necessários para executar o React Native. Utilize o seguinte comando para instalá-los:

```bash
sudo apt install nodejs npm
```

Verifique a versão instalada:

```bash
node -v
npm -v
```

### 2. Instalação do React Native
Instale globalmente a CLI do React Native e o Expo CLI usando o NPM:

```bash
npm install -g expo-cli react-native-cli
```

Verifique as versões instaladas:

```bash
expo --version
react-native --version
```

### 3. Criação de um Novo Componente
Comece criando um novo componente React. Abra o diretório do seu projeto e execute o seguinte comando:

```bash
npx react-native generate component MyComponent
```
Isso criará um arquivo `MyComponent.js` com a estrutura básica do componente.

### 4. Estrutura do Componente
Um componente React é composto por uma função que retorna JSX, que define a interface do componente. Vamos analisar um exemplo:

```javascript
import React from 'react';

const MyComponent = () => {
  return (
    <View>
      <Text>Hello, World!</Text>
    </View>
  );
};

export default MyComponent;
```

Neste exemplo:

* `import React from 'react';`: importa a biblioteca React.
* `const MyComponent = () => {}`: define uma função chamada MyComponent.
* `return ( <View> <Text>Hello, World!</Text> </View> );`: retorna JSX que define a interface do componente.
* `<View>`: componente que representa um contêiner genérico.
* `<Text>Hello, World!</Text>`: componente que exibe o texto "Hello, World!".
* `export default MyComponent;`: exporta o componente para que possa ser utilizado em outros lugares do seu aplicativo.

### 5. Importação e Utilização de Componentes
Para utilizar o componente `MyComponent` em outro componente, importe-o e renderize-o:

```javascript
import React from 'react';
import MyComponent from './MyComponent';

const App = () => {
  return (
    <View>
      <MyComponent />
    </View>
  );
};

export default App;
```

* `import React from 'react';`: importa a biblioteca React.
* `import MyComponent from './MyComponent';`: importa o componente `MyComponent` do arquivo `MyComponent.js`.
* `const App = () => {}`: define uma função chamada `App`.
* `return ( <View> <MyComponent /> </View> );`: retorna JSX que renderiza o componente `MyComponent`.

### 6. Estilos com StyleSheet
Para estilizar os elementos do seu aplicativo, utilize o `StyleSheet`:

```javascript
import React from 'react';
import { StyleSheet, View, Text } from 'react-native';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
    alignItems: 'center',
    justifyContent: 'center',
  },
  text: {
    fontSize: 20,
    fontWeight: 'bold',
    color: '#000',
  },
});

const App = () => {
  return (
    <View style={styles.container}>
      <Text style={styles.text}>Hello, World!</Text>
    </View>
  );
};

export default App;
```

### Vídeos Auxiliares:
* [Configurando ambiente React Native no Linux](https://youtu.be/s833JrzkfII?si=IGSE1ZqQlX1kgdqQ)
* [Como começar no React Native em 2023](https://youtu.be/CO4C9UVaFKk?si=Pjslz4_mztu9eqFu)
* [Criando um aplicativo completo com React Native](https://youtu.be/VDgihqrZUQg?si=ivx4PLLdLocSfFfp)

***

## Spring Boot 🍃
O Java Spring Boot (Spring Boot) é uma ferramenta que facilita e agiliza o desenvolvimento de aplicativos da web e de microsserviços com o Spring Framework.

### 1. Instalação do Java JDK
A maioria das distribuições Linux oferece o OpenJDK 8, que é uma implementação de código aberto do JDK 8. Você pode instalá-lo usando o gerenciador de pacotes da sua distribuição:

```bash
sudo apt install openjdk-8-jdk
```

### 2. Instalação do Wget
O Wget é uma ferramenta para download de arquivos da web. Se ainda não o possui, instale-o:

```bash
sudo apt install wget
```

### 3. Instalação do Spring Boot
Acesse o site oficial do Spring Boot e obtenha o URL de download do arquivo `.jar` da última versão: [https://start.spring.io/](https://start.spring.io/)

```bash
wget https://start.spring.io/download --quiet -O spring-boot-2.7.2.RELEASE.jar
```

Crie um diretório para armazenar os arquivos do Spring Boot e extraia o conteúdo do arquivo `.jar` baixado:

```bash
mkdir ~/spring-boot
jar xf spring-boot-2.7.2.RELEASE.jar -d ~/spring-boot
```

Para facilitar o acesso ao Spring Boot, adicione o diretório `~/spring-boot/bin` à variável de ambiente PATH. Edite o arquivo `~/.bashrc` e adicione a seguinte linha:

```bash
export PATH=$PATH:~/spring-boot/bin
```
Salve o arquivo `~/.bashrc` e execute o seguinte comando para aplicar as alterações:

```bash
source ~/.bashrc
```

Para verificar se o Spring Boot foi instalado corretamente, execute o seguinte comando no terminal:

```bash
java -jar ~/spring-boot/bin/spring-boot-version.jar
```

### 4. Criação de um Projeto
Para criar um novo projeto Spring Boot, utilize o Spring Initializr CLI:

```bash
wget https://start.spring.io/starter.jar
java -jar starter.jar
```

Siga as instruções na tela para escolher as informações do seu projeto (nome, grupo, dependências, etc.).

Após a geração do projeto, navegue até o diretório do projeto e execute o seguinte comando para iniciar a aplicação:

```bash
java -jar target/spring-boot-app-0.0.1-SNAPSHOT.jar
```

O Spring Boot irá iniciar um servidor web em uma porta padrão (geralmente 8080). Você pode acessar a aplicação em seu navegador web usando a URL: `http://localhost:8080`.

### Vídeos Auxiliares:
* [Spring Boot 3 | Curso Completo](https://youtu.be/wlYvA2b1BWI?si=-T5Rbba2Rj3ruuXb)
* [PROJETO FULLSTACK COM LOGIN USANDO SPRING SECURITY + JWT | BACKEND](https://youtu.be/tJCyNV1G0P4?si=DFLM9pS79ghMSxRJ)

***

## PostgreSQL 🐘
PostgreSQL é um sistema gerenciador de banco de dados objeto relacional, desenvolvido como projeto de código aberto.

### 1. Instalação do PostgreSQL
Instale o PostgreSQL executando o seguinte comando:

```bash
sudo apt install postgresql postgresql-contrib
```
Após a instalação, verifique se o PostgreSQL foi instalado corretamente executando:

```bash
psql --version
```

Por padrão, o PostgreSQL é iniciado automaticamente após a instalação. Caso não esteja iniciado, você pode iniciar o serviço executando:

```bash
sudo service postgresql start
```
### 2. Acessar PostgreSQL

Para acessar o PostgreSQL, use o usuário padrão chamado "postgres". Você pode acessá-lo executando o seguinte comando:

```bash
sudo -u postgres psql
```
Isso abrirá o prompt do PostgreSQL onde você pode executar comandos SQL.

Depois de concluir suas operações, você pode sair do prompt do PostgreSQL digitando `\q`.

### Vídeos Auxiliares:
* [Instalando o PostgreSQL e pgAdmin no Linux Ubuntu](https://youtu.be/1jSb4LJH1dw?si=whQ_RS3bhGH2rA_i)
* [Instalando e configurando o PostgreSQL (com SSL)](https://youtu.be/VLpPLaGVJhI?si=HTz-82Px-47zhkHI)

***

## Boas Práticas 🌟
Segue abaixo algumas boas práticas em Javascript que utilizamos no projeto.

### 1. Declarações no topo
Declare as variáveis no início para melhor clareza e para ter um lugar para se procurar as variáveis locais. Isso também evita que façamos novas declarações.

```js
let nome, raca, cidade, idade;

nome = 'Caramelo';
raca = 'Vira-lata';
cidade = 'Teresina';
idade = 2;
```

### 2. Inicialize variáveis
Ao inicializar variáveis pode resultar em um código limpo e evita valores indefinidos.

```js
let nome = '',
raca = '',
cidade = '',
idade = 0;
```

### 3. Não declare objetos Number, String ou Boolean
Sempre trate numbers, strings ou booleans como valores primitivos. Não como objetos. Declarar estes tipos como objetos reduz a velocidade de execução e pode ter alguns efeitos:

```js
let x = 'Caramelo';
let y = new String('Caramelo');
(x === y) // é falso porque x é uma string e y é um objeto.
ou também:

let x = new String('Caramelo');
let y = new String('Caramelo');
(x == y) // é falso porque não podemos comparar objetos.
```

### 4. Não use `new Object()`
* Use `{}` em vez de `new Object()`
* Use `''` ou "" em vez de `new String()`
* Use `0` em vez de `new Number()`
* Use `false` em vez de `new Boolean()`
* Use `[]` em vez de `new Array()`
* Use `/()/` em vez de `new RegExp()`
* Use `function (){}` em vez de `new Function()`

```js
let x1 = {};
let x2 = '';
let x3 = 0;
let x4 = false;
let x5 = [];
let x6 = /()/;
let x7 = function(){};
```

### 5. Cuidado com a conversão automática de tipos
JavaScript não é fortemente tipada. Assim, uma variável pode conter diferentes tipos, e uma variável pode ter seu tipo alterado.

```js
let x = 'Olá'; // x tem o tipo string
x = 5;         // altera o tipo de x para number
```
Ao fazer operações matemáticas, JavaScript pode converter numbers para strings:

```js
let x = 5 + 7;   // x.valueOf() é 12, typeof x é um number
let x = 5 + "7"; // x.valueOf() é 57, typeof x é uma string
let x = "5" + 7; // x.valueOf() é 57, typeof x é uma string
let x = 5 - 7;   // x.valueOf() é -2, typeof x é um number
let x = 5 - "7"; // x.valueOf() é -2, typeof x é um number
let x = "5" - 7; // x.valueOf() é -2, typeof x é um number
let x = 5 - "x"; // x.valueOf() é NaN, typeof x é um number
```
Ao subtrair uma string de uma string não gera nenhum erro, mas retorna NaN(Not a Number):

```js
'String1' - 'String2' // retorna NaN
```

### 6. Comparações com `===`
O operador == sempre converte os tipos antes da conversão para combiná-los. O operador `===` força a comparação entre tipos e valores.

```js
0 == "";    // true
1 == "1";   // true
1 == true;  // true

0 === "";   // false
1 === "1";  // false
1 === true; // false
```

### 7. Use parâmetros predefinidos
Se uma função é chamada faltando um argumento, o valor desse argumento ausente é definido como undefined. Valores undefined podem quebrar seu código. É uma boa prática definir valores padrão para os argumentos.

```js
function (a=1, b=1) { ... }
```

### 8. Termine os switches com defaults
Sempre termine um `switch` com `default`.

```js
switch (new Date().getDay()) {
  case 0:
    day = "Domingo";
    break;
  case 1:
    day = "Segunda-feira";
    break;
  case 2:
    day = "Terça-feira";
    break;
  case 3:
    day = "Quarta-feira";
    break;
  case 4:
    day = "Quinta-feira";
    break;
  case 5:
    day = "Sexta-feira";
    break;
  case 6:
    day = "Sábado";
    break;
  default:
    day = "Desconhecido";
}
```

### 9. Algumas definições para um código mais limpo e legível
* Use indentação com 2 espaços;
* Use aspas simples para strings;
* Adicione um espaço antes de palavras-chave;
* Adicione um espaço antes do parêntese de uma função;
* Adicione um espaço após vírgulas;
