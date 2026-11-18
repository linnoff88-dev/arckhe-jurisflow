# JurisFlow

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![JurisFlow](guia/assets/banner.jpg)](https://inematds.github.io/jurisflow/guia/)

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/jurisflow/guia/**

Sistema de gestÃ£o para escritÃ³rio de advocacia â€” ERP/CRM jurÃ­dico com assistente de IA.

## MÃ³dulos

| MÃ³dulo | O que faz |
| --- | --- |
| Painel Geral | Indicadores de clientes, processos ativos, prazos, audiÃªncias, receitas, despesas e saldo |
| Clientes | Cadastro PF/PJ, CPF/CNPJ, contatos, endereÃ§o, profissÃ£o, estado civil, observaÃ§Ãµes e status |
| Processos | NÃºmero CNJ, tribunal, vara, comarca, Ã¡rea jurÃ­dica, fase, parte contrÃ¡ria, valor da causa e status |
| Andamentos | MovimentaÃ§Ãµes dentro dos processos, com marcaÃ§Ã£o de movimentaÃ§Ãµes importantes |
| Atendimentos | Triagem de novos clientes por WhatsApp, presencial, vÃ­deo, telefone, e-mail |
| Agenda & Prazos | Prazos fatais, audiÃªncias, reuniÃµes, perÃ­cias e diligÃªncias |
| Tarefas | GestÃ£o interna: prioridade, responsÃ¡vel, prazo e status |
| Financeiro | Receitas, despesas, honorÃ¡rios, custas, vencimentos, pagamentos e fluxo financeiro |
| Documentos | Modelos jurÃ­dicos: petiÃ§Ãµes, procuraÃ§Ãµes, contratos, notificaÃ§Ãµes |
| Assistente JurÃ­dico IA | GeraÃ§Ã£o e anÃ¡lise de conteÃºdo jurÃ­dico via LLM |

Fases do processo: **Inicial â†’ InstruÃ§Ã£o â†’ DecisÃ£o â†’ Recurso â†’ ExecuÃ§Ã£o â†’ Arquivado**
Status: **Ativo / Suspenso / Em acordo / Ganho / Perdido / Arquivado**

## Assistente JurÃ­dico IA

Trabalha com Direito Brasileiro (CPC, CPP, CLT, ConstituiÃ§Ã£o Federal, CÃ³digo Civil, CDC, STF, STJ, TST) e cobre seis operaÃ§Ãµes: minuta de petiÃ§Ã£o, anÃ¡lise de jurisprudÃªncia, cÃ¡lculo de prazo, resumo de andamento, notificaÃ§Ã£o extrajudicial e contrato de honorÃ¡rios.

> âš ï¸ NÃ£o hÃ¡, hoje, fonte jurÃ­dica verificadora conectada ao modelo. Toda citaÃ§Ã£o de lei ou jurisprudÃªncia produzida pela IA **precisa ser conferida** antes do uso.

## Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind, Radix UI, Lucide, TanStack Query, tRPC
- **Backend:** Node.js, Express, tRPC, Zod
- **Banco:** MySQL + Drizzle ORM
- **Arquivos:** estrutura preparada para S3
- **Auth:** OAuth + JWT

Tabelas: `users`, `clients`, `consultations`, `lawsuits`, `lawsuit_movements`, `calendar_events`, `tasks`, `financial_transactions`, `legal_documents`.

## Rodando local

```bash
pnpm install
cp .env.example .env     # preencha DATABASE_URL, JWT_SECRET e as chaves do LLM
pnpm db:push             # gera e aplica as migrations
pnpm dev                 # http://localhost:3000
```

Outros scripts: `pnpm build`, `pnpm start`, `pnpm check` (typecheck), `pnpm test` (vitest), `pnpm format`.

## Modo demonstraÃ§Ã£o

O botÃ£o **"Gerar Dados Exemplo"** no menu popula o sistema com clientes, processos, audiÃªncias, tarefas, lanÃ§amentos financeiros e documentos â€” Ãºtil para demo comercial sem cadastrar nada Ã  mÃ£o.

## EstÃ¡gio atual

MVP funcional. Ainda **nÃ£o** implementados: integraÃ§Ã£o com tribunais, captura automÃ¡tica de movimentaÃ§Ãµes CNJ, publicaÃ§Ãµes do DiÃ¡rio Oficial, jurisprudÃªncia em tempo real, RAG com documentos do escritÃ³rio, assinatura digital, export DOCX/PDF, integraÃ§Ãµes WhatsApp/Gmail/Google Calendar, OCR, permissÃµes avanÃ§adas de equipe, auditoria detalhada, multiescritÃ³rio, cobranÃ§a PIX/boleto e automaÃ§Ã£o de prazos.

## LicenÃ§a

MIT

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>