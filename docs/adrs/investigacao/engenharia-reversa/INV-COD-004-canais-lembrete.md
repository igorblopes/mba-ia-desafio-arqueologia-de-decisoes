# INV-COD-004 — Abstração de canais de lembrete

| Campo | Registro |
|---|---|
| Candidato | DEC-CAND-004 |
| Grupo | GRP-GIT-004 |
| Janela | 2020-03-10 em diante |
| Estado anterior | `parent(850b301)` — job dependia da implementação de e-mail |
| Estado posterior | `850b301` — interface `CanalLembrete`, `EmailCanal` e binding no provider |
| Estado BASE | `16d93d2`/`683762f` — fábrica, canais SMS/WhatsApp/log e fallback |

## Comparação técnica

`850b301` cria a interface com `nome`, `aceita` e `enviar`, ajusta o job para depender de `CanalLembrete` e remove o acoplamento direto ao Mailable. Em `16d93d2`, `FabricaDeCanais` instancia os canais conforme configuração e `CanalComFallback` percorre canais elegíveis, registra falhas e lança `FalhaNoEnvioDoLembrete` se nenhum funcionar.

## Consequência demonstrável

O job conhece o contrato do canal, enquanto a escolha de provedor e a ordem de fallback ficam em componentes separados. A abstração é real; a facilidade futura de adicionar canais é inferência de design, não resultado medido.

## Evidências

- EV-COD-009: `850b301`, interface, job e provider.
- EV-COD-010: `16d93d2`, fábrica e fallback.
