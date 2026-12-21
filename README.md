# MVP — Sprint de Análise de Dados e Boas Práticas

Projeto da disciplina de Análise de Dados e Boas Práticas (Pós-graduação em Ciência de Dados e Analytics — PUC-Rio). O objetivo é analisar o comportamento de compra no varejo a partir de 3.900 registros sintéticos do conjunto de dados *Customer Shopping Trends*.

**Autora:** Adriana Santos Carvalho  
**Versão:** v1.0 — 20/12/2026

## O que o projeto analisa

- Valor das compras com e sem desconto, na amostra total e por categoria (H1).
- Variação do valor das compras entre grupos de frequência declarada (H2).
- Participação de cada categoria no volume de registros e no valor total, junto com o ticket médio (H3).

O notebook reúne análise exploratória, decisões de pré-processamento (D1–D3), evidências, limitações e checklist de entrega. O escopo é descritivo, sem treinamento de modelos preditivos.

## Como executar

1. Abra o [notebook no Google Colab](https://colab.research.google.com/drive/1kC665-ZwM0DjKtVkb2HMG2D4P4YGVXIT).
2. Execute todas as células na ordem apresentada.
3. O conjunto de dados é carregado diretamente do GitHub pelo código do notebook, sem necessidade de upload manual.

## Fonte dos dados

- Customer Shopping Trends Dataset — Kaggle
- [Arquivo CSV utilizado no projeto](https://raw.githubusercontent.com/Adriana-Carvalho/mvp-sprint-analise-dados-puc-rio/main/shopping_trends_updated.csv)

A base contém 3.900 registros e 18 variáveis originais. Por se tratar de dados sintéticos e sem datas de compra, os resultados são restritos à amostra analisada e não permitem inferências causais ou temporais.

## Resultados principais

- H1: os valores médios das compras com e sem desconto são próximos, com medianas iguais.
- H2: não foi identificada uma tendência monotônica clara entre a frequência declarada e o valor das compras.
- H3: a categoria Clothing apresenta o maior valor total de compras na amostra.

As interpretações detalhadas, as visualizações e as limitações metodológicas estão documentadas no notebook.
