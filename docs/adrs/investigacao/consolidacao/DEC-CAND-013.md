# DEC-CAND-013 — Resiliência de jobs de lembrete

- Documento: `EV-SLACK-017` relata timeout/tries/backoff após SMS repetido.
- Git/código: há configuração histórica relacionada ao job/canais, mas o Passo 7 não isolou a sequência de commits e seus consumidores como ficha própria.
- Conclusão: existe indício de ajuste localizado; não consolidar como decisão arquitetural.
- Alternativas: não identificadas nas fontes disponíveis.
- Consequência: possível alteração de retentativa; comportamento completo e parâmetros históricos requerem investigação complementar.
- Suficiência: insuficiente; permanece pendente para Passo 9/antes de eventual ADR.

