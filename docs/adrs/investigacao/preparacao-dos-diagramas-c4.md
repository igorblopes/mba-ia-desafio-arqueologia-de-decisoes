# Preparação dos diagramas C4 a partir do HEAD

## Nível 1 — Contexto

| Elemento | Tipo | Relação | Evidências |
|---|---|---|---|
| Horalis | Sistema em escopo | Oferece painel e API de agendamento | EV-HEAD-001, 012, 013 |
| Usuário de clínica | Ator | Acessa painel web autenticado | EV-HEAD-013, 015 |
| Paciente/consumidor externo | Ator/sistema externo | Usa token e API v1 | EV-HEAD-012, 014, 029 |
| WhatsApp Cloud | Sistema externo | Envia templates via Graph API | EV-HEAD-019, 020 |
| Twilio SMS | Sistema externo | Envia SMS via HTTP Basic Auth | EV-HEAD-019, 020 |
| S3 compatível | Sistema externo/infraestrutura | Armazena anexos e fornece URLs | EV-HEAD-017 |
| Sentry | Sistema externo opcional | Recebe erros quando DSN está configurado | EV-HEAD-023 |

## Nível 2 — Containers arquiteturais

| Container | Tecnologia | Relações |
|---|---|---|
| Aplicação web/API | Laravel 10, PHP-FPM 8.2 | Nginx, PostgreSQL, Redis, S3, externos |
| Worker | Processo `queue:work` no mesmo app image | Redis, aplicação/domínio, provedores |
| Scheduler | Processo `schedule:work` no mesmo app image | Aplicação e Redis |
| Nginx | Nginx Alpine | Browser/cliente → PHP-FPM |
| PostgreSQL | PostgreSQL 16 | Aplicação via PDO |
| Redis | Redis 7 | Sessões, cache e filas |
| S3 | Adobe S3Mock 4.7 no Compose; interface S3 | Aplicação via Flysystem |

## Nível 3 — Componentes do container Aplicação

Controllers/rotas, middleware de autenticação e tenancy, modelos Eloquent/migrations, `Disponibilidade`, componentes de lembrete, `ArmazenamentoAnexos`, `HashCpf`, eventos/listeners e comandos Artisan são os componentes candidatos. O agrupamento é lógico; classes individuais não são tratadas automaticamente como containers C4.

## Relações e limitações

Protocolos identificados: HTTP/JSON, HTTP Graph API, HTTP form-encoded Twilio, PDO PostgreSQL, Redis, Flysystem S3 e FastCGI Nginx→PHP-FPM. A topologia de produção, autoscaling, observabilidade efetiva e implementação do consumidor mobile permanecem desconhecidas.

## Resultado da auditoria do HLD — Passo 17

Os elementos de contexto, containers e componentes foram validados contra o HLD corrigido. Não houve omissão de container ou relação arquitetural; a produção dos diagramas oficiais permanece reservada ao Passo 18.

## Resultado do Passo 18 — C4 Nível 1

O diagrama oficial foi produzido em [`docs/c4/horalis-c1.puml`](../../c4/horalis-c1.puml), usando `!include <C4/C4_Context>` e mantendo o limite de escopo no nível de contexto. O catálogo resultante contém um sistema em escopo, dois atores, cinco sistemas externos e sete relações direcionadas.

O render remoto via Kroki/PlantUML foi concluído com sucesso e a saída PNG foi inspecionada visualmente. A execução local do comando PlantUML exigido permanece bloqueada porque Java não está instalado e o daemon Docker não está disponível. C2 e C3 não foram criados neste passo.

## Resultado do Passo 19 — C4 Nível 2

O diagrama [`docs/c4/horalis-c2.puml`](../../c4/horalis-c2.puml) expande Horalis em sete containers confirmados no HEAD: Nginx, aplicação web/API, worker, scheduler, PostgreSQL, Redis e armazenamento S3/S3Mock. O inventário completo está no [catálogo de containers](catalogo-de-containers-c4.md).

O container `app` foi selecionado para o C4 Nível 3. A validação remota e a inspeção visual passaram; a validação local segue bloqueada por Java/Docker indisponíveis. O C4 Nível 3 não foi produzido.

## Resultado do Passo 20 — C4 Nível 3

O diagrama [`docs/c4/horalis-c3.puml`](../../c4/horalis-c3.puml) expande exclusivamente o container `app` e representa dez componentes confirmados por código. Os demais containers do C2 permanecem externos à fronteira expandida.

A renderização remota dos três níveis passou e o C3 foi inspecionado visualmente. A validação local e o comando global PlantUML continuam bloqueados pela ausência de Java e do daemon Docker. A validação integrada foi reservada ao Passo 21.

## Resultado do Passo 21 — Validação integrada

A auditoria integrada identificou e corrigiu uma inconsistência de fronteira: o S3 foi movido para fora de `System_Boundary(horalis)` no C2, como `ContainerDb_Ext`, mantendo continuidade com C1/C3 e com a ressalva do HLD sobre Compose versus produção. Os três diagramas foram re-renderizados remotamente após a correção.
