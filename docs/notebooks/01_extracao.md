# 01 — Extração: MongoDB → MinIO `landing-zone`

Lê todas as 6 coleções do MongoDB via `pymongo` e salva cada uma como arquivo **JSON Lines** no bucket `landing-zone` do MinIO, usando `boto3` para o upload via protocolo S3.

## Objetivo

Mover os dados do banco não-relacional para o Object Storage (MinIO), preservando a estrutura original dos documentos no formato JSON Lines — um objeto por linha, nativo para leitura pelo Apache Spark.

| Origem | Destino |
|--------|---------|
| `streamdb.artists` | `s3://landing-zone/artists/artists.json` |
| `streamdb.albums` | `s3://landing-zone/albums/albums.json` |
| `streamdb.tracks` | `s3://landing-zone/tracks/tracks.json` |
| `streamdb.users` | `s3://landing-zone/users/users.json` |
| `streamdb.playlists` | `s3://landing-zone/playlists/playlists.json` |
| `streamdb.plays` | `s3://landing-zone/plays/plays.json` |

## Dependências

```python
import io
import json
import os
from datetime import datetime

import boto3
from botocore.client import Config
from bson import ObjectId
from dotenv import load_dotenv
from pymongo import MongoClient
```

## Conexões

```python
mongo = MongoClient(os.getenv('MONGO_URI'))
db = mongo[os.getenv('MONGO_DB')]

s3 = boto3.client(
    's3',
    endpoint_url=os.getenv('MINIO_ENDPOINT'),
    aws_access_key_id=os.getenv('MINIO_ACCESS_KEY'),
    aws_secret_access_key=os.getenv('MINIO_SECRET_KEY'),
    config=Config(signature_version='s3v4'),
)
```

## Serialização de tipos MongoDB

O MongoDB utiliza tipos nativos (`ObjectId`, `datetime`) que não são serializáveis pelo JSON padrão. Um encoder customizado converte ambos para `str`:

```python
class MongoEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, ObjectId):
            return str(obj)
        if isinstance(obj, datetime):
            return obj.isoformat()
        return super().default(obj)
```

## Extração e upload

```python
COLLECTIONS = ['artists', 'albums', 'tracks', 'users', 'playlists', 'plays']

for col_name in COLLECTIONS:
    docs = list(db[col_name].find())

    # JSON Lines: um objeto JSON por linha
    jsonl = '\n'.join(json.dumps(doc, cls=MongoEncoder) for doc in docs)
    payload = jsonl.encode('utf-8')

    key = f'{col_name}/{col_name}.json'
    s3.put_object(
        Bucket=LANDING,
        Key=key,
        Body=io.BytesIO(payload),
        ContentType='application/json',
    )
    print(f'  {col_name}: {len(docs)} docs → s3://{LANDING}/{key}')
```

## Saída esperada

```
MongoDB: streamdb
MinIO bucket: landing-zone

  artists: 50 docs → s3://landing-zone/artists/artists.json
  albums: 150 docs → s3://landing-zone/albums/albums.json
  tracks: 500 docs → s3://landing-zone/tracks/tracks.json
  users: 200 docs → s3://landing-zone/users/users.json
  playlists: 100 docs → s3://landing-zone/playlists/playlists.json
  plays: 2000 docs → s3://landing-zone/plays/plays.json

Extração concluída.
```

## Verificação — arquivos no MinIO

```
Arquivos em "landing-zone":
  albums/albums.json        (29.5 KB)
  artists/artists.json      ( 9.0 KB)
  playlists/playlists.json  (72.1 KB)
  plays/plays.json          (403.4 KB)
  tracks/tracks.json        (98.4 KB)
  users/users.json          (40.7 KB)
```
