# Documentação do Projeto

## Montagem de Ambiente

### Requisitos

1. **Java Development Kit (JDK):**
   - **Versão:** JDK 11 ou superior.
   - **Instalação:** [Instruções para instalar o JDK](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)

2. **Node.js e npm:**
   - **Versão:** Node.js 14.x ou superior.
   - **Instalação:** [Instruções para instalar o Node.js](https://nodejs.org/en/download/)

3. **Docker:**
   - **Versão:** Docker CE (Community Edition) 20.10 ou superior.
   - **Instalação:** [Instruções para instalar o Docker](https://docs.docker.com/get-docker/)

### Passos para Subir a Aplicação

1. **Clone o Repositório:**
   - Abra o terminal e execute o comando:
     ```git clone https://github.com/seu-usuario/seu-repositorio.git```
   - Navegue para o diretório clonado:
     ```cd seu-repositorio```

2. **Configuração do Backend (Java Spring):**
   - Navegue até o diretório do backend.
   - Compile e execute o projeto com Maven:
     ```mvn clean install```
     ```mvn spring-boot:run```
   - Verifique se o backend está rodando em [http://localhost:8080](http://localhost:8080).

3. **Configuração do Frontend (React com TypeScript):**
   - Navegue até o diretório do frontend.
   - Instale as dependências:
     ```npm install```
   - Execute o projeto:
     ```npm start```
   - Verifique se o frontend está rodando em [http://localhost:3000](http://localhost:3000).