# Limitações da avaliação externa — Passo 27

## Limitações observadas

1. A avaliação foi executada em clone local independente do candidato, pois `origin/main` do fork remoto ainda apontava para `e40f1b7`, não para `5450681…`.
2. O clone local comprova a reprodutibilidade da referência candidata, mas não comprova sua disponibilidade pública no GitHub.
3. Java não está instalado e o Docker não possui daemon funcional; por isso o comando oficial PlantUML não foi executado.
4. A renderização remota anterior não foi reutilizada como substituto da compilação local.
5. A lista oculta do avaliador não está disponível; nenhuma cobertura exata foi declarada.
6. A execução da aplicação não foi realizada, pois não é requisito obrigatório do fluxo recuperado.

## O que não constitui limitação

- O clone não é shallow.
- O clone não usa alternates nem partial clone.
- O histórico Git e o `BASE_COMMIT` estão acessíveis.
- Os arquivos protegidos não apresentam diferenças contra o baseline.
- O candidato avaliado foi identificado inequivocamente.

## Consequência

O status desta etapa é `INCOMPLETO`/`BLOQUEADO`, não `REPROVADO`: os bloqueios são de ambiente e disponibilidade remota, enquanto as verificações possíveis não encontraram falha de conteúdo corrigível.
