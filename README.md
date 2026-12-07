# Spotify Songs: Exploratory Data Analysis

## Project Overview
This project explores what the audio features and playlist genres of Spotify tracks say about track popularity. It is an EDA assignment for *Introduction to Data Science* (Sapir Academic College).

## Dataset Description
- **Source:** TidyTuesday 2020-01-21, `spotify_songs.csv` - https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-01-21/spotify_songs.csv
- **Size:** 32,833 rows (28,356 unique tracks) and 23 variables.
- **Key variables:** `track_popularity` (0-100), `playlist_genre` / `playlist_subgenre`, audio features (`danceability`, `energy`, `loudness`, `valence`, `tempo`, ...), `duration_ms`, `track_album_release_date`.

## Tools and Libraries
Python 3, pandas, NumPy, SciPy, Matplotlib, Seaborn (all preinstalled in Google Colab).

## Analysis
Data overview -> quality checks (missing values, duplicates, impossible values) -> cleaning with before/after comparison -> univariate statistics and three outlier methods (IQR, Z-score, MAD) -> correlations (Pearson, Spearman, Kendall), group comparison (Kruskal-Wallis) and within-group analysis -> robustness tests -> manual mean/variance/std implementation -> insights and recommendation.

## Key Findings
1. **Genre matters statistically but little in practice:** median popularity ranges from 35 (EDM) to 50 (pop), but genre explains only about 3% of the variation (eta-squared 0.029).
2. **Energy and loudness are strongly related** (Pearson 0.68, Spearman 0.66, Kendall 0.48), so audio features are partly redundant.
3. **Repeated playlist rows inflate popularity** by 3.1 points (42.5 vs 39.3) compared with counting each song once.
4. **Robustness check:** "pop is most popular" is fragile (it disappears among songs released from 2015 on); "EDM is least popular" holds in every test.

![Distributions](figures/distribution.png)
![Correlations](figures/correlation.png)

## How to Run
1. Open https://colab.research.google.com, choose *File -> Upload notebook* and select `analysis.ipynb` (or open it from GitHub).
2. Run *Runtime -> Run all*. The notebook downloads the data directly from the URL above, so no upload is needed. No extra installation is required.

## Limitations
- Genre belongs to the playlist, not the track, and a song can appear under several genres.
- Popularity is a snapshot from early 2020 and depends on release recency.
- The playlists are not a random sample of Spotify; results describe this sample only.
- Correlation does not imply causation.
