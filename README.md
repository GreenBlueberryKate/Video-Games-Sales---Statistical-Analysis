# Video-Games-Sales---Statistical-Analysis
https://www.kaggle.com/code/kathmer/video-games-sales-statistical-analysis

Video Game Sales — Statistical Analysis
📊 Project Overview

This project explores global video game sales using statistical analysis in Python and Pandas.
The goal was not only to describe the data, but to understand how market structure and blockbuster titles shape overall sales behavior.

The analysis focuses on:

distribution patterns

skewness and long-tail dynamics

regional market differences

correlation structure

outlier behavior

Rather than ranking top games, the project investigates why averages are misleading in heavily skewed markets.

🧠 Key Questions

How are video game sales distributed globally?

Do blockbuster titles distort market averages?

How similar are NA and EU markets compared to Japan?

What role do outliers play in overall statistics?

📈 Dataset

Source: Video Game Sales dataset (Kaggle)

Each row represents a video game release with regional sales:

NA Sales

EU Sales

JP Sales

Global Sales

Platform, Genre, Publisher, Year

📊 Statistical Approach

The analysis emphasizes foundational statistical reasoning:

Distribution Analysis

Histograms revealed a strongly right-skewed structure.

Most games sell very little, while a few titles dominate total revenue.

Mean vs Median Comparison

Means are consistently higher than medians.

Indicates blockbuster titles pull averages upward.

Skewness Interpretation

Sales follow a long-tail distribution typical of entertainment markets.

Market performance cannot be understood using averages alone.

Regional Market Behavior

Scatter plots and correlation analysis showed:

NA and EU markets behave similarly.

Japan follows a distinct pattern with lower median sales.

Global success is strongly influenced by Western markets.

Correlation Analysis

Correlation matrix highlights:

Strong alignment between NA and EU sales.

JP sales show weaker relationships.

Global sales are largely driven by Western regions.

Variability & Standard Deviation

Comparing standard deviations across regions revealed:

Western markets exhibit higher variability.

Japan appears more selective, with fewer extreme hits.

Outlier Detection (IQR Method)

Outliers were identified using the Interquartile Range (IQR):

Upper threshold ≈ 1.085 million sales.

Only a small fraction of titles exceed this level.

These blockbuster titles heavily influence averages and perception of success.

🔎 Key Insights
1️⃣ Sales Follow a Long-Tail Market Structure

A small number of blockbuster games drive a disproportionate share of total sales.

2️⃣ Mean Sales Can Be Misleading

Because of extreme outliers, median sales provide a more realistic picture of a typical game’s performance.

3️⃣ Western Markets Move Together

NA and EU sales show strong alignment, suggesting similar player behavior and market dynamics.

4️⃣ Japan Represents a Distinct Market

Lower medians and different correlation patterns indicate unique regional preferences.

🧭 Business Interpretation

The analysis suggests:

Success in Western markets is critical for global performance.

Market averages should be interpreted cautiously due to long-tail effects.

Strategic planning should focus on blockbuster probability rather than average performance.

🛠️ Tools Used

Python

Pandas

Matplotlib / Seaborn (visualization)

Statistical EDA techniques

⭐ Skills Demonstrated

Distribution analysis & skewness interpretation

Mean vs median reasoning

Correlation analysis

Outlier detection using IQR

Regional segmentation

Statistical storytelling
