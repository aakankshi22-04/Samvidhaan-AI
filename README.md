# Samvidhan AI: TF-IDF Legal Document Analysis

A comprehensive machine learning project for legal document similarity and holding prediction using TF-IDF and word embeddings techniques.

## Project Overview

This project implements advanced natural language processing techniques to analyze legal documents and predict the most relevant holdings for legal cases. The system compares TF-IDF and GloVe word embeddings approaches for legal text analysis.

## Features

### 1. Legal Document Processing
- **Dataset**: CaseHold dataset with legal cases and holdings
- **Preprocessing**: Comprehensive text cleaning and tokenization
- **Text Analysis**: Multi-step preprocessing pipeline including:
  - Tokenization using NLTK
  - Lowercase conversion
  - Stopword removal
  - Punctuation filtering

### 2. Machine Learning Models

#### TF-IDF Model
- Implements Term Frequency-Inverse Document Frequency vectorization
- Cosine similarity calculation for document matching
- Legal case-to-holding similarity scoring

#### GloVe Word Embeddings
- Pre-trained GloVe embeddings (100-dimensional)
- Document-level vector averaging
- Semantic similarity computation
- Higher accuracy compared to TF-IDF approach

### 3. Model Evaluation
- **Validation Set Creation**: 50 manually annotated examples
- **Performance Metrics**: 
  - TF-IDF Model Accuracy: 40.00%
  - GloVe Model Accuracy: 42.00%
  - Model Agreement Analysis: 35.00%

### 4. Comparative Analysis
- Side-by-side model performance comparison
- Similarity score distribution analysis
- Disagreement pattern identification
- Holding-specific accuracy breakdown

## Technical Implementation

### Dependencies
```python
pandas>=1.3.0
scikit-learn>=1.0.0
nltk>=3.7
numpy>=1.21.0
matplotlib>=3.5.0
seaborn>=0.11.0
datasets>=2.0.0
tqdm>=4.64.0
openpyxl>=3.0.0
```

### Key Components

1. **Data Loading and Processing**
   - CaseHold dataset integration
   - Excel file generation and management
   - Text preprocessing pipeline

2. **TF-IDF Implementation**
   - Custom vectorization with scikit-learn
   - Cosine similarity computation
   - Best holding prediction algorithm

3. **GloVe Embeddings**
   - Pre-trained model integration
   - Document vector averaging
   - Semantic similarity calculation

4. **Evaluation Framework**
   - Ground truth validation set
   - Accuracy metrics calculation
   - Comparative analysis tools

## Results and Insights

### Model Performance
- **GloVe embeddings** showed superior performance with 42% accuracy
- **TF-IDF approach** achieved 40% accuracy
- Models agreed on predictions in 35% of cases
- Both models showed complementary strengths

### Key Findings
1. **Semantic Understanding**: GloVe embeddings better capture semantic relationships
2. **Traditional NLP**: TF-IDF remains competitive for specific legal terminology
3. **Ensemble Potential**: Model disagreement suggests ensemble benefits
4. **Legal Domain**: Specialized legal language processing challenges identified

## Future Enhancements

1. **Advanced Models**
   - BERT for legal texts (LegalBERT)
   - Transformer-based architectures
   - Domain-specific fine-tuning

2. **Dataset Expansion**
   - Larger validation sets
   - Multi-jurisdiction legal data
   - Real-world case studies

3. **Feature Engineering**
   - Legal citation analysis
   - Named entity recognition
   - Document structure modeling

## Academic Context

This project demonstrates practical application of:
- **Information Retrieval**: Document similarity and ranking
- **Natural Language Processing**: Text preprocessing and analysis
- **Machine Learning**: Comparative model evaluation
- **Legal Technology**: AI applications in legal research

## Usage

1. **Environment Setup**
   ```bash
   pip install -r requirements.txt
   python -m nltk.downloader punkt stopwords wordnet
   ```

2. **Run Analysis**
   ```bash
   jupyter notebook tf-idf.ipynb
   ```

3. **Model Training**
   - Execute notebook cells sequentially
   - Download GloVe embeddings when prompted
   - Review evaluation results and visualizations

## Project Structure
```
SamvidhanAi/
├── tf-idf.ipynb           # Main analysis notebook
├── README.md              # Project documentation
├── requirements.txt       # Python dependencies
└── .gitignore            # Git ignore rules
```

## Contributing

This project is designed for academic research and educational purposes. Contributions to improve model accuracy, add new features, or extend the analysis are welcome.

## License

This project is intended for educational and research purposes. Please ensure compliance with relevant data usage policies and academic integrity guidelines.

---

**Note**: This project demonstrates the practical application of machine learning techniques to legal document analysis, showcasing both traditional NLP methods (TF-IDF) and modern embedding approaches (GloVe) in a real-world legal technology context.