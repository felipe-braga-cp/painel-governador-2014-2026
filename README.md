# Base de dados — Painel de candidaturas a governador no Brasil (2014-2026)

[![DOI](https://zenodo.org/badge/DOI/PENDENTE.svg)](#)

Produto do projeto **"Promessas sem lastro: seleção eleitoral e verificabilidade nos
planos de governo estaduais (2014-2026)"** (Felipe Rodrigues Braga; Luiz Felipe
Bezerra Lopes).

> O selo de DOI acima será atualizado assim que o Zenodo gerar o identificador
> definitivo a partir da primeira *release* deste repositório.

## Arquivos

- `painel_governador_2014_2026.csv` — base completa, 825 linhas, formato aberto (UTF-8, separador vírgula). Use este arquivo para análise em R, Python, Stata ou qualquer outro software.
- `painel_governador_2014_2026.xlsx` — mesma base, com duas abas adicionais:
  - **Dicionário de Variáveis**: descrição de cada coluna, tipo e valores possíveis.
  - **Notas Metodológicas**: fonte dos dados, unidade de observação, como o Índice de Base Empírica (IBE) foi calculado, e como citar.

## Unidade de observação

Uma candidatura a governador, em uma das 27 unidades federativas, em um dos quatro
ciclos eleitorais (2014, 2018, 2022, 2026). 825 candidaturas no total.

## Fonte primária

Portal de Dados Abertos do Tribunal Superior Eleitoral (TSE): bases de candidatos,
de resultados eleitorais e os PDFs dos planos de governo, cruzados pelo identificador
único do candidato (`SQ_CANDIDATO`).

## Variável principal

`INDICE_BASE_EMPIRICA` — o Índice de Base Empírica (IBE), de 0 a 100: proporção de
frases de proposta, no plano de governo, apoiadas em diagnóstico numérico, efeito
mensurável projetado ou referência a evidência externa. Metodologia completa de
cálculo e validação (kappa de Cohen) na seção 4 do artigo associado a este produto.

## Dados ausentes

825 candidaturas no total; 779 têm texto de proposta efetivamente extraível.
As 46 restantes: 43 não tiveram documento entregue à Justiça Eleitoral, e 3 têm
documento entregue mas sem texto recuperável mesmo após OCR (RN, MG e TO, todas de
2022). Nesses 46 casos, as colunas de índice ficam vazias (dado ausente, não zero).

## Privacidade

Este dataset foi derivado de registros públicos do TSE. O CPF do candidato (também
público no registro de candidatura) foi deliberadamente removido desta distribuição
como prática de minimização de dados; o identificador único `SQ_CANDIDATO` (também do
próprio TSE) permanece suficiente para replicação e junção com as bases originais.

## Licença

CC BY 4.0 — compatível com a natureza pública dos dados de origem do TSE. Veja o
arquivo [`LICENSE`](LICENSE).

## Como citar

Veja [`CITATION.cff`](CITATION.cff), ou use o botão "Cite this repository" no GitHub.

Braga, Felipe Rodrigues; Lopes, Luiz Felipe Bezerra. *Base de dados — Painel de
candidaturas a governador no Brasil (2014-2026)*. Zenodo, 2026.
DOI: [a definir após a primeira release].

## Produtos relacionados

Este dataset é um dos seis produtos do projeto "Promessas sem lastro". Os demais
(Índice, Dashboard, Artigo de opinião, Artigo, Policy paper) estão reunidos no
projeto do OSF: https://osf.io/vqh62
