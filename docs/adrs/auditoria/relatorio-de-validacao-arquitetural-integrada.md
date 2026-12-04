# Relatório de validação arquitetural integrada — Passo 21

## 1. Baseline

Auditoria iniciada em `bbca0d261f5c06b3534f35b15cdc84b934f693e0`, branch `main`, repositório não raso e árvore limpa. `BASE_COMMIT=683762ff17c93179b597bb06c703a80d82d82d06`; `HEAD_COMMIT` arquitetural `89ba715711ffdee5c84a49b252d315845ce307cb`. Baseline dos arquivos: HLD `cefddbc2bba1dd8dac29c1a02bc286d67b42143d`; C1 `ea390c8604a9b695e425656fbc326b1be0a53b9e`; C2 pré-correção `56e34d84c11b0249464dd28829b78488f9e8db49`; C3 `2b881006520525afaaabbddca895a4261d5a6b38`. Após a correção, o hash do C2 passou a `a2a0c0e56738cf2464c726bb4079d132e3b28d32`.

## 2. Método

Foram comparadas sete perspectivas: código→documentação; documentação→código; C1→C2; C2→C3; HLD→C4; ADRs→arquitetura atual; e reprodutibilidade técnica. A comparação não se limitou à concordância textual: rotas, Compose, Dockerfile, configurações, controllers, models, serviços, jobs, eventos, listeners, comandos e testes foram confrontados com HLD e diagramas.

## 3. Não conformidade encontrada e correção

Foi encontrada uma inconsistência de fronteira: o C1 e o C3 tratavam S3 como dependência externa, enquanto o C2 o colocava dentro de `System_Boundary(horalis)`. O HLD também o descreve como serviço de runtime confirmado no Compose, mas não como propriedade produtiva da Horalis.

Correção aplicada: `s3` foi alterado para `ContainerDb_Ext` no C2. O inventário de sete serviços/containers foi preservado, mas a fronteira ficou consistente entre os três níveis. O C2 foi renderizado novamente e o C1, C2 e C3 foram reprocessados remotamente.

## 4. Resultado integrado

Horalis mantém identidade e fronteira coerentes. O C1 apresenta o sistema; o C2 expande em sete containers, com seis internos e S3 externo; o C3 expande exclusivamente `app` em dez componentes. Atores chegam por Nginx/entrada; worker e scheduler permanecem containers separados; PostgreSQL, Redis, S3, WhatsApp, Twilio e Sentry mantêm suas classificações e ressalvas.

As dez seções do HLD foram revisadas. Web/API, persistência, filas, anexos, tenancy, segurança, eventos, observabilidade, escalabilidade e riscos estão representados sem garantias produtivas indevidas. ADR-002, schema por clínica e experimento Meilisearch não aparecem como mecanismos atuais.

## 5. Validação técnica

Java não está instalado; o JAR PlantUML foi localizado em ambiente temporário, mas não pode ser executado. O daemon Docker também está indisponível. Portanto, os comandos individuais e globais obrigatórios permanecem BLOCKED localmente. Como verificação complementar, Kroki/PlantUML processou C1, C2 e C3 com HTTP 200; as imagens do C2 corrigido e C3 foram inspecionadas visualmente.

## 6. Parecer

A consistência semântica integrada foi alcançada após uma correção de fronteira. A reprodução local obrigatória não foi possível. A Entrega 5 permanece **INCOMPLETA**, sem homologação final, até que Java/PlantUML ou Docker permitam executar os comandos previstos pelo desafio.
