# Registro de não conformidades — Passo 28

> Atualização corretiva: este documento preserva o resultado histórico da etapa. Para o estado corrigido (10 relações, link ADR-008, alternativas/divergência e PlantUML exit 0), prevalece a [revalidação dos gaps](revalidacao-dos-gaps.md). Nenhuma aprovação anterior substitui essa reexecução.

| ID | Severidade | Problema | Evidência | Correção/ação | Resultado |
|---|---|---|---|---|---|
| NC-028-001 | Alta | Compilação oficial PlantUML não verificada | Java ausente; Docker sem daemon; E07 bloqueada | Preparar ambiente com Java/PlantUML e repetir C1/C2/C3/global | Aberta; bloqueia publicação |
| NC-028-002 | Alta | Estado final do Passo 28 não está no fork remoto | `origin/main=b43bc89`; artefatos do Passo 28 ainda são locais | Publicar somente após todos os gates PASS e autorização | Aberta; bloqueia publicação |
| NC-028-003 | Média | Homologação em clone remoto público não comprovada | Clone usado foi local com `--no-local` | Repetir clone pós-publicação a partir do fork | Aberta; externa |
| NC-028-004 | Média | Cobertura da lista oculta não verificável | Lista interna do avaliador indisponível | Registrar como dependência do avaliador | Aberta; externa |
| NC-028-005 | Baixa | README e registros mudam após cada sessão | Contadores operacionais são atualizados em novos commits | Sempre auditar o estado final antes da publicação | Controlada; revalidada |

Nenhuma não conformidade foi ocultada por ter sido corrigida em etapas anteriores. ERRO-001..006 permanecem no registro de erros da IA; as NCs desta tabela não são erros da IA.
