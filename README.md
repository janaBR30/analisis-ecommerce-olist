# Análise de e-commerce (Olist): entregas atrasadas e satisfação do cliente

Projeto pessoal de análise de dados com **SQL e Python** sobre o dataset público de e-commerce brasileiro da Olist.

## Problema
Entender como o crescimento dos pedidos, as categorias de produto e os **atrasos na entrega** se relacionam com a satisfação do cliente em um marketplace.

## Dados
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). Os dados não estão neste repositório: baixe-os no Kaggle.

## O que foi feito
- Carga e inspeção dos dados (tipos, valores ausentes, status dos pedidos).
- Consultas em **SQL** (SQLite) combinadas com **pandas** e gráficos.
- Três perguntas de negócio:
  1. Evolução mensal de pedidos entregues.
  2. Top 10 categorias por receita.
  3. Percentual de entregas atrasadas e impacto na nota do cliente.

## Principais resultados
- Os pedidos crescem de 2016 a 2017, com pico em **novembro de 2017** (Black Friday), e se estabilizam em 2018.
- Categorias com maior receita: `health_beauty`, `watches_gifts` e `bed_bath_table`.
- **8 %** das entregas chegam atrasadas, e a nota média cai de **4,29** (no prazo) para **2,57** (atrasadas).

## Limitações
- Mostra associação, não causalidade: um atraso pode coincidir com outros problemas.
- "Atrasado" é medido contra a data estimada pela plataforma.
- Só foram analisados pedidos entregues com avaliação.

## Próximos passos
- Preparar variáveis e treinar um modelo simples (Scikit-Learn) para prever se um pedido chegará atrasado, com avaliação das métricas e dos limites.

## Como executar
Abra o notebook no Google Colab, execute as células em ordem e envie o ZIP do dataset quando solicitado.

**Ferramentas:** Python, pandas, SQL (SQLite), Google Colab.
