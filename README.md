# 📊 Relatórios de Dashboards Power BI

Este repositório contém os arquivos e visualizações para duas páginas de relatório desenvolvidas no Power BI (com variações de visualização por botões), usando a fonte de dados `Financial Sample.xlsx` (presente na pasta do projeto).
Os dados contém informações no período de 01/09/2013 até 01/12/2014.

## **Resumo**

- **Propósito:** Analisar vendas e desempenho por país, categoria e período.
- **Fonte de dados:** `Financial Sample.xlsx` (arquivo original utilizado para criar as medidas e visuais).
-- **Observação:** A solução utiliza **duas páginas** no arquivo Power BI:
  - **Página 1:** contém as visualizações principais e botões que permitem alternar entre as vistas que chamamos de "Dashboard 1" e "Dashboard 2" (mesma página, diferentes visuais via bookmarks/seletores). Esta página também tem um botão para limpar filtros.
  - **Página 2:** corresponde ao relatório detalhado (o que anteriormente chamamos de "Dashboard 3"), com foco em análises do ano de 2013 e visuais detalhados.

---

## **Como o conteúdo está organizado**

- **Página 1 – Relatório de Vendas (Visão Geral) (com alternância de visuais):** visão principal da solução com KPIs, gráfico de linha de vendas mensais, barras de clientes e mapa/por categoria. Nesta página existem botões/bookmarks que alternam entre duas apresentações distintas (o que chamamos internamente de Dashboard 1 e Dashboard 2), sem trocar de página além do botão de limpar segmentação e avançar para pagina 2.
- **Página 2 – Relatório Detalhado (Ano 2013):** página com visuais focados no ano de 2013 e 2014 (árvore de decisão, radar e cascata). Esta página inclui um botão para navegar de volta e alternar para a Página 1.

---

## **Dashboard 1 – Relatório de Vendas (Visão Geral)**

- **Gráfico de Linha:**
  - **Descrição:** Soma de vendas por mês ao longo do período selecionado.
  - **Eixo X:** Meses
  - **Eixo Y:** Total de vendas mensais
- **Cartões/KPIs:** Totais agregados (Sales, Units Sold, Discounts, Gross Sales, COGS)
- **Gráfico de Barras (horizontal):**
  - **Descrição:** Distribuição das vendas por tipo de cliente (Enterprise, Small Business, Government, Midmarket, Channel Partners).
  - **Eixo Y:** Tipos de cliente
  - **Eixo X:** Total de vendas
- **Mapa / Visual Geográfico:**
  - **Descrição:** Vendas por país (quando aplicável)


- **Gráfico de Barras Verticais:**
  - **Descrição:** Soma de vendas por mês (janeiro a dezembro) — usado em uma vista segmentada.
  - **Eixo X:** Meses do ano
  - **Eixo Y:** Total de vendas
- **Gráfico de Pizza / Rosca:**
  - **Descrição:** Distribuição percentual das vendas por tipo de cliente.
- **Gráfico de Barras Horizontais:**
  - **Descrição:** Vendas por país.
  - **Eixo Y:** Países
  - **Eixo X:** Total de vendas
- **Gráfico de Barras por Categoria:**
  - **Descrição:** Vendas agregadas por categoria de produto (Peso, VTT, Velo, Manta, Ferro, Cinta, Outros).

---

## **Dashboard 2 – Relatório Detalhado (Ano 2013) — Página 2**

- **Árvore de Decisão / Decomposição:**
  - **Descrição:** Lista o lucro por país no ano de 2013 (exibição hierárquica/branching).
  - **Colunas:** País, Lucro
- **Gráfico de Radar:**
  - **Descrição:** Compara métricas entre diferentes categorias de produto.
  - **Eixos:** Paseo, Carr., Mont., Velo., VTT
- **Gráfico de Cascata:**
  - **Descrição:** Compara resultados por trimestre.
  - **Eixo X:** Trimestres (Q1, Q2, Q3, Q4)
  - **Eixo Y:** Variação do lucro

---

## **Navegação e Botões**

- **Botões de alternância (variações na Página 1):**
  - **Descrição:** Na Página 1 há botões/bookmarks que alternam entre duas apresentações (visualizações diferentes) sem mudar de página — isso corresponde ao que chamamos internamente de Dashboard 1 e Dashboard 2.
- **Botão de navegação entre páginas:**
  - **Descrição:** Na Página 2 há um botão que alterna (ou leva) de volta para a Página 1; em algumas configurações ele pode alternar ciclicamente entre Página 1 e Página 2.
- **Botão 'Limpar Filtros' (Página 1):**
  - **Descrição:** Restaura os filtros aplicados (slicers) para o estado padrão/sem seleção.

---

## **Melhores práticas e notas**

- **Manutenção das medidas:** Prefira criar medidas DAX reutilizáveis (por exemplo, `Total Sales`, `Total Profit`, `Units Sold`) e usá-las em todos os visuais.
- **Performance:** Use agregações e colunas calculadas apenas quando necessário; prefira medidas para cálculos dinâmicos.
- **Interatividade:** Teste os botões e ações (bookmarks, sincronização de slicers) para garantir comportamento consistente entre páginas.



