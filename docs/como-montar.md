# Como montar o dashboard no Power BI Desktop

Passo a passo para reproduzir o Dashboard de Vendas a partir dos arquivos deste repositório.

## 1. Importar os dados
1. Abra o **Power BI Desktop** > **Obter dados** > **Texto/CSV**
2. Selecione `data/vendas.csv` e clique em **Transformar dados**
3. Confira os tipos: `data` como Data, `quantidade` como Número inteiro, `preco_unitario`, `custo_unitario`, `receita` e `lucro` como Número decimal
4. **Fechar e aplicar**. Renomeie a tabela para **Vendas**

## 2. Criar a tabela calendário
Em **Modelagem > Nova tabela**, cole o código da tabela `Calendario` que está no final de `dax/medidas.dax`.
Depois, em **Exibição de modelo**, ligue `Calendario[Date]` em `Vendas[data]` (relação 1 para muitos, direção única).
Marque a tabela como tabela de datas: **Ferramentas de tabela > Marcar como tabela de datas**.

## 3. Criar as medidas
Em **Modelagem > Nova medida**, crie uma a uma as medidas de `dax/medidas.dax`:
KPIs (Receita Total, Lucro Bruto, Margem %, Pedidos, Ticket Medio), comparações (MoM e YoY),
acumulado do ano, média móvel de 3 meses, participação, rankings e meta.

Formate: moeda para receita/lucro/ticket, percentual para margem/variações/participação.

## 4. Aplicar o tema
Em **Exibição > Temas > Procurar temas**, selecione `tema/tema-dashboard.json`.
O tema já traz a paleta azul, cartões brancos com borda arredondada e fontes Segoe UI.

## 5. Montar as páginas

### Página 1 — Visão geral
- 4 cartões no topo: **Receita Total**, **Lucro Bruto**, **Margem %**, **Ticket Medio**
- Gráfico de colunas + linha: receita e lucro por mês (`Calendario[Ano Mes]`)
- Gráfico de barras: receita por categoria
- Gráfico de rosca: participação por canal
- Segmentações: período, categoria, canal e região

### Página 2 — Vendedores e regiões
- Barras: receita por vendedor (com `Ranking Vendedor` na dica de ferramenta)
- Mapa ou barras: receita por região
- Tabela detalhada: vendedor, pedidos, receita, lucro, margem % e atingimento de meta
- Formatação condicional na margem: verde acima de 35%, vermelho abaixo de 25%

### Página 3 — Produto e meta
- Barras: top 10 produtos por receita (filtro Top N com `Ranking Produto`)
- Medidor (gauge): `Atingimento Meta %`
- Cartão: `Falta para Meta`
- Linha: receita acumulada do ano x meta acumulada

## 6. Publicar
**Página inicial > Publicar** e escolha o workspace. Para atualizar os dados depois,
basta substituir o CSV mantendo as mesmas colunas e clicar em **Atualizar**.
