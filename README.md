# Projeto Apache Spark + Delta Lake + MinIO + MongoDB

Projeto desenvolvido para o curso de Engenharia de Dados com Spark e Delta Lake, lendo os dados de um banco MongoDB e carregando no MinIO.

**📖 [Documentação completa](https://xandetds.github.io/Apache-Spark-com-MINIO-e-SQL/)**

1. **Extração** de coleções de um banco MongoDB 7.0
2. **Carga** no MinIO (Object Storage compatível com S3) no formato JSON
3. **Conversão** para formato Delta Lake
4. **Manipulação** dos dados com comandos DML (INSERT, UPDATE, DELETE)

## Arquitetura

```
┌─────────────────┐     ┌──────────────────┐     ┌───────────────────┐
│    MongoDB      │────▶│   MinIO (S3)     │────▶│   MinIO (S3)      │
│    7.0          │     │   landing-zone/  │     │   bronze/         │
│                 │     │   (JSONs)        │     │   (Delta Tables)  │
│    streamdb     │     │                  │     │                   │
│    6 coleções   │     │  1 JSON/coleção  │     │   INSERT/UPDATE   │
│                 │     │                  │     │   DELETE/HISTORY  │
└─────────────────┘     └──────────────────┘     └───────────────────┘
     Notebook 00             Notebook 01            Notebooks 02/03
     (Setup)                 (Extração)             (Delta + DML)
```

## Pré-requisitos

- **Linux** (Ubuntu 24.04 ou WSL do Windows 11)
- **Docker** e **Docker Compose** v2+
- **Python 3.11** (PySpark 3.5.3 requer Python ≤ 3.12)
- **Java 11** (OpenJDK)
- **UV** (gerenciador de pacotes Python) — [instalação](https://github.com/astral-sh/uv)

## Setup do Ambiente

### 1. Subir os Containers (MongoDB + MinIO)

```bash
docker compose up -d
```

**Containers criados:**

| Container | Imagem                                     | Portas |
|-----------|---------------------------------------------|--------|
| mongodb   | `mongo:7.0`                                 | `27017` |
| minio     | `minio/minio:RELEASE.2025-02-03T21-03-04Z` | `9000`, `9001` |

**Credenciais:**

| Serviço  | Usuário      | Senha        |
|----------|-------------|---------------|
| MongoDB  | `admin`      | `admin123`   |
| MinIO    | `minioadmin` | `minioadmin` |

**Console MinIO:** http://localhost:9001

### 2. Configurar Variáveis de Ambiente

Crie o arquivo de configuração a partir do template fornecido:

```bash
cp .env.example .env
```

### 3. Configurar o Ambiente Python

```bash
uv sync
```

### 4. Criar os Buckets no MinIO

Acesse http://localhost:9001, faça login e crie os buckets:
- `landing-zone`
- `bronze`

Gere também uma **Access Key** em **Access Keys → Create Access Key** e atualize o `.env`.

### 5. Iniciar o JupyterLab

```bash
uv run jupyter lab
```

## Executando o Projeto

Execute os notebooks **em ordem**:

| # | Notebook | Descrição |
|---|----------|-----------|
| 0 | `00_setup_mongodb.ipynb` | Gera dados sintéticos com Faker e popula 6 coleções no MongoDB |
| 1 | `01_mongodb_to_landing.ipynb` | Extrai todas as coleções do MongoDB → JSON no MinIO (`landing-zone`) |
| 2 | `02_landing_to_bronze.ipynb` | Lê JSONs do MinIO e converte para Delta Lake (bucket `bronze`) |
| 3 | `03_dml_delta.ipynb` | Executa comandos DML (INSERT, UPDATE, DELETE), exibe HISTORY e TIME TRAVEL |

> **Importante:** Selecione o ambiente virtual (`.venv`) como Kernel do Jupyter antes de executar.

## Coleções MongoDB (`streamdb`)

| Coleção | Registros | Descrição |
|---------|-----------|-----------|
| `artists` | 50 | Artistas cadastrados na plataforma |
| `albums` | 150 | Álbuns vinculados a artistas |
| `tracks` | 500 | Faixas vinculadas a álbuns |
| `users` | 200 | Usuários da plataforma |
| `playlists` | 100 | Playlists criadas por usuários |
| `plays` | 2 000 | Histórico de reproduções |

## Estrutura do Projeto

```
Apache-Spark-com-MINIO-e-SQL/
├── docker-compose.yml                    # MongoDB 7.0 + MinIO
├── .env.example                          # Template de variáveis de ambiente
├── pyproject.toml                        # Dependências Python (UV)
├── .python-version                       # Python 3.11
├── mkdocs.yml                            # Configuração da documentação
├── docs/                                 # Documentação MkDocs
│   ├── index.md
│   ├── arquitetura.md
│   └── notebooks/
│       ├── 00_setup.md
│       ├── 01_extracao.md
│       ├── 02_bronze.md
│       └── 03_dml.md
├── notebooks/                            # Notebooks Jupyter
│   ├── 00_setup_mongodb.ipynb            # Setup: dados sintéticos → MongoDB
│   ├── 01_mongodb_to_landing.ipynb       # Extração: MongoDB → MinIO (JSON)
│   ├── 02_landing_to_bronze.ipynb        # Conversão: JSON → Delta Lake
│   └── 03_dml_delta.ipynb               # DML: INSERT, UPDATE, DELETE
└── README.md
```

## Tecnologias Utilizadas

- **Apache Spark 3.5.3** (PySpark) — Motor de processamento distribuído
- **Delta Lake 3.2.0** — Formato de armazenamento com suporte ACID
- **MinIO** — Object Storage compatível com S3
- **MongoDB 7.0** — Banco de dados não-relacional (documento)
- **Docker Compose** — Orquestração de containers
- **Python 3.11** com UV

## Conceitos Demonstrados

- **Extração de dados** de banco não-relacional (MongoDB)
- **Object Storage** como repositório de dados (MinIO/S3)
- **Delta Lake** como formato de armazenamento lakehouse
- **Transações ACID** em data lakes
- **DML** (INSERT, UPDATE, DELETE) em tabelas Delta
- **Versionamento** de dados (History e Time Travel)
- **Arquitetura Medalhão** (Landing Zone → Bronze)

## Links e Referências

- **[Documentação MkDocs](https://xandetds.github.io/Apache-Spark-com-MINIO-e-SQL/)** — Guia completo do projeto
- [Delta Lake - Releases](https://docs.delta.io/latest/releases.html)
- [Delta Spark - Maven Repository](https://mvnrepository.com/artifact/io.delta/delta-spark)
- [MinIO - Documentação](https://min.io/docs/minio/linux/index.html)
- [MongoDB - Docker Hub](https://hub.docker.com/_/mongo)
