# Catálogo arquitetural validado — Passo 17

## Containers

Aplicação web/API, worker, scheduler, Nginx, PostgreSQL, Redis e S3/S3Mock são os sete containers confirmados no HEAD e representados no HLD.

## Componentes

Entrada web/API; autenticação e tenancy; agenda/disponibilidade; persistência; lembretes; anexos; segurança de dados; eventos; operação; observabilidade.

## Protocolos

HTTP, FastCGI, PDO/PostgreSQL, Redis/Predis, S3/Flysystem, HTTPS Graph API e HTTPS form/Twilio foram confirmados no código/configuração. TLS externo, HA e topologia produtiva não foram presumidos.

## Fluxos

Web autenticado; token e operações API; scheduler → comando → fila → job → canais; alteração de status → listeners.

## C4

O catálogo está pronto para os níveis 1, 2 e 3; os diagramas oficiais não são produzidos no Passo 17.

## Atualização — Passo 18

O C4 Nível 1 foi materializado em `docs/c4/horalis-c1.puml`. O contexto aprovado é: Horalis como sistema em escopo; usuário da clínica e paciente como atores; consumidor externo da API, WhatsApp Cloud, Twilio SMS, armazenamento S3 compatível e Sentry opcional como sistemas externos. As relações e seus protocolos estão detalhados no [catálogo de contexto C4](catalogo-de-contexto-c4.md) e na [matriz de rastreabilidade C4](../evidencias/matriz-de-rastreabilidade-c4-n1.md).

A renderização remota foi validada visualmente. A validação local por `java -jar plantuml.jar` não foi executada por indisponibilidade de Java/Docker; essa limitação não foi convertida em evidência de produção.
