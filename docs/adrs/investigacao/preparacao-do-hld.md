# Preparação do HLD a partir do HEAD

Referência: `HEAD_COMMIT=89ba715711ffdee5c84a49b252d315845ce307cb`; `BASE_COMMIT=683762ff17c93179b597bb06c703a80d82d82d06`.

| Seção do HLD | Informações consolidadas | Evidências | ADRs aplicáveis | Situação | Pendências |
|---|---|---|---|---|---|
| Objetivo técnico | Agendamento para clínicas, painel web e API de pacientes | EV-HEAD-001, 012, 013 | ADR-001, 005, 012 | Preparada | Escopo de negócio externo |
| Arquitetura geral | Monólito Laravel/PHP-FPM com processos Compose separados | EV-HEAD-002, 004–006 | ADR-001, 007 | Preparada | Topologia produtiva |
| Componentes | Controllers, domínio, tenancy, lembretes, anexos, segurança e eventos | EV-HEAD-010–023 | ADR-003, 004, 009–012 | Preparada | Limites internos adicionais |
| Fluxo de requisição | Nginx → PHP-FPM → rotas web/API → middleware → controllers → Eloquent | EV-HEAD-004, 012, 013 | ADR-005, 006, 010 | Preparada | Medidas operacionais |
| Modelo de dados | Tenants, users, pacientes, agendamentos, profissionais, serviços, disponibilidade, bloqueios, anexos e lista de espera | EV-HEAD-011, 016, 021, 022 | ADR-009, 010, 012 | Preparada | Cardinalidades completas |
| Interfaces públicas | Rotas web e API `/api/v1`; Graph API, Twilio e S3 como integrações | EV-HEAD-012, 017, 020 | ADR-005, 006, 008, 011 | Preparada | Contratos externos detalhados |
| Escalabilidade | Separação de worker/scheduler e Redis compartilhável | EV-HEAD-006, 008, 009, 028 | ADR-003, 007, 008 | Parcial | Autoscaling não comprovado |
| Segurança | Sanctum, sessão, CSRF, tenancy, criptografia de campos e HMAC CPF | EV-HEAD-010, 013–016 | ADR-006, 009, 010 | Preparada | Política de papéis incompleta |
| Observabilidade | Logs, health check e integração Sentry opcional | EV-HEAD-023, 024 | ADR-007 | Preparada | DSN/produção e métricas |
| Riscos | Configuração default `log`, autorização por papel não aplicada, secrets de exemplo e migrações no entrypoint | EV-HEAD-015, 024, 030 | ADR-007, 011 | Preparada | Avaliação operacional externa |

## Auditoria do HLD — Passo 17

As dez seções foram confrontadas com o código e passaram após correção do link da ADR-007. A matriz específica está em `docs/adrs/auditoria/matriz-de-validacao-do-hld.md`.
