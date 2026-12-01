ï»¿# JurisFlow

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![JurisFlow](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

Sistema de gestêÂ£o para escritêÂ³rio de advocacia ê¢â¬â ERP/CRM jurêÂ­dico com assistente de IA.

## MêÂ³dulos

| MêÂ³dulo | O que faz |
| --- | --- |
| Painel Geral | Indicadores de clientes, processos ativos, prazos, audiêÂªncias, receitas, despesas e saldo |
| Clientes | Cadastro PF/PJ, CPF/CNPJ, contatos, endereêÂ§o, profissêÂ£o, estado civil, observaêÂ§êÂµes e status |
| Processos | NêÂºmero CNJ, tribunal, vara, comarca, êÂ¡rea jurêÂ­dica, fase, parte contrêÂ¡ria, valor da causa e status |
| Andamentos | MovimentaêÂ§êÂµes dentro dos processos, com marcaêÂ§êÂ£o de movimentaêÂ§êÂµes importantes |
| Atendimentos | Triagem de novos clientes por WhatsApp, presencial, vêÂ­deo, telefone, e-mail |
| Agenda & Prazos | Prazos fatais, audiêÂªncias, reuniêÂµes, perêÂ­cias e diligêÂªncias |
| Tarefas | GestêÂ£o interna: prioridade, responsêÂ¡vel, prazo e status |
| Financeiro | Receitas, despesas, honorêÂ¡rios, custas, vencimentos, pagamentos e fluxo financeiro |
| Documentos | Modelos jurêÂ­dicos: petiêÂ§êÂµes, procuraêÂ§êÂµes, contratos, notificaêÂ§êÂµes |
| Assistente JurêÂ­dico IA | GeraêÂ§êÂ£o e anêÂ¡lise de conteêÂºdo jurêÂ­dico via LLM |

Fases do processo: **Inicial ê¢â â InstruêÂ§êÂ£o ê¢â â DecisêÂ£o ê¢â â Recurso ê¢â â ExecuêÂ§êÂ£o ê¢â â Arquivado**
Status: **Ativo / Suspenso / Em acordo / Ganho / Perdido / Arquivado**

## Assistente JurêÂ­dico IA

Trabalha com Direito Brasileiro (CPC, CPP, CLT, ConstituiêÂ§êÂ£o Federal, CêÂ³digo Civil, CDC, STF, STJ, TST) e cobre seis operaêÂ§êÂµes: minuta de petiêÂ§êÂ£o, anêÂ¡lise de jurisprudêÂªncia, cêÂ¡lculo de prazo, resumo de andamento, notificaêÂ§êÂ£o extrajudicial e contrato de honorêÂ¡rios.

> ê¢Å¡Â ê¯Â¸Â NêÂ£o hêÂ¡, hoje, fonte jurêÂ­dica verificadora conectada ao modelo. Toda citaêÂ§êÂ£o de lei ou jurisprudêÂªncia produzida pela IA **precisa ser conferida** antes do uso.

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

## Modo demonstraêÂ§êÂ£o

O botêÂ£o **"Gerar Dados Exemplo"** no menu popula o sistema com clientes, processos, audiêÂªncias, tarefas, lanêÂ§amentos financeiros e documentos ê¢â¬â êÂºtil para demo comercial sem cadastrar nada êÂ  mêÂ£o.

## EstêÂ¡gio atual

MVP funcional. Ainda **nêÂ£o** implementados: integraêÂ§êÂ£o com tribunais, captura automêÂ¡tica de movimentaêÂ§êÂµes CNJ, publicaêÂ§êÂµes do DiêÂ¡rio Oficial, jurisprudêÂªncia em tempo real, RAG com documentos do escritêÂ³rio, assinatura digital, export DOCX/PDF, integraêÂ§êÂµes WhatsApp/Gmail/Google Calendar, OCR, permissêÂµes avanêÂ§adas de equipe, auditoria detalhada, multiescritêÂ³rio, cobranêÂ§a PIX/boleto e automaêÂ§êÂ£o de prazos.

## LicenêÂ§a

MIT

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>