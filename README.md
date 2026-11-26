# Análise Exploratória dos Pedidos da NovaMart

**Nome:** Giovanni Viecelli
**Turma:** (preencher)
**Data:** 26/11/2026

## Objetivo

Analisar a base `pedidos_novamart.csv` (20.000 pedidos de uma loja virtual fictícia) e explicar ao gestor, em linguagem simples, como são as compras, as entregas e a satisfação dos clientes, destacando dados ausentes e valores incomuns.

## Arquivos

- `analise_novamart.ipynb`: notebook executado, com códigos, resultados, gráficos e explicações.
- `pedidos_novamart.csv`: base de dados utilizada.
- `README.md`: este arquivo.

## Bibliotecas utilizadas

- Python 3
- pandas
- seaborn
- matplotlib
- jupyter (para abrir o notebook)

## Como executar

1. Baixe ou clone o repositório e mantenha os três arquivos na mesma pasta.
2. Instale as bibliotecas:

```
pip install pandas seaborn matplotlib jupyter
```

3. Abra o notebook:

```
jupyter notebook analise_novamart.ipynb
```

4. No menu, escolha **Kernel > Restart & Run All**.

O CSV é carregado com o caminho relativo `pd.read_csv("pedidos_novamart.csv")`.
