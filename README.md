# Analysis of Repetitive Patterns in Hantavirus Nucleotide Sequences

## Project Overview

This project combines bioinformatics, statistical analysis, and machine learning to investigate repetitive nucleotide patterns in four hantaviruses: Hantaan, Dobrava-Belgrade, Puumala, and Sin Nombre.

The main objective is to explore the potential of nucleotide repeats as discriminative features for virus classification and identify patterns relevant to species differentiation.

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

## Getting Started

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

The repeat extraction tool requires a Linux environment. Windows users can use WSL.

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
