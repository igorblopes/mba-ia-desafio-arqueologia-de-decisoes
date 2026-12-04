---
status: Accepted
date: 2021-08-10
---

# ADR-008 — Usar S3 para anexos e Redis para sessões

## Relacionamentos

- `relates to` [ADR-007 — Infraestrutura distribuída](ADR-007-infraestrutura-distribuida.md)

## Contexto

O Slack registra problemas de disco local e sessão em arquivo quando havia duas instâncias. A sequência Git adiciona S3, URLs temporárias, migração de anexos e sessão Redis.

## Opções consideradas

- **Disco local/sessão em arquivo:** mecanismos anteriores, associados ao problema documentado.
- **S3 para anexos e Redis para sessões:** mecanismos escolhidos e implementados.

Não há comparação documentada de outros serviços de armazenamento.

## Decisão

O registro reúne a externalização do estado de instâncias, deliberada na mesma discussão do incidente com duas instâncias (Slack 10/08/2021). Anexos e sessões têm implementações separadas, mas são tratados aqui como partes dessa resposta operacional comum. Isso não equivale a duas decisões para contabilizar cobertura; cada mecanismo continua identificável nas evidências abaixo.

Armazenar anexos no disco S3, gerar URLs temporárias e usar Redis para sessão/cache. O caminho do anexo inclui tenant e agendamento; um comando foi criado para migrar anexos locais.

## Consequências positivas

- O código separa o armazenamento de anexos do filesystem local da aplicação.
- URLs temporárias limitam a validade configurada do acesso ao arquivo.
- Sessões e cache usam uma dependência compartilhada no código configurado.

## Consequências negativas

- S3 e Redis passam a ser dependências operacionais.
- A migração de arquivos é uma operação separada e sua execução não está comprovada.

## Evidências

### Commits

- `72295a38d27795c98bbb8ef6b4d4945ca217c90e` — S3 e serviço local.
- `1eec607b7224b31120340e53d9a06d750b6213fa` — anexos/URL temporária.
- `220dd2ef651ee0203c975ffa143af1b53adb5748` — migração.
- `4e96d46f731cf5273a2774d0e6f9f52b987d6af6` — sessões Redis.

### Arquivos

- `app/Anexos/ArmazenamentoAnexos.php`.
- `app/Console/Commands/MigrarAnexosParaS3.php`.
- `config/filesystems.php`, `config/session.php` e `docker-compose.yml`.

### Rastros documentais

- `contexto/slack/arquitetura.md:113-134` (`EV-SLACK-010/011`).

## Divergências entre fontes

O serviço S3 local do Compose não é tratado como prova do bucket de produção.

## Needs Input

Não há logs que comprovem a migração dos arquivos ou o bucket efetivamente usado em produção.

