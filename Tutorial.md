# Tutorial 💡

***

## Sumário 📑
* [WSL2](https://github.com/ES2-UFPI/BoraJa/wiki/Tutorais#WSL2)
* [React Native](https://github.com/ES2-UFPI/BoraJa/wiki/Tutorais#React-Native)
* [Spring Boot](https://github.com/ES2-UFPI/BoraJa/wiki/Tutorais#Spring-Boot)
* [PostgreSQL]
* [Boas Práticas]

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