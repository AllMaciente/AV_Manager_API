# AV Manager API

API REST para gerenciar equipes de áudio e vídeo em eventos: quem faz parte de cada circuito, quais equipamentos cada pessoa sabe operar, quais são os dias de cada evento e quem está escalado em cada período.

Construída com [NestJS](https://nestjs.com/), PostgreSQL e Drizzle ORM. Documentada com Swagger/OpenAPI.

> **Status:** em desenvolvimento.

## O problema

Em eventos, a equipe de áudio, vídeo e palco precisa responder perguntas como: *quem sabe operar a mesa de som? quem está livre na manhã de sábado? quais circuitos participam deste evento?* Esta API centraliza esses dados e controla quem pode ver ou alterar cada coisa.

## Funcionalidades

- **Autenticação:** cadastro e login por `username` (e-mail opcional), com JWT. O primeiro usuário cadastrado vira administrador; depois disso, novos cadastros exigem um admin ou a permissão `users.create`.
- **Permissões granulares:** em vez de papéis fixos, cada usuário recebe chaves como `equipamentos.create` ou `roster.edit`. Admins passam por todas as verificações.
- **Circuitos:** CRUD de circuitos e vínculo de usuários (um circuito por usuário, vários usuários por circuito).
- **Equipamentos:** CRUD, ordem de prioridade por usuário e marcação de quais equipamentos cada pessoa sabe operar. Também lista os candidatos elegíveis para um equipamento em um evento.
- **Eventos:** CRUD de eventos, cadastro de dias (individual ou em lote) e vínculo de circuitos a cada evento.
- **Escalas:** escala de usuários por evento, dia, período (manhã ou tarde) e equipamento. O banco impede escalar a mesma pessoa duas vezes no mesmo período.
- **Perfil:** edição do próprio perfil e senha, com avatar gerado automaticamente a partir do nome quando não há foto.

## Stack

| Área | Tecnologia |
|---|---|
| Framework | NestJS 11 + TypeScript |
| Banco de dados | PostgreSQL + Drizzle ORM |
| Autenticação | JWT (Passport), senhas com Argon2 |
| Validação | Zod |
| Documentação | Swagger (`@nestjs/swagger`) |
| Segurança | Rate limit (`@nestjs/throttler`), CORS restrito, headers de segurança |
| Infra | Docker (build multi-stage) |
| Testes | Jest + Supertest |

## Como rodar

### Pré-requisitos

- Node.js 22
- PostgreSQL acessível

### Configuração

Crie um arquivo `.env` na raiz:

```bash
DATABASE_URL="postgresql://usuario:senha@localhost:5432/av_manager"
JWT_SECRET="troque-este-segredo"
PORT=3000
```

### Executando

```bash
npm install
npm run start:dev
```

As migrations são aplicadas automaticamente na inicialização da aplicação, então não é preciso rodar nada à parte para subir o banco.

### Variáveis de ambiente

| Variável | Obrigatória | Descrição |
|---|---|---|
| `DATABASE_URL` | sim | String de conexão do PostgreSQL |
| `JWT_SECRET` | sim | Segredo do JWT. Em produção: mínimo de 32 caracteres e diferente da senha do banco |
| `PORT` | não | Porta da API (padrão `3000`) |
| `CORS_ORIGINS` | em produção | Origens permitidas, separadas por vírgula. `*` não é aceito em produção |
| `SWAGGER_ENABLED` | não | Em produção o Swagger fica desligado, a menos que seja `true` |
| `TRUST_PROXY` | não | Defina quando a API estiver atrás de um proxy reverso (necessário para o rate limit funcionar certo) |
| `NODE_ENV` | não | Use `production` em produção |

Em produção, a API recusa subir se o `JWT_SECRET` for fraco ou se o `CORS_ORIGINS` estiver ausente ou com `*`. Isso evita colocar no ar uma configuração insegura por descuido.

## Docker

A imagem usa build multi-stage: o `drizzle-kit` e as demais dependências de desenvolvimento ficam fora da imagem final, que roda como usuário não-root.

```bash
docker build -t av-manager-api .

docker run -p 3001:3001 \
  -e DATABASE_URL="postgresql://usuario:senha@host:5432/av_manager" \
  -e JWT_SECRET="um-segredo-com-pelo-menos-32-caracteres" \
  -e CORS_ORIGINS="https://seu-front.com" \
  av-manager-api
```

Os segredos **não** entram na imagem: eles são injetados em tempo de execução (`-e`, `env_file` no Compose, Secrets no Kubernetes etc.). A imagem usa a porta `3001` e roda com `NODE_ENV=production`, então as regras de segurança acima se aplicam.

## Documentação da API

Com a API no ar:

- Swagger UI: `http://localhost:3000/api`
- OpenAPI JSON: `http://localhost:3000/api-json`

Para testar rotas protegidas, faça login em `POST /auth/login` e use o botão **Authorize** com o `accessToken` retornado.

### Resumo das rotas

| Grupo | Rotas principais |
|---|---|
| `auth` | `POST /auth/register`, `POST /auth/login`, `GET /auth/me` |
| `users` | Listar, editar perfil e senha, ver e definir permissões, listar equipamentos de um usuário |
| `permissions` | `GET /permissions` (catálogo de permissões) |
| `circuitos` | CRUD, listar usuários do circuito, vincular e trocar o circuito de um usuário |
| `equipamentos` | CRUD, listar usuários e candidatos elegíveis, ordem por usuário, marcar o que sabe operar |
| `event` | CRUD de eventos, vínculo de circuitos, listar eventos de um circuito |
| `events/:eventId/days` | Listar, cadastrar (inclusive em lote), editar e remover dias |
| `roster` | CRUD de escalas e `GET /roster/me` para as escalas do usuário logado |
| `health` | `GET /ping` |

A lista completa e os formatos de requisição e resposta estão no Swagger.

## Permissões

As chaves ficam em um único lugar: `src/permissions/permissions.registry.ts`. Na inicialização, a API sincroniza esse catálogo com a tabela `permissions` (insere as novas e remove as que saíram), então **adicionar uma permissão não exige migration**.

| Grupo | Chaves |
|---|---|
| `users` | `view`, `create`, `edit`, `editPassword`, `setPerm`, `viewPerm` |
| `circuito` | `create`, `edit` |
| `equipamentos` | `create`, `edit`, `setOrder` |
| `event` | `create`, `edit` |
| `roster` | `create`, `edit` |

## Estrutura

```
src/
  auth/          cadastro, login, JWT, strategies e guards
  users/         dados de usuários, perfil e avatar
  permissions/   catálogo, guards, decorators e gestão de permissões
  circuitos/     CRUD de circuitos e vínculo de usuários
  equipamentos/  CRUD de equipamentos e ordem por usuário
  event/         eventos, dias, circuitos vinculados e escalas
  db/            schema Drizzle, relations e conexão
  common/        pipe de validação com Zod
  swagger/       schemas compartilhados da documentação
drizzle/         migrations geradas pelo drizzle-kit
test/            testes e2e
```

## Decisões de projeto

- **Zod em vez de class-validator:** cada módulo tem um arquivo `*.schemas.ts` que valida a entrada por um pipe único (`ZodValidationPipe`).
- **IDs `nanoid` de 12 caracteres**, gerados na aplicação em vez de pelo banco.
- **Permissões em vez de roles:** dá para liberar só o necessário a cada pessoa, sem criar um papel novo a cada caso.
- **Falha rápida na inicialização:** configuração insegura em produção impede a API de subir.

## Desenvolvimento

```bash
npm run start:dev   # servidor com reload
npm run build       # compila para dist/
npm run start:prod  # roda o build (node dist/src/main.js)
npm run lint        # ESLint (com --fix, reescreve arquivos)
npm run format      # Prettier
npm test            # testes unitários
npm run test:e2e    # testes e2e (precisam de um Postgres acessível)
```

### Migrations

```bash
npx drizzle-kit generate   # gera a migration a partir das mudanças no schema
npx drizzle-kit migrate    # aplica manualmente (a API também aplica ao subir)
```

Todo arquivo novo em `src/db/schema/` precisa ser exportado em `src/db/schema/index.ts`, e as relações ficam em `src/db/relations.ts`.
