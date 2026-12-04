# Consolidação das evidências

## 1. Objetivo e escopo

O Passo 8 cruzou rastros documentais, histórico Git e código histórico para estabelecer o que pode ser sustentado sobre as decisões candidatas da Horalis. Não foram produzidas ADRs definitivas nem aplicada conclusivamente a regra dos 3 Es.

## 2. Referência histórica e integridade

- BASE_COMMIT: `683762ff17c93179b597bb06c703a80d82d82d06`.
- História completa, BASE ancestral de `main`, fontes originais disponíveis.
- Código, testes, configurações e contexto preservados.
- Alterações desta etapa limitadas a `docs/adrs`.

## 3. Inventário consolidado

| Categoria | Quantidade | Uso |
|---|---:|---|
| DOC | 3 | confiabilidade e documento de arquitetura |
| ATA | 4 | decisões e alternativas registradas |
| SLACK | 19 | contexto, operação, escolhas e consequências relatadas |
| EMAIL | 2 | recomendação DPO e pré-condição de segurança |
| PM | 3 | incidente, causas e ações |
| GIT | 21 | commits e transições |
| COD | 38 | implementação e comportamento demonstrável |
| **Total** | **90** | catálogo normalizado |

O detalhe está no [catálogo consolidado](../evidencias/catalogo-de-evidencias.md) e na [matriz por candidata](../evidencias/matriz-consolidada-de-evidencias.md).

## 4. Validação referencial

Os hashes Git usados na consolidação resolvem como commits e pertencem à história ancestral do BASE. Os caminhos das fichas foram consultados nas referências históricas apropriadas. A validade referencial não foi usada como prova automática de motivação ou consequência.

Resultado: referências válidas; suficiência semântica avaliada individualmente por candidata.

## 5. Método de cruzamento

Para cada candidata, documentos sustentaram contexto, problema, alternativas ou motivação quando explicitamente registrados; Git sustentou cronologia e mudança realizada; código sustentou mecanismos, componentes, fluxos e consequências técnicas. Fontes derivadas não foram contadas como independentes. O resultado por candidata está em [consolidacao/](investigacao/consolidacao/) e na matriz consolidada.

## 6. Decisões sustentadas

As decisões com sustentação suficiente para avaliação arquitetural posterior são DEC-CAND-001, 002, 003, 004, 005, 006, 008, 009, 010, 011, 012, 014, 015 e 016, cada uma com limites próprios. DEC-CAND-007 é insuficiente para afirmar a migração AWS como fato técnico do repositório. DEC-CAND-013 permanece insuficiente e possivelmente localizada.

Nenhuma candidata recebeu status definitivo de ADR.

## 7. Motivações consolidadas

| Candidatas | Motivação sustentada | Classificação |
|---|---|---|
| 001 | prazo, experiência do time e simplicidade | Evidência direta de ata, implementação corroborada |
| 002 | isolamento de dados sensíveis | Evidência direta de ata/documento |
| 003 | duplicidade e lentidão do envio síncrono | Evidência documental corroborada por implementação |
| 004/012 | abstração de canais, operação de SMS, custo/leitura e escolha Cloud API | Documentado; entrega externa desconhecida |
| 005/006 | API no monólito, REST/v1 e escolha de Sanctum sobre JWT | Evidência direta de Slack, implementação corroborada |
| 008 | falhas do estado local com múltiplas instâncias | Documentado; implementação corroborada |
| 009/010 | incidente multi-schema, segurança e pré-condição de criptografia | Corroborado; economia permanece divergente |
| 011 | manutenção/ganho pequeno relatados retrospectiva/operacionalmente | Documentado; reverts comprovam descontinuação |
| 014/015 | automação/organização operacional | Motivação arquitetural não suficientemente registrada |
| 016 | desconhecida | Implementação comprovada, motivação Needs Input |

Não foram deduzidas motivações exclusivamente da tecnologia.

## 8. Alternativas identificadas

- Node/React como alternativa ao monólito/Blade (`EV-ATA-001`).
- Coluna de clínica como alternativa ao schema por clínica (`EV-ATA-002`), distinta do `tenant_id` posterior.
- Database queue e SQS como alternativas discutidas para lembretes (`EV-SLACK-003`).
- JWT como alternativa ao Sanctum (`EV-SLACK-008`).
- Schema por clínica e opções de tenancy avaliadas na ata de 2022 (`EV-ATA-003/004`).
- Busca relacional anterior como estado anterior ao experimento Scout/Meili.
- SMS como fallback do WhatsApp; BSPs foram mencionados, mas não classificados como adoção.

Não foram acrescentadas alternativas tecnicamente possíveis sem fonte.

## 9. Consequências consolidadas

Comprovadas: processamento assíncrono e guards de lembrete; abstração/fallback de canais; rotas API e autenticação Sanctum; armazenamento S3/URL temporária; CPF cifrado e busca por HMAC; escopo global/tenant_id; reverts do Meili; centralização de disponibilidade; readiness local.

