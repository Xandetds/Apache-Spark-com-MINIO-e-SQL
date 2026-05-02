# 02 — Camada Bronze: `landing-zone` → Delta Lake

Lê os arquivos JSON da `landing-zone` com **Apache Spark** e converte cada coleção para uma **tabela Delta Lake** no bucket `bronze`, estabelecendo a primeira camada com suporte ACID da Arquitetura Medalhão.

## Objetivo

Converter dados brutos (JSON) para formato colunar (Delta Lake / Parquet) com transaction log, habilitando:

- Leitura eficiente via predicado (column pruning, predicate pushdown)
- Transações ACID nas operações subsequentes
- Versionamento e Time Travel

## Configuração da SparkSession

Todos os JARs necessários (`delta-spark`, `hadoop-aws`, `aws-java-sdk-bundle`) são copiados para `pyspark/jars/` antes de iniciar o Spark, garantindo que estejam no classpath da JVM durante a inicialização das extensões Delta.

```python
spark = (
    SparkSession.builder
    .appName("landing-to-bronze")
    .config("spark.sql.extensions",
            "io.delta.sql.DeltaSparkSessionExtension")
    .config("spark.sql.catalog.spark_catalog",
            "org.apache.spark.sql.delta.catalog.DeltaCatalog")
    .config("spark.hadoop.fs.s3a.endpoint",               MINIO_ENDPOINT)
    .config("spark.hadoop.fs.s3a.access.key",             MINIO_ACCESS_KEY)
    .config("spark.hadoop.fs.s3a.secret.key",             MINIO_SECRET_KEY)
    .config("spark.hadoop.fs.s3a.path.style.access",      "true")
    .config("spark.hadoop.fs.s3a.impl",
            "org.apache.hadoop.fs.s3a.S3AFileSystem")
    .config("spark.hadoop.fs.s3a.connection.ssl.enabled", "false")
    .config("spark.driver.memory", "2g")
    .getOrCreate()
)
```

## Leitura e escrita em Delta Lake

```python
COLLECTIONS = ["artists", "albums", "tracks", "users", "playlists", "plays"]

for col in COLLECTIONS:
    src  = f"s3a://{LANDING}/{col}/{col}.json"
    dest = f"s3a://{BRONZE}/{col}"

    df = spark.read.json(src)

    (
        df.write
        .format("delta")
        .mode("overwrite")
        .save(dest)
    )

    count = spark.read.format("delta").load(dest).count()
    print(f"  {col}: {count} registros")
```

## Schemas gerados

O Spark infere automaticamente o schema a partir do JSON:

=== artists ===
```
root
 |-- _id: string
 |-- country: string
 |-- created_at: string
 |-- genre: string
 |-- monthly_listeners: long
 |-- name: string
```

=== albums ===
```
root
 |-- _id: string
 |-- artist_id: string
 |-- label: string
 |-- release_year: long
 |-- title: string
 |-- total_tracks: long
```

=== tracks ===
```
root
 |-- _id: string
 |-- album_id: string
 |-- duration_sec: long
 |-- explicit: boolean
 |-- plays_count: long
 |-- title: string
 |-- track_number: long
```

=== plays ===
```
root
 |-- _id: string
 |-- device: string
 |-- duration_played_sec: long
 |-- played_at: string
 |-- track_id: string
 |-- user_id: string
```

## Saída esperada

```
Spark versao: 3.5.3
extensions: io.delta.sql.DeltaSparkSessionExtension
catalog: org.apache.spark.sql.delta.catalog.DeltaCatalog

  artists: 50 registros
  albums: 150 registros
  tracks: 500 registros
  users: 200 registros
  playlists: 100 registros
  plays: 2000 registros

Camada bronze concluida.
```

## Histórico Delta (version 0)

Cada tabela é criada na versão `0` com a operação `WRITE (Overwrite)`:

```
artists:
+-------+-------------------+---------+
|version|timestamp          |operation|
+-------+-------------------+---------+
|0      |2026-05-02 12:59:51|WRITE    |
+-------+-------------------+---------+

plays:
+-------+-------------------+---------+
|version|timestamp          |operation|
+-------+-------------------+---------+
|0      |2026-05-02 12:59:59|WRITE    |
+-------+-------------------+---------+
```
