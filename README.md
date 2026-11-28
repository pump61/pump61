<h1 align="center">Olá, eu sou o Saynt 👋</h1>

<p align="center">
  <b>Desenvolvedor full-stack</b> · SaaS de e-commerce · plugins de Minecraft (Paper) · bots de Discord · automações
</p>

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" />
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" />
  <img alt="React Native" src="https://img.shields.io/badge/React%20Native-20232A?logo=react&logoColor=61DAFB" />
  <img alt="Java" src="https://img.shields.io/badge/Java%2021+-ED8B00?logo=openjdk&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" />
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white" />
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" />
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
</p>

---

## Sobre mim

Construo produtos de ponta a ponta: do banco de dados e dos pagamentos até o painel, o bot do Discord e o plugin que
roda dentro do jogo. Hoje mantenho uma plataforma SaaS de lojas para servidores de jogos, estou lançando um SaaS de
loja virtual para varejo e desenvolvo o ecossistema de plugins de um servidor de Minecraft completo.

- 🛒 **E-commerce e pagamentos:** multi-tenant, PIX, Mercado Pago, Stripe e outros gateways, webhooks, cupons, domínio próprio por loja
- 🎮 **Plugins de Minecraft:** Paper/Spigot 1.21+, Java 21+, NMS, integrações com MMOItems, MythicMobs, Citizens, Vault e PlaceholderAPI
- 🤖 **Bots e automações:** discord.js, GitHub Actions, SFTP/RCON, integrações por API
- 🔐 **Segurança:** criptografia AES-256-GCM de credenciais, RBAC, auditoria, limite de tentativas, anti-robô

---

## 🚀 Projetos em destaque

### EternityCart · SaaS de lojas para servidores de jogos 🔒
Plataforma **multi-tenant** onde donos de servidores criam sua loja e vendem itens com **entrega automática dentro do jogo**.
Minecraft em produção, com Hytale, FiveM e Palworld em andamento. Mais de 670 commits.

- Monorepo (Turborepo + pnpm) com site, painel do lojista, worker de filas e bot de Discord
- **Next.js · TypeScript · Prisma · PostgreSQL · Redis/BullMQ · Auth.js · Zod**
- Vários gateways de pagamento (PIX direto, Mercado Pago, Stripe…), com a credencial de cada loja criptografada
- Subdomínio e domínio próprio por loja (Cloudflare Worker + Vercel), cupons, afiliados, avaliações, webhooks do lojista
- Plugins de entrega próprios: **AbsolutCash** (Minecraft), versões para Forge, Hytale e scripts Lua para FiveM
- Testes de carga e monitoramento

### Zavie · loja virtual para lojas de roupa e varejo 🔒
SaaS de e-commerce para pequenos lojistas, construído sobre um CORE compartilhado com um futuro produto de delivery.

- Arquitetura documentada em ADRs, multi-tenancy, temas em 3 camadas e design system próprio
- Painel do lojista: produtos, pedidos, endereço da loja, **frete por distância** com sugestão de bairros
- Monorepo TypeScript (Turborepo + pnpm), Docker, telas desenhadas no Google Stitch

### Ecossistema de plugins de um servidor de Minecraft
Conjunto de plugins **in-house** que formam a jogabilidade de um servidor survival/RPG completo:

| Plugin | O que faz |
|---|---|
| [**AbsolutEvents**](https://github.com/pump61/AbsolutEvents) | Mais de 30 eventos automáticos (Battle Royale com zona, Spleef, KOTH, torneios com chaveamento, eventos de chat), liga de eventos, guerra de clãs, SQLite/MySQL |
| [**InfinityTower**](https://github.com/pump61/infinitytower) | Dungeon PvE de andares infinitos, solo ou em grupo: chaves de acesso, ranking, estatísticas e setup de arena dentro do jogo |
| [**SuperTrailsPro Reloaded**](https://github.com/pump61/SuperTrailsPro) | Rastros, asas e efeitos visuais, versão otimizada e compatível da 1.8 até as versões atuais |
| **AbsolutStones** 🔒 | Refino de itens de +0 a +12 com fragmentos, proteções e catalisadores, ataques especiais e migração de itens legados |
| **AbsolutCash** 🔒 | Moeda secundária: transferências, cheques físicos, ranking com NPC/holograma, conversão via Vault, webhooks |
| **SimpleClansEvolution** 🔒 | Níveis de clã, missões, baú compartilhado, loja criada pelos líderes e permissões por cargo |
| **AbsolutUtils** 🔒 | Máquinas e itens para Slimefun/MMOItems, integrados às dungeons e ao refino |
| **GemForge · FishingGems · CraftSignature** 🔒 | Addons para MMOItems: remoção de gemas por NPC, gemas de pesca e assinatura de quem craftou o item |
| **Patches de compatibilidade** 🔒 | Atualização de plugins para versões novas do Paper (mapeamentos Mojang, NMS) |

### Bots de Discord e automações 🔒
- **Bot do servidor de Minecraft:** tickets com avaliação, moderação (avisos e lockdown), **chatbot de dúvidas baseado na wiki**,
  publicação de changelog e uma CLI de administração que organiza canais, cargos e permissões sem abrir o Discord
- **Bot da EternityCart:** cargos de plano automáticos, tickets e integração com o site
- **Automações com GitHub Actions:** cupom semanal criado pela API da loja, anúncios no Discord e ajuste da bossbar
  do jogo via SFTP + RCON, tudo agendado por cron

### Outros projetos
- [**Guia da Mata**](https://github.com/pump61/Guia-da-Mata): app de identificação botânica, dendrológica e entomológica e diagnóstico do solo para estudantes de Engenharia Florestal
- **Cocoa Connection** 🔒: plataforma agrotech para a cadeia do cacau brasileiro, desenvolvida como projeto de TCC
- **HeroFit** 🔒: app fitness gamificado em React Native/Expo, com XP, classes, missões e pentágono de atributos
- **Instagram Studio** 🔒: ferramenta em Next.js para montar perfis, gerar paletas de cor a partir de imagens e exportar em PDF
- **whatsapp-offer-bot** 🔒: bot de repasse de ofertas com troca de link de afiliado, deduplicação e envio com atraso

<sub>🔒 = repositório privado (código de produto ou de cliente).</sub>

---

## 🧰 Ferramentas do dia a dia

- **Linguagens:** TypeScript, JavaScript, Java, Python, Lua, SQL
- **Web:** Next.js, React, Tailwind, Auth.js, Zod
- **Mobile:** React Native, Expo
- **Back-end e dados:** Node.js, Prisma, PostgreSQL, Redis, BullMQ, SQLite, MySQL
- **Infra:** Docker, Vercel, Railway, Cloudflare (Workers, DNS), GitHub Actions
- **Minecraft:** Paper/Spigot, Velocity, Maven/Gradle, NMS, MMOItems, MythicMobs, Citizens, Vault, PlaceholderAPI, LuckPerms
- **IA no fluxo de trabalho:** Claude Code, agentes, MCP
