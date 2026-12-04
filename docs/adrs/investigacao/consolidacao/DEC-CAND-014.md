# DEC-CAND-014 — Entrypoint do Compose

- Documento: `EV-SLACK-018` descreve espera do Postgres e migrate/seed.
- Git/código: `EV-GIT-021`, `EV-COD-037/038` comprovam loop de conexão, migrations, seed e marker de healthcheck.
- Conclusão: mecanismo operacional implementado.
- Alternativas: não registradas; não deduzir política de deploy.
- Consequência: readiness local depende da sequência de bootstrap; uso em produção desconhecido.
- Suficiência: suficiente como mecanismo operacional, não necessariamente como decisão arquitetural.

