# Analise Carteira de ativos

### Objetivo
Este projeto é uma análise de uma carteira de ativos investidos usando a biblioteca yfinance em python para mercado financeiro. Obtemos as cotações atuais de ativos, e criamos então uma carteira de investimentos, analisando as cotacoes de um ano até os dias atuais, usando a biblioteca plotly para visualização dinâmica dos dados.

### Análise rentabilidade 
Para analisar a rentabilidade da carteira, comparamos a variação do valor em carteira com alguns bechmarks e então  um gráfico da série temporal da carteira com os benchmarks escolhidos.  Plotamos então o mapa de correlações entre os ativos investidos, os benchmarks e a carteira usando a log variação diária.

### Análise volatilidade
Analisamos também a volatilidade de cada ativo no período de ano, e obtemos que a carteira tem uma volatilidade bem menor em relação aos ativos e bechmarks, indicando baixo risco. Além disso, para cada ativo na carteira, plotamos um gráfico Candlestick para análise técnica.
