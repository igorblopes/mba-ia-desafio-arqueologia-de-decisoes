# Preparação para homologação — Passo 25

## Referência da entrega

| Atributo | Valor |
|---|---|
| Repositório original | `https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes.git` |
| Fork | `https://github.com/igorblopes/mba-ia-desafio-arqueologia-de-decisoes.git` |
| Branch local | `main` |
| BASE_COMMIT | `683762ff17c93179b597bb06c703a80d82d82d06` |
| HEAD_COMMIT arquitetural | `89ba715711ffdee5c84a49b252d315845ce307cb` |
| Referência candidata | Hash final do commit desta etapa deve ser registrado na resposta, conforme regra anti-autorreferencial do brief |
| Quantidade de ADRs | 12 |
| Candidatos descartados | 4 |
| Situação local | `main` limpa; três commits à frente de `origin/main` |
| Situação remota observada | `origin/main = e40f1b7`; candidato ainda não publicado |
| Parecer | BLOQUEADA — IMPEDIMENTOS IDENTIFICADOS |

## Entregáveis oficiais

- `README.md`
- `docs/adrs/ADR-001..ADR-012`
- `docs/adrs/README.md`
- `docs/HLD.md`
- `docs/c4/horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml`
- Catálogo e matrizes em `docs/adrs/evidencias/`
- Auditorias e matrizes globais em `docs/adrs/auditoria/`
- Transferência para o Passo 26 em `docs/adrs/investigacao/transferencia-para-passo-26.md`

## Hashes dos arquivos principais

| Arquivo | SHA-1 do conteúdo na baseline pré-commit |
|---|---|
| `README.md` | `b8b45904882b5f1e256165147cb594133d284a27` |
| `docs/adrs/README.md` | `61b78df135531f06d768602d85f75398f7c31ddd` |
| `docs/HLD.md` | `cefddbc2bba1dd8dac29c1a02bc286d67b42143d` |
| `docs/c4/horalis-c1.puml` | `ea390c8604a9b695e425656fbc326b1be0a53b9e` |
| `docs/c4/horalis-c2.puml` | `a2a0c0e56738cf2464c726bb4079d132e3b28d32` |
| `docs/c4/horalis-c3.puml` | `2b881006520525afaaabbddca895a4261d5a6b38` |

## Pré-requisitos e comandos obrigatórios

- Git com histórico completo.
- Java disponível para `java -jar plantuml.jar -checkonly "docs/c4/*.puml"`.
- JAR PlantUML e biblioteca C4-PlantUML resolvidos pelos includes.
- Docker funcional somente como alternativa documentada, não como substituto silencioso.
- `git fsck --full --no-progress`, `git diff --check`, `git status --short --untracked-files=all`.

## Resultados locais e pendências

- Git, ancestralidade, escopo, hashes, links e consistência documental: PASS.
- PlantUML local/global: BLOCKED; Java ausente e daemon Docker indisponível.
- Publicação da referência candidata: pendente de procedimento autorizado; não houve push automático.
- Lista oculta, renderização GitHub e homologação em clone limpo: dependentes de etapas posteriores.

## Procedimento esperado no Passo 26

1. Obter a referência candidata publicada no fork por procedimento autorizado.
2. Clonar em diretório completamente novo, sem reutilizar esta árvore.
3. Confirmar branch, commit, BASE_COMMIT e histórico.
4. Executar validação PlantUML oficial e conferir links/entregáveis.
5. Registrar o resultado sem transformar homologação em aprovação final do avaliador.
