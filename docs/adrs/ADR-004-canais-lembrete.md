---
status: Accepted
date: 2020-03-10
---

# ADR-004 — Abstrair os canais de envio de lembretes

## Relacionamentos

- `amended by` [ADR-011 — WhatsApp com fallback SMS](ADR-011-whatsapp-fallback.md)
- `relates to` [ADR-003 — Filas de lembretes](ADR-003-filas-lembretes.md)

## Contexto

O envio de lembretes evoluiu de e-mail para SMS. A discussão de arquitetura registra a necessidade de um contrato de canal, mantendo a execução do job separada dos provedores.

## Opções consideradas

- **Acoplamento direto ao e-mail:** estado anterior observado no Mailable/job.
- **Interface `CanalLembrete`:** criada como contrato para os canais.
- **SMS Twilio:** provedor implementado posteriormente.

## Decisão

Usar `CanalLembrete` como contrato entre o job e os canais, com seleção por fábrica/configuração. A decisão permite que o job invoque `aceita` e `enviar` sem conhecer o provedor específico.

## Consequências positivas

- A responsabilidade de escolha do canal foi separada do job.
- O WhatsApp pôde ser acrescentado posteriormente pela mesma cadeia de canais.
- O fallback passou a ser representado por componente próprio.

## Consequências negativas

- A aplicação passou a depender de configuração e implementações de provedores.
- Falhas de entrega externa continuam dependentes dos canais e não são resolvidas pelo contrato.

## Evidências

### Commits

- `850b301b9730bc3157ab30506e9cbb5809d42bc2` — interface e canal de e-mail.
- `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` — fábrica e fallback.

### Arquivos

- `app/Lembretes/CanalLembrete.php`.
- `app/Lembretes/FabricaDeCanais.php`.
- `app/Lembretes/CanalComFallback.php`.

### Rastros documentais

- `contexto/slack/arquitetura.md:46-65` (`EV-SLACK-005/006`).

## Divergências entre fontes

Não há conflito material; há evolução de e-mail para SMS e depois WhatsApp.

## Needs Input

As fontes não demonstram taxas de entrega, retries externos ou disponibilidade dos provedores.

