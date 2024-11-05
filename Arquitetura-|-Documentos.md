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
