# INV-COD-011 — WhatsApp, opt-in e fallback SMS

| Campo | Registro |
|---|---|
| Candidato | DEC-CAND-012 |
| Grupo | GRP-GIT-010 |
| Janela | 2023-09-05 a 2023-09-12 |
| Estados | `174d1ba`, `e1dc55f`, `16d93d2` |
| Estado BASE | `683762f` — WhatsApp configurável e fallback em `FabricaDeCanais` |

## Comparação técnica

`174d1ba` cria cliente HTTP da Cloud API com token, phone number ID, template e timeout de dez segundos. `e1dc55f` adiciona `aceita_whatsapp` na tabela/model/formulários. `16d93d2` compõe a ordem de canais configurada, verifica aceitação, tenta o primeiro e, em exceção, registra warning e segue para o próximo.

## Fluxo comprovado

Job → fábrica → lista configurada → `aceita` do WhatsApp/SMS → POST Cloud API ou Twilio → sucesso encerra; exceção registra e tenta o próximo; esgotamento lança falha.

## Limitações

O código demonstra fallback local e opt-in persistido, mas não comprova entrega externa, idempotência, retry do provedor ou consentimento jurídico além do campo booleano.

## Evidências

- EV-COD-032: `174d1ba`, `WhatsAppCloud`.
- EV-COD-033: `e1dc55f`, migration/model/form/teste.
- EV-COD-034: `16d93d2`, fábrica/fallback.
