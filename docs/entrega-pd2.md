# CutMakers

Marketplace web que liga criadores de conteúdo a editores de vídeo freelancers. Cada pedido tem um
contrato eletrônico aceito pelas duas partes, e o pagamento via PIX fica retido na plataforma até o
criador aprovar a entrega. Projeto desenvolvido na disciplina de Projeto de Desenvolvimento II (PD2)
por **Derek Cavalcanti** e **Eric Bauer**.

## 1. Identificação do Projeto

- **Título do Projeto:** CutMakers: Marketplace de Edição de Vídeo com Pagamento em Custódia e Contrato Eletrônico
- **Integrantes:** Derek Cavalcanti, Eric Bauer
- **Orientadores (coautores do artigo):** Angelo Luz, Gladimir Ceroni

## 2. Links Oficiais e Acesso Técnico

| Recurso | Link |
|---|---|
| 🦊 Repositório no GitLab | https://gitlab.com/derekzinnn/cutmakers |
| 🐙 Repositório no GitHub (espelho) | https://github.com/derekzinnn/CutMakers |
| 🌐 Sistema em produção | https://cutmakers.derek.dev.br |
| 🎬 Apresentação final | vídeo `Demo CutMakers.mp4`, nesta pasta |

### Credenciais de acesso para a banca

**Perfil Administrador:**
- Usuário/E-mail: `cutmakers@admin.com`
- Senha: `cutmakers@123`

**Perfil Criador / Editor:**
- O cadastro é gratuito e não passa por aprovação. Basta criar uma conta em
  https://cutmakers.derek.dev.br/register e escolher, na mesma tela, entre **Criador** (quer contratar)
  e **Editor** (quer receber pedidos).
- Para testar o fluxo inteiro, o ideal é criar duas contas, uma de cada tipo, em abas anônimas diferentes.

### Instruções adicionais de acesso

Não há 2FA nem nenhuma configuração prévia. O pagamento roda em **modo demonstração**: como não há chave
do gateway configurada em produção, o PIX é simulado e confirmado na hora. Assim dá para seguir o pedido
inteiro (contrato, pagamento, entrega, revisão e aprovação) sem gastar dinheiro. Uma faixa no topo da
tela avisa quando o modo demonstração está ligado.

## 3. Checklist de Arquivos no Diretório

- [x] **Artigo Científico:** `CutMakers-Artigo.pdf` (template da SBC)
- [x] **Evidências de Extensão/Validação:** `relatorio-testes-automatizados.pdf` (163 testes automatizados, todos aprovados, executados em 01/12/2026)
- [x] **Apresentação final:** `Demo CutMakers.mp4`

## 4. Informações Adicionais Importantes

### Visão geral

O sistema é um monorepo com dois pacotes:

| Módulo | Pasta | Descrição |
|---|---|---|
| **Aplicação web** | `packages/web/` | Front-end em React com Vite, usado pelo criador, pelo editor e pelo admin |
| **API REST** | `packages/api/` | Back-end em Node.js com Express e Prisma, banco PostgreSQL |

Os dois rodam numa VPS própria com Docker, atrás de um proxy Caddy que cuida do HTTPS. Cada push na
`main` roda typecheck, build e testes no GitHub Actions e, se tudo passar, faz o deploy na VPS.

### Funcionalidades

#### Criador de conteúdo

- Busca de editores por categoria (Reels, YouTube, TikTok, Podcast, Corporativo, Casamento), com portfólio e avaliações;
- Contratação direta de um editor, com proposta de valor e prazo negociada pelo próprio pedido;
- Publicação de uma solicitação aberta para receber propostas de vários editores (marketplace invertido);
- Contrato eletrônico por pedido, com 12 cláusulas e aceite das duas partes;
- Pagamento via PIX que fica retido na plataforma até a aprovação da entrega;
- Envio dos arquivos brutos direto do navegador para o Cloudinary, liberados ao editor só depois do pagamento;
- Pedido de revisão (duas rodadas por padrão), aprovação da entrega e avaliação do editor;
- Abertura de disputa quando não há acordo;
- Chat por pedido, notificações, favoritos e histórico de pagamentos.

#### Editor de vídeo

- Perfil público com portfólio (até 5 itens no plano gratuito e 20 no Premium);
- Quadro de oportunidades com as solicitações abertas, filtradas por categoria, e envio de proposta;
- Entregas versionadas dentro do pedido (v1, v2...), com o histórico guardado;
- Assinatura Premium (R$ 39,90 por mês) com destaque na busca e selo no perfil.

#### Painel administrativo

- Dashboard com indicadores e comparação com o período anterior;
- Gestão de usuários: banimento, que derruba a sessão aberta, e selo de editor verificado;
- Lista de pedidos com leitura da conversa para mediação (o admin lê, mas não envia mensagem);
- Resolução de disputas, com liberação do valor ao editor ou reembolso ao criador;
- Financeiro com o total em custódia, taxas e transações, e acompanhamento das assinaturas;
- Log de auditoria das ações importantes;
- Opção de entrar como criador ou como editor para ver a plataforma do lado de cada um.

#### Rotinas automáticas

- A cada 15 minutos, um job aprova automaticamente as entregas sem resposta há 7 dias e expira as assinaturas vencidas.

### Tecnologias

#### Front-end (`packages/web/`)

- React 18 com TypeScript, empacotado com Vite 6
- React Router 6
- Tailwind CSS 3 e componentes shadcn/ui
- Axios para as chamadas à API
- Tabler Icons

#### Back-end (`packages/api/`)

