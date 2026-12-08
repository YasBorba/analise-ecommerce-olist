# 📦 Análise Exploratória de E-commerce (Olist)

Análise de ~100 mil pedidos reais da Olist (2016–2018) para entender o desempenho de entregas, a satisfação dos clientes e as vendas por categoria.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SEU_USUARIO/analise-ecommerce-olist/blob/main/01_exploracao_olist.ipynb)

## ❓ Perguntas de negócio

1. Quanto tempo leva uma entrega e quantas atrasam?
2. A entrega varia por região?
3. O atraso afeta a avaliação do cliente?
4. Quais categorias geram mais receita?

## 📊 Principais descobertas

1. **Tempo de entrega:** mediana de 10 dias; uma cauda de pedidos muito demorados (até 209 dias) eleva a média para 12. Cerca de 8% dos pedidos entregues atrasaram.
2. **Padrão regional:** Sul e Sudeste recebem mais rápido (SP: 7 dias), e Norte e Nordeste, mais devagar (RR: 25 dias), consistente com a concentração de vendedores em SP (~60%).
3. **Atraso e satisfação:** pedidos atrasados têm **7x mais chance** de receber nota 1 (46% vs 6,6%), e a nota média cai de 4,3 para 2,6.
4. **Categorias:** 10 de 73 categorias concentram 63% da receita. Beleza e saúde lidera em faturamento, e cama, mesa e banho em quantidade.

## 💡 Recomendação

Atrair vendedores ou centros de distribuição para o Norte e o Nordeste pode reduzir atrasos e melhorar as avaliações (hipótese a validar).

## ⚠️ Limitações

- Estados do Norte têm poucos pedidos (ex.: RR com 41), o que torna seus números menos estáveis.
- O RJ tem 13,5% de atraso mesmo perto de SP, o que indica que a distância não é o único fator.
- Análise exploratória: os resultados mostram associações, não causalidade.

## 🛠️ Ferramentas

Python · pandas · matplotlib · Google Colab

## 📁 Dados

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). Os dados são baixados automaticamente pelo notebook via `kagglehub`.

## ▶️ Como executar

Clique no botão **Abrir no Colab** acima e use *Ambiente de execução → Executar tudo*.
