# DEC-CAND-009 — Schema único com `tenant_id` e escopo global

- Documentos: `EV-ATA-003/004`, `EV-PM-001..003`, `EV-SLACK-012/019` registram incidente, alternativas, escolha, riscos e divergência econômica.
- Git/código: `EV-GIT-014/015`, `EV-COD-024..028` comprovam contexto, escopo, migrations, cópia, testes e remoção do schema.
- Conclusão: decisão técnica e transição implementadas; completude em produção não comprovada.
- Alternativas: schema por clínica, schema único sem escopo e soluções comparadas na ata; somente a trajetória de schema→tenant_id é comprovada no código.
- Consequências: escopo global, remapeamento de relações e necessidade de novo login para tokens não copiados.
- Suficiência: suficiente para classificação posterior; DIV-001 permanece aberta sobre economia.

