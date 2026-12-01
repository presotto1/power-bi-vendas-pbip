# 📊 CARBON BI — Inteligência Comercial (Power BI Project `.pbip`)

> [!IMPORTANT]
> **Aviso sobre os Dados (Base 100% Sintética):** Todos os dados, clientes, transações, produtos, custos e métricas utilizados neste projeto são **100% fictícios (base sintética)**, gerados exclusivamente para fins de estudo, modelagem dimensional (Kimball) e portfólio — trata-se da mesma base sintética utilizada na versão Web interativa do dashboard.

Projeto executivo de Business Intelligence desenvolvido no padrão moderno **Power BI Project (`.pbip`)** com **Semantic Model em TMDL** e **Relatório em PBIR v4.0**, pronto para versionamento em Git e integração com Microsoft Fabric.

---

## 🖼️ Visão Geral das Páginas

### 1. Visão Executiva
Painel consolidado com 6 KPIs executivos e comparativo YoY, evolução mensal (Ano Atual vs. Ano Anterior e Média Móvel 3M), Top Categorias com drill-down, Tile Map geográfico por UF, ranking em barras por estado e tabela síntese com Categoria Líder.

![Visão Executiva](img/01-visao-executiva.png)

### 2. Categorias / UF
Matriz `Estado × Categoria` com mapa de calor (`% na UF`) exibindo todas as categorias sem rolagem horizontal, gráficos ampliados de Categorias do Estado e Drill-Down hierárquico (`UF → Categoria → Subcategoria → Produto`), indicador de Categoria Líder e tabela dinâmica de Top N produtos.

![Categorias por Estado](img/02-categorias-uf.png)

### 3. Análise YoY
Comparativo Year-over-Year com destaques automáticos de Maior Alta e Maior Queda por categoria, combo mensal (`Atual vs. LY` + `Var. YoY %`), gráfico de cascata (*Waterfall*) por categoria, variação por UF ordenada por valor e tabela de decomposição com `Contribuição YoY (p.p.)`.

![Análise YoY](img/03-analise-yoy.png)

### 4. Produtos & ABC
Análise de portfólio com Curva ABC / Pareto (classificação `A ≤ 80%`, `B ≤ 95%`, `C > 95%`), gráfico de dispersão (`Quantidade × Receita`), comparativo lado a lado de **Top N vs. Bottom N** produtos (conjuntos disjuntos controlados por `pTopN`) e evolução mensal do produto.

![Produtos e Curva ABC](img/04-produtos-abc.png)

---

## 🏗️ Arquitetura e Modelagem de Dados (Star Schema)

O modelo semântico segue rigorosamente a metodologia **Kimball (Star Schema puro)**, com relacionamentos exclusivamente **`1:N` unidirecionais**, sem relacionamentos bidirecionais ou muitos-para-muitos:

- **Tabela Fato**:
  - `fVendas`: `100.000` itens transacionados (`99.942` pedidos únicos) cobrindo o período de `2010` a `2021`, consolidados dinamicamente via Power Query (`M`) a partir da pasta `Fato/`.
- **Tabelas Dimensão**:
  - `dCalendario`: tabela oficial de datas com hierarquia `Ano → Trimestre → Mês → Dia` e flags de período relativo.
  - `dCanal`: canais de venda (*Internet* e *Loja Física*).
  - `dCliente`: atributos demográficos e cadastrais dos clientes.
  - `dLocalidade`: hierarquia geográfica `Região → Estado → Cidade` (`20` UFs brasileiras).
  - `dProduto`: catálogo desnormalizado (`212` SKUs únicos) com hierarquia `Categoria → Subcategoria → Produto`, marca, preço de tabela, custo e tributo unitário.
- **Tabela Dedicada de Medidas**:
  - `_Medidas`: **76 medidas DAX** organizadas em 5 pastas de exibição (*01. Base & Rentabilidade*, *02. Inteligência de Tempo*, *03. Participação & Ranking*, *04. Análise Avançada & Pareto*, *05. Formatação Condicional & UX*).
- **Parâmetros Dinâmicos (Field Parameters / Calculation Group / What-If)**:
  - `pMetrica`: *Field Parameter* em seleção única para alternar dinamicamente entre **Receita**, **Quantidade** e **Margem** nos visuais.
  - `pCanal`: *Calculation Group* em seleção única (`Todos os Canais`, `Internet`, `Loja Física`) com `KEEPFILTERS`, preservando o Star Schema puro.
  - `pTopN`: parâmetro *What-If* (`5` a `30`, passo `5` + medida `[Top N Selecionado]`) para controle dinâmico de Top N e Bottom N.

