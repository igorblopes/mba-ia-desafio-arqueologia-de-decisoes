# Análise de engenharia reversa

## 1. Objetivo e escopo

O Passo 7 comparou estados históricos do código até o `BASE_COMMIT`, sem modificar a aplicação, para transformar grupos Git em mudanças técnicas verificáveis. A etapa não produz ADRs definitivas, HLD, C4 ou descrição integral do HEAD.

## 2. Metodologia aplicada

Foram consultados os artefatos dos Passos 1–6, o inventário Git e as fontes originais. Para cada grupo foram usados commits de introdução, pais históricos, commits de consolidação/reversão e o BASE quando necessário. Foram executados `git show`, `git diff --stat`, `git diff --name-status`, `git ls-tree`, `git grep` e validações de existência/ancestralidade. As fichas separam evidência direta, interpretação técnica, inferência e desconhecimento.

## 3. Referências históricas e integridade

- `BASE_COMMIT`: `683762ff17c93179b597bb06c703a80d82d82d06`.
- História não rasa, BASE existente e ancestral de `main`.
- 163 commits originais, um root e zero merges.
- Todos os hashes usados nas fichas foram testados como commits da história original.
- O código-fonte, testes, configurações e rastros documentais originais não foram alterados.

## 4. Plano e cobertura

O plano está em [plano-de-engenharia-reversa.md](plano-de-engenharia-reversa.md). Foram previstas e realizadas 13 investigações, cobrindo os 12 grupos Git prioritários; tenancy foi dividido em mecanismo inicial e substituição para evitar misturar estados diferentes.

| Investigação | Tema | Ficha |
|---|---|---|
| INV-COD-001 | Monólito/Blade | [ficha](engenharia-reversa/INV-COD-001-monolito-blade.md) |
| INV-COD-002 | Schema por clínica | [ficha](engenharia-reversa/INV-COD-002-tenancy-schema.md) |
| INV-COD-003 | Filas e lembretes | [ficha](engenharia-reversa/INV-COD-003-filas-lembretes.md) |
| INV-COD-004 | Canais de lembrete | [ficha](engenharia-reversa/INV-COD-004-canais-lembrete.md) |
| INV-COD-005 | API/Sanctum | [ficha](engenharia-reversa/INV-COD-005-api-sanctum.md) |
| INV-COD-006 | Infraestrutura distribuída | [ficha](engenharia-reversa/INV-COD-006-infra-distribuida.md) |
| INV-COD-007 | S3/sessões | [ficha](engenharia-reversa/INV-COD-007-s3-sessoes.md) |
| INV-COD-008 | Criptografia/hash | [ficha](engenharia-reversa/INV-COD-008-criptografia.md) |
| INV-COD-009 | Transição de tenancy | [ficha](engenharia-reversa/INV-COD-009-transicao-tenancy.md) |
| INV-COD-010 | Scout/Meilisearch | [ficha](engenharia-reversa/INV-COD-010-meilisearch.md) |
| INV-COD-011 | WhatsApp/fallback | [ficha](engenharia-reversa/INV-COD-011-whatsapp-fallback.md) |
| INV-COD-012 | Disponibilidade | [ficha](engenharia-reversa/INV-COD-012-disponibilidade.md) |
| INV-COD-013 | Entrypoint/readiness | [ficha](engenharia-reversa/INV-COD-013-entrypoint.md) |

## 5. Estados históricos reconstruídos

Foram reconstruídos estados de introdução e substituição para todas as fichas. Os pontos de maior relevância são:

- 2019: remoção do frontend do skeleton e implementação de `search_path` por clínica.
- 2020: transformação de envio síncrono em comando de enfileiramento, worker Redis e deduplicação.
- 2021: Sanctum/API v1, processos separados de scheduler/worker, S3, URLs temporárias e Redis para sessão.
- 2022: CPF cifrado/hash, contexto/escopo global, cópia de schemas e remoção do mecanismo por schema.
- 2023: experimento Scout/Meilisearch e três reverts; depois WhatsApp, opt-in e fallback SMS.
- 2025: serviço de disponibilidade e entrypoint com readiness/migrations.

## 6. Principais mudanças arquiteturais observadas

### Tenancy e persistência

O código comprova a trajetória `schema por clínica + search_path` → `tenant_id em tabelas public + TenantContext + TenantScope`. O comando `UnificarSchemas` remapeia chaves estrangeiras em transação e informa que tokens não são copiados. Testes verificam que consultas e criações respeitam a clínica. A execução e a completude em produção não são demonstradas.

