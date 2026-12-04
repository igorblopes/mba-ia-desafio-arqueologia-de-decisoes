# Relatório de elaboração do HLD

## 1. Objetivo e escopo

Transformar a engenharia reversa do HEAD em um HLD as-is, sem propor arquitetura futura ou modificar código.

## 2. Metodologia

Foram confrontados diretamente código, configurações, Composer/lock, Compose, Dockerfile, rotas, migrations, models, controllers, serviços, middleware, jobs, eventos, listeners, testes e ADRs.

## 3. Referência arquitetural

O documento usa `HEAD_COMMIT=89ba715711ffdee5c84a49b252d315845ce307cb`, com `BASE_COMMIT=683762ff17c93179b597bb06c703a80d82d82d06`. Não houve mudanças de código/configuração/testes após a investigação do Passo 15.

## 4. Fontes consultadas

As fontes e 30 evidências `EV-HEAD-001..030` estão na [matriz de evidências do HEAD](../evidencias/matriz-de-evidencias-do-head.md). A rastreabilidade específica está na [matriz do HLD](../evidencias/matriz-de-rastreabilidade-do-hld.md).

## 5. Estrutura adotada

`docs/HLD.md` contém introdução de referência e as dez seções obrigatórias: objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos.

## 6. Resultado das dez seções

| Seção | Elaborada | Evidências | ADRs aplicáveis | Revisão preliminar |
|---|---|---|---|---|
| Objetivo técnico | Sim | EV-HEAD-001/012/029 | ADR-001/005/012 | Consistente |
| Arquitetura geral | Sim | EV-HEAD-002/004/006/007 | ADR-001/007/008 | Consistente |
| Componentes | Sim | EV-HEAD-010–023 | ADR-003/004/009–012 | Consistente |
| Fluxo de requisição | Sim | EV-HEAD-012/013/018/027 | ADR-003/005/006/010/012 | Consistente |
| Modelo de dados | Sim | EV-HEAD-007/011/016/021 | ADR-009/010/012 | Consistente |
| Interfaces públicas | Sim | EV-HEAD-012/013/017/020 | ADR-005/006/008/011 | Consistente |
| Escalabilidade | Sim | EV-HEAD-006/008/009/028 | ADR-003/007/008 | Limitações explícitas |
| Segurança | Sim | EV-HEAD-010/013–016 | ADR-006/009/010 | Risco de autorização registrado |
| Observabilidade | Sim | EV-HEAD-023/024 | ADR-007 | Condicional explicitado |
| Riscos | Sim | EV-HEAD-015/024/028/030 | ADR-007/008/011 | Fundamentado |

## 7. Containers representados

Foram representados 7 containers arquiteturais: aplicação web/API, worker, scheduler, Nginx, PostgreSQL, Redis e S3. Worker e scheduler compartilham a imagem da aplicação, mas têm processos separados no Compose.

## 8. Componentes representados

Foram agrupados 10 componentes lógicos: entrada web/API, autenticação/tenancy, agenda, persistência, lembretes, anexos, segurança de dados, eventos, operação e observabilidade.

## 9. Fluxos documentados

O HLD documenta fluxo web autenticado, emissão/uso de token e operações API, enfileiramento/execução de lembrete, alteração de status e listeners.

## 10. Modelo de dados

Foram descritos Tenant, User, Paciente, Profissional, Servico, Disponibilidade, Bloqueio, Agendamento, Anexo, ListaEspera e tokens Sanctum, com seus relacionamentos principais.

## 11. Interfaces públicas

Rotas web, API v1, Graph API do WhatsApp, API Twilio e interface S3 foram descritas apenas até o nível comprovado pelo código/configuração.

## 12. Escalabilidade

O HLD registra separação de processos, Redis compartilhado, S3, paginação e lock transacional, sem afirmar autoscaling, HA ou capacidade operacional.

## 13. Segurança

Foram documentados sessão, CSRF, Sanctum, tenancy, criptografia, HMAC, hashes de senha e URLs temporárias. A ausência de enforcement por papel foi registrada como risco/limitação.

## 14. Observabilidade

Logs, health endpoint, health checks, marcador de prontidão e Sentry condicional foram descritos; métricas e tracing efetivos não foram inventados.

## 15. Riscos

O HLD registra sete riscos sustentados: autorização por papel, topologia produtiva desconhecida, drivers de mensagem, tokens, entrypoint, dependências sem HA comprovada e observabilidade limitada.

## 16. ADRs aplicáveis

ADR-001 e ADR-003–ADR-012 foram referenciadas conforme sua presença no código/configuração. ADR-002 foi explicitamente excluída da arquitetura atual por estar `Superseded`.

## 17. Mecanismos históricos excluídos

Schema por clínica, experimento Scout/Meilisearch e pipeline frontend Node não foram documentados como mecanismos ativos no HEAD.

## 18. Informações desconhecidas

Produção, autoscaling, HA, uso real de provedores, execução de migrations, mobile, expiração efetiva de tokens, papéis e métricas externas permanecem desconhecidos.

## 19. Divergências relevantes

As diferenças entre ADRs e HEAD estão registradas: ADR-002 substituída, mecanismos de produção não comprovados, fallback sem entrega externa e Sanctum sem política completa de revogação demonstrada.

## 20. Matriz de rastreabilidade

Há 12 afirmações HLD rastreadas em [matriz-de-rastreabilidade-do-hld.md](../evidencias/matriz-de-rastreabilidade-do-hld.md).

## 21. Preparação para C4

O Passo 15 já preparou níveis C4 1, 2 e 3 em [preparacao-dos-diagramas-c4.md](preparacao-dos-diagramas-c4.md). O HLD mantém os mesmos nomes, containers, componentes e protocolos.

## 22. Revisões preliminares

Foi conferida a presença das dez seções, coerência com as 30 evidências, ausência de placeholders, distinção entre Compose e produção, e links locais.

## 23. Investigações complementares

Não foram necessárias investigações complementares além das verificações estáticas já realizadas no Passo 15. `docker compose config --quiet` retornou código 0.

## 24. Correções realizadas

Nenhuma correção no código ou nas ADRs. O HLD foi redigido com limites explícitos e sem alterar a arquitetura.

## 25. Erros reais da IA

Nenhum erro novo identificado. Permanecem os registros ERRO-001..ERRO-004.

## 26. Limitações e pendências

O HLD ainda requer validação formal contra código e ADRs no Passo 17. Não há homologação de produção nem de comportamento de integrações externas.

## 27. Preparação para o Passo 17

O auditor deverá conferir cada seção contra `EV-HEAD-001..030`, a matriz HLD, as ADRs aplicáveis e o HEAD fixado, com atenção especial aos riscos e limitações.

## 28. Checklist

- [x] `docs/HLD.md` produzido.
- [x] Dez seções obrigatórias elaboradas.
- [x] 7 containers representados.
- [x] 10 componentes lógicos descritos.
- [x] Fluxos, dados, interfaces e riscos documentados.
- [x] Rastreabilidade e matriz do HLD produzidas.
- [x] HLD/C4 preparados sem criar diagramas oficiais.
- [x] Código e configurações preservados.

**Parecer:** elaboração concluída; homologação definitiva reservada ao Passo 17.
