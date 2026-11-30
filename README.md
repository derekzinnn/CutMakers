# CutMakers

Marketplace que conecta **criadores de conteúdo** a **editores de vídeo freelancers**: um
"Fiverr de edição de vídeo" com escrow de pagamento, portfólio, avaliações e marketplace
invertido (o editor também pode enviar proposta para uma solicitação aberta pelo criador).

Produção: https://cutmakers.derek.dev.br

## Stack

- **Monorepo pnpm workspaces**: `packages/api` (Node + Express + TypeScript + Prisma) e
  `packages/web` (React 18 + Vite + Tailwind)
- **Banco:** PostgreSQL (Supabase)
- **Upload:** Cloudinary (upload assinado direto do navegador, sem passar pelo servidor)
- **Pagamento:** AbacatePay v2 (PIX + assinatura) — sem a chave configurada, roda em
  **modo demonstração** (pagamento simulado)
- **Testes:** Vitest (unidade e integração)

## Pré-requisitos

- Node 20 ou superior
- Corepack ativo (`corepack enable`, uma vez por máquina) — o projeto fixa a versão do
  pnpm em `package.json` (`packageManager`), então basta rodar `pnpm` normalmente depois
- Um projeto Supabase (PostgreSQL) próprio para desenvolvimento/avaliação
- Conta Cloudinary (gratuita) para os uploads de vídeo/avatar funcionarem

## Setup do zero

```bash
git clone https://github.com/derekzinnn/CutMakers.git
cd CutMakers
pnpm install
```

### 1. Variáveis de ambiente

Copie os dois arquivos de exemplo e preencha:

```bash
cp packages/api/.env.example packages/api/.env
cp packages/web/.env.example packages/web/.env
```

Em `packages/api/.env`, o mínimo para rodar:

- `DATABASE_URL` e `DIRECT_URL`: credenciais do seu projeto Supabase (a porta 6543 é o
  pooler, usada em runtime; a 5432 é conexão direta, usada só em migrations)
- `JWT_SECRET` e `JWT_REFRESH_SECRET`: qualquer string longa e aleatória, uma para cada
  (gere com `openssl rand -base64 48`)
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`: do painel da
  sua conta Cloudinary

O resto do arquivo (AbacatePay, rate limit, banco de teste) tem comentário explicando
cada variável e pode ficar em branco para rodar localmente — sem `ABACATEPAY_API_KEY` o
sistema já roda em modo demonstração, com os pagamentos simulados.

### 2. Banco de dados

```bash
pnpm --filter @cutmakers/api db:push   # cria as tabelas a partir do schema.prisma
pnpm --filter @cutmakers/api db:seed   # cria o admin e as categorias
```

O seed cria o login `cutmakers@admin.com` (a senha está no próprio
`packages/api/prisma/seed.ts`, é só de desenvolvimento).

### 3. Rodar

Em dois terminais, na raiz do monorepo:

```bash
pnpm api   # backend em http://localhost:3333
pnpm web   # frontend em http://localhost:5173
```

(`pnpm dev` na raiz sobe os dois juntos.)

### 4. Dados de demonstração (opcional)

Para ver o produto com pedidos, portfólio e avaliações já preenchidos:

```bash
pnpm --filter @cutmakers/api demo:seed
```

Cria contas de exemplo em `@demo.cutmakers` (criadores, editores e pedidos em vários
estágios). Para remover: `demo:reset` (zera e recria) ou `demo:remove` (só apaga).

## Testes

```bash
pnpm --filter @cutmakers/api test              # unidade, sem precisar de banco
pnpm --filter @cutmakers/api test:integration  # integração, precisa de TEST_DATABASE_URL
```

Testes de integração rodam contra um schema isolado do mesmo Postgres
(`?schema=cutmakers_test`) — nunca contra o banco de desenvolvimento. Ver o comentário em
`packages/api/.env.example` para criar esse schema.

```bash
pnpm --filter @cutmakers/api exec tsc --noEmit   # typecheck da API
pnpm --filter @cutmakers/web exec tsc --noEmit   # typecheck do front
```

## CI

Todo push e pull request roda `.github/workflows/ci.yml`: instala, gera o Prisma Client,
typecheck, build e os testes de unidade dos dois pacotes. Os testes de integração só
rodam no CI se o secret `TEST_DATABASE_URL` estiver configurado no repositório.

## Deploy

Manual: a aplicação roda em containers Docker numa VPS, atrás de um proxy Caddy que
termina o HTTPS de `cutmakers.derek.dev.br`. Os arquivos de Docker (compose, Dockerfiles)
ficam só na VPS, fora do controle de versão — não fazem parte deste repositório.

## Mais documentação

- `BRIEFING.md`: produto, público-alvo, regras de negócio
- `CLAUDE.md`: visão geral para quem for mexer no código com assistência de IA
- `docs/contexto-completo.md`: endpoints da API, design system, histórico de decisões
  técnicas por fase
