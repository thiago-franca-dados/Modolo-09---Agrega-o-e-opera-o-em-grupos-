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


Tarefa 02 - # 📊 Análise Exploratória de Dados — SINASC Rondônia (2019)

Projeto desenvolvido em Python utilizando a base do **SINASC (Sistema de Informações sobre Nascidos Vivos)** de Rondônia (2019). O objetivo foi aplicar técnicas de manipulação, discretização, agrupamento e agregação estatística para extrair perfis demográficos e de saúde materno-infantil.

---

## 🛠️ Como o Projeto foi Elaborado

### 📌 Etapa 1: Agrupamentos, Filtros Temporais e Tabelas Cruzadas
1. **Tratamento de Valores Ausentes (`NaN`):** Ao calcular a idade média dos pais por município, identifiquei mais de 19 mil registros sem a idade paterna preenchida e comparei os resultados antes e depois do uso de `.dropna()` para avaliar o viés amostral.
2. **Filtragem por Data e Escolaridade:** Filtrei registros de uma data específica (`24/10/2019`) e utilizei `groupby` combinado com `.reset_index()` para analisar o peso médio dos recém-nascidos por sexo e nível de escolaridade materna.
3. **Manipulação Temporal (`datetime`) e Extremos:** Converti a coluna `DTNASC` para o formato `datetime` para filtrar nascimentos por mês (março) e apliquei múltiplas agregações (`.agg()`) para levantar mínimo, média e máximo de idade dos pais e histórico de filhos nos municípios com menor (**Castanheiras**) e maior (**Porto Velho**) volume de registros.
4. **Análise Visual com `crosstab`:** Cruzei o tipo de parto (`PARTO`) com o índice de vitalidade do bebê no 5º minuto (`APGAR5`) por meio de tabelas cruzadas e gráficos de barras.

---

### 📌 Etapa 2: Discretização Geográfica e Estatística Descritiva
1. **Criação de Faixas com `pd.cut()` e `pd.qcut()`:**
   * **Latitude (`munResLat`) e Área (`munResArea`):** Utilizei `pd.cut()` com limites infinitos (`-inf` e `inf`) nos cortes de `-10.5` e `3000 km²` para garantir que nenhum município ficasse fora das categorias.
   * **Altitude (`munResAlt`):** Optei por `pd.qcut(..., q=3)` para dividir a base em **3 tercis (`Baixo`, `Médio` e `Alto`)**, mantendo o volume de registros equilibrado entre as faixas.
2. **Agregação Estruturada via Dicionário:** Organizei 7 métricas estatísticas (`sum`, `mean`, `min`, `max`, `median`, `std` e `var`) em um dicionário passado diretamente ao método `.agg()`, mantendo o código limpo e escalável para analisar variáveis numéricas ainda não exploradas (`QTDGESTANT`, `QTDPARTCES`, `QTDPARTNOR`, `SEMAGESTAC` e `CONSPRENAT`).

---

## 💡 Principais Insights Encontrados
* **Subnotificação Paterna:** A ausência da idade do pai em grande parte dos registros eleva a média de idade materna quando aplicamos `.dropna()`, mostrando que casais com registro completo tendem a ser mais velhos.
* **Perfil de Partos por Tamanho de Município:** Municípios menores (`< 3000 km²`) apresentam média superior de partos cesáreos anteriores (`0,57` vs `0,50`), enquanto municípios maiores (`> 3000 km²`) têm quase o dobro da média de partos normais anteriores (`0,63` vs `0,37`).
* **Norte vs. Sul de Rondônia:** A região acima da latitude `-10.5` (onde está Porto Velho) concentra maior volume e média de gestações anteriores por mãe (`1,36` contra `1,18` no sul).
* **Vitalidade Neonatal (`Apgar 5`):** A distribuição das notas de Apgar no 5º minuto é bastante semelhante entre partos vaginais e cesáreos (médias próximas a `9,2`).

---

## 💻 Tecnologias Utilizadas
* **Python 3**
* **Pandas** (`groupby`, `agg`, `cut`, `qcut`, `crosstab`, `to_datetime`)
* **NumPy**
* **Matplotlib & Seaborn**

## 📚 Referências
* [Python Data Science Handbook — Aggregation and Grouping](https://github.io)
* [Python Data Science Handbook — Pivot Tables](https://github.io)

