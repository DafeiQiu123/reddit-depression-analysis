# Reddit Depression Symptom Detection
## Credit
#### Name: Yuehuan Qiu
#### CS Login: yqiu35
#### yuehuan_qiu@brown.edu
## Video URL
https://drive.google.com/file/d/1k9tEEtIzTuV62ePpiwRI8PnqQMysEPv0/view?usp=drive_link

## Setup
### Collab Setup
```bash
!pip install happiestfuntokenizing gensim transformers torch tqdm
```
### Python Setup
```bash
pip install happiestfuntokenizing gensim transformers torch tqdm pandas numpy scikit-learn
```

## Basic Outline
#### Dataset preprocessing
#### Train LDA with all tokens
#### Get LDA Embedding
#### Get Pre-trained DistilroBerta Model
#### Get embeddings with all texts
#### K-fold (5 splits) on every Symptom VS Control

## Results Comparison
| Symptom | Paper LDA | Our LDA | Paper RoBERTa | Our RoBERTa |
|---------|-----------|----------|---------------|-------------|
| Anger | 0.794 | 0.829 | 0.928 | 0.819 |
| Anhedonia | 0.906 | 0.954 | 0.956 | 0.899 |
| Anxiety | 0.837 | 0.895 | 0.952 | 0.867 |
| Disordered eating | 0.905 | 0.950 | 0.952 | 0.883 |
| Loneliness | 0.806 | 0.839 | 0.907 | 0.765 |
| Sad mood | 0.788 | 0.799 | 0.919 | 0.763 |
| Self-loathing | 0.815 | 0.844 | 0.922 | 0.800 |
| Sleep problem | 0.909 | 0.973 | 0.956 | 0.923 |
| Somatic complaint | 0.880 | 0.896 | 0.925 | 0.816 |
| Worthlessness | 0.700 | 0.694 | 0.897 | 0.741 |
