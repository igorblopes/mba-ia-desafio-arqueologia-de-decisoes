# Matriz consolidada de evidências — Passo 8

Esta matriz cruza, por candidata, rastros documentais, histórico Git e código. A coluna de suficiência não é a classificação pelos 3 Es; ela apenas prepara essa avaliação.

| Candidata | Documental | Git | Código | Conclusão consolidada | Motivação | Consequências sustentadas | Suficiência |
|---|---|---|---|---|---|---|---|
| DEC-CAND-001 | EV-ATA-001, EV-DOC-002 | EV-GIT-001 | EV-COD-001/002 | Monólito Laravel/Blade foi escolhido e o frontend skeleton foi removido | Prazo, experiência e simplicidade, documentados na ata | Views Blade e ausência do pipeline removido | Suficiente para cruzamento; vigência histórica, não decisão final |
| DEC-CAND-002 | EV-ATA-002, EV-DOC-003 | EV-GIT-002/003/015 | EV-COD-003..005 | Schema/search_path por clínica foi implementado e depois substituído | Isolamento de dados sensíveis é contemporâneo | Isolamento por schema no período; mecanismo superseded | Suficiente como decisão histórica substituída |
| DEC-CAND-003 | EV-SLACK-001/003/004 | EV-GIT-004..006 | EV-COD-006..008 | Lembretes passaram a Redis/worker/job com guards | Duplicidade e lentidão são documentadas | Assíncrono e lock; exatamente uma vez desconhecido | Suficiente; consequências operacionais limitadas |
| DEC-CAND-004 | EV-SLACK-005/006 | EV-GIT-007 | EV-COD-009/010 | Contrato de canais, SMS e fallback implementados | Abstração e operação de SMS documentadas | Job desacoplado; fallback local | Suficiente |
| DEC-CAND-005 | EV-SLACK-007 | EV-GIT-008 | EV-COD-013 | API REST `/api/v1` implementada no monólito | Decisão explícita em Slack | Rotas versionadas e protegidas no BASE | Suficiente |
| DEC-CAND-006 | EV-SLACK-008 | EV-GIT-008/009 | EV-COD-011/012/013 | Sanctum e login por token implementados | JWT foi considerado e Sanctum escolhido, segundo Slack | Token Bearer e middleware Sanctum | Suficiente |
| DEC-CAND-007 | EV-SLACK-009 | EV-GIT-010/011 | EV-COD-014/017 | Migração para AWS é relatada, mas o código só comprova preparações | Contexto AWS documentado; execução não local | Proxy/S3 configurados, produção desconhecida | Insuficiente para afirmar migração concluída |
| DEC-CAND-008 | EV-SLACK-010/011 | EV-GIT-011/012 | EV-COD-017..020 | S3, URLs temporárias, migração de anexos e Redis session implementados | Falha com duas instâncias é documentada | Dependências externas e comando de migração | Suficiente tecnicamente; execução externa pendente |
| DEC-CAND-009 | EV-ATA-003/004, EV-PM-001..003, EV-SLACK-012/019 | EV-GIT-014/015 | EV-COD-024..028 | tenant_id/escopo global e unificação foram implementados | Incidente e alternativas documentados; economia é divergente | Novo isolamento, cópia/remapeamento e testes | Suficiente para decisão técnica; completude operacional pendente |
| DEC-CAND-010 | EV-EMAIL-001/002, EV-ATA-004 | EV-GIT-013 | EV-COD-021..023 | CPF/notas cifrados, hash e comando de conversão implementados | Recomendação DPO e pré-condição documentadas | Busca por HMAC e conversão possível | Suficiente para mecanismo; execução da conversão pendente |
| DEC-CAND-011 | EV-SLACK-013/014 | EV-GIT-016/017 | EV-COD-029..031 | Scout/Meili foi experimento e removido por reverts | Manutenção/ganho pequeno relatados | Ausente no BASE; candidata a descarte | Suficiente para descontinuação, não para 3 Es conclusivo |
| DEC-CAND-012 | EV-SLACK-015/016 | EV-GIT-018/019 | EV-COD-032..034 | WhatsApp, opt-in e fallback SMS implementados | Custo/leitura e escolha Cloud API documentados | Cadeia configurável e tratamento de falha | Suficiente para mecanismo; entrega externa pendente |
| DEC-CAND-013 | EV-SLACK-017 | commits de ajustes 2024 | parcialmente relacionado a jobs/canais | Timeout/tries/backoff foram relatados, mas não foram isolados como decisão estrutural | Repetição de SMS relatada | Possível resiliência localizada | Insuficiente; requer revisão complementar |
| DEC-CAND-014 | EV-SLACK-018 | EV-GIT-021 | EV-COD-037/038 | Entrypoint aguarda banco, migrate/seed e sinaliza readiness | Automação de Compose documentada | Ordem local de inicialização | Suficiente como mecanismo operacional; ADR pendente |
| DEC-CAND-015 | EV-SLACK-009/010 | EV-GIT-010 | EV-COD-014..016 | Proxy, scheduler e healthcheck foram implementados; AWS não é provada | Migração/escala relatadas documentalmente | Processos e checks separados | Suficiente para componentes operacionais; produção pendente |
| DEC-CAND-016 | sem fonte motivacional específica | EV-GIT-020 | EV-COD-035/036 | Disponibilidade foi extraída e adotada pela API | Motivação não documentada | Responsabilidade centralizada | Suficiente para refatoração; relevância arquitetural a avaliar |

