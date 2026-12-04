# INV-COD-012 — Extração do cálculo de disponibilidade

| Campo | Registro |
|---|---|
| Candidato | DEC-CAND-016 |
| Grupo | GRP-GIT-011 |
| Janela | 2025-01-21 a 2025-02-18 |
| Estado anterior | parent de `e3b2252` — regras distribuídas em controllers |
| Introdução | `e3b2252` — `App\\Agenda\\Disponibilidade` |
| Adoção | `8cd4f7d` — API usa o serviço |
| Estado BASE | `683762f` — serviço usado por web, API e command conforme consumidores |

## Comparação técnica

`Disponibilidade` concentra `horariosLivres`, `conflita` e `diaBloqueado`, consultando disponibilidades, agendamentos, bloqueios e feriados. `8cd4f7d` reduz o `HorarioController` e injeta o serviço; o controller valida entrada, resolve profissional/serviço e apenas mapeia o resultado para JSON.

## Consequência demonstrável

Há transferência de responsabilidade dos controllers para uma classe de domínio reutilizável. Os testes de API adicionados exercitam o caminho; o código não prova ganho de desempenho nem ausência de divergência em todos os consumidores.

## Evidências

- EV-COD-035: `e3b2252`, classe e consumidores web/command.
- EV-COD-036: `8cd4f7d`, API, redução do controller e teste.
