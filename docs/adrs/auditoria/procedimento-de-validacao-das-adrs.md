# Procedimento reproduzível de validação das ADRs

Execute na raiz do repositório, em PowerShell ou shell compatível:

```bash
git rev-parse HEAD
git branch --show-current
git rev-parse --is-shallow-repository
git cat-file -e "${BASE_COMMIT}^{commit}"
git merge-base --is-ancestor "$BASE_COMMIT" main
find docs/adrs -maxdepth 1 -type f -name 'ADR-*.md' | sort
find docs/adrs -mindepth 2 -type f -name 'ADR-*.md' | sort
git diff --check
git diff --name-only "$BASE_COMMIT" main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
```

Para cada ADR:

1. Ler o front matter e conferir `status` e `date`.
2. Conferir o nome contra `^ADR-[0-9]{3}-[a-z0-9]+(?:-[a-z0-9]+)*\.md$`.
3. Conferir a sequência `001..012` e ordenar as datas.
4. Conferir as seis seções MADR obrigatórias e as seções condicionais.
5. Extrair hashes com `git cat-file -t HASH` e confirmar tipo `commit`.
6. Confirmar ancestralidade com `git merge-base --is-ancestor HASH HEAD`.
7. Conferir caminhos históricos com `git ls-tree -r --name-only HASH -- CAMINHO`.
8. Resolver links relativos a partir de `docs/adrs/`.
9. Comparar relações declaradas nas ADRs com a matriz e exigir reciprocidade para `supersedes`/`superseded by` e `amends`/`amended by`.
10. Reexecutar todos os comandos após qualquer correção.

Os resultados observados nesta sessão estão em `matriz-de-validacao-das-adrs.md`, `validacao-de-referencias-git.md` e `relatorio-de-validacao-das-adrs.md`.
