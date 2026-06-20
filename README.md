# Greenwashing in Urban Mobility: A Text Mining & Sentiment Analysis Study

> **Master's Thesis | Technical University of Munich (TUM)**
> Chair of Transportation Systems Engineering | Supervisor: Dr. Mohamed Abouelela | June 2025

---

## What is this project?

Companies across the transportation sector — car manufacturers, airlines, logistics firms, ride-sharing apps — increasingly use "green" branding to attract eco-conscious consumers. But how much of it is real, and how much is **greenwashing** (misleading environmental claims)?

This thesis investigates greenwashing in urban mobility through an **integrated NLP-based framework**, combining a systematic literature review of 38 academic papers with topic modeling (LDA & BERTopic) and sentiment analysis — uncovering hidden themes, trends over time, and the tone of academic discourse on the topic.

---

## Research Questions

1. How does greenwashing influence **consumer perceptions** in urban transport systems?
2. How does greenwashing affect **consumer trust** in urban mobility systems?
3. What **greenwashing strategies** are commonly used across different transportation sectors?

---

## Methodology

```
275 records identified (Scopus, WOS, ScienceDirect, Google Scholar)
        ↓  PRISMA screening
38 full-text papers selected
        ↓
Text extraction & preprocessing (tokenization, stopword removal, lemmatization)
        ↓                              ↓
  Topic Modeling                 Sentiment Analysis
  LDA (k=9, coherence=0.32)     TextBlob / SentiWordNet
  BERTopic (coherence=0.72) ✓   → Positive / Neutral / Negative
        ↓
  Results mapped to 3 Research Questions
```

**Tools & Libraries:**
`Python` · `BERTopic` · `scikit-learn` · `gensim` · `NLTK` · `TextBlob` · `VADER` · `SentiWordNet` · `UMAP` · `HDBSCAN` · `WordCloud` · `pandas` · `matplotlib` · `seaborn` · `VOSviewer`

---

## Key Results

### Topic Modeling — 9 Themes Discovered (BERTopic)

| Topic | Theme |
|-------|-------|
| 0 | Credibility of eco-friendly offers in travel & sharing economy |
| 1 | Sustainability & greenwashing in logistics and supply chains |
| 2 | Corporate greenwashing scandals in automotive emissions |
| 3 | Corporate communication strategies on sustainability |
| 4 | The paradox of green innovation and industrial ethics |
| 5 | Psychological drivers of eco-friendly mobility choices |
| 6 | Regional assessment of travel behavior & mode choice |
| 7 | Customer loyalty toward eco-friendly vehicle brands |
| 8 | Regulatory oversight & greenwashing in EV manufacturing |

### LDA vs BERTopic — Head to Head

| Metric | LDA | BERTopic |
|--------|-----|----------|
| Topic Coherence Score | 0.32 | **0.72** ✅ |
| Topic Representation | Bag-of-words | Semantic embeddings |
| Interpretability | Overlapping topics | Clear, distinct themes |
| Temporal Analysis | ✅ Strong | Limited |
| Small Dataset Suitability | ✅ Better | Less effective |

### Sentiment Analysis Findings

- **Most academic papers are neutral/analytical** in tone — focused on understanding and categorizing greenwashing rather than condemning it
- **Negative sentiment** concentrates around explicit corporate fraud (Volkswagen Dieselgate scandal most frequent in negative cluster)
- **Positive sentiment** links to innovation narratives, brand design, and sharing economy frameworks (Tesla, BlaBlaCar)

### Publication Trend
Academic interest in greenwashing + transport grew slowly from 2012–2019, then **spiked sharply from 2020 onward**, peaking in 2023 — driven by growing climate awareness, major scandals, and stricter EU sustainability regulations.

---

## Key Conclusions

- Greenwashing **shapes consumer perceptions in two ways**: it creates excitement about eco-friendly options but simultaneously erodes trust once exposed
- **Scandals like Volkswagen Dieselgate** cause lasting damage to trust across the entire automotive sector — not just the company involved
- Aviation and logistics sectors rely heavily on **vague claims and visual nature imagery** to suggest sustainability without verifiable evidence
- Stronger regulatory frameworks (EU ETS, EPA, CARB), clearer certification standards, and technologies like **blockchain for supply chain transparency** are needed to combat greenwashing

---

## Repository Structure

```
├── README.md
├── notebooks/
│   ├── 1_text_extraction_preprocessing.ipynb    # PDF → cleaned text, wordcloud
│   ├── 2_lda_topic_modeling.ipynb               # LDA, coherence score tuning, trigrams
│   ├── 3_bertopic_modeling.ipynb                # BERTopic, UMAP, HDBSCAN, TF-IDF
│   └── 4_sentiment_analysis.ipynb               # TextBlob/VADER, polarity classification
├── data/
│   └── sample_cleaned_corpus.csv               # Sample data (full corpus not included — copyright)
├── images/
│   ├── wordcloud_full_corpus.png
│   ├── lda_coherence_score_curve.png
│   ├── topic_trends_over_time.png
│   ├── bertopic_wordclouds/                     # Per-topic wordclouds
│   ├── sentiment_distribution_heatmap.png
│   └── vosviewer_keyword_network.png
└── thesis_final_presentation.pdf
```

---

## Data Note

The full corpus of 38 academic PDFs is **not included** due to copyright restrictions. A sample of the cleaned/processed text is provided for code reproducibility. To replicate the full study, papers can be sourced from Scopus, Web of Science, ScienceDirect, and Google Scholar using the search query documented in the thesis.

---

## Author

**Kiran Chataut**
M.Sc. Transportation Systems, Technical University of Munich
[Kiranchataut97@gmail.com] 
