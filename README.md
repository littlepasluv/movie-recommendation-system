# Movie Recommendation System

Build a recommender that suggests movies similar to one the user likes, using both **genre-based content filtering** and **item-based collaborative filtering**. Includes a popularity baseline, three worked examples, unknown-title handling and a cold-start explanation.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/littlepasluv/movie-recommendation-system/blob/main/movie_recommendation_system.ipynb)

> **If the badge does not open:** check that the repository is named `movie-recommendation-system`, that it is public, and that your default branch is `main`.

## Dataset and credit

This run uses the **VirtualWorks AI & Machine Learning practice files supplied with Task 4**, not MovieLens:

- `movies.csv`: 640 fictional movies with `movieId`, `title` and pipe-separated `genres`.
- `ratings.csv`: 41,866 ratings from 520 fictional users, on a 0.5–5.0 star scale.
- The columns follow the MovieLens format so the same code can be reused with `ml-latest-small`.
- Titles, users and ratings were invented by VirtualWorks for internship practice. The supplied task notes permit their use in this task and in a portfolio.
- **No MovieLens data or licence applies to this run.** If you replace these files with MovieLens, credit GroupLens and follow the licence at https://grouplens.org/datasets/movielens/.

## What is included

- `movie_recommendation_system.ipynb` — the complete, executed notebook with printed outputs and plots.
- `movies.csv` and `ratings.csv` — the practice dataset.
- `images/genre_counts.png` — number of movies per genre.
- `images/popularity_baseline.png` — the top ten popular movies with the minimum-rating rule.
- `requirements.txt` — the Python packages needed to run locally.

## Method

### 1. Content-based filtering

`CountVectorizer` turns each pipe-separated genre list into a binary vector over 17 genres. Cosine similarity is computed between every pair of movies. `recommend(title, n=5)` removes the source movie and returns the five nearest neighbours with their genres, average rating, rating count and similarity.

Lookup is case-insensitive. An unknown title returns a clear message and a possible close match instead of raising an opaque indexing error.

### 2. Popularity baseline

The baseline ranks movies by average rating **only when they have at least 50 ratings**. This filters out one- or two-rating five-star outliers while retaining **252 of the 640 movies** (about 39% of the catalog). The threshold is a transparent compromise: lower values include more niche movies; higher values make the averages more stable but reduce choice.

![Top ten movies with at least 50 ratings](images/popularity_baseline.png)

| Rank | Movie | Average rating | Rating count |
| ---: | --- | ---: | ---: |
| 1 | Pallavi and the Railway (2014) | 4.7045 | 66 |
| 2 | Quiet Bazaars (2007) | 4.6340 | 97 |
| 3 | Circus of Blue Hollow (2001) | 4.5645 | 124 |
| 4 | The Silent Signal (2024) | 4.5603 | 58 |
| 5 | Nikhil and the Monsoon (2000) | 4.5000 | 85 |
| 6 | The Invisible Railway (2017) | 4.5000 | 71 |
| 7 | The Iron Signal (2009) | 4.4541 | 109 |
| 8 | Railway of Mirpur (2010) | 4.4423 | 52 |
| 9 | Signal of Mirpur (2001) | 4.4145 | 76 |
| 10 | Hollow Fortresss (1992) | 4.4104 | 67 |

### 3. Optional item-based collaborative filtering

A 520 × 640 user–movie matrix is built from the ratings. Each observed rating is centred by subtracting that movie's mean; missing entries remain zero. Cosine nearest neighbours over the transposed matrix find movies with similar **audience rating patterns**, even when their genres differ.

Only 12.58% of matrix cells contain ratings, so sparse matrices are used. This is item-to-item collaborative filtering, not a personalised rating predictor or matrix factorisation.

## Example outputs


### 1. Compass of Neelgiri (1997)

**Content-based / genres**


