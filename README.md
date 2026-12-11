# Music Library System

A Python `Song` class that stores each song's name, artist and genre, and tracks:

- the total number of songs
- all unique artists and genres
- the number of songs per genre and per artist

## Setup

```bash
pipenv install
pipenv shell
pytest
```

## Usage

Run this from inside the `lib` folder:

```python
from song import Song

Song("Halo", "Beyonce", "Pop")
Song("99 Problems", "Jay-Z", "Rap")

print(Song.count)         # 2
print(Song.genres)        # ['Pop', 'Rap']
print(Song.artists)       # ['Beyonce', 'Jay-Z']
print(Song.genre_count)   # {'Pop': 1, 'Rap': 1}
print(Song.artist_count)  # {'Beyonce': 1, 'Jay-Z': 1}
```

## Screenshot

![All 6 tests passing](ivan.png)
