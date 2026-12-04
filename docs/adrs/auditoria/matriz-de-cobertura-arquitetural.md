# Matriz de cobertura arquitetural — Passo 24

## Decisões históricas

| Decisão identificada | Período | Evidências | Resultado dos 3 Es | ADR correspondente | Situação |
|---|---|---|---|---|---|
| Monólito Laravel/Blade | 2019 | EV-ATA-001; EV-GIT-001; EV-COD-001/002 | SIM/SIM/SIM | ADR-001 | Coberta |
| Schema por clínica | 2019 | EV-ATA-002; EV-DOC-003; EV-GIT-002/003 | SIM/SIM/SIM | ADR-002 | Coberta; superseded |
| Fila Redis/worker | 2020 | EV-SLACK-003/004; EV-GIT-004..006 | SIM/SIM/SIM | ADR-003 | Coberta |
| Abstração de canais | 2020 | EV-SLACK-005; EV-GIT-007 | SIM/SIM/SIM | ADR-004 | Coberta |
| API REST `/api/v1` | 2021 | EV-SLACK-007; EV-GIT-008; EV-HEAD | SIM/SIM/SIM | ADR-005 | Coberta |
| Sanctum | 2021 | EV-SLACK-008; EV-GIT-008/009 | SIM/SIM/SIM | ADR-006 | Coberta |
| Processos/health check | 2021 | EV-SLACK-009/010; EV-GIT-010 | SIM/SIM/SIM | ADR-007 | Coberta com ressalva de produção |
| S3 e Redis | 2021 | EV-SLACK-010/011; EV-GIT-011/012 | SIM/SIM/SIM | ADR-008 | Coberta com ressalva de produção |
| Criptografia/hash | 2022 | EV-EMAIL-001/002; EV-PM-001/002; EV-GIT-013 | SIM/SIM/SIM | ADR-009 | Coberta |
| `tenant_id`/escopo global | 2022 | EV-ATA-003/004; EV-GIT-014/015 | SIM/SIM/SIM | ADR-010 | Coberta; execução produtiva pendente |
| WhatsApp/fallback SMS | 2023 | EV-SLACK-015/016; EV-GIT-018/019 | SIM/SIM/SIM | ADR-011 | Coberta com ressalva de entrega |
| Serviço de disponibilidade | 2025 | EV-GIT-020; EV-COD-035/036 | SIM/SIM/SIM | ADR-012 | Coberta; motivação não comprovada |

## Elementos confirmados no HEAD

| Elemento confirmado no HEAD | Categoria | Evidências | HLD | C4 aplicável | Situação |
|---|---|---|---|---|---|
| Nginx | runtime/proxy | EV-HEAD-001; Compose | Seções 2, 4, 6 | C2/C3 | Representado |
| app Laravel/PHP-FPM | aplicação | EV-HEAD-001; rotas/controllers | Seções 2–10 | C1/C2/C3 | Representado; C3 expandido |
| worker | processamento | EV-HEAD-001; jobs/supervisor | Seções 2, 4, 9 | C2/C3 externo ao boundary app | Representado |
| scheduler | operação | EV-HEAD-001; Kernel/Compose | Seções 2, 4, 9 | C2/C3 | Representado |
| PostgreSQL | persistência | EV-HEAD-001; migrations/config | Seções 2, 5, 8 | C2/C3 | Representado |
| Redis | cache/sessão/fila | EV-HEAD-001; config/Compose | Seções 2, 4, 7 | C2/C3 | Representado |
| S3/S3Mock | dependência externa | EV-HEAD-001; filesystem/Compose | Seções 2, 6, 10 | C1/C2/C3 | Representado como externo; produção desconhecida |
| Entrada | componente | EV-HEAD-001; rotas/controllers | Seções 3, 4, 6 | C3 | Representado |
| Auth/tenancy | componente | EV-HEAD-001; middleware/models | Seções 3, 8 | C3 | Representado |
| Agenda | componente | EV-HEAD-001; serviços/controllers | Seções 3–5 | C3 | Representado |
| Persistência | componente | EV-HEAD-001; models/migrations | Seções 3, 5 | C3 | Representado |
| Lembretes | componente | EV-HEAD-001; jobs/canais | Seções 3, 4, 6 | C3 | Representado |
| Anexos | componente | EV-HEAD-001; filesystem/models | Seções 3, 6 | C3 | Representado |
| Segurança de dados | componente | EV-HEAD-001; casts/HMAC | Seções 3, 8 | C3 | Representado |
| Eventos | componente | EV-HEAD-001; events/listeners | Seções 3, 4 | C3 | Representado |
| Operação | componente | EV-HEAD-001; Artisan/Kernel | Seções 3, 4, 9 | C3 | Representado |
| Observabilidade | componente | EV-HEAD-001; logging/Handler | Seções 3, 9, 10 | C3 | Representado |

## Dimensões e risco residual

| Dimensão | Fontes investigadas | Decisões identificadas | Elementos atuais | Lacunas | Risco residual |
|---|---|---|---|---|---|
| Histórico de produto | contexto, atas, Slack, Git | 12 ADRs e 4 descartes | Linha do tempo 2019–2025 | Fontes privadas/lista oculta | Médio |
| Tenancy e dados | docs, ata, e-mail, postmortem, código | ADR-002/009/010 | tenant_id, escopo, casts/HMAC | Execução completa da conversão | Médio |
| Operação e escalabilidade | Slack, Compose, código | ADR-003/007/008 | worker, scheduler, Redis, S3 | Produção, HA, ownership | Médio |
| Interfaces e integrações | Slack, Git, rotas, config | ADR-004/005/006/011 | API, Sanctum, canais | Provedores/consumidor/entrega | Médio |
| Arquitetura documental atual | HEAD, HLD, C1/C2/C3 | Correspondência entre níveis | 7 containers, 10 componentes | Validação local PlantUML | Médio |
| Uso da IA | registros, briefs, diffs | 19 sessões/prompts; 6 erros | README e registros | Autenticidade externa/log integral | Alto |

## Distinção entre coberturas

- Decisões investigadas: 12 promovidas e 4 descartadas, com inventário independente convergente.
- Elementos atuais confirmados: 7 containers/runtime-dependencies e 10 agrupamentos de componentes no `app`.
- Fontes: 120 IDs únicos catalogados; isso mede o catálogo, não a completude das fontes disponíveis.
- Afirmações: 36 `AF-*` rastreadas; a matriz de contestações testa afirmações materiais adicionais.
- Lista oculta do avaliador: desconhecida e não convertida em percentual ou garantia.
