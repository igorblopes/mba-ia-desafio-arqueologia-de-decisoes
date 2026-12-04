---
status: Accepted
date: 2021-03-02
---

# ADR-005 — Expor a API REST sob `/api/v1` no monólito

## Relacionamentos

- `relates to` [ADR-006 — Autenticar a API com Sanctum](ADR-006-sanctum-api.md)
- `relates to` [ADR-012 — Serviço de disponibilidade](ADR-012-servico-disponibilidade.md)

## Contexto

O Slack registra a necessidade de uma API para o aplicativo consumidor, mantendo a aplicação como monólito, e comunica a escolha de REST com versionamento `/api/v1`.

## Opções consideradas

- **API REST no monólito, versionada:** escolhida e implementada.
- **Versão no header:** sugerida por Marcos e preterida em favor da URL, mais fácil de identificar nos logs e no roteamento, conforme a conversa de 17/02/2021. A manutenção da v1 atende clientes que podem permanecer meses sem atualizar; uma mudança incompatível deve ganhar outra versão.
- Outras alternativas de distribuição não foram identificadas como decisões efetivamente consideradas nas fontes disponíveis.

## Decisão

Organizar a interface externa sob o prefixo `/api/v1`, com controllers versionados e rotas próprias no monólito. A autenticação é tratada separadamente pela ADR-006.

## Consequências positivas

- O contrato de API possui um namespace versionado.
- As rotas de horários e agendamentos têm controllers API separados.

## Consequências negativas

- O contrato e a evolução da API passam a exigir manutenção da versão e dos consumidores.
- O comportamento interno do aplicativo mobile não é conhecido a partir das fontes locais.

## Evidências

### Commits

- `4381c6bdf5612e4cd1f7d14a301e9133456816bc` — estrutura inicial de API v1.

### Arquivos

- `routes/api.php` no BASE, com `Route::prefix('v1')`.
- `app/Http/Controllers/Api/V1/` no BASE.

### Rastros documentais

- `contexto/slack/arquitetura.md:80-87` (`EV-SLACK-007`).

## Divergências entre fontes

Nenhuma divergência material identificada sobre o prefixo. A compatibilidade externa não é afirmada.

## Needs Input

Não há contrato exportado do aplicativo consumidor nem histórico de compatibilidade entre versões.

