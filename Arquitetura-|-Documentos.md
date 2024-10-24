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
![Visão de Contêineres](https://github.com/user-attachments/assets/75cb9545-3698-4465-862b-20cd5f211aa5)

Este diagrama detalha a arquitetura completa do sistema **WordSwap**, desde a interação do usuário até a comunicação com a API externa e o banco de dados.

1. **Usuário**:
   - O usuário é a pessoa que interage com o sistema WordSwap através de uma interface gráfica. Ele pode enviar e receber mensagens, que podem ser traduzidas em tempo real.

2. **Container**:
   - Representado pelo **Container React**, este componente fornece a interface gráfica (frontend) que o usuário utiliza para interagir com o sistema. Ele é responsável por capturar as ações do usuário e enviar as requisições para o back-end via **HTTP/JSON**.

3. **API (Back-end)**:
   - O servidor Tomcat hospeda a API do back-end, que é responsável por processar as requisições recebidas do frontend. A API se comunica com o banco de dados para armazenar e recuperar informações, e também faz chamadas à **API OpenAI** para obter traduções de mensagens. As comunicações com o banco de dados e a API OpenAI são feitas utilizando o formato **JSON/HTTP**.

4. **Banco de Dados (PostgreSQL)**:
   - O sistema utiliza o banco de dados **PostgreSQL** para armazenar e gerenciar dados persistentes, como as mensagens enviadas e as preferências dos usuários. O back-end faz consultas ao banco de dados e retorna os dados conforme necessário para o front-end.

5. **API OpenAI**:
   - O sistema WordSwap se integra com a **API OpenAI**, que fornece a tradução das mensagens em tempo real. As mensagens enviadas para tradução são processadas e retornadas ao back-end, que as envia de volta para o frontend e, consequentemente, para o usuário.


## Diagrama de Casos de Uso
![Diagrama de Casos de Uso](https://github.com/user-attachments/assets/b41390e0-69bf-4da1-b154-4cf9793d9946)

Este diagrama ilustra os casos de uso relacionados ao sistema de **mensagens** e **gerenciamento de amizades**.

### Atores:
- **Usuário**: A pessoa que utiliza o sistema para interagir com o chat, enviar mensagens e gerenciar amizades.
- **Sistema**: O sistema de backend responsável por autenticar o usuário e fornecer as funcionalidades disponíveis.

### Casos de Uso:

1. **Acessar Aplicação**:
   - O usuário acessa a aplicação, que inclui o processo de login e autenticação.

2. **Fazer Cadastro**:
   - Caso o usuário não tenha uma conta, ele pode se cadastrar antes de fazer login.

3. **Fazer Login**:
   - Permite que o usuário entre no sistema após inserir suas credenciais.

4. **Autenticar Usuário**:
   - O sistema valida as credenciais do usuário para permitir o acesso às funcionalidades.

5. **Acessar Chat de Conversa**:
   - Após o login, o usuário pode acessar a interface do chat para interagir com outras pessoas.

6. **Enviar Mensagem**:
   - O usuário pode enviar mensagens para seus contatos.

7. **Enviar Foto**:
   - O sistema permite o envio de fotos através do chat.

8. **Selecionar Função de IA**:
   - O usuário pode selecionar funcionalidades de IA (como tradução automática de mensagens, etc.).

9. **Exibir Mensagens**:
   - As mensagens trocadas são exibidas para o usuário.

10. **Editar Mensagem**:
    - O usuário pode editar uma mensagem que já foi enviada.

11. **Apagar Mensagem**:
    - O usuário pode deletar uma mensagem previamente enviada.

### Gerenciamento de Amizades:

12. **Acessar Solicitações de Amizade**:
    - O usuário pode acessar solicitações de amizade recebidas.

13. **Acessar Aba de Adicionar Amigo**:
    - O usuário pode acessar uma aba para procurar e adicionar novos amigos.

14. **Enviar Convite de Amizade**:
    - Permite ao usuário enviar um convite para adicionar uma nova amizade.

15. **Acessar Amizades**:
    - O usuário pode visualizar suas amizades existentes.

16. **Iniciar Conversa com Amigo**:
    - O usuário pode iniciar uma conversa com um amigo existente.

17. **Deletar Amizade**:
    - Permite que o usuário exclua uma amizade existente do sistema.


## Diagrama de Modelo de Persistência (utilizado DER)

- ![Diagrama sem nome drawio](https://github.com/user-attachments/assets/5ea04a79-ea01-4bdb-8279-3a2fa3f85793)