- Node.js com Express 4 e TypeScript
- Prisma 5 com PostgreSQL (Supabase)
- Autenticação própria com JWT (access token de 15 minutos e refresh de 7 dias) e senhas com bcrypt
- Zod para validar as entradas
- Cloudinary para vídeos, imagens e arquivos (upload assinado, sem passar pelo servidor)
- AbacatePay v2 para PIX e assinatura recorrente
- Rate limit nas rotas sensíveis e cabeçalhos de segurança
- Vitest para os testes de unidade e de integração

#### Infraestrutura

- VPS com Docker Compose e Caddy (HTTPS)
- GitHub Actions para CI e deploy automático
- pnpm workspaces (monorepo)

### Como executar localmente (caso a nuvem fique instável)

#### Pré-requisitos

- Node.js 20 ou superior;
- Corepack ativo (`corepack enable`), que instala a versão certa do pnpm;
- Um banco PostgreSQL (um projeto gratuito no Supabase serve);
- Uma conta gratuita no Cloudinary, para os uploads funcionarem.

#### Passo a passo

```bash
# 1. Clone o repositório
git clone https://gitlab.com/derekzinnn/cutmakers.git
cd cutmakers

# 2. Instale as dependências
pnpm install

# 3. Configure as variáveis de ambiente
cp packages/api/.env.example packages/api/.env
cp packages/web/.env.example packages/web/.env
#    Em packages/api/.env, o mínimo é:
#    DATABASE_URL e DIRECT_URL     conexão com o PostgreSQL
#    JWT_SECRET e JWT_REFRESH_SECRET duas strings longas e diferentes
#    CLOUDINARY_CLOUD_NAME, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET
#    Sem ABACATEPAY_API_KEY o sistema sobe em modo demonstração.

# 4. Crie as tabelas e o usuário admin
pnpm --filter @cutmakers/api db:push
pnpm --filter @cutmakers/api db:seed

# 5. Suba a API (porta 3333) e o front (porta 5173)
pnpm dev
```

Depois é só abrir http://localhost:5173 e entrar com o admin acima ou criar uma conta. Para ver a
plataforma com pedidos, portfólios e avaliações já preenchidos, rode
`pnpm --filter @cutmakers/api demo:seed`.

#### Testes

```bash
pnpm --filter @cutmakers/api test              # unidade, não precisa de banco
pnpm --filter @cutmakers/api test:integration  # integração, precisa de TEST_DATABASE_URL
```

Os testes de integração usam um schema separado do PostgreSQL (`cutmakers_test`) e nunca mexem nos
dados da aplicação. O resultado completo da última execução está em `relatorio-testes-automatizados.pdf`.

### Estrutura do projeto

```
cutmakers/
├── packages/
│   ├── api/                      # API REST (Node.js / Express)
│   │   ├── prisma/               # schema do banco, migrations e seed
│   │   ├── scripts/              # jobs agendados e dados de demonstração
│   │   ├── src/
│   │   │   ├── routes/           # rotas da API
│   │   │   ├── controllers/      # validação da entrada (Zod)
│   │   │   ├── services/         # regras de negócio
│   │   │   ├── middlewares/      # autenticação, papéis, rate limit, erros
│   │   │   └── lib/              # Prisma, Cloudinary, AbacatePay, taxas, planos
│   │   └── test/                 # testes de integração
│   │
│   └── web/                      # Aplicação web (React / Vite)
│       └── src/
│           ├── pages/
│           │   ├── landing/      # página inicial
│           │   ├── creator/      # painel do criador
│           │   ├── editor/       # painel do editor
│           │   ├── orders/       # tela do pedido (contrato, pagamento, entregas, chat)
│           │   └── admin/        # painel administrativo
│           ├── components/       # componentes de interface
│           ├── hooks/            # cache de dados, autenticação
│           └── lib/              # cliente da API
│
├── .github/workflows/ci.yml      # CI e deploy automático
└── docs/                         # documentação técnica
```

### Principais rotas da API

Todas ficam sob `/api`.

| Rota | Descrição |
|---|---|
| `/auth` | Cadastro, login (inclusive com Google), renovação de sessão, perfil e troca de senha |
| `/editors`, `/categories` | Busca de editores, perfil público e categorias |
| `/portfolio`, `/uploads` | Portfólio do editor e assinatura de upload no Cloudinary |
| `/orders` | Pedidos: propostas, contrato, pagamento, entregas, revisões, disputa e avaliação |
| `/requests` | Solicitações abertas pelo criador e propostas dos editores |
| `/payments`, `/webhooks` | Pagamento PIX e confirmações enviadas pelo gateway |
| `/subscriptions` | Assinatura Premium do editor |
| `/conversations`, `/notifications` | Chat por pedido e notificações |
| `/favorites` | Editores favoritos do criador |
| `/admin` | Usuários, pedidos, disputas, financeiro, dashboard e auditoria |
| `/health`, `/config` | Situação da API e configuração pública para o front |

### Regras de negócio

- Taxa da plataforma de 10% sobre cada pedido concluído;
- Duas rodadas de revisão incluídas por padrão no contrato;
- Entrega aprovada automaticamente se o criador não responder em 7 dias corridos;
- Operações financeiras protegidas contra requisições simultâneas (por exemplo, um pagamento só é liberado se ainda estiver retido).

### Limitações conhecidas

- A custódia hoje é contábil: o sistema registra o valor como retido e depois como liberado, mas o repasse para a conta do editor e o estorno ao criador ainda não são feitos pelo gateway;
- Não existe app mobile, só a versão web, que é responsiva.

## Autores

Projeto de Desenvolvimento II, Faculdade de Tecnologia SENAC Pelotas, 2026

- **Derek Cavalcanti**: [github.com/derekzinnn](https://github.com/derekzinnn)
- **Eric Bauer**
