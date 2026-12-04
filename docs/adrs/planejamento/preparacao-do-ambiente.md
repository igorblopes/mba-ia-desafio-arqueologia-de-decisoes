# Preparação do ambiente

> Artefato operacional do Passo 2. Não é ADR, HLD ou diagrama C4 definitivo.

## 1. Objetivo da etapa

Estabelecer uma base íntegra, rastreável e reproduzível para a investigação do Horalis, preservando o histórico original, confirmando as fontes, configurando os remotes e documentando ferramentas e limitações.

## 2. Data, escopo e estado inicial

- Data: 2026-12-04, fuso America/Sao_Paulo.
- Diretório: D:\Projetos\Fullcycle\mba-ia-desafio-arqueologia-de-decisoes.
- O checkout e o fork já existiam e não foram recriados.
- A branch atual é main e o clone não é raso.
- O artefato do Passo 1 já estava versionado no fork e foi preservado.
- Não houve alteração em código, configuração, testes, rastros ou README.
- A aplicação não foi executada.

## 3. Repositórios e remotes

Repositório oficial: https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes

Fork identificado: https://github.com/igorblopes/mba-ia-desafio-arqueologia-de-decisoes

A API pública do GitHub confirmou que o fork é público, é fork do repositório oficial e usa main como branch padrão.

| Remote | URL | Situação |
|---|---|---|
| origin | https://github.com/igorblopes/mba-ia-desafio-arqueologia-de-decisoes.git | Fork público |
| upstream | https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes.git | Adicionado nesta etapa |

Foram executados fetch de origin e upstream. Nenhum remote existente foi substituído.

## 4. Ferramentas e versões

| Ferramenta | Resultado | Papel | Obrigatoriedade |
|---|---|---|---|
| Git | 2.56.0.windows.4 | Histórico e versionamento | Obrigatória |
| GitHub CLI | Indisponível | Administração opcional do GitHub | Auxiliar |
| Java | Indisponível | Execução do PlantUML | Necessária posteriormente |
| PlantUML | v1.2026.10 baixado | Validação dos C4 | Necessária posteriormente |
| Docker | 29.9.2 | Execução opcional | Opcional |
| Docker Compose | v5.6.1 | Ambiente opcional | Opcional |
| Codex | Disponível | Agente e edição Markdown | Ferramenta desta execução |

O JAR oficial foi baixado para fora do repositório em:

C:\Users\User\Documents\Codex\2026-12-04\vo\work\plantuml\plantuml.jar

Como Java não está instalado, não foi possível executar a versão do JAR nem o checkonly. Nenhuma instalação global foi feita.

## 5. BASE_COMMIT

A referência foi obtida de upstream/main:

- Hash completo: 683762ff17c93179b597bb06c703a80d82d82d06
- Autor: PierryMedeiros <pierrymedeiros11@gmail.com>
- Data de autoria: 2026-11-26T19:14:30-03:00
- Committer: PierryMedeiros <pierrymedeiros11@gmail.com>
- Data de commit: 2026-11-26T19:14:30-03:00
- Mensagem: docs: enunciado do desafio
- URL oficial: https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes
- Data de identificação: 2026-12-04

Validações:

- git cat-file -e BASE_COMMIT^{commit}: exit code 0.
- git merge-base --is-ancestor BASE_COMMIT main: exit code 0.
- O objeto está presente no clone.
- A referência não será substituída silenciosamente se upstream mudar.

## 6. Integridade do histórico

| Verificação | Resultado |
|---|---|
| Clone raso | false |
| Commits alcançáveis pela referência base | 163 |
| Primeiro commit | c5c258bd3a316b8e48b29a39dea2534a5dbe3a39, 2019-04-01, projeto inicial (laravel 5.8) |
| Último commit da referência base | 683762ff17c93179b597bb06c703a80d82d82d06, 2026-11-26 |
| Período observado | 2019-04-01 a 2026-11-26 |
| Autores observados | 7; seis do produto e o autor do enunciado |
| git fsck --full | Sem inconsistências |
| Base presente | Sim |
| Base ancestral da main | Sim, exit code 0 |

O brief menciona histórico de abril de 2019 a novembro de 2025 com seis pessoas. A inspeção efetiva encontrou também o commit do enunciado em novembro de 2026 e o sétimo autor correspondente. A divergência foi registrada, não corrigida artificialmente.

## 7. Inventário preliminar das fontes

| Fonte | Caminho | Disponibilidade | Tipo | Observações |
|---|---|---|---|---|
| Código-fonte | app/ | Disponível | Código | Preservado |
| Ambiente | docker-compose.yml | Disponível | Configuração | Não alterado |
| Arquitetura legada | docs/ARQUITETURA.md | Disponível | Documento | Preservado |
| Postmortems | docs/postmortems/ | Disponível | Rastro | Preservado |
| Contexto | contexto/ | Disponível | Rastro | Preservado |
| Guia do contexto | contexto/LEIA-ME.md | Disponível | Metadado de confiabilidade | Preservado |
| Histórico Git | .git/ e refs | Disponível e completo | Fonte primária | fsck sem inconsistências |
| Brief | README.md | Disponível | Enunciado | Não substituído |

A disponibilidade foi verificada preliminarmente; a análise aprofundada pertence às próximas etapas.

## 8. Estrutura documental

Diretórios autorizados criados localmente:

