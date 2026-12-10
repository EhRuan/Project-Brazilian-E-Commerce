# Análise de Dados do Brazilian E-Commerce (Olist)

Projeto de análise exploratória sobre o [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), publicado no Kaggle. O conjunto reúne 99.441 pedidos feitos em marketplaces brasileiros entre setembro de 2016 e outubro de 2018, com dados anonimizados de clientes, vendedores, produtos, pagamentos e avaliações, distribuídos em 9 tabelas.

## Objetivo

Limpar e integrar as tabelas do dataset e transformá-las em informação sobre vendas, logística de entrega e satisfação dos clientes, apresentando os resultados em gráficos, conclusões escritas e um dashboard interativo.

## Perguntas respondidas

- Como evoluíram os pedidos e o faturamento ao longo do tempo?
- Quais categorias e estados concentram as vendas?
- Quantos pedidos chegam atrasados e em quais regiões a entrega é mais lenta?
- O atraso na entrega afeta a nota dada pelo cliente?
- Quais formas de pagamento são mais usadas?
- Em quais dias e horários os clientes mais compram?

## Principais resultados

- Faturamento de R$ 13,49 milhões, com ticket médio de R$ 137,42 por pedido.
- 8,1% dos pedidos entregues chegaram com atraso, e a nota média cai de cerca de 4,3 (no prazo) para cerca de 2,6 (atrasado).
- São Paulo concentra 64,4% do faturamento, e as entregas mais lentas estão no Norte e no Nordeste.
- O cartão de crédito responde por cerca de 74% dos pagamentos.
- As compras se concentram nos dias úteis e entre 10h e 22h.

## Estrutura do notebook

1. **Importação e carregamento:** leitura dos 9 arquivos csv.
2. **Pré-processamento:** conversão de datas, tratamento de nulos e duplicatas, e ajustes em `geolocation` e `products`.
3. **Junção das tabelas:** base por pedido (`df_pedidos`) e base por item vendido (`df_vendas`).
4. **Criação de variáveis:** mês do pedido, tempo de entrega e atraso.
5. **Análise exploratória:** indicadores gerais e 13 análises, cada uma com gráfico e conclusão.
6. **Dashboards:** painel interativo com 8 gráficos em plotly, exportado em `dashboard_olist.html`.
7. **Principais conclusões:** resumo dos resultados, sugestões e limitações.
8. **Exportação:** bases tratadas salvas em csv.

## Ferramentas

- Python e suas bibliotecas: pandas, matplotlib, seaborn e plotly.
- Jupyter Notebook
- VsCode
- Claude
- Git & GitHub
