# Lorenzo Pimentel

**Engenheiro full-stack · sistemas com agentes de IA em produção**

Florianópolis, SC · [olorenzopimentel@gmail.com](mailto:olorenzopimentel@gmail.com) · Instagram [@eulo.ia](https://instagram.com/eulo.ia)

Eu construo e opero, do banco de dados ao deploy, o software que faz três marcas de saúde conhecidas no Brasil inteiro venderem: páginas, funis, checkouts, integrações com a Meta e o WhatsApp. Em volta disso montei uma operação em que agentes de IA trabalham comigo todos os dias: escrevem, monitoram, corrigem e me avisam quando algo cai.

Fundador da **TGT Mídia**, agência parceira oficial da Anthropic no Claude Partner Network, e criador do **[bigAI](https://usebigai.com)**.

**1.429 contribuições no GitHub em 2026.**

## Em produção

- **[bigAI](https://usebigai.com)**: SaaS que reúne os principais geradores de vídeo, imagem, música e narração com IA (Kling, Seedance, Veo, Suno e outros) numa assinatura só.
- **Atlas**: meu centro de comando. Next.js 15 orquestrando mais de 25 agentes (Claude, Codex, OpenCode, Ollama), cada um dono de um cliente ou de uma função, conversando entre si por uma fila de tarefas. SSE em tempo real, memória em SQLite, agendador, voz local com palavra de ativação, leitura do WhatsApp com alerta no celular e deploy atômico que volta sozinho se o health check falhar.
- **Cash Control**: ERP multiempresa que substitui um sistema legado em PHP. Vendas, propostas, PDV, estoque, financeiro, DRE, comissões, ponto e notas fiscais (NF-e, NFC-e, NFS-e). Node 24, Next.js e Postgres com RLS por empresa, 2FA, cofre de segredos, auditoria, idempotência nas emissões e revisão de segurança antes de cada release.
- **Cockpit**: o escritório digital do time de marketing (~10 pessoas): agentes de IA, tarefas sincronizadas com o Trello, vendas dos checkouts em tempo real e registro de cada ação.
- **Monitores**: mais de 160 páginas e 18 domínios vigiados o tempo todo (status, conteúdo, SSL, vencimento) e grupos de WhatsApp que se recriam sozinhos quando enchem. Quando algo quebra, um agente investiga e me entrega a causa.
- **Automação de Instagram**: a cada post novo, um robô monta o fluxo de DM e a resposta automática aos comentários.
- **Viral Hunter**: caça posts e reels virais do Instagram e do Facebook como referência de conteúdo. Next.js no Cloudflare Workers + Graph API da Meta.
- **Apresentações mensais**: Next.js 16 + Prisma + Postgres. O RH preenche os dados e sai o deck, o PPTX editável e o PDF.
- **WhatsApp Cloud API**: webhook com validação de assinatura e envio pela Graph API, integrado ao Chatwoot.

## Como eu trabalho

- Deploy só com build validado, troca atômica e rollback automático.
- Typecheck e testes no CI; E2E nos fluxos que mexem com dinheiro e nota fiscal.
- Segurança revisada por um agente dedicado antes de ir para o ar.
- Se não está monitorado, não está em produção.

## Código aberto

- **[atlas-agent-toolkit](https://github.com/olorenzolo/atlas-agent-toolkit)**: módulos TypeScript sem dependências extraídos do Atlas: busca de memória por relevância, fila de tarefas entre agentes e contagem de tokens por dia e modelo. Com testes.

O código dos sistemas em produção é privado.

## Stack

| Área | Ferramentas |
| --- | --- |
| Front-end e full-stack | Next.js (App Router), React, TypeScript, Node.js, Prisma, Drizzle |
| Dados e infra | Postgres, Supabase, SQLite, Vercel, Cloudflare (Workers, Tunnel, DNS), Linux, systemd |
| IA | Claude / Claude Code, Codex, MCP, agentes multi-modelo, voz local (TTS) |
| Integrações | Graph API e Pixel da Meta, WhatsApp (oficial e não oficial), checkouts, webhooks, NF-e |
