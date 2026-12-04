---
status: Accepted
date: 2022-05-20
---

# ADR-010 — Unificar tabelas clínicas com `tenant_id` e escopo global

## Relacionamentos

- `supersedes` [ADR-002 — Isolamento por schema por clínica](ADR-002-isolamento-schema-clinica.md)
- `depends on` [ADR-009 — Criptografia e hash](ADR-009-criptografia-hash.md)

## Contexto

O postmortem registra problemas operacionais em muitos schemas, incluindo estado misto durante deploy. A ata de 2022 compara alternativas e registra a escolha de tabelas no schema público com `tenant_id` e escopo global, condicionada à segurança dos dados.

## Opções consideradas

- **Manter schemas e paralelizar migrations:** descartada porque reduz o tempo, mas mantém crescimento com o número de clínicas e estado misto durante deploy; o paralelismo também pressiona o banco.
- **Banco por clínica:** descartada por agravar a operação de migrations e a gestão/custo de conexões.
- **Schema único com RLS PostgreSQL:** descartada pelo risco de contexto de clínica herdado em conexões reutilizadas e pela falta de experiência do time com políticas RLS.
- **Schema público com `tenant_id` e escopo global:** escolhida para executar a migration uma única vez e eliminar o estado misto entre schemas. A ata condiciona a transição à proteção dos dados sensíveis.

## Decisão

Substituir o isolamento por schema por tabelas no schema público, adicionar `tenant_id`, identificar o tenant no contexto da requisição e aplicar `TenantScope`/`BelongsToTenant` aos models. O comando de unificação copia dados e remapeia relações; o middleware por schema é removido.

## Consequências positivas

- O código passa a aplicar filtro global por tenant aos models participantes.
- A criação de registros pode herdar o tenant do contexto.
- Testes verificam isolamento entre clínicas para pacientes, agenda, CPF e anexos.

## Consequências negativas

- A transição exige cópia/remapeamento de dados e coordenação com criptografia.
- O comando informa que tokens não são copiados e pacientes precisam entrar novamente.
- A completude da operação em produção não é demonstrada.

## Evidências

### Commits

- `396964c118618412a1348f5e32f91c7936a3d59d` — contexto e escopo global.
- `08fab1a32bdad056719035be7f9ff32346cc3092` — `tenant_id`.
- `f60eb60863b5805ba133ad1a2eb58d95ac4f8961` — cópia de schemas.
- `f61f6057e15d1fc064616766bfdc744c7a7e3e86` — testes de isolamento.
- `827b1b71a4f067c7df7db0d2d6683b90d9a07422` — remoção do schema.

### Arquivos

- `app/Tenancy/TenantContext.php`, `TenantScope.php`, `BelongsToTenant.php`.
- `app/Console/Commands/UnificarSchemas.php`.
- `app/Http/Middleware/IdentificarTenantPorCabecalho.php`.
- `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.

### Rastros documentais

- `docs/postmortems/2022-04-12-deploy-travado.md:11-87` (`EV-PM-001..003`).
- `contexto/atas/2022-05-20-reuniao-tenancy.md:12-72` (`EV-ATA-003/004`).
- `contexto/slack/geral.md:103-105` (`EV-SLACK-019`).

## Divergências entre fontes

A ata de 20/05/2022 afirma explicitamente que a economia potencial não foi motivo da escolha: o motivo foi resolver o tempo e o estado misto do deploy. O Slack de 17/10/2023 associa retrospectivamente a unificação à economia de RDS. Para reconstruir a motivação original, esta ADR adota a ata, por ser contemporânea à deliberação, registrar as alternativas e distinguir expressamente motivo e efeito colateral. O relato posterior permanece como evidência de uma interpretação retrospectiva/benefício relatado, sem substituir a justificativa original ou comprovar economia medida.

## Needs Input

Não há evidência local de execução integral da cópia/conversão em produção nem de que todas as contagens reportadas no Slack correspondam ao estado final.

