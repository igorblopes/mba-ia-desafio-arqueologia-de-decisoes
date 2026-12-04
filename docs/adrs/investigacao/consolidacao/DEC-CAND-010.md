# DEC-CAND-010 — Criptografia de campo e hash de CPF

- Documentos: `EV-EMAIL-001/002` recomendam criptografia, hash, conversão e testes antes da unificação.
- Git/código: `EV-GIT-013`, `EV-COD-021..023` comprovam cast `encrypted`, HMAC e comando de conversão.
- Conclusão: mecanismo implementado e relacionado à pré-condição de DEC-CAND-009.
- Alternativas: busca direta de CPF deixa de ser compatível com o valor cifrado; não há alternativa formal adicional registrada.
- Consequências: leitura cifrada, busca por hash; chave, execução e cobertura da conversão desconhecidas.
- Suficiência: suficiente para mecanismo; execução operacional é Needs Input.