| Movie | Genres | Avg rating | Ratings | Similarity |
| --- | --- | ---: | ---: | ---: |
| Compass of Neelgiri 2 (2002) | Musical / Romance | 4.940 | 25 | 1.0000 |
| Compass of Blue Hollow (2015) | Musical / Romance | 3.803 | 33 | 1.0000 |
| Garden of Kalindi (2006) | Musical / Romance | 2.875 | 12 | 1.0000 |
| The Secret Tide (2012) | Musical / Romance | 3.851 | 74 | 1.0000 |
| Hollow Orbits (2011) | Musical / Romance | 3.467 | 15 | 1.0000 |


**Item-based collaborative filtering / rating patterns**


| Movie | Genres | Avg rating | Ratings | Similarity |
| --- | --- | ---: | ---: | ---: |
| Sana and the Frontier (2008) | Comedy / Romance | 3.500 | 9 | 0.2900 |
| Lantern of Kalindi (2018) | Animation / Children / Comedy / Romance | 3.429 | 14 | 0.2779 |
| Pallavi and the Monastery (2016) | Musical / Romance / Thriller | 4.167 | 18 | 0.2758 |
| Aanya and the Mirror (2010) | Sci-Fi / Adventure | 3.692 | 26 | 0.2713 |
| Compass of Neelgiri 2 (2002) | Musical / Romance | 4.940 | 25 | 0.2688 |


### 2. The Iron Harbour (2008)

**Content-based / genres**


| Movie | Genres | Avg rating | Ratings | Similarity |
| --- | --- | ---: | ---: | ---: |
| Ember of Sundarvan (1998) | Sci-Fi / Adventure | 3.519 | 27 | 1.0000 |
| Vikram and the Harbour (1994) | Sci-Fi / Adventure | 3.557 | 35 | 1.0000 |
| The Hidden Fortress (2006) | Sci-Fi / Adventure | 2.896 | 187 | 1.0000 |
| Island of Blue Hollow (2025) | Sci-Fi / Adventure | 3.323 | 31 | 1.0000 |
| The Iron Harbour 2 (2010) | Sci-Fi / Adventure | 3.833 | 15 | 1.0000 |


**Item-based collaborative filtering / rating patterns**


| Movie | Genres | Avg rating | Ratings | Similarity |
| --- | --- | ---: | ---: | ---: |
| Golden Monsoons (2007) | Sci-Fi / Adventure | 3.390 | 277 | 0.3419 |
| The Broken Lighthouse (2013) | Sci-Fi / Adventure | 2.536 | 266 | 0.2821 |
| The Secret Orbit (2025) | Action / Sci-Fi | 3.200 | 442 | 0.2566 |
| The Hidden Fortress (2006) | Sci-Fi / Adventure | 2.896 | 187 | 0.2455 |
| Saffron Harbours (2003) | Action / Sci-Fi / Comedy | 3.414 | 314 | 0.2444 |


### 3. Broken Mirrors (1997)

**Content-based / genres**


| Movie | Genres | Avg rating | Ratings | Similarity |
| --- | --- | ---: | ---: | ---: |
| Hidden Harbours (2011) | Horror / Thriller | 3.056 | 18 | 1.0000 |
| The Velvet Bazaar (2009) | Horror / Thriller | 3.309 | 136 | 1.0000 |
| Echo of Old Town (2003) | Horror / Thriller | 2.959 | 294 | 1.0000 |
| The Wild Station (1996) | Horror / Thriller | 3.809 | 68 | 1.0000 |
| The Burning Echo (2013) | Horror / Thriller | 3.595 | 21 | 1.0000 |


**Item-based collaborative filtering / rating patterns**


| Movie | Genres | Avg rating | Ratings | Similarity |
| --- | --- | ---: | ---: | ---: |
| The Frozen Railway (2021) | Action / Sci-Fi / Thriller | 3.397 | 29 | 0.2510 |
| The Iron Frontier (2009) | Horror / Thriller | 4.000 | 18 | 0.2489 |
| Island of Mirpur (2023) | Action / Thriller | 3.833 | 9 | 0.2322 |
| Railway of Ravipur (2014) | Action / Sci-Fi | 4.433 | 15 | 0.2284 |
| The Distant Fortress (2002) | Documentary / Adventure | 3.804 | 28 | 0.2120 |



