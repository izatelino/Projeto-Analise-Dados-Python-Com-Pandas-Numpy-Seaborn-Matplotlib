# Análise de Vendas com Python

Projeto de análise exploratória de dados e criação de gráficos a partir de um conjunto de dados de vendas de uma empresa, desenvolvido no Google Colab com Pandas, NumPy, Matplotlib e Seaborn.

> Sobre o projeto: este é um projeto de estudo pessoal. Aprendi tudo sozinha, em casa, movida pelo meu interesse na área de dados. O objetivo foi praticar o ciclo completo de uma análise: importar, limpar, explorar, transformar, visualizar e tirar conclusões.


## Objetivos

- Praticar a leitura e a inspeção de um dataset real em formato CSV
- Tratar e converter tipos de dados (preços em formato brasileiro, datas)
- Aplicar filtros, agrupamentos e estatísticas descritivas
- Criar novas colunas a partir de regras de negócio (classificação de clientes)
- Construir visualizações para responder perguntas de negócio


## Tecnologias utilizadas

| Ferramenta | Para que usei |
|---|---|
| Python 3 | Linguagem principal |
| Google Colab | Ambiente de desenvolvimento (notebook na nuvem) |
| Pandas | Manipulação e análise dos dados (DataFrame) |
| NumPy | Operações numéricas e criação de colunas condicionais (`np.where`) |
| Matplotlib | Gráficos básicos e personalização |
| Seaborn | Gráficos estatísticos |


## Estrutura do repositório

```
├── Projeto_Dados.ipynb              # Notebook com toda a análise
├── dados_venda_empresa1_csv.csv     # Base de dados utilizada
└── README.md
```


## Sobre a base de dados

A base contém 200 registros de vendas, de dezembro/2024 a junho/2025, com 14 colunas:

| Coluna | Descrição |
|---|---|
| `data_venda` | Data da venda |
| `nome_cliente` | Nome do cliente |
| `estado` | Estado (UF) da venda: BA, MG, PE, PR, RJ, RS e SP |
| `nome_produto` | Produto vendido (25 produtos diferentes) |
| `categoria` | Alimentos, Brinquedos, Eletrônicos, Móveis ou Vestuário |
| `quantidade` | Quantidade vendida |
| `preco_unitario` | Preço por unidade (no formato brasileiro, ex.: `1.610,73`) |
| `total_venda` | Valor total da venda (`quantidade × preco_unitario`) |
| `quantidade_estoque` | Quantidade disponível em estoque |
| `localizacao_estoque` | Código de localização no estoque |
| `ano`, `mes`, `dia`, `dia da semana` | Informações extraídas da data |


## Etapas da análise

### 1. Importação e inspeção
- Importação das bibliotecas e do arquivo CSV (via montagem do Google Drive ou upload direto no Colab)
- Visualização das primeiras linhas (`head`), dimensões (`shape`) e nomes das colunas
- Verificação de valores nulos (`isnull().sum()`) e valores zerados nas colunas numéricas
- Resumo estatístico com `describe()`

### 2. Operações básicas
- Soma, multiplicação e média de colunas
- Cálculo do `total_venda` a partir de quantidade × preço unitário

### 3. Filtros e agrupamentos
- Filtro combinado (ex.: categoria *Eletrônicos* com quantidade menor que 10)
- `groupby` por categoria com média, soma, máximo e mínimo (`agg`)

### 4. Limpeza e transformação
- Correção do campo `preco_unitario`: remoção do ponto de milhar, troca da vírgula decimal por ponto e conversão para `float` com `pd.to_numeric`
- Conversão de `data_venda` para `datetime` e extração de ano, mês, dia e dia da semana
- Criação da coluna **`STATUS`** com `np.where`: vendas acima de R$ 10.000 → `VIP`; demais → `NAO VIP`

### 5. Visualizações
- Gráficos de barras (vertical e horizontal)
- Histogramas da distribuição dos valores de venda
- Gráficos de pizza (categorias e VIP × não VIP)
- Gráfico de dispersão (dia da semana × total de venda)
- Boxplots por dia da semana e por mês
- Barras empilhadas por status e categoria

### 6. Análise de oportunidades
- Total e média das vendas
- Categoria com maior faturamento
- Maior venda individual
- Desempenho por dia da semana e por mês
- Comparação entre clientes VIP e não VIP


## Alguns resultados

Números obtidos ao rodar a análise sobre a base:

- Faturamento total: ≈ R$ 1.682.529,38
- Ticket médio por venda: ≈ R$ 8.412,65
- Categoria que mais faturou: Alimentos (≈ R$ 378.777), seguida de Vestuário (≈ R$ 363.675)
- Categoria com mais vendas registradas: Brinquedos (44 vendas)
- Vendas VIP (acima de R$ 10.000): 73 de 200 vendas (36,5%), responsáveis por ≈ R$ 1,18 milhão, cerca de 70% do faturamento total
- Ticket médio VIP: ≈ R$ 16.191, contra ≈ R$ 3.941 das demais vendas

> Esses valores vêm de uma base de 200 linhas e de uma regra de classificação definida por mim (limite de R$ 10.000), então servem como exercício e não como conclusão de negócio.


## Como executar

1. Abra o arquivo `Projeto_Dados.ipynb` no [Google Colab](https://colab.research.google.com/) (*Arquivo → Fazer upload de notebook*).
2. Faça o upload do arquivo `dados_venda_empresa1_csv.csv` para o Colab (ou monte o Google Drive).
3. Ajuste o nome do arquivo na célula de leitura, se necessário:
   ```python
   df = pd.read_csv('dados_venda_empresa1_csv.csv')
   ```
4. Execute as células em ordem (*Ambiente de execução → Executar tudo*).

Para rodar localmente:

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Projeto_Dados.ipynb
```

> Observação: as células `from google.colab import drive` e `files.upload()` só funcionam dentro do Google Colab.
 

## Próximos passos

- [ ] Usar o Seaborn de forma mais ampla (heatmaps, `barplot`, `boxplot` estilizados)
- [ ] Analisar vendas por estado
- [ ] Cruzar vendas com o estoque para identificar produtos com risco de falta
- [ ] Adicionar rótulos, títulos e paletas de cores consistentes em todos os gráficos
- [ ] Explorar tendências ao longo do tempo (série temporal mensal)


## O que aprendi

- Ler e inspecionar dados com Pandas
- Tratar formatos numéricos e de data
- Criar colunas derivadas e segmentações
- Agrupar dados e extrair estatísticas
- Escolher o gráfico certo para cada pergunta
- Documentar o raciocínio com comentários e seções no notebook


## Autora

Projeto desenvolvido por Izabela Telino como parte dos meus estudos autodidatas em análise de dados.
