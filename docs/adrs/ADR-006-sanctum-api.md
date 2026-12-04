---
status: Accepted
date: 2021-03-02
---

# ADR-006 — Usar Sanctum para autenticação da API

## Relacionamentos

- `relates to` [ADR-005 — API REST v1](ADR-005-api-v1.md)

## Contexto

Durante a discussão da API, JWT foi mencionado como alternativa e Sanctum foi escolhido. O código instala Sanctum, cria a tabela de tokens e implementa login de paciente.

## Opções consideradas

- **JWT:** mencionado na discussão, sem implementação localizada.
- **Laravel Sanctum:** escolhido, instalado e usado nas rotas protegidas.

## Decisão

Usar Sanctum para emitir tokens Bearer no endpoint `/api/v1/auth/token` e proteger as rotas API com `auth:sanctum`.

## Consequências positivas

- O paciente pode obter um token por credenciais e dispositivo.
- As rotas protegidas têm um middleware de autenticação identificável.

## Consequências negativas

- A aplicação passa a depender da tabela `personal_access_tokens` e da configuração Sanctum.
- Políticas completas de revogação e uso do consumidor externo não são demonstradas.

## Evidências

### Commits

- `4381c6bdf5612e4cd1f7d14a301e9133456816bc` — Sanctum, config, migration e rotas.
- `e75f6080ff8b83a1ecdb9754a02260f4eaa3c467` — login por token.

### Arquivos

- `composer.json`, `config/sanctum.php`.
- `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- `app/Http/Controllers/Api/V1/AuthController.php`.

### Rastros documentais

- `contexto/slack/arquitetura.md:88-100` (`EV-SLACK-008`).

## Divergências entre fontes

JWT aparece como alternativa considerada, não como implementação concorrente.

## Needs Input

Não há evidência local sobre revogação operacional, rotação ou comportamento do aplicativo mobile.

