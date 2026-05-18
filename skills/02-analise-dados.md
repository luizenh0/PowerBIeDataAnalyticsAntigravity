# Skill 02 — Analise de Dados de Marketing

## KPIs Essenciais do Projeto

| KPI | Formula DAX | Interpretacao |
|-----|------------|---------------|
| ROAS | Total Receita / Total Custo | >3x bom, >5x excelente |
| CPA | Total Custo / Total Vendas | Menor e melhor |
| CTR | Total Cliques / Total Impressoes | Media mercado: 2-5% |
| CVR Lead | Total Leads / Total Cliques | Taxa lead |
| CVR Venda | Total Vendas / Total Leads | Taxa venda |
| CPL | Total Custo / Total Leads | Custo por lead |
| CPM | Total Custo / Total Impressoes * 1000 | Custo por mil |
| Ticket Medio | Total Receita / Total Vendas | Valor medio |
| Margem Bruta | Total Receita - Total Custo | Resultado bruto |

## Funil de Marketing
```
Impressoes → Cliques → Leads → Vendas
    CTR%       CVR Lead%  CVR Venda%
```

## Segmentacoes Importantes
- Por Canal: Google Ads, Meta Ads, Instagram, Facebook, YouTube, TikTok, Email
- Por Objetivo: Awareness, Conversao, Leads, Retencao
- Por Regiao: Sudeste, Sul, Nordeste, Centro-Oeste, Norte
- Por Periodo: Mes, Trimestre — sempre com comparativo anterior

## Perguntas de Negocio para o Dashboard
1. Qual canal tem melhor ROAS?
2. Qual campanha trouxe mais receita?
3. Como evolui custo vs receita ao longo do ano?
4. Qual regiao converte melhor?
5. Onde estao concentrados os cancelamentos?

## Alertas para o Dashboard
- ROAS < 1: campanha dando prejuizo
- CTR < 1%: criativo ou segmentacao ruim
- CPA > ticket medio: estrutura insustentavel
- Leads sem vendas: problema no processo comercial
- Receita negativa sem flag: verificar cancelamentos

## Boas Praticas
- Separar Receita de cancelamentos (usar Tipo_Receita = "Venda")
- Nao analisar ROAS de campanhas de Awareness
- CTR alto + CVR baixo = problema na landing page
- Sempre mostrar variacao MoM nos KPIs principais
