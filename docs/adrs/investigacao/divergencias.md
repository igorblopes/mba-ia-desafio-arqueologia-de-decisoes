# Divergências documentais

> Atualização corretiva: este documento preserva o resultado histórico da etapa. Para o estado corrigido (10 relações, link ADR-008, alternativas/divergência e PlantUML exit 0), prevalece a [revalidação dos gaps](../auditoria/revalidacao-dos-gaps.md). Nenhuma aprovação anterior substitui essa reexecução.

| ID | Candidato | Afirmações/fontes | Fonte adotada | Justificativa | Situação |
|---|---|---|---|---|---|
| DIV-001 | DEC-CAND-009 | Ata 2022-05-20 diz que economia não foi motivo; Slack #geral 2023-10-17 relata economia | Nenhuma definitiva | Ata é contemporânea; Slack é retrospectivo. Preservar ambas e confirmar decisão/implementação | Pendente |
| DIV-002 | DEC-CAND-002/009 | Documento 2019 descreve schema por clínica; ata 2022 escolhe schema único | Ambas em momentos distintos | Pode ser evolução, não contradição; Git deve confirmar transição | Pendente |
| DIV-003 | DEC-CAND-009/010 | E-mail condiciona unificação à conversão; ata diz que falta confirmar execução | Nenhuma definitiva | Fontes prescrevem condição, mas não comprovam conclusão | Pendente |
| DIV-004 | DEC-CAND-003 | Arquitetura 2019 descreve lembrete síncrono; Slack 2020 descreve fila | Ambas em momentos distintos | Provável mudança temporal; confirmar commits | Pendente |

## Atualização após engenharia reversa

| ID | Situação técnica | Resultado |
|---|---|---|
| DIV-001 | Pendente documental | Código confirma unificação, mas não a motivação econômica; ambas as fontes permanecem |
| DIV-002 | Esclarecida tecnicamente | Não é contradição temporal: schema por clínica foi substituído por tenant_id |
| DIV-003 | Pendente operacional | Há comando de conversão/cópia e testes, mas execução e completude em produção não são comprovadas |
| DIV-004 | Esclarecida tecnicamente | Histórico mostra mudança de comando síncrono para job/worker; código não prova toda a motivação |

## Resultado da auditoria epistemológica — Passo 12

DIV-001 e DIV-003 permanecem pendentes por ausência de evidência definitiva sobre motivação econômica e execução completa da conversão. DIV-002 e DIV-004 permanecem registradas como divergências históricas esclarecidas tecnicamente, sem serem apagadas.

## Divergências entre ADRs e HEAD — Passo 15

- ADR-002 está `Superseded`; o HEAD não contém o mecanismo por schema como arquitetura ativa e usa `tenant_id`/escopo global.
- ADR-007 e ADR-008 são observáveis em Compose/configuração, mas o HEAD não comprova produção.
- ADR-011 possui código de WhatsApp/fallback, porém os drivers padrão do `.env.example` são `log`; entrega externa permanece desconhecida.
- ADR-006 possui Sanctum e tokens, mas não há política efetiva de revogação/expiração demonstrada.

## Auditoria de contexto C4 — Passo 18

Nenhuma nova divergência factual foi criada. O diagrama preserva as limitações já registradas: o consumidor móvel não está no repositório, S3/WhatsApp/Twilio/Sentry dependem de configuração e a topologia produtiva não é inferida a partir do Compose. A tentativa remota inicial com URL mal codificada foi descartada como falha de ferramenta, não como evidência sobre a arquitetura; a renderização foi repetida por endpoint que aceita o texto PlantUML diretamente.

## Auditoria de containers C4 — Passo 19

Nenhuma nova divergência factual foi criada. A única ressalva de modelagem é a natureza do S3: o Compose confirma `adobe/s3mock` como serviço da topologia de referência, enquanto a produção e a propriedade operacional do armazenamento permanecem desconhecidas. O C4 N2 registra essa distinção sem inferir implantação produtiva.

## Auditoria de componentes C4 — Passo 20

Nenhuma nova divergência factual foi criada. A fronteira de componentes segue a organização observável do código; a ausência de uma camada formal, repositórios dedicados ou separação arquitetural adicional foi preservada como fato do as-is, não corrigida por idealização.

## Auditoria integrada — Passo 21

Foi identificada e corrigida a divergência de fronteira do S3 entre C1/C3 e C2. Após a correção para `ContainerDb_Ext` no C2, não permanecem divergências semânticas relevantes entre os níveis. Permanecem apenas limitações já conhecidas sobre topologia produtiva e ownership do S3.
