# 📦 DataOps Mini Lab

Um pipeline de dados local construído com boas práticas de **DataOps**, integrando ingestão de arquivos CSV, armazenamento em banco de dados analítico e controle de versão com Git.

---

## 🎯 Objetivo

Este projeto tem como objetivo demonstrar, de forma prática, os fundamentos de um pipeline de dados moderno:

- Ingestão de dados brutos a partir de arquivos CSV
- Armazenamento em banco de dados analítico local (DuckDB)
- Organização por camadas (raw → warehouse)
- Controle de versão com Git e GitHub
- Ambiente reproduzível com Python virtual environment

---

## 🗂️ Estrutura do Projeto

```
dataops-mini-lab/
├── data/
│   └── raw/                    # Arquivos CSV de entrada
│       └── orders_2026_03_23.csv
├── ingestion/
│   └── load_orders.py          # Script de ingestão e transformação
├── warehouse/                  # Banco de dados DuckDB (ignorado pelo .gitignore)
├── docs/                       # Documentação adicional
├── .gitignore
└── README.md
```

---

## 🛠️ Tecnologias

| Ferramenta | Uso |
|---|---|
| Python 3.x | Linguagem principal |
| Pandas | Leitura e manipulação de CSV |
| DuckDB | Banco de dados analítico local |
| Git + GitHub | Controle de versão |

---

## ⚙️ Como Rodar Localmente

### 1. Clone o repositório

```bash
git clone https://github.com/lalinhos/dataops-mini-lab.git
cd dataops-mini-lab
```

### 2. Crie e ative o ambiente virtual

```bash
python -m venv .venv
.venv\Scripts\Activate.ps1   # Windows
# ou
source .venv/bin/activate     # Linux/Mac
```

### 3. Instale as dependências

```bash
pip install pandas duckdb
```

### 4. Execute o script de ingestão

```bash
python ingestion\load_orders.py
```

## 📌 O que o script faz

1. Lê o arquivo CSV da pasta `data/raw/`
2. Conecta ao banco de dados DuckDB em `warehouse/local.duckdb`
3. Cria a tabela `raw_orders` com tipagem explícita
4. Exibe um preview dos dados e um resultado agregado por status do pedido

---

Desenvolvido por como parte de um estudo prático de DataOps.
