# Spotify Song Clustering

## Question
Can songs be sorted into useful groups by how they sound, without looking at their genre?

![Average sound of each group](images/segments.png)

## Result
K-Means found four groups in 20,000 songs:

| Group | Songs | Sound | Playlist idea |
|---|---|---|---|
| Energetic Vocal | 10,198 | High energy, with vocals | Workout, party |
| Calm Acoustic Vocal | 5,572 | Acoustic, with vocals | Relaxing evening |
| Energetic Instrumental | 2,541 | High energy, almost no vocals | Running, gaming |
| Calm Instrumental | 1,689 | Quiet and acoustic, almost no vocals | Studying, sleeping |

## Data
[Spotify Tracks Dataset](https://huggingface.co/datasets/maharshipandya/spotify-tracks-dataset) on Hugging Face: 114,000 rows, 114 genres.
After removing missing values and duplicate songs, 81,343 unique songs were left. The models use a random sample of 20,000.

## Method
1. Cleaned the data: missing values, duplicates, impossible values and an outlier check.
2. Chose three features: energy, acousticness and instrumentalness, then scaled them.
3. Chose four groups, because the silhouette and Davies-Bouldin scores were both best there.
4. Compared five clustering algorithms.
5. Checked the result with shuffled data, other random starts and the genre labels.

![Scores for two to ten groups](images/choosing-k.png)

## Model comparison

| Algorithm | Silhouette (higher is better) | Davies-Bouldin (lower is better) |
|---|---|---|
| **K-Means** | **0.508** | **0.685** |
| BIRCH | 0.461 | 0.913 |
| Agglomerative | 0.422 | 0.767 |
| Gaussian Mixture | 0.089 | 1.625 |
| DBSCAN | -0.300 | 0.794 |

## Limitations
With the links between the features shuffled away, the silhouette score still reached 0.412, against 0.508 for the real data. So a good part of the score comes from the shape of the data, not from the groups.

## My part
This was a Data Mining final project at BINUS University, made by a team of four in December 2026. I cleaned the data and interpreted the results. An AI assistant helped write the code.

## Run it
1. Install the tools: `pip install pandas numpy matplotlib seaborn scikit-learn jupyter`
2. Download the dataset as a CSV from the link above and save it as `input/spotify_tracks.csv`.
3. Open `spotify_music_analysis.ipynb` and run all cells.

## Tools
Python, pandas, scikit-learn, seaborn, matplotlib
