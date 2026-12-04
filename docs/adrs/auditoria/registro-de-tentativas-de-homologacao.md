# Registro de tentativas de homologação — Passo 26

| Tentativa | Origem | Commit | Procedimento | Não conformidades | Resultado |
|---|---|---|---|---|---|
| HOM-026-001 | Fork remoto | — | Não executada: `origin/main` não contém o candidato | Versão remota em `e40f1b7`, candidato local em `5450681` | PENDING EXTERNAL VALIDATION |
| HOM-026-002 | Repositório local, `--no-local` | `545068111244d0af3a76aa12f665c07a47cdec4c` | Clone novo, checks Git, paths, entregáveis, links e registros | Java ausente; Docker sem daemon | BLOQUEADA |

## Detalhes da tentativa executada

- Diretório: `C:\Users\User\Documents\Codex\2026-12-04\vo\work\homologacao-passo-26-5450681`.
- Comando: `git clone --no-local --branch main D:\Projetos\Fullcycle\mba-ia-desafio-arqueologia-de-decisoes <diretório>`.
- Independência: `.git/objects/info/alternates` ausente; configurações de partial clone ausentes.
- Resultado: `HEAD` do clone igual ao candidato; árvore inicial limpa.
- O diretório temporário permanece fora da entrega versionada.

## Reexecuções necessárias

1. Disponibilizar Java/PlantUML ou Docker funcional e repetir C1, C2, C3 e o comando global.
2. Publicar o candidato por procedimento autorizado e repetir o clone a partir do fork remoto.
3. Associar o resultado final à versão remota efetivamente obtida.
