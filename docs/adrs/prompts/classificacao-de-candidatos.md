# Classificação de candidatos

Papel: Analista arquitetural

Objetivo: Aplicar os 3 Es e distinguir decisão de alteração local.

Contexto: consultar instruções compartilhadas, contexto persistente, metodologia e estado. BASE_COMMIT={{BASE_COMMIT}}; sessão={{SESSAO_ID}}.

Entradas: candidato={{CANDIDATO_ID}}; evidências={{EVIDENCIAS}}.

Regras: não inventar evidências, hashes, caminhos, datas, motivos ou alternativas. Separar trecho original de interpretação. Usar Needs Input para lacunas. Registrar divergências e limitações. Não alterar fontes.

Atividades:
1. Confirmar escopo e estado.
2. Consultar entradas originais.
3. Registrar evidências com localização.
4. Classificar afirmações.
5. Atualizar somente o artefato autorizado.
6. Relatar pendências e revisão humana.

Saída: SIM/NÃO/INDETERMINADO para cada E, classificação e justificativa.
