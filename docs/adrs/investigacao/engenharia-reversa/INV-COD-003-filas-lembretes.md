# INV-COD-003 — Filas, worker e deduplicação de lembretes

| Campo | Registro |
|---|---|
| Candidato | DEC-CAND-003 |
| Grupo | GRP-GIT-003 |
| Janela | 2020-02-12 a 2020-02-27 |
| Estado anterior | `parent(d79772d)` — comando enviava diretamente |
| Introdução | `e4cf1d5` — Redis e worker no Compose/Supervisor |
| Mudança de fluxo | `d79772d` — `EnviarLembretes` vira `EnfileirarLembretes` |
| Consolidação | `8142e75` — `Cache::add` evita duplicação da fila |

## Comparação técnica

`d79772d` remove o comando de envio direto e passa a selecionar IDs, despachando `EnviarLembreteAgendamento` para a fila `notificacoes`. `e4cf1d5` configura Redis, worker e Supervisor. `8142e75` adiciona uma chave de cache por agendamento com TTL de uma hora antes do dispatch.

## Fluxo comprovado

Agendador → `lembretes:enfileirar` → consulta de agendamentos elegíveis → `Cache::add` → dispatch do Job → worker Redis → canal de lembrete → marcação de `lembrete_enviado_em`.

O job verifica ausência do agendamento ou de `lembrete_enviado_em` antes de enviar. O código demonstra uma barreira de duplicação no enfileiramento e uma guarda no processamento; não demonstra garantia distribuída completa ou entrega exatamente uma vez.

## Evidências

- EV-COD-006: `e4cf1d5`, Compose, Dockerfile e Supervisor.
- EV-COD-007: `d79772d`, substituição do comando e atualização de teste.
- EV-COD-008: `8142e75`, chave `lembretes:enfileirado:{id}`.
