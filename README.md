# Gestor de Tarefas

[![CI](https://github.com/JoseFerrao20/gestor-de-tarefas/actions/workflows/ci.yml/badge.svg)](https://github.com/JoseFerrao20/gestor-de-tarefas/actions/workflows/ci.yml)

Aplicação web full-stack para gerir tarefas pessoais. Cada pessoa tem a sua conta e organiza as tarefas por prazo,
prioridade, categoria e etiquetas, em lista, quadro Kanban ou calendário. Também pode criar tarefas que se repetem
e receber lembretes por email ou notificação no browser.

**Stack:** React 18 + TypeScript (Vite, TanStack Query, Tailwind) · FastAPI + SQLAlchemy 2 + PostgreSQL 16 (Alembic) ·
Docker Compose · Caddy · GitHub Actions · Playwright

![A página "Hoje": tarefas em atraso e para hoje, com prioridade, categoria, etiquetas, subtarefas, lembrete e recorrência](docs/img/hoje.png)

<sub>Capturas de ecrã da aplicação real a correr localmente, com dados de demonstração criados pela API.</sub>

## O que faz

- **Vistas:** Hoje (em atraso + para hoje), Próximos, Calendário (mês e semana), lista com filtros e quadro Kanban.
  Nas duas últimas, os filtros ficam no URL. No quadro e no calendário, as tarefas mudam-se de sítio arrastando-as.
- **Adição rápida em linguagem natural** (PT e EN): `Pagar renda dia 1 todos os meses #casa !alta` cria uma tarefa
  mensal na categoria Casa, com prioridade alta.
- **Tarefas que se repetem** (diárias, semanais, mensais): concluir uma cria a seguinte.
- **Subtarefas, etiquetas e categorias** com cor.
- **Lixo com Anular:** apagar não pede confirmação, mas é reversível durante 30 dias.
- **Lembretes** por email e por notificação push no browser (Web Push com VAPID), além de alertas de prazo na app e
  de um resumo diário por email à hora que cada pessoa escolhe.
- **Feed iCal privado** para ver as tarefas no Google Calendar, Outlook ou Apple Calendar.
- **Conta:** registo, recuperação de password por email, mudança de password, sessões que se podem terminar e
  apagar a conta.
- **Português e inglês** (por utilizador) e **modo escuro**.

| Quadro Kanban | Calendário |
|---|---|
| ![Quadro com as colunas Por fazer, Em curso e Concluída](docs/img/quadro.png) | ![Calendário do mês com as tarefas em cada dia](docs/img/calendario.png) |

## Arquitetura

```mermaid
flowchart LR
    B["Browser<br/>React SPA + service worker"] -->|HTTPS| C["Caddy<br/>TLS automático,<br/>cabeçalhos de segurança"]
    C --> N["nginx<br/>build estático do React"]
    N -->|/api| A["FastAPI<br/>routers → services → repositories"]
    A --> P[("PostgreSQL 16")]
    S["APScheduler<br/>(no processo da API)"] --> P
    S -->|lembretes, resumo diário| M["SMTP"]
    S -->|Web Push| W["Serviço de push<br/>do browser"]
    K["backup<br/>pg_dump diário"] --> P
```

O backend está organizado por funcionalidade (`backend/app/features/<funcionalidade>/`), cada uma com `models`,
`schemas`, `repository`, `service` e `router`. Só os repositórios tocam no SQLAlchemy, os serviços têm as regras de
negócio e todas as respostas, incluindo os erros, seguem o mesmo formato `{data, error, meta}`. O frontend segue a
mesma divisão (`frontend/src/features/<funcionalidade>/`: `api.ts` → hooks do TanStack Query → componentes), e os
tipos da API são gerados a partir do OpenAPI do backend (`npm run gen:api`).

## Decisões técnicas

**Autenticação e sessões**
- Os JWT vivem em cookies `httpOnly`: o JavaScript nunca vê os tokens. O access token dura 15 min. O refresh token
  dura 7 dias e só é enviado para `/api/auth`.
- Cada login cria uma linha em `sessions` e os dois tokens levam o id da sessão. Assim, o logout tem efeito
  imediato, ao contrário de um JWT que fica válido até expirar.
- O refresh token roda a cada uso e só se guarda o SHA-256. Se um token antigo for reutilizado, a sessão é
  revogada (deteção de roubo), com uma tolerância de 30 s para separadores abertos ao mesmo tempo.
- O limite de tentativas de login (5 por email + IP e 20 por IP em 15 min, depois 429 com `Retry-After`) conta
  linhas no Postgres, sem precisar de Redis.
- O pedido de recuperação de password responde sempre 202, para não revelar quem tem conta. O link é de uso único,
  dura 1 h e é guardado em hash.

**Dados e tempo**
- **Recorrência sem desvios:** cada ocorrência é calculada como `âncora + n × passo` no fuso horário da tarefa, por
  isso uma tarefa no dia 31 ou à volta da mudança de hora não vai derivando.
- **Lembretes idempotentes:** o job que corre a cada minuto insere a notificação com `UNIQUE(task_id, type)`, e só
  as linhas acabadas de inserir disparam email ou push. Se o job correr duas vezes ou o servidor reiniciar, ninguém
  recebe o aviso duas vezes.
- **O feed iCal é escrito à mão segundo o RFC 5545:** escape, linhas dobradas a 75 octetos e `RRULE` com `TZID`.
  O URL tem um token que só aparece uma vez, porque na BD só fica o seu hash.
- **Soft delete:** todas as consultas filtram `deleted_at`, e um job diário apaga de vez o que está no lixo há mais
  de 30 dias.

**Frontend**
- A adição rápida é um parser puro, do lado do cliente, que entende português e inglês, com ou sem acentos, e está
  coberto por testes com uma data fixa.
- O quadro Kanban atualiza todas as listas em cache de forma otimista e volta atrás se o servidor recusar.
- i18n com tipos: o `pt.ts` tem o tipo do `en.ts`, por isso uma chave em falta faz falhar o `tsc`.
- O modo escuro é gerado por um script que inverte as variáveis de cor do Tailwind, sem variantes `dark:` em cada
  componente.

## Testes e CI

| Camada | Ferramentas | Testes |
|---|---|---|
| Backend | pytest contra PostgreSQL real (cada teste numa transação que é desfeita no fim) | 136 |
| Frontend | Vitest + Testing Library, com a API simulada pelo MSW | 161 |
| Ponta a ponta | Playwright (Chromium) contra a stack Docker completa | 8 cenários |

Os cenários ponta a ponta cobrem o registo e a adição rápida, o lixo com Anular, arrastar no quadro e no calendário,
a recuperação de password através do email apanhado pelo Mailpit, o modo escuro, a língua e as notificações push.

O CI (`.github/workflows/ci.yml`) corre em cada PR e push para `main`:
1. **Backend:** `ruff`, `alembic upgrade head && alembic check` numa BD vazia (as migrações têm de bater certo com
   os modelos) e `pytest`.
2. **Frontend:** ESLint (falha com qualquer aviso), `tsc`, Vitest e build.
3. **Ponta a ponta:** constrói as imagens Docker, levanta a stack e corre o Playwright.

Depois de o CI passar na `main`, o workflow `deploy.yml` atualiza o servidor por SSH para exatamente esse commit.

## Produção

`docker-compose.prod.yml` com o Caddy como único serviço exposto (HTTPS automático com Let's Encrypt e cabeçalhos de
segurança), o nginx com o frontend, o backend numa imagem `prod` sem dependências de desenvolvimento e com
utilizador não-root, o PostgreSQL e um serviço de backups diários (7 diários + 4 semanais, com
`deploy/restore.sh` para repor).

Com `ENVIRONMENT=production`, o backend **recusa arrancar** com configurações inseguras: segredo JWT de
desenvolvimento ou curto, cookies sem `Secure`, URL sem HTTPS, limites de tentativas desligados ou SMTP local.

O guia passo a passo para pôr a app num servidor (Oracle Cloud Always Free ou Hetzner), com domínio, email e
backups, está em [`docs/deploy.md`](docs/deploy.md).

## Correr localmente

Requisitos: Docker.

```bash
docker compose up --build
```

- App: http://localhost
- API e documentação OpenAPI interativa: http://localhost:8000/docs
- Emails enviados (Mailpit): http://localhost:8025

Desenvolvimento sem Docker para a app, só para a base de dados:

```bash
docker compose up -d db

cd backend
pip install -e ".[dev]"
alembic upgrade head
uvicorn main:app --reload      # API em :8000
pytest

cd ../frontend
npm ci
npm run dev                    # Vite em :5173, com proxy de /api para :8000
npm test
```

Testes ponta a ponta: ver [`e2e/README.md`](e2e/README.md).

## Estrutura

```
backend/
  app/core/          configuração, envelope das respostas, segurança, rate limit, email, push, scheduler
  app/features/      auth, tasks, subtasks, tags, categories, notifications, reminders, calendar_feed
  alembic/           migrações
  tests/
frontend/src/
  features/          agenda, board, calendar, tasks, quickadd, trash, account, …
  lib/               cliente da API, tipos gerados, tema, erros
  locales/           en.ts, pt.ts
e2e/                 Playwright
deploy/              Caddyfile, backups, update.sh
docs/                guia de deploy e planos de cada fase
```
