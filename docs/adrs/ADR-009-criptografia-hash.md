---
status: Accepted
date: 2022-05-10
---

# ADR-009 — Criptografar campos sensíveis e buscar CPF por hash

## Relacionamentos

- `relates to` [ADR-010 — tenant_id e escopo global](ADR-010-tenant-id-escopo-global.md)

## Contexto

O e-mail da DPO recomenda criptografia de CPF e notas clínicas, hash com chave para permitir busca e conversão antes da unificação. O contexto é anterior à decisão de tenancy global.

## Opções consideradas

- **Manter CPF consultável diretamente:** mecanismo anterior, incompatível com o novo cast cifrado para a busca.
- **Criptografia de campo com hash auxiliar:** recomendação documentada e implementada.

Outras alternativas de proteção não foram registradas nas fontes disponíveis.

## Decisão

Criptografar CPF e notas clínicas no armazenamento, mantendo `cpf_hash` derivado por HMAC para localizar pacientes sem consultar o valor cifrado. Criar comando para converter dados existentes antes da unificação.

## Consequências positivas

- O model passa a ler CPF por cast cifrado.
- A busca por CPF usa um valor derivado separado do CPF armazenado.
- Existe um caminho de conversão para registros anteriores.

## Consequências negativas

- A busca depende da chave HMAC e da consistência do hash.
- A conversão de dados existentes exige operação controlada e não é comprovada por logs.

## Evidências

### Commits

- `1be1d2263713a962e87f4fadc2d13e584cc94b6c` — criptografia de CPF/notas.
- `98ff77d5258c648f8b977eb64405bfd9fa09739f` — hash e busca.
- `1896d92d18c9b63f4c8b6fec23fa66b33cc26f59` — conversão.

### Arquivos

- `app/Models/Paciente.php`.
- `app/Criptografia/HashCpf.php`.
- `app/Console/Commands/CriptografarDadosPacientes.php`.
- `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`.

### Rastros documentais

- `contexto/emails/2022-05-03-dpo-criptografia.md:14-65` (`EV-EMAIL-001/002`).
- `contexto/atas/2022-05-20-reuniao-tenancy.md:46-72` (`EV-ATA-004`).

## Divergências entre fontes

Não há divergência sobre a recomendação de segurança. A relação causal com economia da unificação não é afirmada.

## Needs Input

Não é possível comprovar a execução completa da conversão, a gestão operacional da chave ou a cobertura de todos os dados.