Limitadas ou desconhecidas: exatamente uma entrega, desempenho, disponibilidade, redução de custo, execução de migrações/conversões, produção AWS/S3, entrega de WhatsApp/SMS, compatibilidade mobile e cobertura operacional.

## 10. Janelas temporais fundamentadas

2019-04 monólito/Blade; 2019-05 schema por clínica; 2020-02 filas; 2020-03 canais; 2021-03 API/Sanctum; 2021-05/08 infraestrutura, S3 e sessões; 2022-05/06 criptografia e tenancy global; 2023-05/06 experimento/reversão Meili; 2023-09 WhatsApp/fallback; 2025-01/03 disponibilidade e entrypoint. Datas de implementação vêm do Git; datas de motivação vêm dos documentos correspondentes.

## 11. Divergências e Needs Input

- DIV-001: economia da unificação permanece não resolvida; ata contemporânea e Slack retrospectivo são preservados.
- DIV-002: esclarecida como evolução temporal schema→tenant_id.
- DIV-003: mecanismo de cópia/conversão existe, execução completa permanece desconhecida.
- DIV-004: esclarecida como evolução síncrono→fila; motivação completa não é provada pelo código.
- NI-010..NI-013: execução de migração, AWS/bucket, provedores e deploy continuam pendentes.

## 12. Relacionamentos candidatos

REL-001 (`DEC-CAND-009 supersedes DEC-CAND-002`) foi corroborado tecnicamente; REL-002 e REL-003 permanecem relações de dependência/associação; REL-004/REL-007 ligam WhatsApp à abstração de canais; REL-005 liga S3 ao contexto de escala sem provar causalidade; REL-008 registra a extração de responsabilidade para o serviço de disponibilidade.

## 13. Normalização e suficiência

Foram consolidadas 16 candidatas em fichas individuais. Não há duplicatas indevidas. 14 estão prontas para avaliação arquitetural posterior com limitações; 2 (007 e 013) têm evidência insuficiente para uma conclusão arquitetural sem investigação adicional. DEC-CAND-011 está pronta para avaliação como descontinuação/candidato descartado, sem antecipar os 3 Es.

## 14. Auditoria adversarial

Foram testados: hashes inexistentes, caminhos inválidos, mistura de estado histórico com BASE, dependência sem consumidor, motivação inferida do código, consequência potencial apresentada como observada, ambiente local apresentado como produção e divergência econômica apagada. Nenhuma dessas condições permaneceu como afirmação factual consolidada. A contagem de evidências do estado anterior estava incorreta e foi corrigida como `ERRO-001`.

## 15. Auditoria de consistência

| Verificação | Resultado |
|---|---|
| IDs de evidência | Únicos; 90 no total |
| Afirmações rastreáveis | 36, AF-001..AF-036 |
| Candidatas consolidadas | 16, uma ficha por candidata |
| Evidências contrárias/divergentes | Preservadas em DIV-001 e Needs Input |
| Referências Git | Verificadas contra objetos e ancestralidade |
| Caminhos | Verificados nas referências históricas das fichas |
| Fontes originais | Intactas |
| Alterações fora de docs/adrs | Nenhuma |

## 16. Afirmações refutadas e correções

Nenhuma afirmação factual foi silenciosamente removida. A vigência atual do Scout/Meili foi limitada/refutada pela sequência de três reverts e ausência no BASE. Não se concluiu que a migração de dados foi completa. A inconsistência de contagem foi corrigida e registrada como erro operacional, não como alteração das fontes.

## 17. Preparação para os 3 Es

As fichas fornecem indícios de estrutura, evidência e estabilidade, mas não atribuem a classificação definitiva. Candidatas com maior material para o Passo 9: 002/009, 003, 004/012, 005/006, 008, 010 e 011. Candidatas que exigem cautela: 007, 013, 014, 015 e 016. O agrupamento final deve respeitar responsabilidades e evidências, não metas numéricas.

## 18. Limitações

Os exports documentais não contêm calls, DMs, threads completas, anexos, reações ou assinaturas. O código não demonstra produção, logs de migração ou entrega de terceiros. A consolidação não substitui a revisão humana futura nem determina ADRs definitivas.

## 19. Checklist

- [x] Fontes dos Passos 1–7 consultadas e integridade validada.
- [x] Catálogo normalizado: 90 evidências.
- [x] 36 afirmações revisadas e rastreadas.
- [x] Documentos, Git e código cruzados por candidata.
- [x] Motivações e alternativas separadas de implementação.
- [x] Consequências sustentadas e desconhecidas explicitadas.
- [x] 16 fichas consolidadas produzidas.
- [x] Divergências, Needs Input e relações atualizados.
- [x] Auditorias referencial, adversarial e de consistência realizadas.
- [x] Material preparado para o Passo 9 sem aplicar conclusivamente os 3 Es.
- [x] Transferência de contexto produzida.

**Status do Passo 8: CONCLUÍDO.** A matriz está consolidada para classificação posterior; lacunas legítimas permanecem registradas.
