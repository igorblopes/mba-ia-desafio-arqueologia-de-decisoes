# Relatório de elaboração e validação do C4 Nível 2

## 1. Referência e escopo

O diagrama foi elaborado a partir do HLD validado, do C4 Nível 1, do código/configuração no `HEAD_COMMIT=89ba715711ffdee5c84a49b252d315845ce307cb` e do Compose versionado. O HEAD da elaboração é `f0b28acc9cb2e390e84751b44db5ea33f590e890`; a diferença fora da documentação arquitetural é vazia.

O único novo diagrama é `docs/c4/horalis-c2.puml`. O C4 Nível 3 não foi produzido.

## 2. Modelo resultante

Foram confirmados sete containers: proxy Nginx; aplicação web/API Laravel/PHP-FPM; worker Laravel; scheduler Laravel; PostgreSQL; Redis; e armazenamento S3 compatível/S3Mock. A aplicação web e a API permanecem no mesmo container executável. Worker e scheduler são processos separados no Compose, mas compartilham a imagem e o código da aplicação.

## 3. Relações

Os atores e o consumidor externo entram pelo Nginx; Nginx usa FastCGI com a aplicação; a aplicação usa PostgreSQL, Redis e S3; scheduler e worker usam Redis; worker chama WhatsApp e Twilio; aplicação envia telemetria condicional ao Sentry. As direções e protocolos estão na matriz de rastreabilidade.

## 4. Consistência e auditoria adversarial

Foram excluídos controllers, models, jobs individuais, volumes, bibliotecas, mobile não versionado e mecanismos históricos obsoletos. Não foram inventados brokers, caches, workers adicionais, réplicas, APIs ou topologias produtivas. O S3 é apresentado como serviço/container externo da topologia Compose/HLD, com a ressalva de que sua gestão produtiva não é comprovada.

## 5. Validação

A contagem estrutural foi conferida: 7 containers, 2 atores, 4 sistemas externos e 12 relações. A renderização remota via Kroki/PlantUML retornou HTTP 200 para o C2 e para a regressão do C1; as imagens foram inspecionadas visualmente. Java não está instalado e o daemon Docker não está disponível, portanto a execução local obrigatória permanece bloqueada.

## 6. Continuidade para o C4 Nível 3

O container `app` foi selecionado para expansão. Os componentes candidatos são entrada web/API, autenticação/tenancy, agenda/disponibilidade, persistência, lembretes, anexos, segurança de dados, eventos, operação e observabilidade. A expansão deve preservar as relações externas e não transformar worker/scheduler em componentes do `app` sem evidência adicional.

## 7. Parecer

O C4 Nível 2 está semanticamente elaborado, rastreado e visualmente validado por renderização remota. Após a auditoria integrada, a fronteira do S3 foi corrigida e o diagrama foi re-renderizado. O Passo 19 permanece **INCOMPLETO** porque os critérios exigem a execução local do PlantUML ou Docker, impossibilitada neste ambiente.
