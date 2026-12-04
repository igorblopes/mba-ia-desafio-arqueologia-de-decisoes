# INV-COD-005 — API v1 e autenticação Sanctum

| Campo | Registro |
|---|---|
| Candidatos | DEC-CAND-005 e DEC-CAND-006 |
| Grupo | GRP-GIT-005 |
| Janela | 2021-03-02 a 2021-03-04 |
| Estado anterior | `parent(4381c6b)` — sem Sanctum e sem endpoint de token |
| Introdução | `4381c6b` — dependência, configuração, migration e prefixo v1 |
| Implementação | `e75f608` — `AuthController`, senha de paciente e token |
| Estado BASE | `683762f` — `/api/v1`, `auth:sanctum` e middleware `tenant` |

## Comparação técnica

`4381c6b` instala Laravel Sanctum e cria `personal_access_tokens`. `e75f608` valida `email`, `senha`, `clinica` e dispositivo, localiza o tenant, verifica a senha e retorna token Bearer. No BASE, as rotas protegidas de horários e agendamentos estão agrupadas por `auth:sanctum` e `tenant`.

## Fluxo comprovado

POST `/api/v1/auth/token` → validação → busca da clínica → consulta do paciente → `Hash::check` → `createToken` → token Bearer. Requisições protegidas → Sanctum → middleware de tenant → controller de domínio.

## Limitações

O código comprova o contrato local e o mecanismo de autenticação; não comprova o comportamento do aplicativo mobile consumidor nem compatibilidade com versões externas.

## Evidências

- EV-COD-011: `4381c6b`, dependência/configuração/migration.
- EV-COD-012: `e75f608`, controller e rota de token.
- EV-COD-013: `683762f`, rotas protegidas atuais.
