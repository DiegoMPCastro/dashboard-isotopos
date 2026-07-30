# Explorador de Isótopos Estáveis

Dashboard de página única para exploração visual de dados de isótopos estáveis
(δ¹³C e δ¹⁵N) e preparação das planilhas de entrada dos pacotes **MixSIAR**,
**simmr** e **SIBER** do R.

O arquivo `index.html` é autocontido: abre com duplo clique, funciona offline e
não depende de servidor, instalação ou conexão. **A planilha é lida e processada
inteiramente dentro do navegador — nada é enviado para nenhum servidor.**

## Como usar

1. Abra a página (ou baixe o `index.html` e abra no navegador).
2. Arraste a planilha de isótopos para a área indicada, ou clique para selecionar.
3. Use os filtros da barra lateral — eles valem para todos os gráficos ao mesmo tempo.

## Colunas esperadas

`Sequencia` · `Ponto` · `Material` · `Indicador` · `Replica` · `Codigo` ·
`Regiao` · `Estacao` · `ID_Taxonomica` · `ID_geral` · `Amount` · `NT` ·
`d15N` · `CT` · `d13C` · `C:N`

A detecção dos nomes ignora maiúsculas, acentos e espaços (`d15N`, `D15N` e
`δ15N` caem no mesmo campo). Colunas ausentes apenas desativam os gráficos que
dependem delas. Formatos aceitos: `.xlsx`, `.xls`, `.csv`, `.tsv`.

## Análises disponíveis

- **Visão geral** — indicadores-resumo, biplot com elipses padrão, composição das amostras
- **Biplot δ¹³C × δ¹⁵N** — elipses de nicho, envoltórios convexos, centróides ± erro,
  regressão, facetas e mapa de centróides
- **Distribuições** — boxplot, violino, densidade, histograma e ridgeline
- **Comparações** — médias ± erro-padrão/desvio/IC 95% e comparação ordenada
- **Relações** — dispersão livre com regressão e matriz de correlação
- **Pontos & matrizes** — matriz de médias por ponto e perfil espacial
- **Estrutura trófica** — escada de δ¹⁵N, posição trófica aproximada e métricas de
  nicho (SEAc, TA, CR, NR)
- **Dados & estatísticas** — descritivas por grupo e tabela completa
- **Preparar para o R** — exportação para MixSIAR, simmr e SIBER

Todos os gráficos têm legenda clicável, tabela equivalente com os mesmos números e
exportação em SVG, PNG e CSV.

## Exportação para o R

A aba **Preparar para o R** gera, a partir do recorte filtrado:

- `mixsiar_mistura.csv`, `mixsiar_fontes.csv`, `mixsiar_tef.csv`
- `simmr_mistura.csv`, `simmr_fontes.csv`, `simmr_tef.csv` (+ concentração, se aplicável)
- `siber_dados.csv` — colunas `iso1`, `iso2`, `group`, `community`
- `analise_isotopos.R` — script pronto para os três pacotes
- `LEIA-ME.txt` — registro do recorte, dos papéis e dos valores de TEF usados

Os CSVs usam ponto decimal e vírgula como separador, prontos para `read.csv()`.
Antes da exportação, um painel de conferência aponta os problemas que costumam
derrubar o modelo: número de fontes em relação aos traçadores, fontes com poucas
réplicas, combinações fonte × fator vazias e consumidores fora do polígono de
mistura corrigido pelo TEF.

## Notas

- Os valores de fracionamento trófico oferecidos como preset são de uso corrente
  na literatura e todos os campos são editáveis. Confira-os na publicação
  original antes de usar em um manuscrito.
- As análises são exploratórias: não há verificação de pressupostos nem correção
  para comparações múltiplas.

## Créditos

Leitura de planilhas por [SheetJS](https://sheetjs.com) (xlsx.js, licença Apache 2.0),
embutida no arquivo. Os gráficos são SVG gerados sem bibliotecas externas.
