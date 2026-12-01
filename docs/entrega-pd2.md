# Instruções de Entrega Final: Projeto de Desenvolvimento II (PD2)

> Documento de entrega para a banca examinadora, no modelo exigido pela disciplina.
> O setup de desenvolvimento (para quem for rodar o código) está no `README.md`, na raiz do repositório.

Este diretório contém os artefatos finais para a avaliação da banca examinadora.

## 1. Identificação do Projeto

- **Título do Projeto:** CutMakers: Marketplace de Edição de Vídeo com Pagamento em Custódia e Contrato Eletrônico
- **Integrantes:** Derek Cavalcanti, Eric Bauer
- **Professores (coautores do artigo):** Angelo Luz, Gladimir Ceroni

## 2. Links Oficiais e Acesso Técnico

| Recurso | Link |
|---|---|
| 🦊 Repositório no GitLab (disciplina) | https://gitlab.com/derekzinnn/cutmakers |
| 🐙 Repositório no GitHub (espelho) | https://github.com/derekzinnn/CutMakers |
| 🌐 Sistema em produção | https://cutmakers.derek.dev.br |
| 🎤 Apresentação final | *[a preencher: link da apresentação do seminário]* |

### Credenciais de acesso para a banca

**Perfil Administrador:**
- Usuário/E-mail: `cutmakers@admin.com`
- Senha: `cutmakers@123`

**Perfil Criador / Editor (usuário comum):**
- O cadastro é gratuito e não depende de aprovação: a banca pode criar a própria conta em
  https://cutmakers.derek.dev.br/cadastro, escolhendo na primeira tela se é criador de conteúdo ou editor.
- Para testar com a plataforma já "viva" (pedidos, portfólio e avaliações preenchidos), há um elenco
  de demonstração (contas `@demo.cutmakers`) que pode ser carregado sob pedido.

### Instruções adicionais de acesso

Não há 2FA nem configuração prévia de banco. O pagamento (PIX) roda em **modo demonstração** em
produção, porque não há chave do gateway configurada: a cobrança é simulada e confirma na hora, então
dá para testar o fluxo inteiro (pedido, pagamento, entrega e aprovação) sem PIX de verdade.

## 3. Checklist de Arquivos no Diretório

- [ ] **Artigo Científico:** PDF no template da SBC
- [ ] **Evidências de Extensão/Validação:** a definir (depoimentos, testes com usuários ou métricas de produção)

## 4. Informações Adicionais Importantes

- **Integrações reais:** Cloudinary (upload de vídeo e avatar direto do navegador, sem passar pelo
  servidor) e AbacatePay v2 (PIX em custódia e assinatura recorrente; em produção, no modo demonstração).
- **Regras de negócio que valem atenção na avaliação:** taxa da plataforma de 10% sobre cada pedido
  concluído; aprovação automática da entrega se o criador não responder em 7 dias corridos; contrato
  eletrônico por pedido, com aceite das duas partes; marketplace invertido (além da contratação direta,
  o editor pode enviar proposta para uma solicitação aberta pelo criador).
- **Limitações conhecidas do escopo atual:** a custódia do pagamento hoje é contábil (o valor fica
  marcado como retido no banco, mas o repasse ao editor e o estorno ainda não passam pelo gateway);
  não há app mobile, só a versão web responsiva.
- **Testes automatizados:** 23 arquivos de teste (Vitest), de unidade e de integração, rodando no CI
  a cada push (`.github/workflows/ci.yml`).
- **Instalação local:** se a nuvem ficar instável, o passo a passo de setup do zero (clonar, variáveis
  de ambiente, banco e seed) está no `README.md`, na raiz do repositório.
