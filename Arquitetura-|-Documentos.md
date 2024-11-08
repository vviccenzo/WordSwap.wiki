# Diagramas C4

## Visão Geral
![Visão Geral](https://github.com/user-attachments/assets/9649787c-0cd3-44f1-82d2-7df2e2669c02)

Este diagrama ilustra a interação entre os principais componentes do sistema **WordSwap**.

1. **Usuário**:
   - Representa uma pessoa que utiliza o sistema WordSwap para enviar e traduzir mensagens em tempo real.
   
2. **WordSwap**:
   - É o sistema de chat desenvolvido que permite que os usuários se comuniquem e façam traduções de mensagens em tempo real. O sistema oferece uma experiência de chat com tradução automática, facilitando a comunicação entre pessoas que falam diferentes idiomas.
   
3. **OpenAI API**:
   - A API da OpenAI é usada pelo sistema WordSwap para realizar a tradução das mensagens enviadas. Sempre que um usuário envia uma mensagem e opta por traduzi-la, o sistema WordSwap faz uma requisição para a API, que processa a tradução e devolve o resultado.

A interação principal destacada no diagrama é a utilização da **API da OpenAI** pelo sistema **WordSwap** para obter traduções das mensagens, facilitando uma comunicação fluida entre usuários que falam diferentes idiomas.


## Visão de Contêineres
![conteiner drawio (2)](https://github.com/user-attachments/assets/29e9fbcb-e09b-4eb6-b68d-cd53bcdfe415)

Este diagrama detalha a arquitetura completa do sistema **WordSwap**, desde a interação do usuário até a comunicação com a API externa e o banco de dados.

1. **Usuário**:
   - O usuário é a pessoa que interage com o sistema WordSwap através de uma interface gráfica. Ele pode enviar e receber mensagens, que podem ser traduzidas em tempo real.

2. **Container**:
   - Representado pelo **Container React**, este componente fornece a interface gráfica (frontend) que o usuário utiliza para interagir com o sistema. Ele é responsável por capturar as ações do usuário e enviar as requisições para o back-end via **HTTP/JSON**.

3. **API (Back-end)**:
   - O servidor Tomcat hospeda a API do back-end, que é responsável por processar as requisições recebidas do frontend. A API se comunica com o banco de dados para armazenar e recuperar informações, e também faz chamadas à **API Gemini** para obter traduções de mensagens. As comunicações com o banco de dados e a API OpenAI são feitas utilizando o formato **JSON/HTTP**.

4. **Banco de Dados (PostgreSQL)**:
   - O sistema utiliza o banco de dados **PostgreSQL** para armazenar e gerenciar dados persistentes, como as mensagens enviadas e as preferências dos usuários. O back-end faz consultas ao banco de dados e retorna os dados conforme necessário para o front-end.

5. **API Gemini**:
   - O sistema WordSwap se integra com a **API Gemini**, que fornece a tradução das mensagens em tempo real. As mensagens enviadas para tradução são processadas e retornadas ao back-end, que as envia de volta para o frontend e, consequentemente, para o usuário.


## Diagrama de Casos de Uso
![Diagrama de Casos de Uso](https://github.com/user-attachments/assets/498ecca7-30a8-4fa6-8ee6-0b85fdc5526a)

Este diagrama ilustra os casos de uso relacionados ao sistema de **mensagens** e **gerenciamento de amizades**.

### Atores:
- **Usuário**: A pessoa que utiliza o sistema para interagir com o chat, enviar mensagens e gerenciar amizades.

## Diagrama de Modelo de Persistência (utilizado DER)
![conteiner drawio (3)](https://github.com/user-attachments/assets/ba0ad11c-0062-4007-ba6b-89550267b91d)


- Usuários (users) têm um perfil (user_profile) e podem ter vários amigos (relação muitos para muitos com outros users).
- Solicitações de amizade (friendship_requests) envolvem remetente e destinatário, ambos relacionados a users.
- Conversas (conversation) são associadas a users como iniciador e destinatário, e contêm múltiplas mensagens (message).
- Mensagens (message) podem ter uma imagem associada (message_images).
- Configurações de tradução (translation_configuration) podem estar associadas a um usuário ou uma conversa.

# Requisitos do Sistema

## Requisitos Funcionais (RF)

- **[RF01] Enviar Mensagem**
  - **Descrição:** O usuário poderá enviar mensagens para outros usuários.
  - **Prioridade:** Alta

- **[RF02] Cadastro de Usuário**
  - **Descrição:** Uma pessoa poderá efetuar o cadastro de seu usuário.
  - **Prioridade:** Alta

- **[RF03] Login de Usuário**
  - **Descrição:** O usuário poderá realizar o login na plataforma.
  - **Prioridade:** Alta

- **[RF04] Deslogar Usuário**
  - **Descrição:** O usuário poderá deslogar da plataforma.
  - **Prioridade:** Alta

- **[RF05] Validar Usuário**
  - **Descrição:** Validar se o usuário e senha estão corretos.
  - **Prioridade:** Alta

- **[RF06] Editar Mensagem**
  - **Descrição:** O usuário poderá editar uma mensagem já enviada.
  - **Prioridade:** Alta

- **[RF07] Editar Dados do Usuário**
  - **Descrição:** O usuário poderá editar os dados de sua conta.
  - **Prioridade:** Alta

- **[RF08] Enviar Solicitação de Amizade**
  - **Descrição:** O usuário poderá enviar uma solicitação de amizade para outro usuário.
  - **Prioridade:** Média

- **[RF09] Selecionar Tradução**
  - **Descrição:** O usuário poderá selecionar a tradução para sua mensagem que será enviada.
  - **Prioridade:** Alta

- **[RF10] Aceitar/Recusar Solicitação de Amizade**
  - **Descrição:** O usuário poderá aceitar ou recusar um pedido de amizade enviado por outro usuário.
  - **Prioridade:** Média

## Requisitos Não-Funcionais (RNF)

- **[RNF01] Conexão de Rede**
  - **Descrição:** O usuário precisa estar conectado na internet.
  - **Prioridade:** Alta

- **[RNF02] Segurança dos Dados**
  - **Descrição:** Garantir que as informações dos usuários, como dados pessoais e mensagens, sejam protegidas e mantidas em sigilo.
  - **Prioridade:** Alta

- **[RNF03] Escalabilidade**
  - **Descrição:** O sistema deve ser capaz de lidar com muitos usuários e mensagens sem comprometer o desempenho.
  - **Prioridade:** Alta

- **[RNF04] Disponibilidade**
  - **Descrição:** Garantir que a aplicação esteja sempre disponível para uso, com o mínimo de tempo de inatividade possível.
  - **Prioridade:** Alta

- **[RNF05] Desempenho**
  - **Descrição:** Garantir que a aplicação seja responsiva e tenha um tempo de resposta rápido para proporcionar uma experiência de usuário satisfatória.
  - **Prioridade:** Alta

- **[RNF06] Usabilidade**
  - **Descrição:** A interface do usuário deve ser intuitiva e fácil de usar, permitindo que os usuários interajam com a aplicação de forma eficiente.
  - **Prioridade:** Alta

- **[RNF07] Manutenibilidade**
  - **Descrição:** O código-fonte da aplicação deve ser bem-organizado e documentado, facilitando futuras atualizações e manutenções.
  - **Prioridade:** Alta

- **[RNF08] Desfazer Amizade**
  - **Descrição:** O usuário poderá desfazer a amizade com outro usuário.
  - **Prioridade:** Média

- **[RNF09] Atualizar Lembrete de Usuário**
  - **Descrição:** O usuário poderá atualizar um lembrete de usuário.
  - **Prioridade:** Baixa

