---
status: Accepted
date: 2020-02-12
---

# ADR-003 — Processar lembretes por fila Redis e worker dedicado

## Relacionamentos

- `relates to` [ADR-004 — Abstrair canais de lembrete](ADR-004-canais-lembrete.md)

## Contexto

Os lembretes eram disparados de forma síncrona pelo cron. O Slack registra duplicidade e lentidão como problemas e menciona database queue e SQS antes da escolha de Redis com worker.

## Opções consideradas

- **Database queue:** mencionada na discussão.
- **SQS:** mencionada na discussão.
- **Redis e worker dedicado:** alternativa escolhida e implementada.

Não há evidência de adoção das duas primeiras opções.

## Decisão

Processar lembretes de forma assíncrona por jobs em Redis, com worker dedicado e fila `notificacoes`. O comando seleciona agendamentos elegíveis, despacha `EnviarLembreteAgendamento` e usa uma chave de cache para evitar duplicação imediata.

## Consequências positivas

- O envio deixou de ocorrer integralmente no comando síncrono.
- O worker separou o processamento dos demais processos da aplicação.
- Há uma barreira de duplicação no enfileiramento e uma guarda no job.

## Consequências negativas

- Redis, worker e operação de fila passaram a ser dependências.
- O código não comprova entrega exatamente uma vez, retry bem-sucedido ou ganho de desempenho.

## Evidências

### Commits

- `e4cf1d529e4d30ee85d420fffeab644f8dae13a1` — Redis e worker.
- `d79772dcc23b7b2158cfb6e051cba7285b812311` — comando de enfileiramento.
- `8142e75d0b2ee1555c2af49408d22b04ab9c85ae` — deduplicação.

### Arquivos

- `docker-compose.yml`, `scripts/supervisor/horalis-worker.conf`.
- `app/Console/Commands/EnfileirarLembretes.php`.
- `app/Jobs/EnviarLembreteAgendamento.php`.

### Rastros documentais

- `contexto/slack/arquitetura.md:12-44` (`EV-SLACK-003/004`).

## Divergências entre fontes

O cron síncrono de 2019 e a fila de 2020 são estados históricos distintos. Não há divergência após considerar a cronologia.

## Needs Input

Não há métricas históricas suficientes para afirmar melhora de desempenho ou garantia de entrega.