## Correspondência com ADRs — Passo 11

| Candidata | ADR | Arquivo | Status | Divergência | Needs Input |
|---|---|---|---|---|---|
| DEC-CAND-001 | ADR-001 | `docs/adrs/ADR-001-monolito-laravel-blade.md` | Accepted | — | Processo formal posterior |
| DEC-CAND-002 | ADR-002 | `docs/adrs/ADR-002-isolamento-schema-clinica.md` | Superseded | Evolução temporal | Produção/migrations |
| DEC-CAND-003 | ADR-003 | `docs/adrs/ADR-003-filas-lembretes.md` | Accepted | Cron→fila é temporal | Exatamente uma entrega |
| DEC-CAND-004 | ADR-004 | `docs/adrs/ADR-004-canais-lembrete.md` | Accepted | — | Provedores |
| DEC-CAND-005 | ADR-005 | `docs/adrs/ADR-005-api-v1.md` | Accepted | — | Mobile |
| DEC-CAND-006 | ADR-006 | `docs/adrs/ADR-006-sanctum-api.md` | Accepted | JWT foi alternativa documental | Revogação/mobile |
| DEC-CAND-015 | ADR-007 | `docs/adrs/ADR-007-infraestrutura-distribuida.md` | Accepted | AWS separada/descartada | Produção |
| DEC-CAND-008 | ADR-008 | `docs/adrs/ADR-008-s3-sessoes-redis.md` | Accepted | Compose local não é produção | Migração/bucket |
| DEC-CAND-010 | ADR-009 | `docs/adrs/ADR-009-criptografia-hash.md` | Accepted | — | Conversão/chave |
| DEC-CAND-009 | ADR-010 | `docs/adrs/ADR-010-tenant-id-escopo-global.md` | Accepted | Economia divergente | Completude |
| DEC-CAND-012 | ADR-011 | `docs/adrs/ADR-011-whatsapp-fallback.md` | Accepted | — | Entrega/retry |
| DEC-CAND-016 | ADR-012 | `docs/adrs/ADR-012-servico-disponibilidade.md` | Accepted | Motivação desconhecida | Desempenho |

## Normalização

- DEC-CAND-002 e DEC-CAND-009 são relacionadas por `supersedes`, não duplicatas.
- DEC-CAND-005 e DEC-CAND-006 permanecem separadas: contrato/versionamento de API e mecanismo de autenticação têm evidências e responsabilidades distintas.
- DEC-CAND-007 e DEC-CAND-015 foram separadas: AWS é uma alegação de ambiente; proxy/scheduler/healthcheck são implementações observáveis.
- DEC-CAND-004 e DEC-CAND-012 são relacionadas por `amends`: WhatsApp amplia a abstração de canais.
- DEC-CAND-011 não deve ser tratada como arquitetura vigente.

## Auditoria epistemológica — Passo 12

As correspondências de DEC-CAND-001..016 com ADR-001..ADR-012 foram auditadas contra as fontes primárias e as fichas individuais. Nenhum ID de evidência foi alterado e nenhum status de candidata foi reclassificado. A única correção semântica material foi em ADR-011: a consequência passou a descrever apenas a segunda tentativa de canal observável no fluxo.

## Consolidação global — Passo 22

As 36 afirmações `AF-*` e suas evidências foram mantidas. A matriz global conecta as evidências às candidatas, ADRs, HLD e C4; fatos observados, inferências e Needs Input continuam diferenciados.
