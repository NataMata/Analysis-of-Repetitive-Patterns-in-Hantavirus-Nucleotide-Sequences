# Analysis of Repetitive Patterns in Hantavirus Nucleotide Sequences

## Project Overview

This project combines bioinformatics, statistical analysis, and machine learning to investigate repetitive nucleotide patterns in four hantaviruses.

The main objective is to explore the potential of nucleotide repeats as discriminative features for virus classification and identify patterns relevant to species differentiation.

## Dataset

The nucleotide sequences used in this project were obtained from the [NCBI Nucleotide database](https://www.ncbi.nlm.nih.gov/nucleotide/) and stored in FASTA format.

The dataset includes nucleotide sequences from four hantaviruses: Hantaan, Dobrava-Belgrade, Puumala, and Sin Nombre.

Two datasets were analyzed separately:

- All available nucleotide sequences.
- Complete nucleotide sequences.

This approach enables a comparative analysis of repetitive nucleotide patterns and classification performance across datasets.

## Methodology

- Nucleotide repeat extraction using Repeats Plus (StatRepeats).
- Data preprocessing and feature engineering based on repeat frequencies.
- Feature selection using SelectKBest and the Chi-square test.
- Dimensionality reduction and visualization using t-SNE.
- Classification using SVM, KNN, Decision Tree, and XGBoost.
- Comparative analysis of shared and species-specific nucleotide repeats.
- Feature importance analysis and model interpretation.

## Project Structure

- `Obrada_podataka.ipynb` — preprocessing, feature extraction, and classification of all available nucleotide sequences.
- `Obrada_podataka_complete.ipynb` — analysis and classification of complete nucleotide sequences.
- `Analiza_ripita.ipynb` — comparative repeat analysis, identification of species-specific patterns, and model interpretation.
- `Seminarski_2_NatalijaFilipovic.zip` — project archive containing datasets, notebooks, and supporting software.
- `Seminarski_2.pdf` — accompanying academic report.

## Technologies

Python · Pandas · NumPy · Scikit-learn · XGBoost · Matplotlib · Biopython · Jupyter Notebook · Repeats Plus

## Installation and Usage

The project was developed and executed in a Linux environment.

### 1. Clone the repository

```bash
git clone https://github.com/NataMata/Analiza-ponavljajucih-sekvenci-u-nukleotidnim-sekvencama-hantavirusa.git
cd Analiza-ponavljajucih-sekvenci-u-nukleotidnim-sekvencama-hantavirusa
```

### 2. Install dependencies

```bash
pip install numpy pandas scikit-learn xgboost matplotlib biopython notebook
```

### 3. Extract the project archive

Extract `Seminarski_2_NatalijaFilipovic.zip` and navigate to:

```text
Repeats_Plus_package/Programs/StatRepeats/Linux/
```

Copy `Analiza_ripita.ipynb` into the same directory.


If necessary, grant execution permission:

```bash
chmod +x StatRepeatsNoDB
```

### 4. Run the notebooks

Start Jupyter Notebook from the Linux directory:

```bash
jupyter notebook
```

Execute the notebooks in the following order:

1. `Obrada_podataka.ipynb`
2. `Obrada_podataka_complete.ipynb`
3. `Analiza_ripita.ipynb`

Run all cells in each notebook. The preprocessing notebooks generate the datasets required for further analysis and model interpretation.

## Author

Natalija Filipović

Academic project in bioinformatics and machine learning.
