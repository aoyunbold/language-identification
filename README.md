# Language Identification with Hugging Face

Final project, Group 26.

This project identifies the language of a written text using a pre-trained Hugging Face model, without any fine-tuning, and evaluates it on 20 languages.

- **Dataset:** [papluca/language-identification](https://huggingface.co/datasets/papluca/language-identification) (90k rows, 20 languages)
- **Model:** [papluca/xlm-roberta-base-language-detection](https://huggingface.co/papluca/xlm-roberta-base-language-detection)

**Languages:** Arabic, Bulgarian, Chinese, Dutch, English, French, German, Greek, Hindi, Italian, Japanese, Polish, Portuguese, Russian, Spanish, Swahili, Thai, Turkish, Urdu, Vietnamese

## Project structure

```
├── README.md
├── requirements.txt
├── notebook/
│   └── project.ipynb
└── results/
    ├── figures/
    └── evaluation.csv
```

## Method

1. Sample 200 texts per language from the train split (for data exploration) and 200 per language from the test split (for evaluation).
2. Trim whitespace and remove empty and duplicate texts, which leaves 3,998 and 3,902 texts.
3. Explore class balance, text length and writing scripts.
4. Predict the language of each test text with the pre-trained model.
5. Evaluate the predictions and analyse the errors.

## Results

**Accuracy: 99.59%** on 3,902 test texts (16 errors). Scores for each language are in [results/evaluation.csv](results/evaluation.csv).

![Confusion matrix](results/figures/confusion_matrix.png)

Very short texts are the hardest:

| Text length (characters) | Accuracy | Texts |
|---|---|---|
| 20 or fewer | 91.3% | 46 |
| 21–50 | 99.2% | 933 |
| 51–100 | 99.8% | 1,215 |
| 101–200 | 99.9% | 1,366 |
| More than 200 | 99.7% | 342 |

Other figures: [class distribution](results/figures/class_distribution.png), [text length](results/figures/text_length.png), [scripts](results/figures/scripts.png), [accuracy by length](results/figures/accuracy_by_length.png).

## Limitations

- Short, mixed-language and romanized texts are less reliable. For example, "ok" is predicted as Swahili.
- The model always picks one of its 20 languages, so a text in any other language gets a wrong label. Korean is predicted as Hindi, for example.
- The test data comes from the same dataset the model was trained on, so accuracy on other real-world text may be lower.

## How to run

The easiest way is to upload `notebook/project.ipynb` to [Google Colab](https://colab.research.google.com/) and run all cells.

To run it locally:

```
pip install -r requirements.txt
jupyter notebook notebook/project.ipynb
```

The first run downloads the dataset and the model (about 1.1 GB). A GPU is used if one is available. New outputs are saved to a `results/` folder next to the notebook.

The last cell starts a Gradio demo with `share=True`, which creates a temporary public link.
