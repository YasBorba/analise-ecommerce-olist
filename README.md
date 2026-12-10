#  Análise Exploratória de E-commerce (Olist)

> Pedidos atrasados têm **7x mais chance** de receber nota 1. Esta análise de ~100 mil pedidos reais investiga entregas, satisfação e vendas de um e-commerce brasileiro.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YasBorba/analise-ecommerce-olist/blob/main/01_exploracao_olist_.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

##  Contexto e objetivo

A [Olist](https://olist.com/) conecta pequenos vendedores a grandes marketplaces. Usando dados públicos de 2016 a 2018, este projeto responde a quatro perguntas de negócio:

1. Quanto tempo leva uma entrega e quantas atrasam?
2. A entrega varia por região?
3. O atraso afeta a avaliação do cliente?
4. Quais categorias geram mais receita?

##  Principais descobertas

### 1. A entrega típica leva 10 dias, mas há uma cauda longa

![Tempo de entrega](01_tempo_entrega.png)

A mediana é de 10 dias, mas pedidos muito demorados (até 209 dias) elevam a média para 12. Por isso, a mediana representa melhor o cliente típico. **~8% dos pedidos entregues atrasaram.**

### 2. Sul e Sudeste recebem mais rápido

![Entrega por estado](02_entrega_por_estado.png)

SP tem mediana de 7 dias, contra 25 em RR. O padrão é consistente com a concentração de vendedores em SP (~60%). Mas o **RJ**, perto de SP e com ~12 mil pedidos, tem **13,5% de atraso**, o que indica que a distância não é o único fator.

### 3. Atraso derruba a satisfação

![Atraso vs nota](03_atraso_vs_nota.png)

**46% dos pedidos atrasados recebem nota 1**, contra 6,6% dos entregues no prazo. A nota média cai de 4,3 para 2,6.

### 4. A receita é concentrada

![Top categorias](04_top_categorias.png)

**10 de 73 categorias geram 63% do faturamento.** Beleza e saúde lidera em receita; cama, mesa e banho lidera em quantidade, por ter um preço médio menor (R$ 93 vs R$ 130).

##  Recomendação

Atrair vendedores ou centros de distribuição para o Norte e o Nordeste pode reduzir atrasos e melhorar as avaliações. *Hipótese a ser validada com dados de logística.*

##  Limitações

- Estados do Norte têm poucos pedidos (ex.: RR com 41), o que torna seus números menos estáveis.
- Análise exploratória: os resultados mostram associações, não relações de causa e efeito.
- 8 pedidos marcados como "entregues" não têm data de entrega (inconsistência de registro).

## 🗂️ Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| `01_exploracao_olist_.ipynb` | Notebook com a análise completa |
| `graficos/` | Gráficos usados neste README |
| `README.md` | Este resumo |

## ▶️ Como executar

Clique em **Abrir no Colab** e use *Ambiente de execução → Executar tudo*. Os dados são baixados automaticamente do [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) via `kagglehub`.

##  Próximos passos

- Testar estatisticamente a diferença de notas entre pedidos atrasados e no prazo
- Incluir a distância entre vendedor e cliente (tabela de geolocalização)
- Modelar a probabilidade de atraso de um pedido

## 👤 Contato

[LinkedIn](https://www.linkedin.com/in/yasborba/) · [GitHub](https://github.com/YasBorba)
