# Transferência de contexto — Passo 20 para Passo 21

## Referência

- `BASE_COMMIT`: `683762ff17c93179b597bb06c703a80d82d82d06`.
- `HEAD_COMMIT` arquitetural: `89ba715711ffdee5c84a49b252d315845ce307cb`.
- HEAD da transferência: `3489fdb75ad687303eb4f6656315e1ae11fe6549`.
- HLD: `docs/HLD.md`.
- Diagramas: `docs/c4/horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml`.

## C4 Nível 3

O container expandido é `app`, Aplicação web/API Laravel 10.50.3/PHP-FPM 8.2. Foram confirmados dez componentes: `entrada`, `auth_tenancy`, `agenda`, `persistencia`, `lembretes`, `anexos`, `seguranca_dados`, `eventos`, `operacao` e `observabilidade`.

O C3 preserva os containers externos do C2: Nginx, worker, scheduler, PostgreSQL, Redis e S3. Atores e sistemas externos permanecem coerentes com C1/C2. A matriz de rastreabilidade registra os arquivos e evidências `EV-HEAD-*` de cada componente e das dependências.

## Validação e pendências

- Renderização remota de C1, C2 e C3: PASS, HTTP 200.
- Inspeção visual do C3: PASS.
- Java, PlantUML local, Docker e comando global local: BLOCKED neste ambiente.
- Nenhuma nova ADR foi criada e nenhum C4 N4 foi produzido.
- A validação integrada de continuidade, consistência com HLD, rastreabilidade e execução sintática deve ser realizada no Passo 21.
