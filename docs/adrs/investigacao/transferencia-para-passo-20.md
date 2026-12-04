# Transferência de contexto — Passo 19 para Passo 20

## Referência

- `BASE_COMMIT`: `683762ff17c93179b597bb06c703a80d82d82d06`.
- `HEAD_COMMIT` arquitetural: `89ba715711ffdee5c84a49b252d315845ce307cb`.
- HEAD da transferência: `f0b28acc9cb2e390e84751b44db5ea33f590e890`.
- HLD validado: `docs/HLD.md`.
- C4 N1: `docs/c4/horalis-c1.puml`.
- C4 N2: `docs/c4/horalis-c2.puml`.

## Contexto preservado

Horalis possui sete containers no modelo as-is: `nginx`, `app`, `worker`, `scheduler`, `postgres`, `redis` e `s3`. O usuário da clínica, o paciente e o consumidor externo acessam a entrada web/API; `app` usa PostgreSQL, Redis e S3; scheduler e worker usam Redis; worker chama WhatsApp/Twilio; app envia Sentry condicionalmente.

O container a expandir no Nível 3 é `app` — Aplicação web/API, Laravel 10.50.3/PHP-FPM 8.2. Componentes candidatos: entrada web/API; autenticação e tenancy; agenda/disponibilidade; persistência; lembretes; anexos; segurança de dados; eventos; operação; observabilidade.

## Evidências e limitações

- A matriz [C4 N2](../evidencias/matriz-de-rastreabilidade-c4-n2.md) cobre os sete containers e 12 relações.
- Renderização remota do C2 e regressão do C1: PASS; inspeção visual realizada.
- Java e daemon Docker locais: indisponíveis; validação local obrigatória permanece BLOCKED.
- O Compose/S3Mock é topologia de referência; produção, HA, autoscaling e ownership do S3 não são conhecidos.
- Não criar componentes como conclusões definitivas sem investigar o código do container `app`.

## Próxima atividade

Elaborar e validar `docs/c4/horalis-c3.puml`, expandindo exclusivamente `app`, preservando os demais containers e as relações externas do C2.
