---
status: Accepted
date: 2019-04-02
---

# ADR-001 — Adotar monólito Laravel com apresentação Blade no MVP

## Relacionamentos

- `relates to` [ADR-002 — Isolamento por schema por clínica](ADR-002-isolamento-schema-clinica.md)

## Contexto

No kickoff de 2019, o produto precisava ser iniciado com um escopo de MVP. A ata registra a escolha de Laravel/Blade sobre Node/React, associando a decisão a prazo, experiência do time e simplicidade. O documento histórico de arquitetura descreve o monólito Laravel com views Blade.

## Opções consideradas

- **Laravel com Blade:** opção escolhida na ata.
- **Node/React:** alternativa explicitamente mencionada, mas não adotada no estado investigado.

Não há comparação documentada além dos critérios registrados no kickoff.

## Decisão

Adotar um monólito Laravel com apresentação server-rendered em Blade para o MVP. O commit `92b00f0` removeu os artefatos frontend do skeleton, enquanto `resources/views/` permaneceu como camada de apresentação.

## Consequências positivas

- O pipeline frontend inicial do skeleton deixou de fazer parte da árvore.
- A aplicação passou a concentrar a apresentação nas views Blade observáveis no histórico.

## Consequências negativas

- O frontend do skeleton e seu pipeline de build foram removidos.
- A ata não registra como a escolha limitaria evoluções futuras.

## Evidências

### Commits

- `92b00f0e34422d1bbdec3530c7f7677bfaa929cc` — remove `package.json`, `resources/js`, `resources/sass` e `webpack.mix.js`.

### Arquivos

- `resources/views/` no estado de referência.
- `package.json` e `webpack.mix.js` removidos em `92b00f0`.

### Rastros documentais

- `contexto/atas/2019-04-02-kickoff-tecnico.md:20-43` (`EV-ATA-001`).
- `docs/ARQUITETURA.md:9-19` (`EV-DOC-002`).

## Divergências entre fontes

Não foi identificada divergência material sobre a escolha inicial. A vigência completa no HEAD atual não é objeto desta ADR histórica.

## Needs Input

As fontes não registram o processo formal de aprovação além da ata nem todas as decisões posteriores sobre frontend.

