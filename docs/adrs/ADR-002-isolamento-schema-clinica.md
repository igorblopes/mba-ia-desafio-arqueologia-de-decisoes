---
status: Superseded
date: 2019-05-08
---

# ADR-002 — Isolar dados por schema PostgreSQL de cada clínica

## Relacionamentos

- `superseded by` [ADR-010 — Usar tenant_id e escopo global](ADR-010-tenant-id-escopo-global.md)
- `relates to` [ADR-001 — Monólito Laravel/Blade](ADR-001-monolito-laravel-blade.md)

## Contexto

O documento de arquitetura e a ata de kickoff descrevem a necessidade de separar dados de clínicas, especialmente informações sensíveis. A alternativa de uma coluna de clínica foi registrada como não escolhida naquele momento.

## Opções consideradas

- **Schema por clínica:** escolhido para isolamento, com `search_path` e migrations próprias.
- **Coluna de clínica:** mencionada na ata e descartada para a decisão inicial.

## Decisão

Isolar os dados clínicos por schema PostgreSQL. O middleware `DefinirSchemaTenant` identifica o tenant do usuário; `GerenciadorSchemas` altera o schema da conexão e as migrations clínicas ficam em `database/migrations/tenant/`.

## Consequências positivas

- O código separou as tabelas clínicas por schema durante o período histórico.
- O mecanismo possuía comandos e migrations específicos para tenants.

## Consequências negativas

- A operação de migrations passou a envolver os schemas das clínicas.
- O mecanismo foi posteriormente substituído por tabelas públicas com `tenant_id`.

## Evidências

### Commits

- `7a4da6ad5a62eb8a38caf923518d32ca734cfd84` — middleware, `search_path` e migrations tenant.
- `797ec444b306458bb6173a1cbd97143ba98c6a5b` — `TenantsMigrate`.
- `827b1b71a4f067c7df7db0d2d6683b90d9a07422` — remoção do mecanismo por schema.

### Arquivos

- `app/Http/Middleware/DefinirSchemaTenant.php` em `7a4da6a`.
- `app/Tenancy/GerenciadorSchemas.php` em `7a4da6a`.
- `database/migrations/tenant/` em `7a4da6a`.

### Rastros documentais

- `contexto/atas/2019-04-02-kickoff-tecnico.md:53-62` (`EV-ATA-002`).
- `docs/ARQUITETURA.md:23-37` (`EV-DOC-003`).

## Divergências entre fontes

O documento de 2019 e a ata de 2022 descrevem mecanismos diferentes em momentos diferentes. O histórico Git confirma uma substituição temporal, não uma contradição simultânea.

## Needs Input

Não há logs locais que comprovem o período exato de uso em produção nem a execução completa de todas as migrations tenant.

