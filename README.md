# Feature_Engineering

## Description
This project focuses on feature engineering workflows using  
pandas, and machine learning  preprocessing techniques to  
transform raw datasets into optimized features for predictive  
modeling, analytics, and data science applications. 

## Features
The repository contains notebooks and reusable utilities focused on:
- Joining Data
- Mutual Information
- Creating Features
- Clustering with K-Means
- Principal Component Analysis
- Target Encoding

## Installation

Clone the repository:

```bash
git clone https://github.com/BenjaminRueling/Feature_Engineering.git
```

Enter the directory:

```bash
cd Feature_Engineering
```

### Install dependencies
Install dependencies using Poetry:
```bash
poetry install --no-root
```
Or use pip:
```bash
pip install -r requirements.txt
```
_ _ _

## Notes
Additional notes or important information.

## Author
Benjamin Rüling

## Created On
Fri May 15 21:58:43 CEST 2026

## Project Structure
``` text
Feature_engineering
├── 1. Joining_data.ipynb
├── 2. Mutual_information.ipynb
├── 3. Creating_features.ipynb
├── 4. Clustering_with_k_means.ipynb
├── 5. Principal_component_analysis.ipynb
├── 6. Target_encoding.ipynb
├── Datasets
│   └── ames.csv
├── LICENSE
├── README.md
├── poetry.lock
├── pyproject.toml
└── requirements.txt

1 directory, 12 files
```

## Dependencies

- python==3.13.13
- category_encoders==2.9.0
- matplotlib==3.10.9
- numpy==2.4.4
- pandas==3.0.2
- protobuf==7.34.1
- scikit_learn==1.8.0
- seaborn==0.13.2
- xgboost==3.2.0


## Data

Data is stored inside the Datasets directory:

```text
Datasets
└── ames.csv

0 directories, 1 file
```

## License 

MIT