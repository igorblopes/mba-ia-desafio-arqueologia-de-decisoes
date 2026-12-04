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

## Atualização — Passo 19

O catálogo de containers C4 foi consolidado em [catalogo-de-containers-c4.md](catalogo-de-containers-c4.md). Os sete containers confirmados no HEAD são Nginx, aplicação web/API, worker, scheduler, PostgreSQL, Redis e S3/S3Mock. O worker e o scheduler são unidades de execução separadas no Compose, embora compartilhem imagem e código com a aplicação.

O container principal para expansão no Nível 3 é `app`. Controllers, models, jobs individuais, volumes e bibliotecas foram mantidos fora do nível de containers.

## Atualização — Passo 20

O catálogo de componentes C4 foi consolidado em [catalogo-de-componentes-c4.md](catalogo-de-componentes-c4.md), com dez componentes no container `app`: entrada web/API; autenticação/tenancy; agenda/disponibilidade; persistência/domínio; lembretes; anexos; segurança de dados; eventos; operação; observabilidade.

O C4 Nível 3 não transforma worker, scheduler, bancos, jobs individuais ou classes em componentes do `app`. A validação integrada dos três níveis permanece reservada ao Passo 21.

## Resultado da auditoria integrada — Passo 21

O S3 permanece no inventário de sete serviços/containers do HLD, mas é uma dependência externa à fronteira da Horalis nos diagramas C1, C2 e C3. Essa correção eliminou a única inconsistência semântica de fronteira encontrada na auditoria integrada.
