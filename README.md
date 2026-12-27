# Pallessiani — loja online e painel de gestão

**Pallessiani** é uma loja online de calçado, roupa e acessórios para o mercado português, que desenhei e desenvolvi de raiz: a loja que o cliente vê, o painel de gestão, as integrações com fornecedores, pagamentos e publicidade, e um conjunto de agentes de IA que ajudam a manter o catálogo.

> O código-fonte está num repositório privado, por ser um projeto comercial ativo.
> **Se estiver a avaliar a minha candidatura e quiser ver o código, envie-me o seu utilizador GitHub e dou acesso.**
> Contacto: [LinkedIn](https://linkedin.com/in/zacarias-barros-dos-santos-950980308) · contacto.pallessiani@gmail.com

---

## Capturas de ecrã

| Computador | Telemóvel |
| --- | --- |
| ![Página inicial no computador](docs/desktop-inicio.jpg) | ![Página inicial no telemóvel](docs/mobile-inicio.jpg) |

| Novidades (telemóvel) | Conjuntos com pontos clicáveis |
| --- | --- |
| ![Grelha de produtos com carrossel de fotografias](docs/mobile-novidades.jpg) | ![Conjunto completo com pontos que levam a cada peça](docs/mobile-conjuntos.jpg) |

---

## O que o projeto faz

**Loja**
- Catálogo por categoria, cartões de produto com carrossel de fotografias, cores e tamanhos
- "Conjuntos completos": fotografias de outfits com pontos clicáveis que levam a cada peça
- Carrinho, conta de cliente (email ou Google) e CAPTCHA (Cloudflare Turnstile) no login
- Checkout com Stripe, incluindo MB WAY, Multibanco e IVA calculado por região (Continente, Madeira, Açores)
- Antes de aceitar a encomenda, o checkout confirma com o fornecedor a cor, o tamanho e a quantidade
- Emails de encomenda e envio, consentimento de cookies e Google Analytics 4 só com autorização

**Painel de gestão**
- Produtos, coleções, clientes, fornecedores, canais e tráfego
- Tratamento automático de fotografias: remoção de fundo com um modelo BiRefNet (ONNX), imagens geradas com IA e triagem das fotos rejeitadas
- Estatísticas de campanhas de Facebook e Instagram através da Meta Marketing API

**Automação e agentes de IA**
- Tarefa agendada que sincroniza o stock com os fornecedores e verifica os canais de venda
- Regras diárias, sem IA, que limpam dados de produto e arquivam coleções vazias e rascunhos antigos
- Agentes de IA (API da Anthropic / Claude) que trabalham sobre o catálogo com limites de segurança:
  - cada execução tem um teto de tempo e de número de alterações
  - todas as alterações podem ser desfeitas
  - os agentes nunca mudam preços nem apagam produtos
  - a frequência de cada agente é escolhida no painel

---

## Integrações

| Área | Serviço |
| --- | --- |
| Base de dados, autenticação e armazenamento | Supabase (PostgreSQL) |
| Pagamentos e impostos | Stripe (Checkout, webhooks, Stripe Tax) |
| Fornecedores | AliExpress, CJ Dropshipping, Printful, BigBuy |
| Publicidade | Meta Marketing API (Graph API) |
| IA | API da Anthropic (Claude), BiRefNet via ONNX Runtime |
| Email | SMTP (encomendas e envios) |
| Análise | Google Analytics 4 com consentimento |
| Alojamento e tarefas agendadas | Vercel |

---

## Stack técnica

- **Frontend e servidor:** TypeScript, React 19, TanStack Start (Router + Query), Tailwind CSS 4, Radix UI
- **Dados:** Supabase / PostgreSQL, Drizzle ORM, validação com Zod
- **Qualidade:** Vitest + Testing Library, ESLint, Prettier, GitHub Actions com análise de segurança (CodeQL)
- **Segurança:** Content-Security-Policy, HSTS e restantes cabeçalhos de segurança, segredos só no servidor
- **Ferramentas:** Bun, Vite, Git; desenvolvido com o Claude Code como par de programação

---

## Arquitetura

```mermaid
flowchart LR
  C[Cliente] --> L[Loja<br/>TanStack Start na Vercel]
  A[Painel de gestão] --> L
  L --> S[(Supabase<br/>Postgres, Auth, Storage)]
  L --> P[Stripe<br/>pagamentos e IVA]
  L --> F[Fornecedores<br/>AliExpress, CJ, Printful, BigBuy]
  L --> M[Meta Marketing API]
  T[Tarefas agendadas] --> L
  T --> G[Agentes de IA<br/>API da Anthropic]
  G --> S
```

---

## O que aprendi

- Ligar vários fornecedores e serviços externos num só fluxo e lidar com as falhas de cada um (por exemplo, recusar a encomenda se o fornecedor não confirmar o stock)
- Dar autonomia a agentes de IA sem perder o controlo: limites por execução, alterações reversíveis e ações proibidas
- Pôr em produção um projeto real, com pagamentos, IVA, privacidade (RGPD) e segurança