### Processamento e comunicação

O envio de lembretes saiu do comando síncrono e passou a despachar jobs para Redis/worker. Há chave de cache para evitar duplicação no enfileiramento e guardas no job. O contrato `CanalLembrete` separa o job dos provedores; `CanalComFallback` tenta canais elegíveis em ordem e registra falhas.

### Interfaces e autenticação

Sanctum foi introduzido antes do login de paciente. O contrato local inclui `/api/v1/auth/token`, token Bearer e rotas protegidas por `auth:sanctum` e `tenant`. O aplicativo externo foi tratado apenas como consumidor; seu comportamento interno não foi inferido.

### Infraestrutura e dependências

Foram identificados Redis, worker, scheduler separado, health check, S3, storage local de teste, sessões Redis, proxy confiável e entrypoint de inicialização. O Compose demonstra configuração executável local; não comprova topologia ou execução de produção.

### Segurança e isolamento

CPF e notas clínicas receberam cast/criptografia; CPF passou a ter HMAC para busca sem consultar o valor cifrado. Um comando de conversão percorre os dados antigos. Isso comprova mecanismos implementados, não gestão da chave, auditoria ou cobertura operacional.

### Integrações

WhatsApp Cloud usa token, template, phone number ID e timeout HTTP; o opt-in é persistido no paciente. A fábrica compõe WhatsApp/SMS conforme configuração e o fallback só avança quando o canal aceita e lança exceção.

### Responsabilidades e refatoração

`Disponibilidade` concentra cálculo de horários, conflitos e bloqueios; controllers passam a validar/formatar e delegar. A mudança é estrutural de responsabilidade, mas não há métrica de desempenho ou prova de que todos os consumidores tenham comportamento idêntico.

## 7. Fluxos técnicos reconstruídos

### Lembretes

```mermaid
flowchart LR
  A[Scheduler] --> B[lembretes:enfileirar]
  B --> C[Consulta agendamentos]
  C --> D[Cache::add por id]
  D --> E[Dispatch EnviarLembreteAgendamento]
  E --> F[Worker Redis]
  F --> G[Fábrica/canal]
  G --> H[Marca lembrete_enviado_em]
```

Representa `d79772d`/`8142e75` e o estado BASE. Não representa garantias de entrega externa.

### Tenancy no estado final

```mermaid
flowchart LR
  A[Requisição] --> B[Identificação do tenant]
  B --> C[TenantContext]
  C --> D[Model BelongsToTenant]
  D --> E[TenantScope com tenant_id]
  E --> F[Consulta/criação isolada]
```

Representa `396964c`, `e75b0d0`, `08fab1a` e `827b1b7`. O cabeçalho usado por parte do fluxo histórico não é tratado como prova de todos os contratos externos.

### API de horários

Requisição autenticada → `auth:sanctum` → middleware `tenant` → `HorarioController` → `Disponibilidade::horariosLivres` → consultas de profissional/serviço/bloqueios/agendamentos → JSON. O fluxo é suportado por `8cd4f7d` e pelo código no BASE.

## 8. Dependências introduzidas, alteradas ou removidas

- Introduzidas: Sanctum, Flysystem S3, Predis/Redis, Scout/Meilisearch no experimento, clientes HTTP/Cloud API e serviços Docker correspondentes.
- Alteradas: armazenamento de anexos, sessão/cache, autenticação API, modelo de tenancy e fluxo de lembretes.
- Removidas do estado final: frontend skeleton, Gerenciador de schemas, comando de migração de tenants, Scout/Meilisearch e seus serviços.
- Declarar dependência não foi tratado como prova de uso; as fichas exigem consumidor/configuração.

## 9. Implementações incrementais e transições

As transições mais claras são: job antes do lock; interface de canal antes de WhatsApp; Sanctum antes do login; `tenant_id` antes da remoção de schemas; S3 antes do comando de migração; WhatsApp antes do fallback; serviço de disponibilidade antes da adoção pela API. A estratégia Scout/Meili foi experimental e revertida.

## 10. Consequências demonstráveis e não demonstráveis

Demonstráveis: isolamento por escopo no código e testes; existência de dispatch/worker; seleção/fallback de canais; contrato e rotas API; gravação/URL temporária S3; CPF cifrado com hash; reversão do mecanismo Meili; centralização de disponibilidade; readiness local.

