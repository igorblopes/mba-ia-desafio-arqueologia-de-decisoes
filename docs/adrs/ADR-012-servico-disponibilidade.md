---
status: Accepted
date: 2025-01-21
---

# ADR-012 — Extrair o cálculo de disponibilidade para serviço compartilhado

## Relacionamentos

- `relates to` [ADR-005 — API REST v1](ADR-005-api-v1.md)

## Contexto

Antes da mudança, regras de horários livres, conflitos e bloqueios estavam distribuídas em controllers. A engenharia reversa demonstra a criação de `App\\Agenda\\Disponibilidade` e a adoção pela API.

## Opções consideradas

As fontes não registram alternativas formais. O estado anterior, com cálculo nos controllers, é evidência de implementação anterior, não prova de que foi uma alternativa deliberada durante a decisão.

## Decisão

O escopo arquitetural deste registro é a centralização duradoura de uma responsabilidade consumida pelas interfaces da agenda, evidenciada pela extração e pela adoção posterior na API. Não se registra cada refatoração interna como ADR: esta seleção depende da mudança de fronteira de responsabilidade e de seus consumidores. A classificação continua sujeita ao julgamento do avaliador, sem atribuir à fonte uma motivação desconhecida.

Centralizar o cálculo de disponibilidade no serviço `Disponibilidade`, incluindo horários livres, conflitos e dias bloqueados, e fazer controllers delegarem a ele. A API de horários injeta o serviço e formata sua resposta.

## Consequências positivas

- A responsabilidade de cálculo fica em um componente compartilhável.
- O controller da API delega o cálculo ao serviço compartilhado, e o caminho possui teste de feature relacionado.

## Consequências negativas

- O serviço passa a ser dependência dos consumidores que precisam calcular disponibilidade.
- Não há métrica que comprove ganho de desempenho ou equivalência de todos os fluxos anteriores.

## Evidências

### Commits

- `e3b22522a2d372e212768e44a73b79c11eb419ce` — extração do serviço.
- `8cd4f7d229c8e4a459e66ae8e84114a991e2b167` — API adota o serviço.

### Arquivos

- `app/Agenda/Disponibilidade.php`.
- `app/Http/Controllers/Api/V1/HorarioController.php`.
- `tests/Feature/Api/AgendamentosTest.php`.

### Rastros documentais

Não há rastro documental específico da motivação; a conclusão é de implementação e responsabilidade demonstradas pelo Git/código.

## Divergências entre fontes

Não há fonte documental conflitante. A motivação histórica permanece desconhecida.

## Needs Input

Não é possível determinar por que a extração foi feita nem medir seus efeitos de desempenho ou manutenção.

