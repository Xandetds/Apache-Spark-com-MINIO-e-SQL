# 03 — Operações DML no Delta Lake (Bronze)

Demonstra as operações **INSERT**, **UPDATE** e **DELETE** nas tabelas Delta Lake do bucket `bronze`, além de **Time Travel** para consulta de versões anteriores — provando o versionamento ACID nativo do Delta Lake.

## Operações realizadas

| Operação | Tabela | Descrição | Resultado |
|----------|--------|-----------|-----------|
| `INSERT` | `artists` | Adiciona 2 novos artistas | 50 → 52 registros |
| `UPDATE` | `artists` | Dobra `monthly_listeners` do gênero Samba | 7 756 439 → 15 512 878 |
| `DELETE` | `plays` | Remove todas as reproduções de `smart_tv` | 2 000 → 1 474 registros |
| `TIME TRAVEL` | `artists` | Lê a versão 0 (estado original) | 50 artistas sem as inserções |

## INSERT — Adicionar novos artistas

O INSERT usa `write` com `mode("append")` para adicionar registros sem sobrescrever os existentes:

```python
new_artists_data = [
    ("id_novo_001", "Brasil", datetime(2024, 1, 15).isoformat(), "Sertanejo", 8_500_000, "Thiago Nogueira"),
    ("id_novo_002", "Brasil", datetime(2023, 6, 10).isoformat(), "Funk",      3_200_000, "MC Vitoria"),
]

schema = df_artists.schema
df_new = spark.createDataFrame(new_artists_data, schema)

(
    df_new.write
    .format("delta")
    .mode("append")
    .save(artists_path)
)
```

```
Total apos INSERT: 52 artistas (+2)
```

## UPDATE — Atualizar monthly_listeners

O `DeltaTable.update()` permite atualizar campos com condição, similar ao `UPDATE ... WHERE` do SQL:

```python
dt_artists = DeltaTable.forPath(spark, artists_path)

dt_artists.update(
    condition = F.col("genre") == "Samba",
    set = {"monthly_listeners": F.col("monthly_listeners") * 2}
)
```

```
Antes do UPDATE (Samba):
+------------+-----+-----------------+
|        name|genre|monthly_listeners|
+------------+-----+-----------------+
|Vitor Vargas|Samba|          7756439|
+------------+-----+-----------------+

Apos UPDATE (Samba - listeners dobrados):
+------------+-----+-----------------+
|        name|genre|monthly_listeners|
+------------+-----+-----------------+
|Vitor Vargas|Samba|         15512878|
+------------+-----+-----------------+
```

## DELETE — Remover reproduções por dispositivo

O `DeltaTable.delete()` remove fisicamente os registros que atendem à condição:

```python
dt_plays = DeltaTable.forPath(spark, plays_path)

dt_plays.delete(condition = F.col("device") == "smart_tv")
```

```
Total antes do DELETE: 2000
Registros smart_tv a remover: 526
Total apos DELETE: 1474 (-526)
```

## Histórico de versões (ACID Log)

O Delta Lake registra automaticamente cada operação no transaction log (`_delta_log/`):

```
=== Historico: artists ===
+-------+-------------------+---------+---------------------------------------+
|version|          timestamp|operation|                    operationParameters|
+-------+-------------------+---------+---------------------------------------+
|      2|2026-05-02 13:02:22|   UPDATE|{predicate -> ["(genre = Samba)"]}     |
|      1|2026-05-02 13:02:12|    WRITE|{mode -> Append, partitionBy -> []}    |
|      0|2026-05-02 12:59:51|    WRITE|{mode -> Overwrite, partitionBy -> []} |
+-------+-------------------+---------+---------------------------------------+

=== Historico: plays ===
+-------+-------------------+---------+-------------------------------------------+
|version|          timestamp|operation|                        operationParameters|
+-------+-------------------+---------+-------------------------------------------+
|      1|2026-05-02 13:02:28|   DELETE|{predicate -> ["(device = smart_tv)"]}     |
|      0|2026-05-02 12:59:59|    WRITE|{mode -> Overwrite, partitionBy -> []}     |
+-------+-------------------+---------+-------------------------------------------+
```

## Time Travel — consultar versão anterior

O Time Travel permite ler qualquer versão anterior da tabela com a opção `versionAsOf`:

```python
df_v0 = (
    spark.read
    .format("delta")
    .option("versionAsOf", 0)
    .load(artists_path)
)
```

```
Versao 0 (original): 50 artistas
Versao atual:        52 artistas

Artistas APENAS na versao atual (inseridos):
+---------------+---------+-----------------+
|           name|    genre|monthly_listeners|
+---------------+---------+-----------------+
|Thiago Nogueira|Sertanejo|          8500000|
|     MC Vitoria|     Funk|          3200000|
+---------------+---------+-----------------+
```

O Delta Lake mantém os arquivos Parquet de cada versão no bucket, permitindo "voltar no tempo" sem precisar de backups externos.
