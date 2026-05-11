# ESG Consumer Sentiment Analysis
### What do consumers *really* think about sustainable products?

---

## Overview
This project analyzes consumer sentiment across four sustainable product categories using Natural Language Processing (NLP). It explores how language, emotion, and ratings relate to ESG (Environmental, Social, Governance) consumer behavior — a growing area at the intersection of AI and marketing research.

**Categories analyzed:**
- Zero-Waste Products
- Organic Food
- Sustainable Fashion
- Eco Appliances

---

## Key Findings
- Positive sentiment dominates across all ESG categories, but negative reviews cluster around **greenwashing concerns** and **price-to-value dissatisfaction**
- **Eco Appliances** and **Organic Food** show the highest average sentiment polarity
- Star ratings and NLP polarity scores are strongly correlated, validating TextBlob as a lightweight sentiment tool for consumer text
- Words like *love*, *organic*, *ethical*, and *sustainable* dominate positive reviews; *expensive*, *misleading*, and *disappointed* appear most in negative ones

---

## Tools & Libraries
- Python 3
- pandas — data handling
- TextBlob — sentiment polarity scoring
- matplotlib & seaborn — visualizations
- WordCloud — text frequency visualization
- Jupyter Notebook

---

## Project Structure
esg-consumer-sentiment/
│
├── esg_reviews.csv              # Dataset (60 synthetic ESG product reviews)
├── esg_sentiment_analysis.ipynb # Main analysis notebook
├── sentiment_charts.png         # Bar charts and scatter plot
├── wordcloud.png                # Word cloud of positive reviews
└── README.md                    # This file

---

## How to Run
```bash
pip install pandas matplotlib seaborn textblob wordcloud
python -m textblob.download_corpora
jupyter notebook
```
Then open `esg_sentiment_analysis.ipynb` and run all cells.

---

## Research Context
This project was built as part of an interest in **AI applications in consumer behavior and ESG marketing**. It demonstrates how NLP tools can extract behavioral signals from unstructured consumer text — relevant to research in digital marketing, sustainability communication, and AI-driven market analysis.

---

*Built by Navya | 2025*