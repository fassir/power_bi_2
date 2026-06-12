<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F9BD4,50:2E75B6,100:16265F&height=200&section=header&text=Power%20BI%20—%20Relatórios%20Financeiros&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=Financial%20Sample%20%7C%20Set%2F2013%20–%20Dez%2F2014%20%7C%20Análise%20Completa&descAlignY=58&descSize=18" width="100%"/>

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://microsoft.com/excel)
[![Financial](https://img.shields.io/badge/Financial%20Sample-Análise-blue?style=for-the-badge)](https://github.com/fassir)

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)](https://microsoft.com/excel)
[![DAX](https://img.shields.io/badge/DAX-Medidas-orange?style=flat-square)](https://learn.microsoft.com/pt-br/dax/)
[![Bookmarks](https://img.shields.io/badge/Bookmarks-Interativo-blueviolet?style=flat-square)](https://powerbi.microsoft.com/)

</div>

---

## 🎯 Sobre o Projeto

Dashboards **Power BI** baseados no dataset **Financial Sample** (`Financial Sample.xlsx`) com dados de set/2013 a dez/2014. O relatório está organizado em **duas páginas** com análises complementares: visão operacional de vendas (Página 1) e análise comparativa anual 2013 vs 2014 (Página 2).

---

## 🗂️ Estrutura do Repositório

```
power_bi_2/
├── Financial Sample.xlsx       # Dataset fonte (set/2013–dez/2014)
├── relatorio_financeiro.pbix   # Relatório Power BI completo
└── README.md
```

---

## 💡 Tecnologias

<div align="center">

[![My Skills](https://skillicons.dev/icons?i=windows&theme=dark)](https://powerbi.microsoft.com/)

</div>

| Tecnologia | Uso |
|------------|-----|
| Power BI Desktop | Criação do relatório |
| Excel (Financial Sample) | Fonte de dados |
| DAX | Medidas e cálculos avançados |
| Bookmarks | Alternância de visualizações |
| Power Query (M) | Transformações de dados |

---

## 📊 Página 1 — Visão Operacional de Vendas

<div align="center">

```
┌─────────────────────────────────────────────────────────────┐
│  🎯 KPIs Principais                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │  Vendas  │ │  Lucro   │ │ Unidades │ │  Margem  │      │
│  │  Totais  │ │  Total   │ │ Vendidas │ │   %      │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
├─────────────────────────────────────────────────────────────┤
│  📈 Vendas Mensais (Linha)  │  👥 Vendas por Cliente (Barra)│
│  [Tendência set/13–dez/14]  │  [Top clientes por receita]  │
├─────────────────────────────────────────────────────────────┤
│  🗺️ Mapa Geográfico [alternar via bookmark]                 │
│  [Bolhas por país/região — Sales e Profit]                  │
├─────────────────────────────────────────────────────────────┤
│  Segmentadores: País │ Categoria │ Período (data)           │
└─────────────────────────────────────────────────────────────┘
```

</div>

### Visuais — Página 1

| Visual | Tipo | Dimensão | Métrica |
|--------|------|----------|---------|
| KPIs | Cartão | — | Vendas, Lucro, Unidades, Margem |
| Vendas Mensais | Gráfico de Linha | Mês/Ano | Sales |
| Vendas por Cliente | Barras Horizontais | Segment | Sales |
| Mapa Geográfico | Mapa de Bolhas | Country | Sales / Profit |

---

## 📊 Página 2 — Análise Comparativa 2013 vs 2014

<div align="center">

```
┌─────────────────────────────────────────────────────────────┐
│  📅 Análise Anual: 2013 × 2014                              │
├────────────────────┬────────────────────────────────────────┤
│  🌳 Árvore de      │  🕸️ Gráfico Radar                      │
│  Decomposição      │  (Comparativo dimensional)             │
│  (fatores de       │                                        │
│   variação YoY)    │                                        │
├────────────────────┴────────────────────────────────────────┤
│  💧 Gráfico Cascata (Waterfall)                             │
│  [Variação de Lucro: 2013 → 2014, por categoria]            │
├─────────────────────────────────────────────────────────────┤
│  Segmentadores: País │ Categoria de Produto │ Período        │
└─────────────────────────────────────────────────────────────┘
```

</div>

### Visuais — Página 2

| Visual | Tipo | Dimensão | Métrica |
|--------|------|----------|---------|
| Árvore de Decomposição | Decomposition Tree | Categoria, País, Segmento | Profit |
| Radar | Spider/Radar | Categoria | Sales, Profit, COGS, Discounts |
| Cascata | Waterfall | Mês | Variação de Profit YoY |

---

## 🔖 Bookmarks — Alternância de Visualizações

<details>
<summary><strong>🗺️ Bookmark: Mapa de Vendas ↔ Tabela de Países</strong></summary>

```
Estado A (padrão): Mapa de bolhas geográfico visível
Estado B (alternativo): Tabela detalhada por país

Botão de alternância posicionado no canto superior direito
do visual, com ícone intuitivo de mapa/tabela.
```

</details>

---

## 🔢 Medidas DAX

<details>
<summary><strong>📐 Medidas implementadas</strong></summary>

```dax
-- Total de Vendas
Total Vendas = SUM(financials[Sales])

-- Lucro Total
Lucro Total = SUM(financials[Profit])

-- Margem %
Margem % = DIVIDE([Lucro Total], [Total Vendas], 0)

-- Variação YoY (Ano a Ano)
Variação YoY = 
VAR anoAtual   = [Total Vendas]
VAR anoAnterior = CALCULATE([Total Vendas], SAMEPERIODLASTYEAR(Calendario[Data]))
RETURN DIVIDE(anoAtual - anoAnterior, anoAnterior, 0)

-- Variação MoM (Mês a Mês)
Variação MoM = 
VAR mesAtual    = [Total Vendas]
VAR mesAnterior = CALCULATE([Total Vendas], PREVIOUSMONTH(Calendario[Data]))
RETURN DIVIDE(mesAtual - mesAnterior, mesAnterior, 0)
```

</details>

---

## 🌍 Segmentadores Disponíveis

```
┌─────────────────────────────────────────────┐
│  Filtrar por:                               │
│  🌍 País        [Canada, France, Germany…]  │
│  📦 Categoria   [Channel Partners, Gov…]    │
│  📅 Período     [set/2013 — dez/2014]       │
└─────────────────────────────────────────────┘
```

---

## 📈 Insights do Dataset

- O dataset cobre **16 meses** (set/2013 a dez/2014) com dados de 6 países
- Picos de vendas observáveis em **outubro/novembro** de ambos os anos
- Segmento **Enterprise** apresenta maior receita; **Midmarket** melhor margem
- Categoria **Paseo** lidera em unidades vendidas

---

## 🚀 Como Usar

1. **Baixe** `Financial Sample.xlsx` e o arquivo `.pbix`
2. **Abra** o Power BI Desktop
3. **Carregue** o arquivo `.pbix`
4. Verifique se o caminho para `Financial Sample.xlsx` está correto
5. **Explore** as duas páginas e os segmentadores

---

## 👤 Autor

<div align="center">

**Fabio Piassi**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/fabio-piassi)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fassir)

</div>

---

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:16265F,50:2E75B6,100:1F9BD4&height=120&section=footer" width="100%"/>
