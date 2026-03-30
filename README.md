# French Next-Word Prediction with DiaBLa Dataset

A French dialogue next-word prediction project using PyTorch and the DiaBLa dataset. The notebook compares RNN, LSTM, and GRU architectures and shows how to prepare French text data for sequence modeling.

This repository contains an NLP assignment built around the DiaBLa dataset, focusing on French dialogue text. The work demonstrates data cleaning, vocabulary construction, PyTorch dataset preparation, and training of autoregressive next-word prediction models.

## What is included

- `assignment_22268.ipynb` - Main Jupyter notebook that contains:
  - Dataset cloning and loading from `DiaBLa-dataset`
  - Cleaning French text and filtering sentences with 8+ words
  - Vocabulary creation with a padding token
  - PyTorch `Dataset` and `DataLoader` preparation for sequence prediction
  - An autoregressive language model class supporting `RNN`, `LSTM`, and `GRU`
  - Training, validation, and testing of each architecture
  - A next-word prediction function for inference
- `DiaBLa-dataset/` - Local copy of the DiaBLa dataset used for the assignment

## Why this work was done

The goal is to build a simple language model for French dialogue data and compare different recurrent architectures. This work is useful for learning:

- how to clean raw dialogue text for NLP tasks
- how to convert text into indexed sequences
- how to create a PyTorch dataset for next-word prediction
- the difference between `RNN`, `LSTM`, and `GRU` models
- how to evaluate model loss, accuracy, and perplexity

Based on the notebook experiments, `LSTM` is often the best choice for French next-word prediction because it preserves long-term context better than a plain `RNN` while remaining efficient to train.

## How to use

1. Open `assignment_22268.ipynb` in Jupyter Notebook or JupyterLab.
2. Install required packages if needed:
   - `torch`
   - `numpy`
3. Run the notebook cells in order.
4. The notebook trains three models and prints validation/test metrics.
5. Use the prediction function in the notebook to try new input text.

## Recommended repository setup

The repository is already pushed to GitHub at:

`https://github.com/rudrab06/french_NLP_model`

If you need to recreate or sync locally, use:

```bash
cd C:\D_Drive\NLP
git add .
git commit -m "Update README and project description"
git push
```

## Notes

- The local `DiaBLa-dataset` folder contains the dataset JSON files used by the notebook.
- If you want a cleaner Git history, create a new GitHub repository named something like `diabla-french-next-word-prediction` or `french-dialogue-lm`.
