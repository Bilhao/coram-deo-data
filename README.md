# Coram Deo — Repositório de Dados (`coram-deo-data`)

Repositório centralizado e versionado de bases de dados e mídia do aplicativo **Coram Deo** (`Bilhao/Coram-Deo`), permitindo atualizações leves e estáveis sem inflar o repositório principal nem misturar assets com releases de APK.

## Estrutura

- `manifest.json` — índice raiz dos módulos disponíveis.
- `liturgia/` — **Lecionário Perpétuo** (`lecionario_br.db.gz` e `lecionario_pt.db.gz` cobrindo Ciclos Dominicais **A, B, C**, Férias **I e II**, Tempos Fortes e Santoral) + pacotes anuais civis (`2026`, `2027`) + `liturgia/manifest.json`.
- `biblias/` — traduções católicas adicionais (`Matos Soares`, `Vulgata Clementina`, `Douay-Rheims`, `Torres Amat`) em `.db.gz` + `biblias/manifest.json`.
- `santos/` — base compactada `santos.db.gz`, manifesto de versão e as 366 imagens em `santos/images/santo_MM_DD.webp`.

## Integridade

Todos os arquivos compactados possuem hash `sha256` e tamanho em bytes registrados nos respectivos arquivos `manifest.json`.
