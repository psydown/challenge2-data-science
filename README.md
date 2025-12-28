# TelecomX — Análise de Evasão (Churn)

Resumo
------
Este repositório contém a análise exploratória, limpeza e relatórios para o desafio TelecomX (análise de churn — evasão de clientes). O trabalho foi realizado em um Jupyter Notebook (`TelecomX_BR.ipynb`) que implementa ETL, EDA (visualizações), análise de correlação e um relatório final com conclusões e recomendações.

Conteúdo do repositório
-----------------------
- `TelecomX_BR.ipynb` — Notebook principal com todo o fluxo: extração, transformação, limpeza, EDA, análise numérica e relatório final.
- `TelecomX_Data.json` — Dados brutos (originais) fornecidos para o desafio.
- `TelecomX_dicionario.md` — Dicionário de dados / descrição das colunas.
- `TelecomX_cleaned.csv` — Arquivo intermediário com dados limpos.
- `TelecomX_cleaned_with_daily.csv` — Versão com coluna `Contas_Diarias` adicionada.
- `TelecomX_standardized.csv` — Versão padronizada com flags binárias e nomes amigáveis.
- `numeric_churn_stats.csv` — Estatísticas por variável numérica agrupadas por `Churn`.
- `corr_matrix.csv`, `corr_with_churn.csv` — Matrizes de correlação e correlação com `Churn_Flag`.
- `figs_numeric_churn/` — Figuras (boxplots, KDE/hist) por variável numérica.
- `figs_corr/` — Figuras relacionadas à análise de correlação.
- `churn_distribution.png`, `churn_by_*.png` — Gráficos categóricos de churn por variável.

Objetivo
--------
Identificar fatores que estão associados à evasão de clientes (churn) e fornecer recomendações acionáveis para reduzir a taxa de churn. O notebook acompanha o caminho desde a ingestão dos dados até as conclusões e sugestões de próximos passos (modelagem preditiva, ações de retenção, etc.).

Instalação e dependências
-------------------------
Recomenda-se criar um ambiente virtual (venv/conda) e instalar as dependências abaixo. Se você já tiver um `requirements.txt`, instale com `pip install -r requirements.txt`. Caso contrário, as dependências essenciais são:

```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn jupyterlab notebook scikit-learn
```

Como usar
---------
1. Abra o notebook:

```bash
jupyter lab    # ou jupyter notebook
```

2. No `TelecomX_BR.ipynb`, execute as células na ordem (ou selecione "Run all"). O notebook carrega os dados (ou lê os CSVs gerados), aplica transformações e salva os artefatos (CSV e PNG) na raiz do projeto e em pastas como `figs_numeric_churn/` e `figs_corr/`.

3. Principais células/etapas dentro do notebook:
- Extração e flatten do JSON
- Verificação e limpeza de inconsistências (strings, NAs, duplicatas)
- Criação de features: `Contas_Diarias`, médias históricas, flags binárias
- Análise descritiva e visualizações categóricas
- Análise numérica por churn (boxplots, KDE, `numeric_churn_stats.csv`)
- Análise de correlação (matriz, heatmap, `corr_with_churn.csv`)
- Relatório final (markdown) com conclusões e recomendações

Saída / Artefatos
-----------------
- `TelecomX_cleaned.csv`, `TelecomX_standardized.csv` — arquivos de dados limpos e padronizados
- `numeric_churn_stats.csv` — estatísticas numéricas por grupo
- `corr_matrix.csv`, `corr_with_churn.csv` — correlações
- PNGs em `figs_numeric_churn/` e `figs_corr/` e gráficos categóricos salvos na raíz

Principais conclusões
---------------------
- Clientes com **tenure curto** (poucos meses) têm maior probabilidade de churn.
- Clientes com **contratos month-to-month** e `PaymentMethod = Electronic Check` mostram churn rate superior.
- `Faturamento_Mensal` e `Contas_Diarias` apresentam correlação positiva com churn (clientes mais caros tendem a churnar mais, especialmente se são novos).

Recomendações (resumo)
----------------------
- Priorizar retenção em clientes com tenure < 12 meses e em contratos `Month-to-month`.
- Oferecer incentivos de adesão inicial ou descontos temporários para reduzir churn precoce.
- Incentivar migração para pagamento automático (reduzir churn em `Electronic Check`).
- Monitorar clientes `Fiber optic` e clientes com alto `Faturamento_Mensal` para ações proativas.

Próximos passos técnicos sugeridos
---------------------------------
- Rodar testes estatísticos para validar significância das diferenças observadas (t-test / Mann–Whitney).
- Construir um pipeline de modelagem: preprocessamento (one-hot / label encoding), balanceamento (se necessário), e treinar modelos (LogisticRegression, RandomForest, XGBoost).
- Gerar relatórios de importância de variáveis (feature importance / SHAP) para priorizar ações.

Notas sobre reprodutibilidade
----------------------------
- O notebook salva artefatos intermediários para acelerar re-execuções (`TelecomX_standardized.csv`). Para reexecutar do zero, garanta que `TelecomX_Data.json` esteja presente na mesma pasta e execute as células de ETL antes das análises.

Contato / Autor
---------------
- Projeto criado como parte do desafio TelecomX.
- Para dúvidas ou alterações, abra uma issue / contacte o autor do repositório.

Licença
-------
Verifique o arquivo de licença do repositório ou selecione uma (ex.: MIT) se necessário.
