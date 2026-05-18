# Skill 01 — Limpeza de Dados (Power Query / M Language)

## Quando usar esta skill
Sempre que precisar importar, limpar ou transformar dados no Power Query via MCP.
Usar a ferramenta `named_expression_operations` para escrever o codigo M.

## Ordem de Limpeza — Projeto Marketing

### 1. Importar CSV
- Delimitador: virgula
- Encoding: UTF-8
- Promover cabecalhos
- NAO detectar tipos automaticamente para a coluna data

### 2. Padronizar Datas (3 formatos)
```m
DataPadronizada =
  let
    txt = Text.Trim([data]),
    partes = Text.Split(txt, "/"),
    convertida =
      if Text.Contains(txt, "-") then
        Date.From(txt)
      else if Number.From(List.First(partes)) > 12 then
        Date.FromText(txt, [Format="dd/MM/yyyy"])
      else
        Date.FromText(txt, [Format="MM/dd/yyyy"])
  in convertida
```

### 3. Padronizar Canal
```m
CanalPadronizado =
  let txt = Text.Upper(Text.Trim([canal])) in
    if List.Contains({"IG","INSTA","INSTAGRAM"}, txt) then "Instagram"
    else if List.Contains({"FB","FACE","FACEBOOK"}, txt) then "Facebook"
    else if List.Contains({"META ADS","META"}, txt) then "Meta Ads"
    else if List.Contains({"GOOGLE ADS","GOOGLE"}, txt) then "Google Ads"
    else if List.Contains({"YT","YOUTUBE"}, txt) then "YouTube"
    else if List.Contains({"TT","TIKTOK"}, txt) then "TikTok"
    else if List.Contains({"EMAIL","E-MAIL","E-MAIL"}, txt) then "Email"
    else if List.Contains({"GDN","DISPLAY","GOOGLE DISPLAY"}, txt) then "Google Display"
    else Text.Proper(Text.Trim([canal]))
```

### 4. Padronizar Campanha
```m
CampanhaPadronizada = Text.Proper(Text.Trim(
  Text.Replace([campanha], "  ", " ")
))
```

### 5. Corrigir CPC Nulo
```m
CPCCalculado =
  if [cpc] = null or [cpc] = "" then
    if [cliques] > 0 then [#"custo_r$"] / [cliques] else 0
  else Number.From([cpc])
```

### 6. Flag Receita Negativa
```m
Tipo_Receita = if [#"receita_r$"] < 0 then "Cancelamento" else "Venda"
```

### 7. Flag Inconsistencia Leads
```m
Flag_Leads =
  if [vendas] > 0 and [leads] = 0 then "Revisar" else "OK"
```

### 8. Converter tipos finais
- receita_r$ e custo_r$ → Decimal
- data → Date
- impressoes, cliques, leads, vendas → Int64

## Nomes de Colunas Finais
```
Data | Campanha | Canal | Objetivo | Regiao |
Impressoes | Cliques | Leads | Vendas | Receita |
Custo | CPC | CPM | Tipo_Receita | Flag_Leads
```

## Regra critica: ADDCOLUMNS vs SUMMARIZE
Para criar colunas calculadas que usam medidas DAX, SEMPRE usar:
```dax
ADDCOLUMNS(VALUES(Tabela[Coluna]), "nome_col", [Medida])
```
NUNCA usar SUMMARIZE com medidas — causa erro "coluna nao encontrada".
