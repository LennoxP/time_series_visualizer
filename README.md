# 📊 Page View Time Series Visualizer

Este projeto faz parte do currículo de Ciência de Dados do [freeCodeCamp](https://www.freecodecamp.org/), com o objetivo de praticar a visualização de dados de séries temporais utilizando as bibliotecas **Pandas**, **Matplotlib** e **Seaborn**.

## 🧠 Objetivo

Visualizar dados de tráfego diário do fórum da freeCodeCamp entre **2016-05-09 e 2019-12-03**. As visualizações ajudam a identificar padrões, tendências sazonais e comportamentos de longo prazo.

---

## 📁 Dataset

- Arquivo: `fcc-forum-pageviews.csv`
- Colunas:
  - `date` (índice): Data do registro
  - `value`: Quantidade de visualizações de página naquele dia

---

## 📌 Etapas do Projeto

### 1. 📥 Importação e Limpeza de Dados

- Carregar os dados com `pandas.read_csv`, definindo `date` como índice.
- Remover os 2.5% maiores e menores valores para reduzir o impacto de outliers extremos.

---

### 2. 📈 Linha Temporal (Line Plot)

- Função: `draw_line_plot()`
- Ferramenta: `Matplotlib`
- Objetivo: Mostrar a evolução diária de visualizações.
- Características:
  - Eixo X: Datas
  - Eixo Y: Visualizações
  - Título: `Daily freeCodeCamp Forum Page Views 5/2016-12/2019`

---

### 3. 📊 Gráfico de Barras (Bar Plot)

- Função: `draw_bar_plot()`
- Ferramenta: `Seaborn`
- Objetivo: Visualizar a média de visualizações por mês e por ano.
- Características:
  - Agrupamento: Média por mês, separada por ano
  - Eixo X: Anos
  - Eixo Y: Média de visualizações diárias
  - Legenda: Meses (Jan a Dec)
  - Título da legenda: `Months`

---

### 4. 🧱 Box Plots

- Função: `draw_box_plot()`
- Ferramenta: `Seaborn`
- Objetivo: Analisar distribuição e sazonalidade.
- Dois gráficos lado a lado:
  - **Year-wise Box Plot (Trend)**: Distribuição por ano
  - **Month-wise Box Plot (Seasonality)**: Distribuição por mês (ordem cronológica)

---

## 🧪 Testes

- Os testes automatizados estão no arquivo `test_module.py`
- Eles são importados em `main.py` para facilitar a execução durante o desenvolvimento.

---

## 🛠️ Requisitos

Você pode instalar os pacotes necessários com:

```bash
pip install matplotlib pandas seaborn

