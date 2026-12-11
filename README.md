# Casos de Código

Plataforma de investigação criminal (Serious Game) em que consultas **SQL** reais funcionam como mecânica central para examinar pistas, cruzar álibis e solucionar casos narrativos nos modos individual, sala de prática e cooperativo em equipe.

---

### Arquitetura do Ecossistema

O repositório unifica a API em Go e o cliente web oficial via submódulo Git (`client/`):

```text
┌─────────────────────────────┐      REST / WebSockets      ┌──────────────────────────────────────┐
│    Cliente Web (client/)    │ ◄─────────────────────────► │        API & Motor (Go)              │
│  HTML · CSS · JS Vanilla    │                             │  HTTP · Brokers WS/Chat · JWT/Guest  │
└─────────────────────────────┘                             └──────────┬───────────────────────────┘
                                                                       │
                                                       ┌───────────────┴───────────────┐
                                                       ▼                               ▼
                                            ┌─────────────────────┐         ┌─────────────────────┐
                                            │  SQLite (In-Memory) │         │   MongoDB (Atlas)   │
                                            │  Sandbox isolado    │         │  Progressão, logs   │
                                            │  por sessão/caso    │         │  e metadados        │
                                            └─────────────────────┘         └─────────────────────┘
```

- **Núcleo (`cmd/api/`, `internal/`):** Servidor em **Go** responsável pelo gerenciamento de sessões, comunicação em tempo real via WebSockets (`internal/ws`, `internal/chat`), integração de torneios e entrega dos recursos narrativos (`assets/cases/`).
- **Motor SQL (`internal/engine/`, `internal/db/sqlite_factory.go`):** Instancia um banco relacional **SQLite em memória** temporário e isolado por sessão (*sandbox*), normaliza e valida consultas (`SELECT` e operações DML como `UPDATE`, `INSERT`, `DELETE`) em tempo real e vincula interações de cenário (`CurrentFocus`) ao estado do banco.
- **Autenticação e Sessões:** Suporte a usuários registrados via **JWT** e a jogadores convidados (*Guest Players*) através do cabeçalho customizado `X-Guest-ID`.
- **Cliente Oficial (`client/`):** Submódulo vinculado ao repositório [leovical/tcctextgame](https://github.com/leovical/tcctextgame), reunindo a interface investigativa, fluxo cooperativo, sala de prática e trilha sonora.

---

### Casos e Telemetria

- **Casos Investigativos:** Inclui histórias como *O Assassinato do DBA* (análise forense com filtros textuais, numéricos e `JOINs`), além dos arcos *Cronos* e *Whitmore*.
- **Telemetria Educacional (`internal/models/telemetry.go`):** Registra erros recorrentes de sintaxe SQL, tempo médio de resolução, volume de tentativas e retenção entre sessões registradas e convidadas.

---

### Estrutura do Repositório

```text
├── cmd/api/             # Ponto de entrada da aplicação Go
├── config/              # Carregamento de variáveis de ambiente
├── internal/
│   ├── auth/            # Autenticação JWT, sessões Guest e middlewares
│   ├── chat/            # Broker de mensagens em tempo real entre equipes
│   ├── db/              # Persistência MongoDB e factory de instâncias SQLite in-memory
│   ├── engine/          # Processador de regras, normalizador e validador SQL
│   ├── handlers/        # Rotas HTTP, WebSockets, modos solo, prática e equipe
│   ├── integration/     # Eventos e cliente de torneios/olimpíadas
│   ├── models/          # Modelos de casos, progressão, sessões e telemetria
│   └── ws/              # Broker de sincronização de estado via WebSocket
├── assets/cases/        # Evidências visuais e recursos dos casos
└── client/              # Submódulo Git — Cliente Web oficial (tcctextgame)
```

---

### Instalação e Execução

#### 1. Clonar o repositório com o submódulo
```bash
git clone --recurse-submodules [https://github.com/LeonanFr/CasosDeCodigo.git](https://github.com/LeonanFr/CasosDeCodigo.git)
cd CasosDeCodigo
```

*(Caso já tenha clonado sem o submódulo, execute `git submodule update --init --recursive`.)*

#### 2. Configurar variáveis de ambiente
Defina as seguintes variáveis antes de iniciar a API:

#### 2. Configurar variáveis de ambiente e banco de casos
Defina as seguintes variáveis antes de iniciar a API:

```env
JWT_SECRET=sua_chave_secreta
MONGO_URI=sua_string_de_conexao_mongodb
MONGO_DB=casos_de_codigo
PORT=8080
```

> **Nota sobre os casos investigativos:** Apenas os recursos visuais (`assets/cases/`) são versionados neste repositório. As definições narrativas, o SQL de inicialização do ambiente *sandbox* e os critérios de validação ficam armazenados no **MongoDB**. Ao subir uma instância própria, basta popular a coleção de casos seguindo o modelo definido em `internal/models/case.go`.

#### 3. Executar a API (Go)
```bash
go mod download
go run ./cmd/api
```

#### 4. Executar o Cliente Web (`client/`)
Sirva o diretório `client/` via servidor HTTP local apontando `client/scripts/config.js` para o endereço da API:

```bash
npx serve client
```

---

### Autores

- **Leonan Freitas** — [GitHub](https://github.com/LeonanFr)
- **Leonardo Victor** — [GitHub](https://github.com/Leovical)