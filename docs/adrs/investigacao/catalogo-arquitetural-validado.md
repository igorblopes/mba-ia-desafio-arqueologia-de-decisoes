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