## Do the recommendations make sense?


**1. Compass of Neelgiri (1997) — yes, with a useful contrast.** All five genre-based suggestions are Musical | Romance, and the first is its direct sequel, *Compass of Neelgiri 2 (2002)*. The collaborative list also finds the sequel and keeps Romance in four of its five suggestions, but adds Comedy, Animation, Thriller and Sci-Fi | Adventure. That broader list is plausible as audience behaviour, but with only 21 ratings for the source movie it should be read as a weaker signal than the exact genre match.

**2. The Iron Harbour (2008) — yes, the clearest case.** Every content suggestion shares Sci-Fi | Adventure and includes *The Iron Harbour 2 (2010)*. The collaborative recommendations are equally easy to explain: all five contain Sci-Fi, three also contain Adventure, and they have much more rating support (187 to 442 ratings each). Agreement between the two approaches makes this the strongest of the three tests.

**3. Broken Mirrors (1997) — the content list is clear; the collaborative list is less obvious.** The five genre matches are all Horror | Thriller, exactly as expected. Collaborative filtering instead mixes Thriller, Horror, Action, Sci-Fi, Documentary and Adventure. Those suggestions may reflect the hidden taste patterns in the practice ratings, but they do not look similar from genre labels alone; with 29 ratings for the source and as few as 9 for a suggestion, this list needs more evidence before calling it reliable.

Across all three tests, identical genre sets produce similarity scores of 1.0, so the top five are tied and catalog order breaks the tie. That is a limitation of using genres alone: the recommender cannot distinguish two films with the same labels by story, cast, tone or quality.


## Unknown titles

Running:

```python
recommend("A Movie That Does Not Exist (2099)")
```

returns:

```text
Movie not found: "A Movie That Does Not Exist (2099)". Did you mean "The Neon Kite (2022)"?
```

The collaborative function applies the same title validation. Both functions also return a clear message when `n` is not a positive whole number.

## Cold start (2–3 sentences)

**Cold start** means there is too little history to make a reliable recommendation. A new user has no ratings for collaborative filtering or personalisation, and a new movie has no rating pattern for item-based filtering; genre-based recommendations can still work if its genres are known. Until those signals arrive, the popularity baseline is a useful fallback, although it is not personalised.

## Genre overview

![Number of movies in each genre](images/genre_counts.png)

## Conclusion

Use the **content-based recommender** for “more movies with these genres” and the **item-based collaborative recommender** for “movies with similar audience rating patterns”. The popularity baseline is a simple fallback for new users, provided the minimum of 50 ratings is applied so a couple of lucky five-star ratings cannot dominate the list.

The two approaches answer different definitions of similarity, so their lists should not be expected to match. A stronger evaluation would split ratings by time and measure ranking quality on held-out interactions; this is a transparent first recommender, not a production accuracy claim.

## How to run in Google Colab

Click the **Open In Colab** badge, then choose **Runtime → Run all**. If the CSV files are not already present, the notebook downloads them from this repository. No separate MovieLens download is needed.

## How to run locally

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scriptsctivate
pip install -r requirements.txt
jupyter notebook movie_recommendation_system.ipynb
```

Keep both CSV files next to the notebook and run all cells from top to bottom. The notebook is saved with its executed outputs, so the results can also be read without running it.

## Submission checklist

- `recommend()` returns five similar movies and handles unknown titles with a clear message.
- The popularity baseline explains its minimum of 50 ratings.
- Optional item-based collaborative filtering is included.
- Three movies are tested and the recommendations are discussed.
- The cold-start problem is explained in three sentences.
- The README credits VirtualWorks and explains why no MovieLens licence applies to this run.
