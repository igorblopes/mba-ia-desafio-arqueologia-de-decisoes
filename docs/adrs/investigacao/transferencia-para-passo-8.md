# Transferência para o Passo 8 — Cruzamento das fontes

## Referência e cobertura

- BASE_COMMIT: `683762ff17c93179b597bb06c703a80d82d82d06`
- Investigações previstas/realizadas: 13/13
- Evidências de código: `EV-COD-001` a `EV-COD-038`
- Relatório: [analise-de-engenharia-reversa.md](analise-de-engenharia-reversa.md)
- Plano: [plano-de-engenharia-reversa.md](plano-de-engenharia-reversa.md)
- Fichas: [engenharia-reversa/](engenharia-reversa/)

## Conclusões técnicas que podem ser cruzadas

1. Schema por clínica/search_path foi substituído por tabelas public com `tenant_id`, contexto e escopo global (`INV-COD-002`, `INV-COD-009`).
2. Lembretes passaram de envio síncrono para job/Redis/worker com deduplicação (`INV-COD-003`).
3. Canais foram abstraídos e depois ampliados com WhatsApp, opt-in e fallback SMS (`INV-COD-004`, `INV-COD-011`).
4. Sanctum/API v1 e login por token foram implementados em sequência (`INV-COD-005`).
5. S3, URLs temporárias, migração de anexos e Redis session foram implementados (`INV-COD-007`).
6. CPF foi cifrado, ganhou HMAC para busca e comando de conversão (`INV-COD-008`).
7. Scout/Meilisearch foi introduzido e removido por três reverts (`INV-COD-010`).
8. Disponibilidade foi extraída para serviço e adotada pela API (`INV-COD-012`).
9. Entrypoint passou a aguardar Postgres e executar migrate/seed (`INV-COD-013`).

## Três conjuntos de fontes

- Documentais: catálogo `EV-DOC`, `EV-ATA`, `EV-SLACK`, `EV-EMAIL`, `EV-PM`.
- Histórico Git: `EV-GIT-001..021` e linha do tempo Git.
- Código: `EV-COD-001..038`, fichas e matriz `AF-025..036`.

## Pontos de cruzamento prioritários

- Ata 2019 + código de schema versus ata 2022 + código de tenant_id.
- DPO/postmortem + comando de conversão/cópia; confirmar o que é implementação e o que foi executado.
- Slack de filas + job/worker/lock; separar motivação de garantias não implementadas.
- Slack de S3/AWS + configuração local; não promover Compose a prova de produção.
- Slack de custo do Meili + três reverts; avaliar descarte sem transformar mensagem em métrica.
- Slack de WhatsApp + opt-in/fallback; distinguir integração implementada de entrega externa.

## Afirmações refutadas ou limitadas

- Meilisearch não permanece no BASE; sua vigência atual foi refutada pelo histórico de reverts.
- Não há base para afirmar exatamente-uma-vez, ganho de desempenho, disponibilidade ou execução em produção.
- A divergência econômica sobre tenancy não é resolvida pelo código.

## Perguntas para o cruzamento

- A cópia de schemas e a conversão criptográfica foram executadas integralmente?
- A motivação econômica é contemporânea, retrospectiva ou apenas hipótese?
- Quais ajustes de 2024 merecem candidata própria ou são manutenção do pipeline de lembretes?
- Quais decisões técnicas possuem documentação independente além das mensagens do Git?

## Limite da transferência

Não foram produzidas ADRs definitivas, HLD ou C4. O Passo 8 deve consolidar as três fontes e preservar as divergências restantes.
