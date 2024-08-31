# Documentação do Projeto

## Requisitos de Software e Hardware

### Requisitos de Software

1. **Sistema Operacional:**
   - A aplicação web é compatível com os principais sistemas operacionais, incluindo Windows, macOS e Linux. É recomendável utilizar versões atualizadas para garantir a melhor compatibilidade e segurança.

2. **Navegador Web:**
   - A aplicação é otimizada para os navegadores mais recentes. Para garantir uma experiência ideal, recomenda-se o uso das versões mais recentes dos seguintes navegadores:
     - Google Chrome
     - Mozilla Firefox
     - Safari
     - Microsoft Edge
   - Navegadores desatualizados podem não oferecer suporte completo a todas as funcionalidades e podem apresentar problemas de segurança.

3. **Conexão com a Internet:**
   - A aplicação requer uma conexão com a internet para acessar seus recursos e funcionalidades. A largura de banda mínima recomendada é de 1 Mbps para garantir um desempenho adequado. Conexões mais rápidas proporcionarão uma experiência mais fluida, especialmente ao enviar e receber mensagens em tempo real.

4. **Software Adicional:**
   - **JavaScript:** A aplicação faz uso extensivo de JavaScript para interatividade e funcionalidade dinâmica. O JavaScript deve estar habilitado no navegador do usuário.
   - **Cookies:** A aplicação utiliza cookies para gerenciar sessões e preferências do usuário. O suporte a cookies deve estar ativado no navegador.

### Requisitos de Hardware

1. **Requisitos do Computador do Usuário:**
   - **Processador:** Processador moderno com capacidade mínima de 1 GHz. Processadores mais rápidos proporcionarão uma experiência mais responsiva.
   - **Memória RAM:** Recomenda-se pelo menos 2 GB de RAM para garantir um desempenho adequado durante o uso da aplicação. Sistemas com 4 GB ou mais de RAM oferecerão uma melhor experiência ao lidar com múltiplas tarefas simultaneamente.
   - **Espaço em Disco:** A aplicação não requer armazenamento significativo no disco rígido do usuário, mas uma capacidade mínima de 100 MB é recomendada para armazenar dados temporários e caches.

2. **Dispositivos de Entrada e Saída:**
   - **Teclado e Mouse:** A aplicação é otimizada para uso com teclado e mouse. Outras formas de entrada, como telas sensíveis ao toque, podem ser suportadas dependendo do navegador e da configuração do dispositivo.
   - **Tela:** A aplicação é projetada para ser visualizada em resoluções de tela padrão (mínimo de 1024x768 pixels). Resoluções mais altas proporcionarão uma melhor visualização e mais espaço para interagir com a aplicação.

### Considerações Adicionais

- **Segurança:** Para garantir a segurança da aplicação e a proteção dos dados dos usuários, é recomendável manter o sistema operacional e o navegador web atualizados com os últimos patches de segurança.
- **Desempenho:** O desempenho da aplicação pode variar dependendo da configuração do hardware e da qualidade da conexão com a internet. Para otimizar a experiência do usuário, certifique-se de usar dispositivos e conexões que atendam ou superem os requisitos mínimos recomendados.

---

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

4. **Configuração do Frontend (React com TypeScript) com Docker:**
   - Certifique-se de que o Docker está em execução.
   - Navegue até o diretório onde o Dockerfile está localizado.
   - Construa as imagens Docker:
     ```docker-compose build```
   - Inicie os containers Docker:
     ```docker-compose up```
   - Verifique se a aplicação está acessível nas portas configuradas (por padrão, o backend em [http://localhost:8080](http://localhost:8080) e o frontend em [http://localhost:3000](http://localhost:3000)).

---

## Documentação de API

- **Status:** Ainda não feita.
