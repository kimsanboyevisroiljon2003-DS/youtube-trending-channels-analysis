# Trending YouTube Channels Analysis

## About
I collected data for 18 trending YouTube channels using the YouTube Data API v3
in Google Colab, cleaned it with pandas, and analysed channel strength.

Two of the 20 handles I tried (`@BANGTANTV` and `@EminemMusic`) were not found
by the API, so the final dataset contains 18 channels. The cleaned dataset is
in [`data/youtube_channels.csv`](data/youtube_channels.csv), and the full
analysis with charts is in
[`youtube_channel_analysis.ipynb`](youtube_channel_analysis.ipynb).

## Questions
- Which channel has the most subscribers?
- Which channel has the highest average views per video?
- Which channel has the highest views per subscriber?

## Key findings
- **MrBeast** has the most subscribers (531M) and the highest average views
  per video (about 147M).
- **Capybluh** has the highest views per subscriber (about 1,334), which
  shows that Shorts reach many viewers who are not subscribers.
- Subscriber count alone does not show channel strength; views per video
  and views per subscriber give a better picture.

## Data cleaning
- Checked missing values and duplicate rows with pandas.
- Converted `created_at` to datetime with `format="ISO8601"` because some
  timestamps include microseconds and others do not.
- Created `views_per_video` and `views_per_subscriber` features.

## Tools
Python, pandas, matplotlib, YouTube Data API v3, Google Colab

## How to run
Open the notebook in Google Colab, add your own YouTube Data API key to
Colab Secrets as `YOUTUBE_API_KEY`, and run all cells.
