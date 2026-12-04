# Reconstrução do ciclo de vida das decisões

## 1. Objetivo e escopo

O Passo 10 reconstruiu eventos, datas, status oficiais e relações das 12 candidatas elegíveis no Passo 9. Os quatro descartes permanecem fora da numeração e não recebem status de ADR.

## 2. Referência e método

Foi usado o `BASE_COMMIT` `683762ff17c93179b597bb06c703a80d82d82d06`. Cada data selecionada coincide com uma ata, e-mail, Slack ou commit citado. Eventos de discussão, implementação, consolidação e substituição foram separados de status oficial. A matriz de status, relações, mapeamento e metadados contém os detalhes operacionais.

## 3. Distribuição dos status

| Status oficial | Quantidade |
|---|---:|
| `Accepted` | 11 |
| `Superseded` | 1 |
| `Proposed` | 0 |
| `Rejected` | 0 |
| `Deprecated` | 0 |

DEC-CAND-002 é `Superseded` por DEC-CAND-009. Não foram encontradas propostas selecionadas sem adoção comprovada; rejeições/experimentos descartados não foram transformados em ADRs oficiais.

## 4. Tabela consolidada

| ADR | Decisão | Data | Status | Relacionamentos | Evidências principais |
|---|---|---|---|---|---|
| ADR-001 | Monólito Laravel/Blade | 2019-04-02 | `Accepted` | relates ADR-002 | EV-ATA-001, EV-COD-001/002 |
| ADR-002 | Schema por clínica | 2019-05-08 | `Superseded` | superseded by ADR-010 | EV-ATA-002, EV-GIT-002/003/015 |
| ADR-003 | Filas/worker de lembretes | 2020-02-12 | `Accepted` | relates ADR-004; depends ADR-007 | EV-SLACK-003/004, EV-COD-006..008 |
| ADR-004 | Canais/SMS | 2020-03-10 | `Accepted` | amended by ADR-011 | EV-SLACK-005/006, EV-COD-009/010 |
| ADR-005 | API `/api/v1` | 2021-03-02 | `Accepted` | relates ADR-006/012 | EV-SLACK-007, EV-COD-013 |
| ADR-006 | Sanctum | 2021-03-02 | `Accepted` | relates ADR-005 | EV-SLACK-008, EV-COD-011/012 |
| ADR-007 | Infra distribuída | 2021-05-11 | `Accepted` | relates ADR-003/008 | EV-GIT-010, EV-COD-014..016 |
| ADR-008 | S3/sessões Redis | 2021-08-10 | `Accepted` | relates ADR-007 | EV-SLACK-010/011, EV-COD-017..020 |
| ADR-009 | Criptografia/hash | 2022-05-10 | `Accepted` | ADR-010 depends on ADR-009 | EV-EMAIL-001/002, EV-COD-021..023 |
| ADR-010 | tenant_id/escopo global | 2022-05-20 | `Accepted` | supersedes ADR-002; depends ADR-009 | EV-ATA-003/004, EV-COD-024..028 |
| ADR-011 | WhatsApp/fallback | 2023-09-12 | `Accepted` | amends ADR-004 | EV-SLACK-015/016, EV-COD-032..034 |
| ADR-012 | Serviço de disponibilidade | 2025-01-21 | `Accepted` | relates ADR-005 | EV-GIT-020, EV-COD-035/036 |

## 5. Ciclos individuais

As fichas em [ciclo-de-vida/](ciclo-de-vida/) registram para cada decisão primeiro registro, implementação, consolidação, substituição/emenda, status, data, relações e limitações. Não foram inventados eventos formais de aprovação quando a fonte só demonstra adoção.

## 6. Decisões vigentes, substituídas e depreciadas

No BASE, permanecem indícios de vigência para ADR-001, 003, 004, 005, 006, 007, 008, 009, 010, 011 e 012. ADR-002 não está vigente como mecanismo: seu status é `Superseded`. Não há decisão selecionada com status `Deprecated`; não se confundiu remoção de arquivos com depreciação.

## 7. Relações e cadeias de evolução

- Tenancy: ADR-002 `superseded by` ADR-010; ADR-010 `depends on` ADR-009.
- Canais: ADR-004 `amended by` ADR-011.
- Operação: ADR-008 `relates to` ADR-007; ADR-003 permanece associada apenas à decisão de canais.
- API/domínio: ADR-012 `relates to` ADR-005.

A relação de dependência entre criptografia e unificação foi corrigida no Passo 10: a pré-condição de segurança é anterior à reunião/implementação da unificação. A correção está registrada como `ERRO-002`.

## 8. Datas e cronologia

Todas as datas estão em `AAAA-MM-DD`, coincidem com fonte citada e respeitam a ordem cronológica ADR-001..ADR-012. Empates em 2021-03-02 representam dois aspectos introduzidos no mesmo commit de Sanctum/API e foram mantidos separados por granularidade.

## 9. Grafo e reciprocidade

O grafo preliminar está em [grafo-preliminar-de-decisoes.md](grafo-preliminar-de-decisoes.md). A matriz é normativa: toda substituição possui par `supersedes`/`superseded by`; a emenda possui `amends`/`amended by`. `relates to` é simétrica por natureza; `depends on` mantém direção sem criar reciprocidade artificial.

## 10. Auditorias

| Auditoria | Resultado |
|---|---|
| Status | 12 decisões possuem status permitido e justificativa |
| Relações | 7 relações confirmadas; sem relações transitivas inventadas |
| Datas | Formato, fonte, janela e ordem verificados |
| Numeração | ADR-001..ADR-012, sem lacunas, descartes não numerados |
| Grafo/metadados | Arestas correspondem à matriz e ao mapeamento |
| Referências Git | Hashes resolvíveis e pertencentes à história original |

## 11. Divergências, Needs Input e limitações

DIV-001 sobre economia da unificação permanece aberta; DIV-003 permanece pendente sobre execução de cópia/conversão. Needs Input sobre produção AWS/S3, migrações, entrega externa e deploy continuam válidos. Status `Accepted` significa adoção histórica/implementação sustentada, não garantia de produção.

## 12. Preparação para o Passo 11

O [mapeamento-das-adrs.md](mapeamento-das-adrs.md) define identificadores e nomes planejados; [metadados-das-adrs.md](metadados-das-adrs.md) fornece datas, status, evidências e relações. Os arquivos definitivos ainda não existem. O Passo 11 deverá usar MADR, preservar as limitações e não inventar conteúdo ausente.

## 13. Checklist

- [x] 12 ciclos de vida reconstruídos.
- [x] Status oficiais atribuídos somente quando sustentados.
- [x] Datas elegíveis selecionadas e verificadas.
- [x] Relações de substituição, emenda, dependência e associação registradas.
- [x] Reciprocidade e cronologia auditadas.
- [x] Grafo preliminar produzido.
- [x] Numeração ADR-001..ADR-012 preparada.
- [x] Mapeamento e metadados preparados.
- [x] Descartes, divergências e Needs Input preservados.
- [x] Transferência para o Passo 11 produzida.
- [x] Nenhuma ADR definitiva elaborada.

**Status do Passo 10: CONCLUÍDO.**

