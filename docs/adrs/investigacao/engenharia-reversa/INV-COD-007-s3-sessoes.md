# INV-COD-007 — S3 para anexos e Redis para sessões

| Campo | Registro |
|---|---|
| Candidato | DEC-CAND-008 |
| Grupo | GRP-GIT-007 |
| Janela | 2021-08-10 a 2021-08-17 |
| Estados | `72295a3`, `1eec607`, `220dd2e`, `4e96d46` |

## Comparação técnica

`72295a3` declara Flysystem S3, configura o disco e adiciona serviço S3 local no Compose. `1eec607` cria `ArmazenamentoAnexos`, grava em caminhos `tenants/{tenant}/agendamentos/{agendamento}` e gera URL temporária de dez minutos. `220dd2e` cria comando de migração dos anexos locais. `4e96d46` troca cache/sessão para Redis.

## Consequências demonstráveis

O código demonstra armazenamento por disco S3, URL temporária e uma estratégia explícita de migração. O serviço local é ambiente Compose; não prova uso de um bucket de produção. Também não prova que o comando de migração foi executado.

## Evidências

- EV-COD-017: `72295a3`, dependência, configuração e serviço local.
- EV-COD-018: `1eec607`, `ArmazenamentoAnexos` e controller consumidor.
- EV-COD-019: `220dd2e`, comando de migração.
- EV-COD-020: `4e96d46`, configuração de sessão/cache Redis.
