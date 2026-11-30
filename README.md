## Data Analysis Task 1: Use NLP techniques to analyze a collection of texts

This project uses Natural Language Processing (NLP) to explore a collection of consumer complaints and identify recurring topics in the texts. It compares two topic modeling approaches, Latent Dirichlet Allocation (LDA) with Bag of Words (BoW), and Non-negative Matrix Factorization (NMF) with TF-IDF.

### Dataset

The project uses the Consumer Complaints Dataset for NLP (https://www.kaggle.com/datasets/shashwatwork/consume-complaints-dataset-fo-nlp) founded in Kaggle. The file used is complaints_processed.csv. The original dataset contains 162,421 complaints and two main fields, product and narrative. 

Download `complaints_processed.csv` from the Kaggle link above and place it in the `Data/` folder. Then run the notebooks from the `Src/` folder, since the paths are relative to it.

### Project structure

```text
Project Data Analysis Task 1/
├── Data/
│   └── .gitkeep
├── Results/
│   └── ...
├── Src/
│   ├── 01_setup_and_eda.ipynb
│   ├── 02_text_preprocessing.ipynb
│   └── 03_vectorization_and_topic_modeling.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

### Running the notebooks

The project uses Python 3.12. (Details in requirements.txt).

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

Important: Notebook `02_text_preprocessing.ipynb` generates and saves the processed dataset (processed_complaints.pkl) in the Results/ folder. This file is required by Notebook 03 and is generated automatically during preprocessing. It is not included in the repository due to its file size.

### Methodology

Data was cleaned to remove missing, duplicate and anonymization placeholder entries. Text was then tokenized, converted into its base form and further filtered. The resulting dataset contains 124,676 complaints.

Topic modelling was conducted using LDA with BoW and NMF with TF-IDF. Different numbers of topics were tested and assessed using UMass coherence and topic diversity. Based on this evaluation, 10 topics were selected for both models. Topics were manually labelled and then compared using NMI and an overlap analysis.