Não demonstradas: disponibilidade, desempenho, redução de custo, exatamente uma entrega, execução de comandos de migração, estado de produção, comportamento dos provedores, cobertura total da conversão e impacto real no mobile.

## 11. Alterações potencialmente não arquiteturais

Foram mantidos fora de conclusões arquiteturais definitivas: ajustes isolados de timeout/tries/backoff, tags de imagem, testes de infraestrutura, health check como operação local e mudanças de documentação. `DEC-CAND-013` permanece em revisão por poder ser uma evolução localizada de resiliência.

## 12. Refinamento das candidatas e janelas

O refinamento está em [decisoes-candidatas.md](decisoes-candidatas.md). Em síntese, 001–010, 012 e 016 possuem implementação técnica corroborada; 011 é candidata a descarte por reversão completa; 014 é mecanismo operacional; 013 ainda requer separação entre ajuste local e decisão arquitetural. Nenhuma recebeu status definitivo de ADR.

## 13. Relacionamentos, divergências e lacunas

Os relacionamentos REL-006 a REL-008 foram adicionados: a unificação substitui o schema, WhatsApp amplia a abstração de canais e o serviço extrai responsabilidade dos controllers. DIV-002 e DIV-004 foram esclarecidas tecnicamente como mudanças temporais; DIV-001 e DIV-003 permanecem abertas sobre motivação e execução operacional. NI-010 a NI-013 registram produção, migração, provedores e deploy como desconhecidos.

## 14. Evidências catalogadas e rastreabilidade

Foram catalogadas 38 evidências de código, `EV-COD-001` a `EV-COD-038`, associadas às fichas e às afirmações `AF-025` a `AF-036`. O catálogo documental/Git anterior foi preservado. A matriz agora distingue afirmações corroboradas, limites operacionais e candidata a descarte.

## 15. Auditoria da cobertura

| Verificação | Resultado |
|---|---|
| Mudanças relevantes do plano | 13/13 realizadas |
| Estados anteriores/posteriores | Registrados por ficha |
| Componentes/consumidores | Analisados nos grupos prioritários |
| Dependências/configuração | Investigadas quando pertinentes |
| Fluxos técnicos | Lembretes, tenancy e API reconstruídos |
| Substituições/reversões | Tenancy e Meili investigados |
| Limitações | Registradas em cada ficha e neste relatório |
| Fichas reproduzíveis | 13 produzidas |

A cobertura é completa em relação ao plano definido para o Passo 7, não em relação a todo o HEAD nem a ambientes externos.

## 16. Auditoria técnica das afirmações

Os hashes e caminhos citados foram validados; os estados históricos foram recuperados sem checkout/reset; dependências foram associadas a consumidores/configurações; inferências sobre motivação, produção e desempenho foram explicitamente limitadas. Não foi encontrada afirmação anterior que exigisse correção material nesta etapa.

## 17. Erros da IA

Nenhum erro real foi identificado. Não houve revisão humana simulada nem erro fabricado para preencher o registro. A classificação preliminar do Git continua marcada como preliminar.

## 18. Verificações experimentais

Não foram executadas migrations históricas, não foram alterados testes e não foram realizados testes contra bancos existentes. A validação foi estática e histórica; os testes foram consultados como evidência de intenção/comportamento codificado, não executados como prova de produção.

## 19. Limitações e pendências para o Passo 8

- Código não fornece motivação histórica sozinho.
- Não há logs de execução dos comandos de migração/conversão.
- Não há prova local do ambiente AWS, bucket real, deploy ou entrega de provedores.
- O conteúdo ausente de calls/DMs permanece indisponível.
- A consolidação definitiva entre documentos, Git e código ainda não foi feita.

## 20. Checklist de conclusão

- [x] Referências históricas validadas.
- [x] Plano organizado e 13 investigações realizadas.
- [x] Estados históricos, componentes, dependências e fluxos registrados.
- [x] Substituições, incrementos e reversões investigados.
- [x] 38 evidências de código catalogadas.
- [x] Candidatas, janelas, relações, divergências e lacunas atualizadas.
- [x] Matriz de rastreabilidade atualizada.
- [x] Auditoria de cobertura e afirmações realizada.
- [x] Transferência para o Passo 8 preparada.
- [x] Restrições Git verificadas.
- [x] Nenhuma ADR definitiva, HLD ou C4 produzido.

**Status do Passo 7: CONCLUÍDO.** A etapa está concluída dentro do escopo histórico e técnico definido; a motivação final e a consolidação das fontes permanecem para o Passo 8.
