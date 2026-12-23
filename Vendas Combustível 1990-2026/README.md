# Análise Histórica de Vendas de Combustíveis no Brasil (1990–2026)

## Objetivo
Construir um painel interativo para analisar a evolução do volume comercializado de combustíveis no Brasil (em metros cúbicos — `m³`), segmentado por década, produto, grande região e Unidade da Federação (UF).

## Base de Dados
- **Arquivo:** `vendas-combustiveis-m3-1990-2025.csv`
- **Volume:** 95.472 registros cobrindo o período de 1990 a 2026 (sendo 2026 parcial, de janeiro a outubro).
- **Dimensões principais:** Ano, Mês, Grande Região, Unidade da Federação, Produto e Vendas (`m³`).

## Tratamento e Validação de Dados (ETL)
1. **Correção de localidade e separador decimal:** Conversão da coluna `VENDAS` via *Alterar Tipo com Localidade (Português - Brasil)* no Power Query para evitar a interpretação incorreta da vírgula decimal.
2. **Padronização semântica e de unidades:** Adequação dos rótulos para volume físico (`m³`) e correção da granularidade geográfica (Unidades da Federação).
3. **Auditoria de filtros dinâmicos:** Configuração de filtros *Top N* baseados explicitamente na soma de `VENDAS`, garantindo rankings dinâmicos por década e produto.

## Principais Insights
- **Tendência de longo prazo:** Expansão contínua do consumo — de 797,26M m³ (1990–1999) e 932,06M m³ (2000–2009) para 1,34bn m³ (2010–2019) e 1,02bn m³ no acumulado parcial de 2020–2026.
- **Picos históricos:** Os maiores volumes anuais ocorreram em 2025 (159,80M m³), 2024 (156,07M m³) e 2023 (149,70M m³).
- **Matriz de produtos:** Predomínio de Óleo Diesel (1,69bn m³) e Gasolina C (1,10bn m³), seguidos por GLP (0,45bn m³) e Etanol Hidratado (0,44bn m³).
- **Distribuição geográfica:** Liderança da Região Sudeste (1,94bn m³), seguida por Sul (738M m³) e Nordeste (664M m³). No recorte estadual de 2020–2026, a Bahia (51,7M m³) ingressou no Top 5 nacional ao lado de São Paulo, Minas Gerais, Paraná e Rio Grande do Sul.

## Ferramentas Utilizadas
- Power BI (Power Query, Modelagem e Visualização)
- Validação exploratória em Python (`pandas`)