```text
                        +-----------------------+
                        |        dCanal         |
                        +-----------+-----------+
                                    | 1:N
                                    v
+-----------------------+     +-----+-------------------+     +-----------------------+
|      dCalendario      | 1:N |         fVendas         | N:1 |       dProduto        |
|  (Tabela de Datas)    +---->|  (100.000 transações)   |<----+ (Cat > Subcat > Prod) |
+-----------------------+     +-----+-------------+-----+     +-----------------------+
                                  ^                 ^
                              1:N |                 | 1:N
                        +---------+-----+     +-----+-----------------+
                        |  dLocalidade  |     |       dCliente        |
                        | (Reg>UF>Cid)  |     |   (18.484 clientes)   |
                        +---------------+     +-----------------------+

   Tabelas de Apoio Analítico:  _Medidas (76 medidas)  |  pMetrica  |  pCanal  |  pTopN
```

---

## ✨ Principais Recursos de UX e Análise

- **Navegação Executiva Completa**:
  - **4 páginas principais**: `Visão Executiva`, `Categorias / UF`, `Análise YoY` e `Produtos & ABC`.
  - **Página oculta de Drill-through (`Detalhamento`)**: acessível por clique direito em qualquer Produto, Categoria ou Estado/UF, exibindo transações detalhadas e botão `← Voltar`.
  - **Tooltips customizados**: `Tooltip - Estado` e `Tooltip - Categoria`, com KPIs contextuais e mini-gráfico de tendência mensal (Atual vs. LY).
- **Inteligência Analítica em DAX**:
  - **Indicadores YoY**: `Receita Ano Anterior`, `Var. YoY (R$)`, `Var. YoY (%)`, `YTD`, `MTD`, `Var. MoM (%)`, **Média Móvel 3M/12M** e **Contribuição YoY (`p.p.`)** fechando exatamente com a variação geral.
  - **Análise de Pareto (Curva ABC)**: ordenação estrita por receita `DESC`, percentual acumulado monotônico (`0% → 100%`) e segmentação em Classes **A (`≤ 80%`)**, **B (`≤ 95%`)** e **C (`> 95%`)**.
  - **Drill-down hierárquico**: exploração nativa em `Categoria → Subcategoria → Produto` e `UF → Cidade` com cabeçalhos de drill habilitados.
- **Design & Experiência do Usuário**:
  - Barra lateral dark/teal (`#11172A` / `#369488`) com segmentadores de botões nativos (`advancedSlicerVisual`) sem barra de rolagem, segmentadores sincronizados entre páginas, tema personalizado (`CarbonExecutiveTheme.json`) e bookmark **`↺ Limpar Filtros`**.

---

## 📁 Estrutura do Repositório (`.pbip`)

```text
power-bi-vendas-pbip/
├── VendasExecutivo.pbip                   # Atalho principal do Power BI Project
├── VendasExecutivo.SemanticModel/         # Modelo Semântico em formato TMDL
│   ├── definition.pbism
│   ├── .pbi/editorSettings.json
│   └── definition/
│       ├── database.tmdl
│       ├── model.tmdl
│       ├── expressions.tmdl               # Parâmetro Power Query (PastaRaiz)
│       ├── relationships.tmdl
│       └── tables/                        # fVendas, dCalendario, dProduto, _Medidas, pMetrica, pCanal, pTopN...
├── VendasExecutivo.Report/                # Relatório em formato PBIR v4.0
│   ├── definition.pbir
│   ├── StaticResources/                   # Tema executivo CarbonExecutiveTheme.json
│   └── definition/
│       ├── report.json
│       ├── pages/                         # 7 páginas (4 principais, 1 drill-through, 2 tooltips)
│       └── bookmarks/                     # Bookmark "Limpar Filtros"
├── Fato/                                  # Planilhas sintéticas de transações (2010–2021)
├── Dimensão/                              # Tabelas dimensionais sintéticas
├── img/                                   # Capturas de tela das páginas do relatório
├── .gitignore                             # Exclusão de cache (.abf), localSettings e temporários
└── README.md
```

---

## 🚀 Como Abrir o Projeto Localmente no Power BI Desktop

1. **Pré-requisitos**:
   - **Microsoft Power BI Desktop** atualizado (versão 2024 ou superior).
   - Em *Arquivo → Opções e configurações → Opções → Recursos de visualização*, mantenha habilitados:
     - **Opção de salvamento de Projeto do Power BI (`.pbip`)**
     - **Armazenar modelos semânticos usando o formato TMDL**
     - **Armazenar relatórios usando o formato de metadados aprimorado (PBIR)**
2. **Clonar o repositório**:
   ```bash
   git clone https://github.com/presotto1/power-bi-vendas-pbip.git
   ```
3. **Abrir e configurar o caminho dos dados**:
   - Dê duplo clique no arquivo `VendasExecutivo.pbip`.
   - Vá em *Página Inicial → Transformar dados → Editar parâmetros* e atualize o parâmetro **`PastaRaiz`** para o caminho local onde você clonou este repositório.
   - Clique em **Fechar e Aplicar** / **Atualizar (Refresh)** para carregar os dados sintéticos das pastas `Fato/` e `Dimensão/` no modelo.
