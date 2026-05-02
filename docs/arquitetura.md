# Arquitetura

## Visão Geral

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

## Fluxo Detalhado

```
MongoDB (streamdb)
  ├── artists      (50 docs)
  ├── albums       (150 docs)
  ├── tracks       (500 docs)
  ├── users        (200 docs)
  ├── playlists    (100 docs)
  └── plays        (2.000 docs)
        │
        ▼  Notebook 01 — pymongo + boto3
MinIO: landing-zone/
  ├── artists/artists.json      (9,0 KB)
  ├── albums/albums.json        (29,5 KB)
  ├── tracks/tracks.json        (98,4 KB)
  ├── users/users.json          (40,7 KB)
  ├── playlists/playlists.json  (72,1 KB)
  └── plays/plays.json          (403,4 KB)
        │
        ▼  Notebook 02 — Apache Spark + Delta Lake
MinIO: bronze/
  ├── artists/    (Delta Table — version 0: WRITE)
  ├── albums/     (Delta Table — version 0: WRITE)
  ├── tracks/     (Delta Table — version 0: WRITE)
  ├── users/      (Delta Table — version 0: WRITE)
  ├── playlists/  (Delta Table — version 0: WRITE)
  └── plays/      (Delta Table — version 0: WRITE)
        │
        ▼  Notebook 03 — DML ACID
  artists: version 1 (INSERT +2), version 2 (UPDATE Samba)
  plays:   version 1 (DELETE smart_tv -526 registros)
  Time Travel: leitura da version 0 de artists
```

## Arquitetura Medalhão

| Camada | Bucket | Formato | Descrição |
|--------|--------|---------|-----------|
| **Landing Zone** | `landing-zone` | JSON Lines | Dados brutos extraídos do MongoDB, sem transformação |
| **Bronze** | `bronze` | Delta Lake | Dados convertidos para formato colunar com transaction log ACID |

## Tecnologias

| Tecnologia | Versão | Papel |
|------------|--------|-------|
| Apache Spark | 3.5.3 | Processamento distribuído dos dados |
| Delta Lake | 3.2.0 | Formato de tabela com suporte ACID e versionamento |
| MinIO | 2025-02-03 | Object Storage compatível com S3 |
| MongoDB | 7.0 | Banco de dados não-relacional de origem |
| Python | 3.11 | Linguagem principal |
| UV | latest | Gerenciador de pacotes e ambientes virtuais |
| Docker Compose | v2+ | Orquestração dos containers |

## Decisões de Projeto

- **JSON Lines** na landing-zone: formato nativo do Spark para leitura de JSONs, um objeto por linha
- **Delta Lake** (não Iceberg): requisito do trabalho, formato com suporte a DML e Time Travel
- **Dados sintéticos** com Faker: dados realistas em português BR sem dependência de fontes externas
- **JARs no classpath**: `hadoop-aws`, `aws-java-sdk-bundle` e JARs do Delta copiados para `pyspark/jars/` para garantir carregamento antes da inicialização das extensões Spark
