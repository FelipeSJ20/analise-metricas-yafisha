# Métricas de Produto, Vendas e Marketing da Y.Afisha

## Contexto e problema
Análise de negócio da plataforma de venda de bilhetes Y.Afisha: como as pessoas usam o produto (audiência, sessões, retenção), como convertem em compradores e qual o retorno das despesas de marketing por fonte de anúncio, para recomendar onde investir o orçamento.

## Dados utilizados
Registos de visitas, pedidos e custos de marketing (junho de 2017 a maio de 2018).
- Incluídos neste repositório: `orders_log_us.csv` e `costs_us.csv`.
- **Não incluído por tamanho**: `visits_log_us.csv` (~24 MB). Para correr o notebook completo, coloque esse ficheiro na mesma pasta do notebook.

## Métodos e ferramentas
Python, pandas, NumPy, matplotlib e seaborn: DAU/WAU/MAU, retenção por coorte, funil de conversão por janela de tempo/dispositivo/fonte, ticket médio, LTV acumulado por coorte, CAC e ROMI por fonte.

## Principais resultados
- Audiência média: DAU ~908, WAU ~5.716 e MAU ~23.228 utilizadores, com ~987 sessões por dia; retenção baixa após o primeiro mês (4,2%–8,5% no Mês 1).
- Conversão global de 16,01% (36.523 compradores em 228.169 visitantes); cerca de 72% dos compradores convertem no próprio dia da primeira visita. Desktop converte mais no Dia 0 do que touch/mobile (13,45% vs. 7,02%) e tem ticket médio superior (5,16 $ vs. 4,29 $).
- A Fonte 1 é o melhor canal: ROMI de +49,24%, CAC de 7,19 $ e 24,07% de conversão no Dia 0. A Fonte 3 é o pior: consome ~43% do orçamento total (141.322 $ de 329.131 $), tem o maior CAC (13,49 $) e ROMI de −61,43% (prejuízo de 86.810 $).
- Só a coorte de 2017-06 recupera o investimento (LTV/CAC de 1,05 no mês 6 e 1,33 no mês 11); as coortes de 2018 ficam entre 0,42 e 0,63.
- Recomendação: cortar cerca de metade do orçamento da Fonte 3 e reinvestir gradualmente na Fonte 1, com testes controlados nas Fontes 2, 5 e 9.

## Como correr

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

## Limitações
Custos de marketing discriminados apenas por fonte (sem divisão por dispositivo); um cliente outlier em dezembro de 2017 distorce médias e LTV (investigado e recalculado no notebook); junho de 2018 está praticamente vazio e foi excluído das leituras mensais.

---
*Projeto do bootcamp de Análise de Dados da TripleTen (2026), aprovado na revisão. Autor: Felipe Silva de Jesus.*
