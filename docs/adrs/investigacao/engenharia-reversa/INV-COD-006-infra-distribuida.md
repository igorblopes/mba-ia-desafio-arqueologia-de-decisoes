# INV-COD-006 — Infraestrutura distribuída e operação

| Campo | Registro |
|---|---|
| Candidatos | DEC-CAND-007 e DEC-CAND-015 |
| Grupo | GRP-GIT-006 |
| Janela | 2021-05-11 a 2021-06-22 |
| Estados | `69b2887`, `d93c79b`, `3f8c39d` |

## Comparação técnica

`69b2887` configura confiança em proxies para execução atrás de load balancer. `d93c79b` separa o scheduler em serviço Compose próprio. `3f8c39d` adiciona rota de health check e teste de feature. No BASE, `docker-compose.yml` também separa `app`, `worker`, `scheduler`, `postgres`, `redis` e `s3`, com healthcheck do app.

## Consequências demonstráveis

Há processos separados para web, worker e scheduler e um endpoint/teste de saúde. Isso comprova organização operacional e pontos de integração; não comprova que a aplicação foi efetivamente executada em AWS ou que houve ganho de disponibilidade.

## Evidências

- EV-COD-014: `69b2887`, `TrustProxies`.
- EV-COD-015: `d93c79b`, serviço scheduler.
- EV-COD-016: `3f8c39d`, rota e teste de health check.
