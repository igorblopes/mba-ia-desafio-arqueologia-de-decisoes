# INV-COD-001 — Monólito Laravel e Blade

| Campo | Registro |
|---|---|
| Candidato | DEC-CAND-001 |
| Grupo | GRP-GIT-001 |
| Janela | 2019-04-01 |
| Estado anterior | `c5c258b` — skeleton Laravel; referência root, sem estado anterior do produto |
| Estado posterior | `92b00f0` — remoção do frontend do skeleton |
| Estado BASE | `683762f` — `resources/views/` e `public/css/painel.css` permanecem; não há `package.json` |

## Comparação técnica

`92b00f0` remove `package.json`, `resources/js`, `resources/sass`, `webpack.mix.js` e assets de exemplo. O código histórico passa a depender das views Blade e do CSS servido pelo diretório público. Isso comprova a remoção do pipeline frontend inicial, não uma decisão sobre todo o futuro frontend.

## Componentes e consequência demonstrável

- A camada de apresentação server-rendered fica em `resources/views/`.
- Não há evidência nesse commit de SPA, bundler ou cliente JavaScript substituto.
- A consequência demonstrável é estrutural: o skeleton frontend deixou de fazer parte da árvore.

## Limitações

A ata de kickoff fornece a motivação; o diff sozinho não prova prazo, experiência ou simplicidade como causa.

## Evidências

- EV-COD-001: `92b00f0`, diff dos nove arquivos removidos.
- EV-COD-002: `683762f`, presença de `resources/views/` e ausência dos artefatos removidos.
