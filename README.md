# 🛒 TechStore 360 — Pipeline ETL com Python

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/pandas-2.0%2B-150458.svg)](https://pandas.pydata.org/)
[![Status](https://img.shields.io/badge/status-completed-success.svg)]()
[![License](https://img.shields.io/badge/license-MIT-green.svg)]()

> **Projeto Integrador Final — Residência CTE-IA**  
> Laboratório prático de consolidação de Engenharia de Dados e construção de pipelines ETL robustos, defensivos e orientados a objetos.

---

## 👥 Equipe de Desenvolvimento

| Integrante | RA | Responsabilidade Principal no Projeto |
|---|---|---|
| **Antonio Daniel de Souza Linhares** | `1020` | Extração de Dados Heterogêneos & API REST ViaCEP (Partes 1 a 4) |
| **Stanley de Oliveira Souza** | `1030` | Transformação, Validação em 3 Camadas & Reconciliação (Partes 5 a 7) |
| **Francisco Jefferson de Araujo Teixeira** | `1040` | POO, Logging Estruturado, Carga Multiformato & Clean Code (Partes 8 a 10) |

---

## 📌 Contexto & Desafio de Negócio

A **TechStore 360** é uma empresa de e-commerce e varejo tecnológico que apresentava três desafios críticos de dados:

1. **Reconciliação Financeira & Integridade Referencial:** Existência de suspeitas de estornos/reembolsos não conciliados e devoluções órfãs (referenciando pedidos inexistentes na base transacional).
2. **Consolidação Trimestral:** Necessidade de unificação de múltiplos arquivos mensais com agregações por categoria e reshape analítico (GroupBy, Pivot Table e Melt).
3. **Modernização & Arquitetura Corporativa:** Migração de scripts manuais isolados para uma classe de pipeline modular (`ETLPipelineFinal`), com configuração JSON externa, logging contínuo e quarentena de dados inconsistentes.

---

## 🏗️ Arquitetura do Pipeline

```mermaid
flowchart TD
    subgraph EXTRACT ["1. Extração (Extract)"]
        CSV[orders_raw.csv]
        JSON[customers.json]
        XLSX[products.xlsx]
        DEV[devolucoes.csv]
        API[ViaCEP REST API]
    end

    subgraph TRANSFORM ["2. Transformação & Validação (Transform)"]
        CLEAN[Limpeza & Deduplicação]
        TYPES[Tipagem & Padronização]
        VAL_SCHEMA[Validação de Schema]
        VAL_RULES[Validação de Regras de Negócio]
        VAL_REF[Integridade Referencial]
        QUARANTINE[(Quarentena: devolucoes_orfas)]
        MERGE[Left Merges Relacionais]
        RECON[Reconciliação Financeira]
    end

    subgraph LOAD ["3. Carga & Entrega (Load)"]
        TRUSTED_CSV[trusted/pedidos_final.csv]
        TRUSTED_PQ[trusted/pedidos_final.parquet]
        ANALYTICS_XLSX[analytics/relatorio_diretoria.xlsx]
        ANALYTICS_TXT[analytics/relatorio_executivo.txt]
        LOGS[logs/pipeline.log]
    end

    CSV & JSON & XLSX & DEV & API --> CLEAN
    CLEAN --> TYPES
    TYPES --> VAL_SCHEMA --> VAL_RULES --> VAL_REF
    VAL_REF -->|Devolução Órfã D003| QUARANTINE
    VAL_REF -->|Dados Válidos| MERGE
    MERGE --> RECON
    RECON --> TRUSTED_CSV & TRUSTED_PQ & ANALYTICS_XLSX & ANALYTICS_TXT & LOGS
```

---

## 🛡️ Camadas de Validação de Dados

* **Camada 1 — Schema:** Verificação de existência obrigatória de chaves primárias e colunas essenciais (`order_id`, `customer_id`, `valor_reembolso`).
* **Camada 2 — Regras de Negócio:** Detecção e correção defensiva de anomalias contábeis (ex.: valores negativos de reembolso em `D006` corrigidos com `abs()`).
* **Camada 3 — Integridade Referencial:** Identificação de registros órfãos (`D003` / `O9999`) e segregação automática em uma tabela de **quarentena** (`devolucoes_quarentena.csv`), garantindo que apenas transações 100% íntegras componham as métricas da diretoria.

---

## 📊 Principais Indicadores Financeiros (Reconciliação Final)

```
=======================================================
 RELATÓRIO EXECUTIVO — TECHSTORE 360 (PROJETO FINAL)
=======================================================
Total de Pedidos Processados:    9
Pedidos com Devolução/Estorno:   4
-------------------------------------------------------
Faturamento Bruto Total:         R$ 12,676.60
Valor Total Reembolsado:         R$  6,948.40
Faturamento Líquido Real:        R$  5,728.20
-------------------------------------------------------
Ticket Médio Bruto:              R$  1,584.57
Ticket Médio Líquido:            R$    716.02
Categoria Líder em Vendas:       Eletrônicos
=======================================================
```

---

## 📂 Estrutura do Repositório

```
techstore360-etl-pipeline/
├── Lab_4day_TechStore360.ipynb    # Notebook completo, resolvido e com outputs pré-renderizados
├── customers.json                 # Dados brutos de clientes
├── devolucoes.csv                 # Dados brutos de devoluções
├── orders_raw.csv                 # Dados brutos de pedidos
├── products.xlsx                  # Dados brutos de produtos e fornecedores
├── vendas_2024_01.csv             # Vendas de Janeiro
├── vendas_2024_02.csv             # Vendas de Fevereiro
├── vendas_2024_03.csv             # Vendas de Março
├── techstore_final/
│   ├── config/
│   │   └── config.json            # Arquivo de configuração de caminhos e schemas
│   ├── data/
│   │   ├── raw/                   # Camada Raw (dados brutos arquivados)
│   │   ├── trusted/               # Camada Trusted (dados limpos e quarentena)
│   │   │   ├── pedidos_final.csv
│   │   │   ├── pedidos_final.parquet
│   │   │   └── devolucoes_quarentena.csv
│   │   └── analytics/             # Camada Analytics (relatórios finais)
│   │       ├── relatorio_diretoria.xlsx
│   │       └── relatorio_executivo.txt
│   └── logs/
│       └── pipeline.log           # Log de execução com timestamps e severidade
├── .gitignore                     # Configuração de arquivos ignorados no Git
└── README.md                      # Documentação técnica do projeto
```

---

## 💻 Como Executar o Projeto

### Pré-requisitos
- Python 3.10 ou superior
- Jupyter Notebook / Jupyter Lab / VS Code com extensão Python

### Instalação de Dependências
```bash
pip install pandas numpy requests openpyxl pyarrow fastparquet jupyter
```

### Execução via Jupyter
Abra e execute as células sequencialmente do notebook:
```bash
jupyter notebook Lab_4day_TechStore360.ipynb
```

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Python 3
- **Manipulação de Dados:** Pandas, NumPy
- **Consumo de APIs REST:** Requests (com resiliência e timeouts)
- **Persistência de Dados:** OpenPyXL (Excel multi-abas), PyArrow/FastParquet (armazenamento colunar otimizado)
- **Engenharia & Observabilidade:** Logging padrão Python (`logging`), Programação Orientada a Objetos (POO), Clean Code e Type Hinting
