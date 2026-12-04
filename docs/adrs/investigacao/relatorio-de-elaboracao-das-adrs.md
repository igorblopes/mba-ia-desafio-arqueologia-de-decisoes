# Relatório de elaboração das ADRs

## 1. Objetivo e escopo

Foram redigidas as 12 ADRs históricas selecionadas no Passo 10, diretamente em `docs/adrs/`, no formato MADR. Cada documento registra uma decisão, sua data, status, relações, contexto, opções, decisão, consequências, evidências, divergências e `Needs Input`.

## 2. Método e template

Foi usado o template `docs/adrs/templates/adr-madr.md`, adaptado apenas para incluir as exigências do desafio. O conteúdo foi derivado das fichas de consolidação, classificação e ciclo de vida e conferido contra os caminhos/commits citados. Não foram criadas decisões novas.

## 3. Conjunto produzido

| ADR | Título | Data | Status | Commits citados | Rastros citados | Needs Input | Revisão |
|---|---|---|---|---:|---:|---:|---|
| ADR-001 | Monólito Laravel/Blade | 2019-04-02 | Accepted | 1 | 2 | Sim | Preliminar concluída |
| ADR-002 | Isolamento por schema | 2019-05-08 | Superseded | 3 | 2 | Sim | Preliminar concluída |
| ADR-003 | Filas de lembretes | 2020-02-12 | Accepted | 3 | 1 | Sim | Preliminar concluída |
| ADR-004 | Canais de lembrete | 2020-03-10 | Accepted | 2 | 1 | Sim | Preliminar concluída |
| ADR-005 | API v1 | 2021-03-02 | Accepted | 1 | 1 | Sim | Preliminar concluída |
| ADR-006 | Sanctum API | 2021-03-02 | Accepted | 2 | 1 | Sim | Preliminar concluída |
| ADR-007 | Infraestrutura distribuída | 2021-05-11 | Accepted | 3 | 1 | Sim | Preliminar concluída |
| ADR-008 | S3/sessões Redis | 2021-08-10 | Accepted | 4 | 1 | Sim | Preliminar concluída |
| ADR-009 | Criptografia/hash | 2022-05-10 | Accepted | 3 | 2 | Sim | Preliminar concluída |
| ADR-010 | tenant_id/escopo global | 2022-05-20 | Accepted | 5 | 3 | Sim | Preliminar concluída |
| ADR-011 | WhatsApp/fallback | 2023-09-12 | Accepted | 3 | 1 | Sim | Preliminar concluída |
| ADR-012 | Serviço de disponibilidade | 2025-01-21 | Accepted | 2 | 0 | Sim | Preliminar concluída |

As contagens de commits são referências citadas, não contagem de decisões ou prova de relevância.

## 4. Status e relacionamentos

Foram usados somente `Accepted` e `Superseded`. ADR-002 é `Superseded` por ADR-010. Foram documentadas 7 relações na matriz; substituição e emenda possuem representação recíproca. `Needs Input` não foi usado como status.

## 5. Conteúdo e evidências

Todas as ADRs possuem pelo menos um commit e um caminho de arquivo pertinente. As fontes documentais foram citadas quando disponíveis. Consequências foram limitadas ao que o código demonstra; não foram afirmados desempenho, custo, disponibilidade, execução de produção ou entrega de terceiros sem evidência.

## 6. Divergências e lacunas

ADR-010 preserva a divergência entre ata contemporânea e Slack retrospectivo sobre economia da unificação. ADR-002/010 registra a transição temporal de tenancy. ADR-008, ADR-009, ADR-010 e ADR-011 explicitam lacunas operacionais. ADR-012 registra que sua motivação não foi localizada.

## 7. Revisões individuais e integrada

Foi verificada a presença das seções MADR, status permitido, data ISO, commit, caminho, rastros, divergências e `Needs Input` em cada ADR. A revisão integrada confirmou 12 arquivos, numeração contínua, ordem cronológica, ausência de candidatos descartados, reciprocidade de relações e ausência de placeholders.

Esta é uma revisão preliminar; a auditoria epistemológica completa pertence ao Passo 12 e a validação estrutural definitiva ao Passo 13.

## 8. Ajustes realizados

- Incorporada a correção de direção da dependência entre criptografia e unificação (`ERRO-002`).
- Atualizada a matriz consolidada com a correspondência ADR/candidata.
- Mantida a separação entre AWS não comprovada e infraestrutura observável.
- Mantidas as quatro candidatas descartadas fora do conjunto de ADRs.

## 9. Limitações

Os exports não contêm calls, DMs, threads completas, anexos ou logs de produção. As ADRs descrevem decisões históricas reconstruídas, não uma auditoria completa do HEAD nem recomendações atuais.

## 10. Checklist

- [x] 12 ADRs completas produzidas.
- [x] Arquivos diretamente em `docs/adrs/`, ADR-001..ADR-012.
- [x] Datas, status e relações preparados.
- [x] Contexto, opções, decisão e consequências presentes.
- [x] Commits, caminhos e rastros citados.
- [x] Divergências e `Needs Input` preservados.
- [x] Candidatos descartados não incluídos.
- [x] Revisões individual e integrada realizadas.
- [x] Transferência para auditoria do Passo 12 preparada.

**Status do Passo 11: CONCLUÍDO.**

