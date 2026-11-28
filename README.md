## Data Analysis Task 1: Use NLP techniques to analyze a collection of texts

Project developed for the course CSEBDSEDA02 at IU International University.

This project uses Natural Language Processing (NLP) to explore a collection of consumer complaints and identify recurring topics in the texts. It compares two topic modeling approaches, Latent Dirichlet Allocation (LDA) with Bag of Words (BoW), and Non-negative Matrix Factorization (NMF) with TF-IDF.

### Dataset

The project uses the Consumer Complaints Dataset for NLP (https://www.kaggle.com/datasets/shashwatwork/consume-complaints-dataset-fo-nlp) founded in Kaggle. The file used is complaints_processed.csv. The original dataset contains 162,421 complaints and two main fields, product and narrative. 

Download `complaints_processed.csv` from the Kaggle link above and place it in the `Data/` folder. Then run the notebooks from the `Src/` folder, since the paths are relative to it.

### Project structure

```text
Project Data Analysis Task 1/
├── Data/
│   └── complaints_processed.csv
├── Results/
├── Src/
│   ├── 01_setup_and_eda.ipynb
│   ├── 02_text_preprocessing.ipynb
│   └── 03_vectorization_and_topic_modeling.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

### Running the notebooks

The project uses Python 3.12. (Check requirements.txt).

Clone the repository and install the required packages:

```bash
git clone <repository_url>
cd <repository_folder>
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Open the notebooks in the `Src/` folder and run them in order:

- `01_setup_and_eda.ipynb` – Exploratory Data Analysis
- `02_text_preprocessing.ipynb` – Text preprocessing
- `03_vectorization_and_topic_modeling.ipynb` – Vectorization and topic modeling

Important: Notebook 02 generates and saves the processed dataset (processed_complaints.pkl) in the Results/ folder. This file is required by Notebook 03 and is generated automatically during preprocessing. It is not included in the repository due to its file size.

### Methodology

The analysis is divided into three notebooks:

- Setup and Exploratory Data Analysis: Examines the dataset structure, missing values, duplicate records, text length and word frequencies.

- Text Preprocessing: Removes missing narratives and exact duplicates within the same product category. It also removes anonymization placeholders (xxx, xxxx...), tokenizes the text, removes stopwords while retaining negations, applies lemmatization and filters out terms appearing in fewer than five documents. The processed dataset contains 124,676 complaints.

- Vectorization and Topic Modeling: Converts the narratives into BoW and TF-IDF representations. LDA is trained on BoW, while NMF is trained on TF-IDF. Both models use 10 topics. The topics are interpreted using their most frequent or relevant terms. Their document assignments are also compared with the original product categories using Normalized Mutual Information (NMI), and the assignments of both models are compared with each other.

Topic labels were assigned manually based on the terms associated with each topic. LDA uses BoW, while NMF uses TF-IDF, so their differences cannot be attributed to the algorithms alone. The number of topics was set to 10 for both models. It was not selected through a systematic optimization process. WordNet lemmatization was applied without part of speech tagging, which can affect how some words are reduced to their base forms.