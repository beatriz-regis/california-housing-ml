# Predição de Preços de Casas na Califórnia

Machine Learning – Regressão e Modelos Baseados em Árvores

## Visão Geral

Este projeto tem como objetivo prever o preço mediano das casas na Califórnia com base em características socioeconômicas e geográficas de diferentes regiões.

Ele foi desenvolvido como um estudo prático de Machine Learning supervisionado, com foco não apenas no desempenho preditivo, mas também em avaliação, interpretabilidade e comparação entre modelos.

O projeto segue um fluxo completo de ML, desde a construção de um modelo baseline simples até a aplicação de abordagens não lineares mais robustas.

## Objetivos

Construir um modelo baseline utilizando Regressão Linear, avaliar seu desempenho com métricas adequadas e analisar as limitações dos modelos lineares

Aplicar um modelo mais expressivo (Random Forest Regressor) e comparar seu desempenho com o baseline

Interpretar os resultados utilizando diferentes técnicas de explicabilidade de modelos

## Dataset

Nome: California Housing Dataset

Origem: scikit-learn (fetch_california_housing)

Descrição:O dataset contém informações agregadas por região, incluindo renda média, características das residências e localização geográfica.

Variável alvo: MedHouseVal – valor mediano das casas (em centenas de milhares de dólares)

## Metodologia
### 1. Divisão dos Dados

Os dados foram divididos em conjuntos de treino (80%) e teste (20%), com o objetivo de avaliar adequadamente a capacidade de generalização dos modelos.
Um valor fixo de random_state foi utilizado para garantir reprodutibilidade.

### 2. Modelo Baseline — Regressão Linear

A Regressão Linear foi utilizada como modelo inicial devido à sua simplicidade e interpretabilidade.
O modelo foi treinado com escalonamento das variáveis apenas para permitir a interpretação correta dos coeficientes.

Métricas de avaliação (Regressão Linear):

- MAE: 0.533

- RMSE: 0.746

- R²: 0.576

Interpretação:
O modelo explica aproximadamente 58% da variância dos preços das casas, capturando tendências gerais, mas não conseguindo modelar toda a complexidade do problema.

### 3. Interpretação dos Coeficientes

Para permitir a interpretação adequada dos coeficientes, foi utilizado um Pipeline combinando StandardScaler e Regressão Linear.

Isso garante que todas as variáveis estejam na mesma escala e que os coeficientes sejam diretamente comparáveis.

A análise mostrou que renda média e localização geográfica são as variáveis mais fortemente associadas aos preços das casas.

### 4. Modelo Não Linear — Random Forest Regressor

Como a Regressão Linear apresentou desempenho moderado, foi aplicado o Random Forest Regressor.

Esse modelo é capaz de capturar relações não lineares e interações entre variáveis.

Embora o Random Forest não exija escalonamento das variáveis, os dados foram mantidos consistentes dentro do pipeline.

Métricas de avaliação (Random Forest):

- MAE: 0.327

- RMSE: 0.504

- R²: 0.806

Interpretação:
O Random Forest explica mais de 80% da variância dos preços das casas, representando uma melhora substancial em relação ao modelo linear.

### Interpretabilidade do Modelo Random Forest
### Feature Importance

A importância das variáveis foi analisada com base na redução média do erro ao longo das árvores.
O modelo destacou fortemente:

- renda média

- padrões de ocupação

- localização geográfica

### Permutation Importance

Para obter uma interpretação mais robusta, foi aplicada a Permutation Importance.
Esse método mede a queda no desempenho do modelo quando os valores de cada variável são embaralhados aleatoriamente.

A análise confirmou que:

- MedInc (renda média) é o fator mais crítico

- latitude e longitude possuem impacto significativo

- variáveis demográficas, como população, apresentam baixa relevância preditiva

## Principais Aprendizados

- Modelos lineares são bons baselines, mas são limitados para problemas complexos

- Relações não lineares e interações entre variáveis são importantes neste dataset

- Avaliar modelos utilizando múltiplas métricas é essencial

- Interpretabilidade deve ir além de coeficientes simples

- Permutation importance fornece insights mais confiáveis do que medidas internas de importância do modelo

## Limitações

- O dataset é agregado por região, não por imóvel individual

- Feature importance não implica causalidade

## Tecnologias usadas 

- Python

- Pandas, NumPy

- scikit-learn

- Matplotlib

## Notebook

O notebook completo contendo todo o código, experimentos e análises está disponível neste repositório.

## Observações finais

Este projeto foi desenvolvido com forte foco em entendimento conceitual, boas práticas e interpretação crítica, indo além da simples aplicação de modelos de machine learning.

## Autora 
Ana Beatriz Regis de Souza

Graduanda em Inteligência Artificial – UFPE