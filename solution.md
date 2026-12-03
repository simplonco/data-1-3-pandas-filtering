---
title: "1.3 Pandas - Filtering - Solution"
description: "Filtre les données d'un DataFrame Pandas avec des conditions, trie-les selon une colonne et calcule des statistiques simples."
show_toc: true
parent: "1.3 Pandas - Filtering"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-1-3-pandas-filtering/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code trouve les mêmes résultats, il est tout aussi valable !

Dans un notebook, il suffit d'écrire une expression sur la dernière ligne d'une cellule pour l'afficher. Ici, on utilise `print(...)` pour que le code fonctionne aussi dans un script Python. Les sorties en commentaire ont été obtenues avec pandas 2 (la version de Google Colab).

## Mission 1

> Display the first 10 rows of the following file. Store the DataFrame in `df`.

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/simplonco/data-1-3-pandas-filtering/main/data/imdb_1000.csv", sep=",")

# Affiche les 10 premières lignes, de The Shawshank Redemption à Fight Club
print(df.head(10))
```

```python
print(df.shape)
# (979, 6)
```

Le fichier contient 979 films et 6 colonnes : `star_rating`, `title`, `content_rating`, `genre`, `duration` et `actors_list`.

## Mission 2

> Sort your dataframe in ascending order according to the star_rating column.

```python
df_sorted = df.sort_values("star_rating", ascending=True)
print(df_sorted[["star_rating", "title", "genre"]].head())
#      star_rating        title   genre
# 978          7.4  Wall Street   Crime
# 950          7.4        Bound   Crime
# 949          7.4   Home Alone  Comedy
# 948          7.4   Frances Ha  Comedy
# 947          7.4   Eraserhead   Drama
```

`ascending=True` est la valeur par défaut : `df.sort_values("star_rating")` donne le même résultat. Pour trier du mieux noté au moins bien noté, on écrit `ascending=False`.

`sort_values` renvoie un nouveau DataFrame et ne modifie pas `df`. Beaucoup de films ont la note 7.4 : l'ordre des films à égalité peut changer selon la version de Pandas.

## Mission 3

> What is the median star rating?

```python
print(df["star_rating"].median())
# 7.8
```

> What is the genre of the most highly rated film?

```python
print(df.loc[df["star_rating"].idxmax(), "genre"])
# Crime
```

`idxmax()` renvoie l'en-tête de la ligne qui contient la note maximale. On le donne ensuite à `loc`, avec le nom de la colonne voulue.

Autre écriture possible, avec un filtre : on garde les films dont la note est égale à la note maximale.

```python
print(df.loc[df["star_rating"] == df["star_rating"].max(), "genre"])
# 0    Crime
# Name: genre, dtype: object
```

> How many (in percentage) of films belong to each genre?

```python
print(df["genre"].value_counts(normalize=True) * 100)
# genre
# Drama        28.396323
# Comedy       15.934627
# Action       13.891726
# Crime        12.665986
# Biography     7.865169
# Adventure     7.660878
# Animation     6.332993
# Horror        2.962206
# Mystery       1.634321
# Western       0.919305
# Sci-Fi        0.510725
# Thriller      0.510725
# Film-Noir     0.306435
# Family        0.204290
# History       0.102145
# Fantasy       0.102145
# Name: proportion, dtype: float64
```

`value_counts()` compte le nombre de films par genre. Avec `normalize=True`, il renvoie une proportion (entre 0 et 1) : on la multiplie par 100 pour obtenir un pourcentage.

## Mission 4

> Display only the rows with films that belong to the lowest rated genre (based on the average rating of the films in this genre).

On calcule d'abord la note moyenne de chaque genre avec `groupby`, puis on cherche le genre dont la moyenne est la plus basse.

```python
genre_means = df.groupby("genre")["star_rating"].mean()
print(genre_means.sort_values().head(3))
# genre
# Thriller    7.680000
# Fantasy     7.700000
# Horror      7.806897
# Name: star_rating, dtype: float64

lowest_genre = genre_means.idxmin()
print(lowest_genre)
# Thriller
```

Il ne reste plus qu'à filtrer les films de ce genre :

```python
print(df.loc[df["genre"] == lowest_genre, ["star_rating", "title", "genre"]])
#      star_rating                      title     genre
# 350          8.0          Shadow of a Doubt  Thriller
# 496          7.8                     Misery  Thriller
# 728          7.6         La piel que habito  Thriller
# 848          7.5  The Man Who Knew Too Much  Thriller
# 902          7.5                     Frenzy  Thriller
```

Le filtre affiche toutes les colonnes si on écrit seulement `df.loc[df["genre"] == lowest_genre]` : ici, on en garde trois pour que l'affichage reste lisible.

## Mission 5

> Display films which are longer than 200 minutes **and** which belong to a genre with a name containing the letter 'h' (either lower case or upper case).

```python
long_films = df["duration"] > 200
genre_with_h = df["genre"].str.contains("h", case=False)

print(df.loc[long_films & genre_with_h, ["title", "genre", "duration"]])
#          title      genre  duration
# 630  Malcolm X  Biography       202
```

`str.contains` teste si chaque valeur de la colonne contient un texte. Avec `case=False`, il ne tient pas compte des majuscules : il trouve `h` comme `H`. On peut aussi écrire `str.contains("h|H")` : le `|` veut dire « ou ».

Les deux conditions sont combinées avec `&` (et non `and`), comme vu dans la ressource.

## Mission 6

> Which **actor trio** is mentioned most often in the entire dataframe?

Chaque valeur de la colonne `actors_list` contient un trio d'acteurs. Il suffit de compter combien de fois chaque trio apparaît, puis de garder le premier.

```python
print(df["actors_list"].value_counts().head(1))
# actors_list
# [u'Daniel Radcliffe', u'Emma Watson', u'Rupert Grint']    6
# Name: count, dtype: int64
```

`value_counts()` trie les résultats du plus fréquent au moins fréquent. Le trio de la saga Harry Potter apparaît dans 6 films.

Autre écriture possible : `df["actors_list"].mode()`, qui renvoie directement la valeur la plus fréquente.
