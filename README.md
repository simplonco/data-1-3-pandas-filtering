---
title: "1.3 Pandas - Filtering"
description: "Filtre les données d'un DataFrame Pandas avec des conditions, trie-les selon une colonne et calcule des statistiques simples."
show_toc: true
---

## Introduction

Dans cette ressource, tu apprendras à sélectionner des données en utilisant les filtres.

![](images/pandas-filtering.jpeg)

## Objectifs

- ✅ Apprendre à utiliser les filtres avec la bibliothèque Pandas
- ✅ Ordonner les données en fonction d'une colonne
- ✅ Obtenir des informations statistiques des données

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "1.2 Pandas - Slicing"](https://simplonco.github.io/data-1-2-pandas-slicing/)

## Connaissances théoriques

### Filtrer des données

Avec Pandas, tu peux filtrer les données que tu souhaites afficher suivant leurs valeurs.

Reprenons notre exemple de fruits :

|  | apple | pear |
| --- | ----- | ---- |
| **last year** | 1 | 2 |
| **last month** | 3 | 4 |
| **today** | 5 | 6 |

**Tests logiques**  
Je peux appliquer un test logique à une Série (= une colonne) ou bien à tout le DataFrame.

Test logique pour le DataFrame entier, j'obtiens un DataFrame rempli de booléens :

```python
df == 3
```

|  | apple | pear |
| --- | ----- | ---- |
| **last year** | False | False |
| **last month** | True | False |
| **today** | False | False |

Test logique pour une Série, j'obtiens une Série remplie de booléens :

```python
df['apple'] >= 3
```

|  | apple |
| --- | ----- |
| **last year** | False |
| **last month** | True |
| **today** | True |

**Filtrer avec un .loc**  
Rappelons-nous que la syntaxe du .loc permet de filtrer sur des lignes en fonction de leur en-tête de ligne. Comme ici :

```python
df.loc[['last month', 'today']]
```

|  | apple | pear |
| --- | ----- | ---- |
| last month | 3 | 4 |
| today | 5 | 6 |

Je vais maintenant faire le même filtre, mais en indiquant au .loc de ne conserver que les lignes pour lesquelles ma Série renvoyait des "True".

```python
df.loc[ df['apple'] >= 3 ]
```

|  | apple | pear |
| --- | ----- | ---- |
| last month | 3 | 4 |
| today | 5 | 6 |

> **Attention**  
> Pour mettre plusieurs critères, Pandas n'utilise pas la syntaxe standard Python. Il faut utiliser la syntaxe suivante :
>
> * `or` doit être remplacé par `|`
> * `and` doit être remplacé par `&`
>
> Par exemple :  
> `df.loc[ (df['apple'] >= 3) &  (df['pear'] < 6)]`

## Ressources

**Un toujours très bon "cheatsheet"**

[https://pandas.pydata.org/Pandas_Cheat_Sheet.pdf](https://pandas.pydata.org/Pandas_Cheat_Sheet.pdf)
{:.alert-info}

## Challenge

![](images/imdb.jpg)

Dans ce challenge, tu vas devoir réaliser une nouvelle série de missions pour apprendre à utiliser pandas.

Crée toi une copie du notebook ci-après pour démarrer le challenge : [1.3 Pandas - Filtering](https://colab.research.google.com/github/simplonco/data-1-3-pandas-filtering/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous. Les consignes sont en anglais.

### Mission 1

Display the first 10 rows [of the following file](https://raw.githubusercontent.com/simplonco/data-1-3-pandas-filtering/main/data/imdb_1000.csv). Store the DataFrame in `df`.

```python
import pandas as pd
df = pd.read_csv()
```

### Mission 2

Sort your dataframe in ascending order according to the star_rating column.  
[This resource could be useful](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.sort_values.html).

First expected rows:

![](images/sortie-attendue-mission-2.png)

Plusieurs films ont la même note : l'ordre des films à égalité peut être différent chez toi.

### Mission 3

Answer the question below:

- What is the median star rating? [This resource could be useful](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.median.html) - *expected result: 7.8*
- What is the genre of the most highly rated film? [This resource could be useful](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.max.html) - *expected result: Crime*
- How many (in percentage) of films belong to each genre? [This resource could be useful](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.value_counts.html)

*First expected rows:*

![](images/sortie-attendue-mission-3.png)

### Mission 4

Display only the rows with films that belong to the lowest rated genre (based on the average rating of the films in this genre).  
[This resource could be useful](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html)

### Mission 5

Display films which are longer than 200 minutes **and** which belong to a genre with a name containing the letter 'h' (either lower case or upper case).

You should get only one film: `Malcolm X`

### Mission 6

Which **actor trio** is mentioned most often in the entire dataframe?

You should get : `'Daniel Radcliffe', 'Emma Watson', 'Rupert Grint'`

### Critères de réussite

* Toutes les missions ont été réalisées

---

[Voir la solution](solution){:.alert-info}
