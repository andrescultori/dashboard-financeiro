🇧🇷 Português | [🇺🇸 English](README.en.md)

# Dashboard Financeiro — fluxo de caixa por ano, mês e centro de custo

Dashboard financeiro interativo para uma instituição educacional sem fins lucrativos, feito em **um único arquivo HTML estático** (sem etapa de build). Mostra créditos, débitos e saldo por ano, mês e centro de custo, uma aba de previsão ("Previsto") e exporta relatório em PDF.

**[🔗 Demonstração](https://andrescultori.github.io/dashboard-financeiro/)** — abre sem login.

> ⚠️ **Tudo aqui é fictício.** O nome "Instituto Horizonte" e todos os valores são inventados. Este repositório é uma **cópia gerada** de um sistema real em produção: um script troca a camada de dados por dados de exemplo e remove nomes, logotipos e chaves.

![Visão anual](screenshots/dashboard-anual.png)

| Relatório mensal | Previsto |
|---|---|
| ![Relatório mensal](screenshots/relatorio-mensal.png) | ![Previsto](screenshots/previsto.png) |

## Como funciona o sistema real

1. **Origem:** o ERP financeiro da instituição.
2. **Carga diária:** uma tarefa agendada no Claude lê o ERP por um servidor MCP (ferramentas somente leitura), consolida os lançamentos pagos (últimos 45 dias) e os em aberto (previsão) e envia para uma Edge Function do Supabase, que grava e publica.
3. **Entrega:** a página não guarda dados. Os números ficam no Supabase e só são entregues após login Microsoft, para e-mails de uma lista de acesso (Row Level Security).
4. **Hospedagem:** página estática, sem servidor para manter, custo de operação próximo de zero.

## O que esta demonstração contém

- O mesmo `index.html` da produção, exceto que o cliente do Supabase é trocado por um substituto que devolve dados gerados. "Sair" e "Entrar com Microsoft" apenas alternam uma sessão de demonstração.
- Gráficos com Chart.js, filtro por centro de custo, aba de previsão e exportação em PDF, tudo no navegador.

## Destaques técnicos

- Arquivo único e autocontido, Chart.js embutido, respeita `prefers-reduced-motion`.
- Controle de acesso no banco (RLS), nunca no front-end.
- Testes automatizados (Playwright) com dados 100% fictícios no repositório privado de origem.
- O gerador da demonstração falha se restar qualquer nome de instituição, chave ou referência ao ERP.

---
Desenvolvido por [André Scultori](https://github.com/andrescultori) · © 2026 · [GitHub](https://github.com/andrescultori/dashboard-financeiro)
