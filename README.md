# Lorenzo Pimentel

**Desenvolvedor Full-Stack · Automação com IA** — Next.js · TypeScript · Vercel · Supabase · Claude

Florianópolis, SC · [olorenzopimentel@gmail.com](mailto:olorenzopimentel@gmail.com) · Instagram [@eulo.ia](https://instagram.com/eulo.ia)

Responsável por todas as páginas, funis e integrações de três marcas nacionalmente conhecidas na área da saúde, do código ao deploy. Também construo sistemas internos com agentes de IA que automatizam operação, monitoramento e relatórios.

Fundador da **TGT Mídia**, agência parceira oficial da Anthropic no Claude Partner Network, e criador do **[bigAI](https://usebigai.com)**.

## O que eu construí

- **[bigAI](https://usebigai.com)**: SaaS brasileiro que reúne os principais geradores de vídeo, imagem, música e narração com IA (Kling, Seedance, Veo, Suno e outros) numa assinatura só.
- **Atlas**: painel em Next.js 15 que orquestra mais de 25 agentes de IA (Claude, Codex, OpenCode, Ollama), cada um especialista num cliente ou função. Chat em tempo real (SSE), memória em SQLite, fila de tarefas, agendador, deploy atômico com rollback e acesso via Cloudflare Tunnel. Tem voz local (TTS e palavra de ativação) e lê o WhatsApp para mandar os alertas urgentes no celular.
- **Cash Control**: ERP multiempresa em produção, que substitui um sistema legado em PHP: vendas, propostas, PDV, estoque, financeiro, DRE, comissões, ponto e notas fiscais (NF-e, NFC-e, NFS-e). Node 24, Next.js e Postgres com RLS, 2FA, cofre de segredos, auditoria e testes E2E.
- **Cockpit**: painel multiusuário do time de marketing (~10 pessoas) com agentes de IA, tarefas integradas ao Trello, vendas dos checkouts e registro de atividade.
- **Apresentações mensais**: sistema em Next.js 16 + Prisma + Postgres em que o RH preenche os dados e sai o deck, o PPTX editável e o PDF, com login por papel.
- **Monitor de Grupos**: checa grupos de WhatsApp e páginas a cada poucos minutos, cria grupos novos quando um enche e alerta se uma página, o pixel ou a entrada de leads cai.
- **Viral Hunter**: encontra posts e reels virais do Instagram e do Facebook como referência de conteúdo. Next.js no Cloudflare Workers + Graph API da Meta.
- **Automação de Instagram**: robô que, a cada post novo, monta o fluxo de DM e a resposta automática aos comentários a partir de modelos.
- **WhatsApp Cloud API**: webhook com validação de assinatura e envio pela Graph API, integrados ao Chatwoot.

## Código aberto

- **[atlas-agent-toolkit](https://github.com/olorenzolo/atlas-agent-toolkit)**: módulos TypeScript sem dependências extraídos do Atlas: busca de memória por relevância, fila de tarefas entre agentes e contagem de tokens por dia e modelo. Com testes.
- **[endobras](https://github.com/olorenzolo/endobras)**: landing page em HTML.

O código dos sistemas em produção (Atlas, Cockpit, páginas dos clientes) é privado.

## Stack

| Área | Ferramentas |
| --- | --- |
| Front-end e full-stack | Next.js (App Router), React, TypeScript, Prisma |
| Infra e deploy | Vercel, Cloudflare (Workers, Tunnel, DNS), Linux, SQLite, Postgres, Supabase |
| IA e automação | Claude / Claude Code, agentes de IA, MCP, cron e monitores com alerta |
| Integrações | Pixel e Graph API da Meta, WhatsApp (oficial e não oficial), checkouts, webhooks |

## Estudando agora

**AI Automation Engineer**: programa de 16 semanas (out/2026 a fev/2027) em IA aplicada e engenharia de software.
