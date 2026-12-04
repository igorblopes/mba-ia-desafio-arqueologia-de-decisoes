---
status: Accepted
date: 2023-09-12
---

# ADR-011 — Adotar WhatsApp Cloud como canal principal com fallback SMS

## Relacionamentos

- `amends` [ADR-004 — Abstração de canais de lembrete](ADR-004-canais-lembrete.md)

## Contexto

O Slack registra a intenção de usar WhatsApp como canal principal, com opt-in e SMS como fallback. Também registra discussão de custo/leitura e a escolha da Cloud API direta.

## Opções consideradas

- **WhatsApp Cloud API:** escolhida e implementada.
- **SMS:** mantido como fallback.
- BSPs aparecem como opções avaliadas na conversa, mas não há evidência de adoção de um BSP específico.

## Decisão

Adicionar WhatsApp Cloud à abstração de canais, registrar `aceita_whatsapp` no paciente e configurar a cadeia para tentar WhatsApp e, quando aplicável, SMS. O fallback captura falhas, registra warning e tenta o próximo canal elegível.

## Consequências positivas

- A aplicação possui um canal WhatsApp configurável com template e token.
- O opt-in é persistido no cadastro do paciente.
- A cadeia de fallback oferece uma segunda tentativa de canal no fluxo implementado quando o canal anterior aceita o paciente e falha.

## Consequências negativas

- A integração depende da Cloud API, token, template e disponibilidade dos provedores.
- O fallback não comprova entrega, retry externo ou consentimento além do campo implementado.

## Evidências

### Commits

- `174d1ba2171ab50deb1b0486cb7c47b5e2623919` — cliente WhatsApp Cloud.
- `e1dc55ffc4ed867224f84cf2c1d29d423871706f` — opt-in.
- `16d93d2f5ca9cd398f70e06a17c8811a35c29fab` — fábrica/fallback.

### Arquivos

- `app/Lembretes/Canais/WhatsAppCloud.php`.
- `app/Lembretes/CanalComFallback.php`.
- `app/Lembretes/FabricaDeCanais.php`.
- `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.

### Rastros documentais

- `contexto/slack/geral.md:85-100` (`EV-SLACK-015/016`).

## Divergências entre fontes

Não há conflito material sobre o mecanismo. O Slack descreve escolha e operação; o código demonstra o fluxo local, não a entrega externa.

## Needs Input

Não há logs dos provedores nem evidência suficiente sobre retries, respostas HTTP históricas ou entrega efetiva.

