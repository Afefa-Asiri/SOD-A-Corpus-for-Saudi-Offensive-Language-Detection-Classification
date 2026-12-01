# SOD: A Corpus for Saudi Offensive Language Detection Classification

This repository contains the code and resources used in the research paper titled **"SOD: A Corpus for Saudi Offensive Language Detection Classification"** by Afefa Asiri and Mostafa Saleh.

## Overview

This study introduces the Saudi Offensive Dialectal dataset (SOD), consisting of over 24,000 tweets annotated across three levels: offensive or non-offensive, with offensive tweets further categorized as general insults, hate speech, or sarcasm. The dataset includes deeper analysis subtypes related to sports, religion, politics, race, and violence.

The research demonstrates the effectiveness of using a specialized dialectal dataset for offensive language detection, achieving an F1-Score of 84% with traditional models and up to 91% with data augmentation techniques.

## Dataset Access

The SOD dataset is available for academic and non-commercial research use.

To request access, open the link below and click **Request access**. Please include your name, affiliation and a short description of how you will use the data:

**[Request access to the SOD dataset](https://drive.google.com/drive/folders/1k0Fw78UFeoG3dcz3gxPk3STpiCyp3JYk)**

## Repository Contents

This repository, named **SOD-A-Corpus-for-Saudi-Offensive-Language-Detection-Classification**, includes all the codes required to replicate the data collection, annotation, and analysis processes described in the paper. The main components are:

- **Data Collection Scripts:**
  - Scripts for scraping data from X (formerly Twitter) using the `snscrape` Python package. These scripts were used to collect over 24,000 tweets in the Saudi dialect.
  
- **Data Annotation Guidelines:**
  - A guide detailing the hierarchical annotation process, including classification into offensive and non-offensive categories, further categorization, and the exploration of specific hate speech subtypes.

- **Exploratory Data Analysis (EDA) Scripts:**
  - Scripts used to perform EDA, including token analysis, unigram, bigram, and trigram analysis, and emoji sentiment analysis.

- **Machine Learning and Deep Learning Models:**
  - Implementation of various machine learning, deep learning, and transformer models (including AraBERT) used in the study, along with code for training, evaluation, and result analysis.
  
- **Data Augmentation Techniques:**
  - Code implementing different data augmentation strategies to address the issue of dataset imbalance, which improved the model performance.

## Usage

1. **Data Collection:**
   - To replicate the data collection process, navigate to the `data_collection/` directory and run the provided scripts using the `snscrape` package.
   
2. **Data Annotation:**
   - Refer to the `annotation_guidelines/` directory for detailed instructions and examples of the annotation process.

3. **Model Training and Evaluation:**
   - The `models/` directory contains scripts for training the machine learning, deep learning, and transformer models. Follow the instructions in the script comments to train and evaluate the models on your local machine or a cloud platform.

4. **Data Augmentation:**
   - Use the scripts in the `data_augmentation/` directory to apply augmentation techniques to your dataset.

## Citation

If you use the SOD dataset or this code, please cite:

Asiri, A.; Saleh, M. SOD: A Corpus for Saudi Offensive Language Detection Classification. *Computers* 2024, 13(8), 211. https://doi.org/10.3390/computers13080211

```bibtex
@article{asiri2024sod,
  title   = {SOD: A Corpus for Saudi Offensive Language Detection Classification},
  author  = {Asiri, Afefa and Saleh, Mostafa},
  journal = {Computers},
  volume  = {13},
  number  = {8},
  pages   = {211},
  year    = {2024},
  doi     = {10.3390/computers13080211}
}
```

## License

The code in this repository is released under the [MIT License](LICENSE). The SOD dataset is not covered by this license; it is available on request for academic and non-commercial research use only (see [Dataset Access](#dataset-access)).

## Contact

For any questions or issues, please contact:
- Afefa Asiri: [aseere@uj.edu.sa](mailto:aseere@uj.edu.sa), [aasiri0410@stu.kau.edu.sa](mailto:aasiri0410@stu.kau.edu.sa)
