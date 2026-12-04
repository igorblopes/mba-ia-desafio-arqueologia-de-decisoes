# INV-COD-013 — Entrypoint e readiness do Compose

| Campo | Registro |
|---|---|
| Candidato | DEC-CAND-014 |
| Grupo | GRP-GIT-012 |
| Janela | 2025-03-11 |
| Estado anterior | `parent(eff7ee9)` — app iniciava sem espera/migrate/seed no entrypoint |
| Estado posterior/BASE | `eff7ee9`/`683762f` — espera Postgres, migrate, seed e marker de saúde |

## Comparação técnica

`docker/entrypoint.sh` remove `/tmp/horalis-pronto`, repete `docker/aguardar-banco.php` até conexão funcionar, executa `php artisan migrate --force` e `db:seed --force`, cria o marker e só então executa o processo. O Compose expõe esse marker no healthcheck do serviço `app`.

## Consequência demonstrável

O app sinaliza prontidão após a sequência local de inicialização; serviços dependentes podem aguardar o healthcheck. Isso é automação operacional comprovada, não prova de uma política de deploy em produção.

## Evidências

- EV-COD-037: `eff7ee9`, entrypoint e espera de banco.
- EV-COD-038: `683762f`, healthcheck e `depends_on` do Compose.
