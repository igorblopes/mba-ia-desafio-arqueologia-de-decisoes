# Validação de referências Git e caminhos históricos

## Resultado

- 29 hashes únicos citados nas ADRs foram verificados com `git cat-file -t`: 29 são objetos `commit`, 0 inválidos.
- Os 29 commits são ancestrais do HEAD da validação: 29/29.
- 37 referências de arquivos/configuração nas seções `Arquivos` foram conferidas contra os commits pertinentes ou seus pais quando a própria evidência descreve remoção: 37 válidas, 0 inválidas.
- 15 linhas de rastros documentais foram conferidas contra arquivos existentes no repositório: 15 válidas, 0 inválidas.
- O BASE_COMMIT existe, o repositório não é shallow e o BASE_COMMIT é ancestral de `main`.

## Procedimento

Para hashes: `git cat-file -t HASH` e `git merge-base --is-ancestor HASH HEAD`.

Para caminhos: `git ls-tree -r --name-only HASH -- CAMINHO`, considerando o commit citado e, para arquivos explicitamente removidos, o pai do commit. Para documentos: `Test-Path` a partir da raiz do repositório e leitura dos caminhos citados.

Hash existente não foi tratado isoladamente como prova da decisão: a pertinência foi conferida nas ADRs, na matriz de evidências e nas fichas epistemológicas.
