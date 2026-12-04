# DEC-CAND-012 — WhatsApp Cloud API com fallback SMS

- Documentos: `EV-SLACK-015/016` registram canal principal, opt-in, fallback, custo e escolha Cloud API.
- Git/código: `EV-GIT-018/019`, `EV-COD-032..034` comprovam cliente, campo de opt-in, fábrica e fallback.
- Conclusão: integração e mecanismo de fallback implementados; entrega externa não demonstrada.
- Alternativas: SMS permanece canal de fallback; BSPs foram mencionados, mas não tratados como alternativas adotadas sem evidência adicional.
- Consequências: tentativa ordenada, logging e exceção ao esgotar canais; retries externos desconhecidos.
- Suficiência: suficiente para mecanismo.

