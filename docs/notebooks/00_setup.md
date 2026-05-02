# 00 — Setup MongoDB

Gera dados sintéticos com **Faker** e popula o banco `streamdb` no MongoDB com 6 coleções que simulam uma plataforma de streaming de música.

## Objetivo

Criar uma base de dados não-relacional realista sem depender de fontes externas. Todos os dados são gerados com `Faker('pt_BR')` e `random.seed(42)` para garantir reprodutibilidade.

## Coleções criadas

| Coleção | Registros | Descrição |
|---------|-----------|-----------|
| `artists` | 50 | Artistas com nome, gênero, país e ouvintes mensais |
| `albums` | 150 | Álbuns vinculados a artistas por `artist_id` |
| `tracks` | 500 | Faixas vinculadas a álbuns por `album_id` |
| `users` | 200 | Usuários com plano (free / premium / family) |
| `playlists` | 100 | Playlists criadas por usuários com lista de `track_ids` |
| `plays` | 2 000 | Histórico de reproduções com dispositivo e duração |

## Dependências

```python
import os
import random
from datetime import datetime

from dotenv import load_dotenv
from faker import Faker
from pymongo import MongoClient
```

## Geração dos dados

### Artistas

```python
GENRES = ['Pop', 'Rock', 'Samba', 'Forró', 'MPB', 'Funk', 'Hip-Hop', 'Eletrônico', 'Sertanejo', 'Jazz']

artists = []
for _ in range(50):
    artists.append({
        'name': fake.name(),
        'genre': random.choice(GENRES),
        'country': fake.country(),
        'monthly_listeners': random.randint(1_000, 10_000_000),
        'created_at': fake.date_time_between(start_date='-5y', end_date='now'),
    })

result = db['artists'].insert_many(artists)
```

### Álbuns

```python
albums = []
for _ in range(150):
    albums.append({
        'title': fake.catch_phrase(),
        'artist_id': str(random.choice(artist_ids)),
        'release_year': random.randint(1990, 2024),
        'total_tracks': random.randint(5, 20),
        'label': fake.company(),
    })
```

### Faixas

```python
tracks = []
for _ in range(500):
    tracks.append({
        'title': fake.bs().title(),
        'album_id': str(random.choice(album_ids)),
        'duration_sec': random.randint(90, 420),
        'track_number': random.randint(1, 20),
        'plays_count': random.randint(0, 5_000_000),
        'explicit': random.choice([True, False]),
    })
```

### Usuários

```python
PLANS = ['free', 'premium', 'family']

users = []
for _ in range(200):
    users.append({
        'username': fake.user_name(),
        'email': fake.email(),
        'plan': random.choice(PLANS),
        'country': 'BR',
        'birth_date': str(fake.date_of_birth(minimum_age=13, maximum_age=70)),
        'registered_at': fake.date_time_between(start_date='-3y', end_date='now'),
    })
```

### Plays (Histórico de Reproduções)

```python
plays = []
for _ in range(2000):
    played_at = fake.date_time_between(start_date='-1y', end_date='now')
    plays.append({
        'user_id': str(random.choice(user_ids)),
        'track_id': str(random.choice(track_ids)),
        'played_at': played_at,
        'duration_played_sec': random.randint(10, 420),
        'device': random.choice(['mobile', 'desktop', 'tablet', 'smart_tv']),
    })
```

## Saída esperada

```
Conectado ao MongoDB: streamdb
Coleções limpas.
50 artistas inseridos.
150 álbuns inseridos.
500 faixas inseridas.
200 usuários inseridos.
100 playlists inseridas.
2000 reproduções inseridas.

=== Contagem por coleção ===
  artists: 50 documentos
  albums: 150 documentos
  tracks: 500 documentos
  users: 200 documentos
  playlists: 100 documentos
  plays: 2000 documentos

Conexão encerrada.
```
