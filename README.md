# Momentary Backend

Backend de mensageria instantânea em tempo real com **mensagens efêmeras**, desenvolvido com **Flask**, **Flask-SocketIO**, **PostgreSQL** e **Redis**. As mensagens possuem tempo de expiração configurável (TTL) e são removidas periodicamente, assim como conversas sem mensagens e sessões expiradas.

---

## Sumário

- [Principais Funcionalidades](#principais-funcionalidades)
- [Stack Tecnológica](#stack-tecnológica)
- [Arquitetura e Estrutura do Projeto](#arquitetura-e-estrutura-do-projeto)
- [Modelo de Dados](#modelo-de-dados)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Como Executar o Projeto](#como-executar-o-projeto)
- [Autenticação e Formato das Respostas](#autenticação-e-formato-das-respostas)
- [Documentação da API REST (OpenAPI)](#documentação-da-api-rest-openapi)
- [Documentação WebSocket (Socket.IO)](#documentação-websocket-socketio)
- [Tarefas Agendadas (CRON)](#tarefas-agendadas-cron)

---

## Principais Funcionalidades

- **Cadastro e Autenticação de Usuários:** Registro com validação de nome, `username` único e política de senha forte armazenada com hash `bcrypt`.
- **Sessões com JWT + Refresh Token:** Tokens `auth_token` (JWT `HS256`) e `refresh_token` persistidos no PostgreSQL, com renovação automática transparente no cabeçalho `Authorization`.
- **Gestão de Perfil:** Consulta dos dados do usuário autenticado e atualização de nome, `username` e senha.
- **Conversas Diretas (1-a-1):** Criação e listagem de chats diretos entre usuários com prevenção de duplicidade e controle transacional (`FOR UPDATE`).
- **Tempo Real via Socket.IO:** Envio e recebimento instantâneo de mensagens no namespace `/sockets/chats`, com estado de sessão de socket armazenado no Redis.
- **Mensagens Efêmeras e Limpeza Automática:** Expiração automática de mensagens após `MESSAGE_TTL_SECS` segundos e rotinas agendadas para remoção de mensagens expiradas, chats vazios e sessões vencidas, notificando os clientes conectados via WebSocket.

---

## Stack Tecnológica

| Categoria | Tecnologia |
| :--- | :--- |
| **Linguagem** | Python 3.11 |
| **Framework Web** | Flask 3.1.1 |
| **WebSocket / Async** | Flask-SocketIO 5.5.1 + Eventlet 0.40.0 |
| **ORM e Migrações** | Flask-SQLAlchemy 3.1.1, SQLAlchemy 2.0.41, Flask-Migrate 4.1.0 (Alembic 1.15.2) |
| **Banco de Dados** | PostgreSQL 17 (`psycopg2-binary`) |
| **Cache / Sessão Socket** | Redis 8 (`redis` 6.1.0) |
| **Validação e Schemas** | Marshmallow 4.0.0 (`flask-marshmallow`, `marshmallow-sqlalchemy`) |
| **Autenticação e Criptografia** | PyJWT 2.10.1, bcrypt 4.3.0 |
| **Agendamento (CRON)** | Flask-APScheduler 1.13.1 (APScheduler 3.11.0) |
| **Infraestrutura** | Docker e Docker Compose |

---

## Arquitetura e Estrutura do Projeto

O projeto segue uma arquitetura em camadas separando controladores HTTP, namespaces Socket.IO, serviços de negócio, modelos ORM, DTOs, schemas de validação e tarefas agendadas:

```text
momentary-backend/
├── app.py                          # Ponto de entrada da aplicação (inicia o servidor SocketIO na porta 5000)
├── docker-compose.yml              # Orquestração dos serviços: momentary, db (Postgres 17) e redis (Redis 8)
├── Dockerfile                      # Imagem Python 3.11-slim com entrypoint de migração e execução
├── entrypoint.sh                   # Executa `flask db upgrade` e inicia `python app.py`
├── openapi.yaml                    # Especificação OpenAPI 3.0.3 da API REST
├── requirements.txt                # Dependências Python fixadas
├── migrations/                     # Scripts de migração Alembic / Flask-Migrate
│   └── versions/
│       └── 8b0120dfb7f6_init.py    # Migração inicial do banco de dados
└── src/
    ├── config.py                   # Factory `create_app`: configura extensões, CRON, blueprints, error handlers e namespaces
    ├── api/                        # Camada HTTP REST
    │   ├── blueprint/api_bp.py     # Blueprint principal (`url_prefix="/"`)
    │   ├── controller/             # Rotas de Health, Auth, Users e Chats
    │   ├── decorator/              # Decorator `@requires_auth`
    │   ├── dto/                    # DTOs de resposta HTTP
    │   ├── response_body/          # Padronização de respostas (`SuccessResponseBody`, `ErrorResponseBody`)
    │   ├── schema/                 # Schemas Marshmallow de validação de entrada
    │   └── error_handler.py        # Tratadores globais de HttpException, UnauthorizedException e ValidationError
    ├── common/                     # Recursos compartilhados
    │   ├── dto/                    # `JwtPayload`, `SessionData`, `UserData`
    │   └── exception/              # Exceções de domínio e exceções HTTP (401, 404, 409)
    ├── model/                      # Modelos SQLAlchemy (`User`, `Session`, `Chat`, `ChatParticipant`, `Message`)
    ├── schedule/                   # Tarefas CRON com APScheduler
    ├── service/                    # Regras de negócio (`auth`, `chat`, `session`, `socket`, `user`)
    ├── singleton/                  # Instâncias únicas (`app`, `db`, `env`, `marshmallow`, `migrate`, `redis`, `scheduler`, `socketio`)
    └── socket/                     # Camada WebSocket (Socket.IO)
        ├── decorator/              # Autenticação na conexão e limpeza na desconexão
        ├── dto/chat/               # DTO de evento (`NewMessageDto`)
        ├── namespace/              # `ChatNamespace` (`/sockets/chats`)
        ├── schema/chat/            # Validação de payload (`SendMessageSchema`)
        ├── error_handler.py        # Tratamento de erros de socket (`error_response`)
        └── response_body.py        # Padronização de payloads emitidos via socket
```

---

## Modelo de Dados

As entidades persistidas no PostgreSQL (definidas em `src/model/`) são:

- **`users` (`User`):** Armazena `id` (UUID PK), `name`, `username` (único) e `password_hash`. Possui exclusão em cascata para `sessions` e `chat_participations`.
- **`sessions` (`Session`):** Armazena `id` (UUID PK), `user_id` (FK para `users.id`), `refresh_token` (indexado e único, gerado com `secrets.token_urlsafe(32)`), `created_at`, `updated_at` e `expires_at`.
- **`chats` (`Chat`):** Armazena `id` (UUID PK) e mantém relacionamento em cascata com `participants` e `messages`.
- **`chat_participants` (`ChatParticipant`):** Tabela associativa com chave primária composta `(chat_id, user_id)` referenciando `chats.id` e `users.id`.
- **`messages` (`Message`):** Armazena `id` (UUID PK), `chat_id` (FK para `chats.id`), chave estrangeira composta `(sender_chat_id, sender_user_id)` referenciando `chat_participants(chat_id, user_id)`, `content`, `timestamp` e `expires_at` (calculado na criação como `now + MESSAGE_TTL_SECS`).

---

## Variáveis de Ambiente

Todas as variáveis abaixo são obrigatórias e validadas na inicialização em `src/singleton/env.py` (caso alguma esteja ausente ou inválida, a aplicação lança `EnvNotDefinedException`):

| Variável | Tipo / Valores | Descrição |
| :--- | :--- | :--- |
| `FLASK_ENV` | `development` \| `production` | Ambiente de execução da aplicação. Em `development`, ativa o modo debug no `socketio.run` e exibe mensagens detalhadas de exceções não tratadas. |
| `DB_URL` | String (URI) | String de conexão do banco de dados PostgreSQL (ex.: `postgresql://postgres:postgres@localhost:5432/mydb`). |
| `REDIS_URL` | String (URI) | String de conexão do Redis (ex.: `redis://localhost:6379`). |
| `SECRET_KEY` | String | Chave secreta usada pelo Flask. |
| `JWT_SECRET_KEY` | String | Chave secreta usada para assinar e verificar tokens JWT (`HS256`). |
| `JWT_EXPIRATION_SECS` | Inteiro | Tempo de vida do `auth_token` JWT em segundos. |
| `SESSION_EXPIRATION_SECS` | Inteiro | Tempo de vida da sessão e do `refresh_token` em segundos. |
| `MESSAGE_TTL_SECS` | Inteiro | Tempo de vida das mensagens em segundos até expirarem (`expires_at`). |

### Exemplo de `.env` / `.env.dev`

```env
FLASK_ENV=development
DB_URL=postgresql://postgres:postgres@localhost:5432/mydb
REDIS_URL=redis://localhost:6379
SECRET_KEY=sua-chave-secreta-flask
JWT_SECRET_KEY=sua-chave-secreta-jwt
JWT_EXPIRATION_SECS=900
SESSION_EXPIRATION_SECS=604800
MESSAGE_TTL_SECS=60
```

> **Observação:** Ao rodar via `docker-compose.yml`, o arquivo utilizado é o `.env.dev`, e o próprio `docker-compose.yml` sobrescreve `DB_URL` (`postgresql://postgres:postgres@db:5432/mydb`) e `REDIS_URL` (`redis://redis:6379`) para apontarem aos containers da rede Docker.

---

## Como Executar o Projeto

### Opção 1: Com Docker Compose (Recomendado)

**Pré-requisitos:** Docker e Docker Compose instalados.

1. Crie o arquivo `.env.dev` na raiz do projeto com as variáveis de ambiente (conforme exemplo acima).
2. Suba os containers:

   ```bash
   docker compose up --build
   ```

3. O container `momentary` executará `entrypoint.sh`, que aplica automaticamente as migrações (`flask db upgrade`) e inicia o servidor na porta `5000`.
4. A API estará acessível em `http://localhost:5000`.

### Opção 2: Execução Local (sem Docker)

**Pré-requisitos:** Python 3.11+, PostgreSQL e Redis em execução.

1. Crie e ative um ambiente virtual:

   ```bash
   python3.11 -m venv .venv
   source .venv/bin/activate
   ```

2. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. Crie o arquivo `.env` na raiz do projeto com todas as variáveis obrigatórias apontando para as suas instâncias locais de PostgreSQL e Redis.
4. Aplique as migrações do banco de dados:

   ```bash
   flask db upgrade
   ```

5. Inicie a aplicação:

   ```bash
   python app.py
   ```

   O servidor iniciará em `http://0.0.0.0:5000`.

---

## Autenticação e Formato das Respostas

### Cabeçalho `Authorization`

A autenticação combina um JWT de curta duração (`auth_token`) com um token de atualização (`refresh_token`) separados por pipe (`|`):

```http
Authorization: Bearer <auth_token>|<refresh_token>
```

- **Login (`POST /auth/signin`):** Retorna o par inicial no cabeçalho de resposta `Authorization`.
- **Renovação automática:** Em requisições HTTP autenticadas, se o `auth_token` estiver expirado ou inválido, mas o `refresh_token` existir no banco e não estiver expirado, o backend rotaciona o `refresh_token`, emite um novo `auth_token` e devolve o novo par no cabeçalho de resposta `Authorization`. Os clientes devem sempre atualizar os tokens armazenados quando esse cabeçalho estiver presente na resposta.
- **Logout / Erro 401:** Em `POST /auth/signout` e em respostas `UnauthorizedException` (`401`), o servidor envia o cabeçalho `Authorization` limpo (`None`).

### Padrão de Resposta JSON

**Sucesso (`SuccessResponseBody`):**

```json
{
  "status_code": 200,
  "message": "Mensagem descritiva",
  "data": {}
}
```
*(O campo `data` é omitido quando não há payload de retorno.)*

**Erro (`ErrorResponseBody`):**

```json
{
  "status_code": 400,
  "message": "Validation error",
  "errors": {
    "campo": ["Descrição do erro de validação"]
  }
}
```
*(O campo `errors` é incluído apenas em erros de validação do Marshmallow.)*

---

## Documentação da API REST (OpenAPI)

A especificação completa da API REST está disponível no arquivo [`openapi.yaml`](./openapi.yaml) (OpenAPI **3.0.3**).

Você pode visualizá-la e testá-la importando o arquivo `openapi.yaml` em ferramentas como:
- [Swagger Editor](https://editor.swagger.io/)
- Extensões de OpenAPI/Swagger no VS Code (ex.: *OpenAPI (Swagger) Editor*)
- Postman / Insomnia (importação direta de OpenAPI 3.0)

### Resumo dos Endpoints

| Método | Rota | Autenticação | Descrição |
| :--- | :--- | :---: | :--- |
| `GET` | `/` | Não | Mensagem de boas-vindas da API |
| `GET` | `/ping` | Não | Health check (`Pong!`) |
| `POST` | `/auth/signup` | Não | Cadastro de novo usuário |
| `POST` | `/auth/signin` | Não | Login e emissão dos tokens no header `Authorization` |
| `POST` | `/auth/signout` | Sim | Encerra a sessão atual |
| `GET` | `/users/me` | Sim | Retorna os dados do usuário autenticado |
| `PUT` | `/users/me/name` | Sim | Atualiza o nome do usuário autenticado |
| `PUT` | `/users/me/username` | Sim | Atualiza o username do usuário autenticado |
| `PUT` | `/users/me/password` | Sim | Atualiza a senha do usuário autenticado |
| `GET` | `/chats` | Sim | Lista todas as conversas e mensagens do usuário |
| `GET` | `/chats/<chat_id>` | Sim | Busca uma conversa específica pelo UUID |
| `POST` | `/chats/direct` | Sim | Cria uma conversa direta com outro usuário via `contact_username` |

---

## Documentação WebSocket (Socket.IO)

A comunicação em tempo real é gerenciada pelo `ChatNamespace` registrado no namespace:

```text
/sockets/chats
```

### Ciclo de Conexão e Autenticação

1. **Conexão (`connect`):** O cliente deve enviar o cabeçalho `Authorization` no formato `Bearer <auth_token>|<refresh_token>`. O servidor valida o `refresh_token` da sessão (`for_socket=True`). Caso seja inválido ou ausente, a conexão é recusada.
2. **Sessão no Redis:** Ao conectar com sucesso, os dados da sessão são armazenados no Redis na chave `socket_session:<sid>` com TTL de 30 dias.
3. **Salas (Rooms):** O usuário é automaticamente conectado às salas correspondentes aos UUIDs de todos os chats dos quais participa (`chat.id`).
4. **Desconexão (`disconnect`):** Ao desconectar, a chave `socket_session:<sid>` é removida do Redis.

### Eventos: Cliente → Servidor

#### `send_message`
Envia uma nova mensagem para uma conversa em que o usuário participa.

- **Payload esperado:**

```json
{
  "chat_id": "11111111-1111-1111-1111-111111111111",
  "content": "Olá! Esta mensagem é temporária."
}
```

### Eventos: Servidor → Cliente

Todos os payloads emitidos pelo servidor seguem a estrutura `ResponseBody` (`{ "message": "...", "data": ... }`).

#### `new_message`
Emitido para todos os participantes conectados à sala do chat (`chat_id`) quando uma mensagem é enviada via `send_message`.

```json
{
  "message": "New message coming.",
  "data": {
    "id": "22222222-2222-2222-2222-222222222222",
    "sender_id": [
      "11111111-1111-1111-1111-111111111111",
      "550e8400-e29b-41d4-a716-446655440000"
    ],
    "content": "Olá! Esta mensagem é temporária."
  }
}
```

#### `message_expired`
Emitido para a sala do chat quando uma mensagem expirada é removida pela rotina de limpeza.

```json
{
  "message": "Message expired.",
  "data": {
    "id": "22222222-2222-2222-2222-222222222222"
  }
}
```

#### `chat_deleted`
Emitido para a sala do chat quando uma conversa sem mensagens é removida por inatividade.

```json
{
  "message": "Deleting chat due to inactivity.",
  "data": {
    "id": "11111111-1111-1111-1111-111111111111"
  }
}
```

#### `error_response`
Emitido ao remetente quando ocorre erro de validação (`ValidationError`), erro de negócio (`HttpException`) ou erro inesperado no processamento de um evento. Caso a sessão de socket não seja encontrada no Redis (`SocketSessionNotFoundException`), o servidor desconecta o cliente.

```json
{
  "message": "Validation error.",
  "data": {
    "chat_id": ["Not a valid UUID."]
  }
}
```

---

## Tarefas Agendadas (CRON)

O projeto define tarefas periódicas com **Flask-APScheduler** em `src/schedule/`:

| ID da Tarefa | Arquivo | Frequência | Descrição |
| :--- | :--- | :--- | :--- |
| `clean_sessions` | `src/schedule/clean_sessions.py` | A cada 1 hora (`hour="*/1"`) | Remove sessões expiradas (`expires_at < now`) do banco de dados. |
| `clean_expired_messages` | `src/schedule/clean_expired_messages.py` | A cada 1 minuto (`minute="*/1"`) | Remove mensagens expiradas (`expires_at < now`) e emite `message_expired` para as respectivas salas. |
| `clean_empty_chats` | `src/schedule/clean_empty_chats.py` | A cada 1 hora (`hour="*/1"`) | Remove chats sem nenhuma mensagem e emite `chat_deleted` para as respectivas salas. |

> **Nota:** Atualmente em `src/schedule/__init__.py`, apenas `clean_sessions` é importado na inicialização do módulo.
