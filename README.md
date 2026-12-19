# Tweets-Sentiment-Analysis-in-Covid

Basic Tweets Sentimental Analysis Model for Covid. I have used libraries such as Pandas, NumPy, TextBlob, Matplotlib, Seaborn, and WordCloud for data wrangling, sentiment scoring, and visualization.

<ul>
  <h4>Data Preparation and Cleaning</h4>
  <li>Import libraries such as Pandas, NumPy, TextBlob, Matplotlib, Seaborn, and WordCloud for data wrangling, sentiment scoring, and visualization.</li>
  <li>Load relevant tweet columns (location, text, timestamp), filter by date, clean text by removing URLs, mentions, hashtags, and short tweets.</li>
</ul>
<ul>
  <h4>Sentiment Scoring and Trend Analysis</h4>
  <li>Use TextBlob to assign polarity scores to tweets, ranging from -1 (negative) to +1 (positive).</li>
  <li>Aggregate daily average sentiment scores and plot time series with markers for key events like WHO pandemic declaration and India’s lockdown.</li>
  <li>Identify sudden sentiment shifts using rolling statistics and z-scores to flag days with significant emotional changes.</li>
  <img src="Screenshot 2026-12-19 195626.png" alt="Dashboard" width="1000"/><br>
  <img src="Screenshot 2026-12-19 195728.png" alt="Dashboard" width="1000"/><br>
</ul>
<ul>
  <h4>Content Analysis and Insights</h4>
  <li>Generate word clouds for tweets during lockdown to visualize common themes and concerns.</li>
  <img src="Screenshot 2026-12-19 195739.png" alt="Dashboard" width="1000"/><br>
  <li>Summarize findings: mostly neutral average sentiment, 11 days with strong sentiment deviations, reflecting public emotional responses to COVID-19 events.</li>
</ul>
