# Skill 03 — DAX + Power BI via MCP

## Fluxo de Trabalho com MCP
1. Conectar ao modelo aberto
2. Listar tabelas com connection_operations
3. Validar DAX com dax_query_operations (EVALUATE) antes de criar
4. Criar medida com measure_operations (Operation=Create)
5. Confirmar listando as medidas criadas

## REGRA CRITICA — Nomes das Medidas
SEMPRE referenciar medidas com estes nomes exatos:
- [Total Receita] — NAO [Receita Total]
- [Total Custo] — NAO [Custo Total]
- [Total Leads], [Total Vendas], [Total Cliques], [Total Impressoes]
- [ROAS], [CTR], [CPA]

## REGRA CRITICA — ADDCOLUMNS vs SUMMARIZE
Para calculos dinamicos por dimensao, SEMPRE usar:
```dax
ADDCOLUMNS(VALUES(tabela[coluna]), "_x", [Medida])
```
NUNCA usar SUMMARIZE com medidas — causa erro "coluna nao encontrada".

Exemplo correto para top 5 canais por ROAS:
```dax
TOPN(5,
    ADDCOLUMNS(
        VALUES(campanhas_marketing_2024[Canal]),
        "_x", DIVIDE([Total Receita], [Total Custo], 0)
    ),
    [_x], DESC
)
```

## Medidas DAX do Projeto

### Grupo 1: Volume
```dax
Total Impressoes = SUM(campanhas_marketing_2024[Impressoes])
Total Cliques = SUM(campanhas_marketing_2024[Cliques])
Total Leads = SUM(campanhas_marketing_2024[Leads])
Total Vendas = SUM(campanhas_marketing_2024[Vendas])
```

### Grupo 2: Financeiro
```dax
Total Receita =
CALCULATE(
    SUM(campanhas_marketing_2024[Receita]),
    campanhas_marketing_2024[Tipo_Receita] = "Venda"
)

Total Custo = SUM(campanhas_marketing_2024[Custo])

Margem Bruta = [Total Receita] - [Total Custo]

Ticket Medio = DIVIDE([Total Receita], [Total Vendas], 0)
```

### Grupo 3: Performance
```dax
ROAS = DIVIDE([Total Receita], [Total Custo], 0)

CTR = DIVIDE([Total Cliques], [Total Impressoes], 0)

Taxa de Conversao de Lead = DIVIDE([Total Leads], [Total Cliques], 0)

Taxa de Conversao de Venda = DIVIDE([Total Vendas], [Total Leads], 0)

CPA = DIVIDE([Total Custo], [Total Vendas], 0)

CPL = DIVIDE([Total Custo], [Total Leads], 0)

CPM = DIVIDE([Total Custo], [Total Impressoes], 0) * 1000
```

### Grupo 4: Calendario
```dax
-- Criar tabela dCalendario via database_operations
-- Relacionamento: dCalendario[Data] → campanhas_marketing_2024[Data]
-- Tipo: One-to-Many, ativa
```

### Grupo 5: JSON para HTML Visual
```dax
-- Ver skill 04 para o padrao correto de geracao de JSON
-- Usar ADDCOLUMNS + VALUES + CONCATENATEX
-- Chaves curtas: d=data, r=receita, c=custo, l=leads, v=vendas, cl=cliques, i=impressoes, ca=canal
```

## Validacao DAX antes de criar
```dax
-- Sempre testar com EVALUATE primeiro:
EVALUATE
ROW(
    "Total Receita", [Total Receita],
    "ROAS", [ROAS],
    "CTR", [CTR]
)
```
