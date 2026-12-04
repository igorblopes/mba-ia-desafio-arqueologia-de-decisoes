# Matriz de responsabilidades

| Artefato | Produção | Revisão | Consumidores |
|---|---|---|---|
| Inventário documental | Investigador documental | Analista de evidências | Analista arquitetural |
| Linha do tempo | Investigador Git | Auditor | Analista arquitetural |
| Código histórico/HEAD | Investigador de código | Analista de evidências | HLD/C4 |
| Catálogo de evidências | Analista de evidências | Auditor | Todos |
| Decisões candidatas | Analista arquitetural | Auditor | Redator de ADRs |
| ADRs | Redator de ADRs | Auditor | HLD/C4 |
| HLD/C4 | Arquiteto HLD/C4 | Auditor | Orquestrador |
| Estado da investigação | Orquestrador | Executor humano | Todos |

Cada registro tem um responsável principal. Agentes não são fontes independentes e não aprovam seu próprio resultado sem revisão definida.
