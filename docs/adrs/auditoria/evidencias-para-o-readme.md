# Evidências preparadas para o README — Passo 22

## Ferramentas e papéis

| Ferramenta | Uso comprovado | Evidência |
|---|---|---|
| Codex desktop | Investigação, edição documental, comandos e auditorias | Registro de sessões/prompts; commits documentais |
| PowerShell + Git | Inspeção de histórico, hashes, diffs e restrições | Comandos registrados nos relatórios e commits |
| `apply_patch` | Edição dos artefatos no workspace | Diffs dos commits |
| Kroki/PlantUML | Renderização remota complementar dos diagramas | Relatórios C4 e Passo 21, HTTP 200 |
| `view_image` | Inspeção visual das saídas PNG | Registros operacionais da validação C4 |

Não há evidência de uso de plugins externos, subagentes ou revisão humana formal. O modelo/versão exata do Codex não foi registrada nos artefatos.

## Prompts reais selecionados

Os dois excertos abaixo foram recuperados dos briefs anexados pelo usuário e correspondem aos prompts que iniciaram as sessões registradas como PROMPT-020 e PROMPT-021. O arquivo não reproduz o briefing integral.

### PROMPT-020 — C4 Nível 3

```text
# Passo 20 — Elaboração e validação do C4 Nível 3 — Componentes

Atue como um arquiteto de software sênior, especialista em modelo C4, Component Diagrams, C4-PlantUML, engenharia reversa de sistemas legados, arquitetura de aplicações, PHP, Laravel, modularização, distribuição de responsabilidades, dependências internas e documentação arquitetural.
```

Resultado verificável: C4 N3, catálogo, matrizes, relatório e transferência para o Passo 21; 10 componentes e 26 relações.

### PROMPT-021 — Validação integrada

```text
# Passo 21 — Validação integrada dos diagramas C4 e do HLD

Atue como um arquiteto de software sênior e auditor independente, especialista em modelo C4, C4-PlantUML, High Level Design (HLD), Architecture Decision Records (ADRs), engenharia reversa de sistemas legados, documentação arquitetural, análise estática de código, rastreabilidade e validação integrada de arquitetura.
```

Resultado verificável: 28 gates; inconsistência de fronteira S3 corrigida; C1/C2/C3 re-renderizados remotamente.

## Erros reais selecionados

| Erro | Evidência | Correção | Revalidação |
|---|---|---|---|
| ERRO-001 | Catálogo contava 87, mas soma direta era 90 | Contagens e estado corrigidos | Catálogo/matrizes conferidos |
| ERRO-006 | C2 colocava S3 dentro da fronteira, contradizendo C1/C3/HLD | `ContainerDb` → `ContainerDb_Ext` | C2 e os três diagramas renderizados novamente |

Esses casos são preferíveis para o README porque possuem resultado original, evidência refutadora, correção e revalidação registrados. ERRO-002..005 permanecem no registro completo.

## Ordem efetiva de leitura

1. `docs/adrs/README.md`
2. `docs/HLD.md`
3. `docs/c4/horalis-c1.puml`
4. `docs/c4/horalis-c2.puml`
5. `docs/c4/horalis-c3.puml`
6. Catálogo global e relatório de rastreabilidade
7. ADRs, evidências, auditorias e registros de uso da IA
