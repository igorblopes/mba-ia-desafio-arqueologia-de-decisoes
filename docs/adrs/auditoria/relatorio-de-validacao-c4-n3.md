# Relatório de elaboração e validação do C4 Nível 3

## 1. Escopo e referência

O container `app` do C4 Nível 2 foi expandido em `docs/c4/horalis-c3.puml`. A modelagem usa o código no `HEAD_COMMIT=89ba715711ffdee5c84a49b252d315845ce307cb`, `BASE_COMMIT=683762ff17c93179b597bb06c703a80d82d82d06` e HEAD da elaboração `3489fdb75ad687303eb4f6656315e1ae11fe6549`.

## 2. Componentes

Foram confirmados e representados dez componentes: Entrada web/API; Autenticação e tenancy; Agenda e disponibilidade; Persistência e domínio; Lembretes; Anexos; Segurança de dados; Eventos de domínio; Operação; e Observabilidade. O agrupamento foi fundamentado por responsabilidades, pontos de entrada, arquivos associados e dependências observadas.

## 3. Dependências e fluxos

As requisições chegam ao componente de entrada por Nginx. A entrada aplica autenticação/tenancy e coordena agenda, persistência e anexos. Agenda dispara eventos; persistência usa PostgreSQL; anexos usam S3; scheduler/worker acionam o componente de lembretes, que usa Redis e chama WhatsApp/Twilio. Logs e erros passam pelo componente de observabilidade e Sentry condicional.

## 4. Auditoria adversarial

Não foram representados componentes para cada classe, controller, model, job, migration, view ou biblioteca. Worker e scheduler permanecem containers externos; PostgreSQL, Redis e S3 permanecem armazenamentos externos ao container expandido. Não foram inventados repositórios, camadas, adaptadores ou padrões arquiteturais.

## 5. Validação

A renderização remota do C1, C2 e C3 retornou HTTP 200. A imagem do C3 foi inspecionada visualmente. Java não está instalado e o daemon Docker não está disponível, portanto a validação sintática/local e o comando global obrigatório não puderam ser executados.

## 6. Preparação para o Passo 21

Os três diagramas, o HLD, seus catálogos, matrizes e relatórios estão disponíveis para validação integrada. O Passo 21 deverá reexecutar a validação sintática em ambiente habilitado, verificar a continuidade C1→C2→C3, conferir o HLD e avaliar as relações de forma integrada.

## 7. Parecer

O C4 Nível 3 está semanticamente elaborado, rastreado e visualmente validado remotamente. O Passo 20 permanece **INCOMPLETO** porque os comandos locais/global obrigatórios não puderam ser executados.