~~~text
docs/
├── adrs/
│   ├── planejamento/
│   │   ├── analise-do-brief.md
│   │   └── preparacao-do-ambiente.md
│   ├── investigacao/
│   ├── evidencias/
│   └── auditoria/
└── c4/
~~~

Diretórios vazios não foram preenchidos com arquivos artificiais.

## 9. Ferramentas de investigação

As operações Git relevantes estão disponíveis:

- git log
- git show
- git diff
- git blame
- git grep
- git ls-tree
- git cat-file
- git rev-list
- git shortlog
- git fsck

Não foram executadas operações destrutivas nem reescrita de histórico.

## 10. PlantUML

- Release: v1.2026.10.
- Local: C:\Users\User\Documents\Codex\2026-12-04\vo\work\plantuml\plantuml.jar.
- Origem: release oficial do PlantUML.
- Biblioteca C4: ainda não validada por execução.
- Comando planejado: java -jar plantuml.jar -checkonly "docs/c4/*.puml".

A validação permanece pendente por ausência de Java. O JAR não foi adicionado ao repositório.

## 11. Execução opcional da aplicação

A aplicação não foi executada. O brief declara que sua execução não é requisito de aceite. Docker e Compose estão disponíveis para uso posterior caso a investigação precise de confirmação comportamental.

Não foi criado .env, não foram iniciados containers, não foram criados volumes e nenhuma configuração local foi sobrescrita.

## 12. Baseline de integridade

Foram confirmados:

- BASE_COMMIT existe e está presente no clone.
- BASE_COMMIT é ancestral da main.
- Clone não é raso.
- git fsck --full não reportou inconsistências.
- O diff entre BASE_COMMIT e main fora dos caminhos permitidos não listou arquivos.
- O estado local estava limpo antes do artefato deste passo.
- O artefato do Passo 1 já estava no histórico do fork e foi preservado.

Comando de restrição utilizado:

~~~text
git diff --stat BASE_COMMIT main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
~~~

Resultado: nenhuma saída.

## 13. Comandos e resultados relevantes

~~~text
git --version
git version 2.56.0.windows.4

git rev-parse --is-shallow-repository
false

git rev-parse upstream/main
683762ff17c93179b597bb06c703a80d82d82d06

git cat-file -e BASE_COMMIT^{commit}
exit code 0

git merge-base --is-ancestor BASE_COMMIT main
exit code 0

git rev-list --count BASE_COMMIT
163

git fsck --full
sem inconsistências

docker --version
Docker version 29.9.2

docker compose version
Docker Compose version v5.6.1
~~~

Também foram executados git fetch origin, git fetch upstream, git remote -v, git branch -a, git status e verificações públicas do fork.

## 14. Registro do uso da IA

- Ferramenta/agente: Codex.
- Papel: inspeção, execução de comandos, preservação do escopo e redação deste registro.
- Prompt: brief do Passo 2 fornecido pelo usuário.
- Artefato de entrada: docs/adrs/planejamento/analise-do-brief.md.
- Erros concretos da IA identificados nesta etapa: nenhum.
- As falhas de gravação intermediárias não produziram arquivo parcial ou alteração indevida.
- Não foram fabricados erros, hashes, resultados, URLs ou evidências.

## 15. Decisões metodológicas

1. Reutilizar checkout e fork existentes.
2. Adicionar upstream sem alterar origin.
3. Usar upstream/main como fonte do BASE_COMMIT.
4. Baixar PlantUML fora do repositório e não versionar binários.
5. Não executar Docker nesta etapa.
6. Não instalar Java ou GitHub CLI globalmente sem autorização específica.
7. Manter a validação Java/PlantUML como pendência explícita.
8. Criar apenas diretórios documentais autorizados.

## 16. Limitações e pendências

- Java indisponível; PlantUML e checkonly ainda não executados.
- GitHub CLI indisponível; não necessário porque o fork foi identificado e validado por remotes e API pública.
- Biblioteca C4 ainda não compilada/testada.
- Aplicação não executada, o que é permitido pelo brief.
- Investigação arqueológica ainda não iniciada.
- Nenhuma ADR definitiva, HLD ou C4 definitivo foi produzido.
- O artefato deste passo ainda precisa ser revisado, commitado e publicado.

## 17. Checklist de conclusão

- [x] Fork público identificado.
- [x] Fork vinculado ao repositório oficial.
- [x] Branch main disponível.
- [x] Clone completo e não raso.
- [x] origin e upstream configurados.
- [x] BASE_COMMIT identificado e registrado.
- [x] BASE_COMMIT presente e ancestral da main.
- [x] Histórico Git verificado.
- [x] Fontes principais disponíveis.
- [x] Ferramentas Git disponíveis.
- [ ] Java disponível para executar PlantUML.
- [x] PlantUML baixado fora do repositório.
- [x] Decisão sobre executar a aplicação documentada.
- [x] Estrutura documental estabelecida.
- [x] Artefato do Passo 1 preservado.
- [x] Nenhuma alteração fora do escopo introduzida.
- [x] Resultados registrados.
- [ ] Artefato do Passo 2 revisado, versionado e publicado.
- [x] Nenhuma atividade arqueológica antecipada.

**Status antes do commit:** INCOMPLETO, por Java ausente e por ainda não ter versionado/publicado este artefato.

**Próxima ação:** revisar, commitar somente este artefato e tentar push convencional, sem force push.
