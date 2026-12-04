---
status: Accepted
date: 2021-05-11
---

# ADR-007 — Separar processos operacionais e configurar health check

## Relacionamentos

- `relates to` [ADR-003 — Filas de lembretes](ADR-003-filas-lembretes.md)
- `relates to` [ADR-008 — S3 e sessões Redis](ADR-008-s3-sessoes-redis.md)

## Contexto

O histórico registra configuração para execução atrás de load balancer, criação de scheduler próprio e rota de health check. Esses mecanismos organizam processos e sinais operacionais distintos.

## Opções consideradas

As fontes não preservam uma comparação completa de topologias alternativas. O estado anterior de processo único e a configuração posterior são observáveis, mas não devem ser tratados como uma alternativa formal documentada.

## Decisão

Separar o scheduler em contêiner próprio, configurar confiança em proxy e expor health check testado. No Compose de referência, worker, scheduler e aplicação aparecem como serviços distintos.

## Consequências positivas

- Scheduler e worker podem ser executados como processos separados.
- Há um sinal técnico de prontidão/saúde exercitado por teste.

## Consequências negativas

- A operação passa a depender de múltiplos processos e configuração de orquestração.
- O código local não comprova a topologia ou disponibilidade de produção.

## Evidências

### Commits

- `69b2887b6af87ae28086a233c1d35914f7a477fa` — proxy.
- `d93c79ba68e899bda630e253308c6f2448b2a726` — scheduler.
- `3f8c39d61acd6ac387c10c0d28264dcbf4065c29` — health check.

### Arquivos

- `app/Http/Middleware/TrustProxies.php`.
- `docker-compose.yml` serviço `scheduler`.
- `routes/web.php` e `tests/Feature/HealthTest.php`.

### Rastros documentais

As mensagens Slack sobre AWS/duas instâncias (`EV-SLACK-009/010`) fornecem contexto, mas não provam ambiente de produção.

## Divergências entre fontes

Não se atribui a esta ADR a migração AWS de DEC-CAND-007, que foi descartada por insuficiência.

## Needs Input

O uso efetivo desses componentes em produção e seus efeitos de disponibilidade permanecem desconhecidos.

