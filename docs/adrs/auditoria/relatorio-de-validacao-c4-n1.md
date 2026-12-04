# Relatório de elaboração e validação do C4 Nível 1

## 1. Objetivo e escopo

Representar o contexto as-is da Horalis em C4-PlantUML, exclusivamente no arquivo `docs/c4/horalis-c1.puml`, sem expor containers ou componentes internos.

## 2. Referência arquitetural

O diagrama usa `HEAD_COMMIT=89ba715711ffdee5c84a49b252d315845ce307cb`, `BASE_COMMIT=683762ff17c93179b597bb06c703a80d82d82d06` e branch `main`. O HEAD atual da elaboração foi `c98bd9d1fac78ce91c91aebdffb612098769b42b`; a diferença para o HEAD arquitetural fora de documentação é vazia.

## 3. Estratégia C4-PlantUML

O arquivo usa `!include <C4/C4_Context>`, `Person`, `System`, `System_Ext` e `Rel`. Não há caminhos absolutos, bibliotecas versionadas ou dependências temporárias no repositório.

## 4. Sistema e fronteira

Horalis é o único sistema de interesse e permanece caixa-preta. A fronteira inclui painel/API e capacidades de agendamento; atores e integrações externas ficam fora.

## 5. Atores

Foram representados dois atores comprovados: Usuário da clínica e Paciente. O paciente é descrito apenas pelo uso de autenticação e agendamento via API/cliente; não foi inventada a implementação de aplicativo.

## 6. Sistemas externos

Foram representados cinco sistemas externos pertinentes: consumidor externo da API, WhatsApp Cloud, Twilio SMS, armazenamento S3 compatível e Sentry opcional. Nginx, PostgreSQL, Redis, worker, scheduler e S3Mock não aparecem como contexto externo; pertencem aos níveis internos/operacionais posteriores.

## 7. Relacionamentos e direções

Há sete relações: dois atores e um consumidor externo iniciam interações com Horalis; Horalis solicita mensagens a WhatsApp/Twilio, armazena anexos no S3 e envia telemetria ao Sentry quando configurado. As direções correspondem ao código e às configurações observadas.

## 8. Correspondência HLD/ADRs

O diagrama é consistente com o HLD validado, com `EV-HEAD-001..030`, com ADR-005/006 para API/auth, ADR-008 para S3, ADR-011 para canais e ADR-007 para observabilidade condicional. ADR-002 não é representada como mecanismo atual.

## 9. Validação sintática e renderização

Java não está instalado e o daemon Docker não estava disponível; por isso o comando local obrigatório `java -jar ... -checkonly` não pôde ser executado. A matriz registra esse bloqueio. A validação remota via endpoint POST do Kroki/PlantUML retornou HTTP 200 e gerou PNG; a inspeção visual confirmou a presença e legibilidade do sistema, atores, sistemas externos e relações. Isso é PASS remoto, não aprovação local.

## 10. Auditoria adversarial

Foram procurados elementos internos indevidamente expostos, atores especulativos, integrações históricas, mobile inventado, direções invertidas e relações não sustentadas. Nenhum problema semântico foi identificado.

## 11. Continuidade para C4 Nível 2

O sistema `Horalis`, os dois atores, os cinco sistemas externos e suas relações devem manter identidade no próximo nível. O Nível 2 expandirá Horalis nos containers já catalogados no Passo 15; não deve alterar o significado das interações externas.

## 12. Parecer

Elaboração semântica do C4 Nível 1: concluída. Renderização e inspeção remotas: PASS. Validação técnica local: bloqueada pela ausência de Java/Docker. Como o brief exige a execução local do comando PlantUML ou Docker, o Passo 18 permanece **INCOMPLETO** até essa reexecução em ambiente habilitado.
