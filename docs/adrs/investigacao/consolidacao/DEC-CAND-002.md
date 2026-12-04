# DEC-CAND-002 — Isolamento por schema por clínica

- Documentos: `EV-ATA-002`, `EV-DOC-003` registram isolamento sensível e descarte de `clinica_id`.
- Git/código: `EV-GIT-002/003`, `EV-COD-003/004` comprovam `search_path`, migrations tenant e `TenantsMigrate`; `EV-COD-005/028` mostram remoção posterior.
- Conclusão: decisão histórica implementada e posteriormente superseded por DEC-CAND-009.
- Alternativa documentada: coluna de clínica foi discutida/descartada na ata; não deve ser confundida com `tenant_id` posterior.
- Consequência: isolamento por schema no período; não é mecanismo vigente no BASE.
- Suficiência: suficiente como decisão substituída.

