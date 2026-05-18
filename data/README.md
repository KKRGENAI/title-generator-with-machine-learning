# Dataset Description

## sample_articles.csv

This file contains 30 sample (article text, title) pairs used to train and test the title generator.

### Columns

| Column | Description | Example |
|--------|-------------|---------|
| `text` | Full article or paragraph body | "Scientists discovered a new deep-sea fish..." |
| `title` | Human-written title for the article | "New Deep-Sea Fish Species Discovered" |

### Topics Covered

- Science & Technology
- Health & Medicine
- Space Exploration
- Environment & Climate
- Economy & Finance
- Sports & Culture
- AI & Machine Learning

### How to Add Your Own Data

1. Open the CSV file in Excel or any text editor.
2. Add new rows with your own `text` and `title` values.
3. Make sure each row has both columns filled.
4. Save the file.
5. Retrain the model: `python src/train.py`

### Format for Custom Dataset

Your CSV file must have exactly these two columns:

```
text,title
"Your article text here...","Your Title Here"
```

### Recommended Dataset Size

| Purpose | Minimum Rows |
|---------|--------------|
| Learning/Demo | 30+ rows |
| Better accuracy | 500+ rows |
| Production quality | 5,000+ rows |

For large datasets, look for publicly available news datasets on Kaggle:
- BBC News Dataset
- AG News Dataset
- CNN/DailyMail Dataset
