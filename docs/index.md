# Projeto Apache Spark + Delta Lake + MinIO + MongoDB

Projeto desenvolvido para o curso de Engenharia de Dados com Spark e Delta Lake, lendo os dados de um banco MongoDB e carregando no MinIO.

## Objetivo

Demonstrar um pipeline completo de engenharia de dados seguindo a **Arquitetura Medalhão**:

1. **Extração** de coleções de um banco MongoDB 7.0 (banco não-relacional)
2. **Carga** no MinIO no formato JSON (`landing-zone`)
3. **Conversão** para Delta Lake (`bronze`)
4. **Manipulação** dos dados com operações ACID (INSERT, UPDATE, DELETE)

## Serviços

| Serviço | Porta | Credenciais |
|---------|-------|-------------|
| MongoDB | `27017` | admin / admin123 |
| MinIO API | `9000` | minioadmin / minioadmin |
| MinIO Console | `9001` | minioadmin / minioadmin |
| JupyterLab | `8888` | — |

## Coleções MongoDB

| Coleção | Registros | Descrição |
|---------|-----------|-----------|
| `artists` | 50 | Artistas cadastrados |
| `albums` | 150 | Álbuns vinculados a artistas |
| `tracks` | 500 | Faixas vinculadas a álbuns |
| `users` | 200 | Usuários da plataforma |
| `playlists` | 100 | Playlists criadas por usuários |
| `plays` | 2 000 | Histórico de reproduções |

## Execução Rápida

```bash
# 1. Subir containers
docker compose up -d

# 2. Instalar dependências
uv sync

# 3. Iniciar JupyterLab
uv run jupyter lab
```

Execute os notebooks em ordem: `00` → `01` → `02` → `03`.
