# 📊 Análise Exploratória de Dados - SINASC Rondônia (2019)

Este projeto apresenta uma análise exploratória de dados utilizando a base do **SINASC (Sistema de Informações sobre Nascidos Vivos)** referente ao estado de Rondônia no ano de 2019. O objetivo principal foi praticar técnicas de agrupamento, agregação, filtragem temporal e visualização de dados em Python.

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Python 3**
* **Pandas:** Manipulação, limpeza, filtragem e agregação de dados (`groupby`, `agg`, `crosstab`).
* **NumPy:** Suporte a operações numéricas.
* **Matplotlib & Seaborn:** Visualização de dados e geração de gráficos.

## 🔍 Principais Análises Realizadas
1. **Perfil Etário dos Pais por Município:** Cálculo da idade média de mães e pais por município de residência, analisando o impacto de valores ausentes (`NaN`) no preenchimento da idade paterna.
2. **Peso Médio dos Recém-Nascidos:** Segmentação do peso médio por sexo e faixa de escolaridade da mãe em uma data específica (`24/10/2019`).
3. **Extremos de Natalidade:**
   * Identificação do município com menor número de nascimentos no ano (**Castanheiras**, com 32 registros) e análise estatística (mínimo, média e máximo) da idade dos pais.
   * Identificação do município com maior número de nascimentos no mês de março (**Porto Velho**, com 744 registros) e análise da quantidade de filhos vivos/mortos e idade dos pais.

## 💡 Insights Encontrados
* **Subnotificação da Idade Paterna:** Mais de 19 mil registros na base não possuem a idade do pai informada, o que altera significativamente o perfil médio ao filtrar apenas registros completos.
* **Idade Materna vs. Histórico de Filhos Mortos:** Observou-se um crescimento gradual na média de filhos mortos conforme o avanço da idade materna, com variações abruptas acima dos 45 anos devido à menor amostra populacional nessa faixa.
* **Tipo de Parto vs. Índice Apgar (5º minuto):** A distribuição das notas de Apgar5 mostrou-se muito semelhante entre partos vaginais e cesáreos (médias próximas a 9,2), indicando que a via de parto, isoladamente, não altera de forma expressiva a vitalidade imediata do recém-nascido nos primeiros minutos de vida.

## 📚 Referências
* [Python Data Science Handbook - Aggregation and Grouping](https://github.io)
* [Python Data Science Handbook - Pivot Tables](https://github.io)


Tarefa 02 -
