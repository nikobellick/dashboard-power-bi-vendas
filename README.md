# Dashboard de Vendas — Power BI

Projeto de portfólio de **Rafael Pimentel** — Analista de Sistemas (Inovação) e professor de tecnologia (Power BI e informática).

Dashboard comercial completo em Power BI: da base bruta ao painel que o gestor olha todo dia, com KPIs, comparação com o mês e o ano anterior, ranking de vendedores, análise por categoria, canal e região, e acompanhamento de meta.

> Os dados são **100% sintéticos** (1.800 vendas geradas para o projeto). Nenhum dado real de empresa ou cliente é usado.

## Resultado da base de exemplo

| KPI | Valor |
|---|---|
| Receita total | R$ 4.720.390,51 |
| Lucro bruto | R$ 1.866.302,32 |
| Margem | 39,5% |
| Pedidos | 1.800 |
| Ticket médio | R$ 2.622,44 |

## Prévia dos visuais

![Receita e lucro por mês](assets/receita_lucro_mes.png)

![Receita por categoria e participação por canal](assets/categoria_canal.png)

![Receita por vendedor e por região](assets/vendedor_regiao.png)

## O que o dashboard responde

- Quanto vendemos, quanto lucramos e qual a margem?
- Estamos melhor ou pior que o mês passado (MoM) e que o ano passado (YoY)?
- Quais categorias, canais e regiões puxam o resultado?
- Quem são os vendedores que mais vendem — e com qual margem?
- Quanto falta para bater a meta do mês?

## Estrutura do projeto

```
dashboard-power-bi-vendas/
├── data/
│   └── vendas.csv              # base sintética (1.800 vendas, 2026)
├── dax/
│   └── medidas.dax             # 18 medidas DAX + tabela calendário
├── tema/
│   └── tema-dashboard.json     # tema visual importável no Power BI
├── assets/                     # prévia dos visuais
└── docs/
    └── como-montar.md          # passo a passo de montagem (3 páginas)
```

## Medidas DAX incluídas

- **KPIs:** Receita Total, Lucro Bruto, Margem %, Pedidos, Quantidade Vendida, Ticket Medio, Preco Medio
- **Tempo:** Receita Mes Anterior, Variação MoM %, Receita Ano Anterior, Variação YoY %, Receita Acumulada Ano, Média Móvel 3M
- **Análise:** Participação Receita %, Ranking Vendedor, Ranking Produto
- **Meta:** Meta Receita, Atingimento Meta %, Falta para Meta

## Como reproduzir

Siga o passo a passo em [`docs/como-montar.md`](docs/como-montar.md): importar o CSV, criar a tabela calendário, colar as medidas DAX, aplicar o tema e montar as 3 páginas (Visão geral, Vendedores e regiões, Produto e meta).

## Tecnologias

Power BI · DAX · Power Query · modelagem dimensional (fato + calendário)

No dia a dia também trabalho com Python, SQL Server, Oracle, PostgreSQL e Excel/VBA.

---

Rafael Pimentel · Belo Horizonte e região, Brasil
LinkedIn: https://www.linkedin.com/in/rafael-pimentel-0b679513a
