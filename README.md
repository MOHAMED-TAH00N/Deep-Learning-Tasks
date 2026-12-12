# Deep Learning Tasks

A small collection of educational notebooks exploring recurrent networks and attention calculations through compact, inspectable examples.

## Projects

- [`Self_Attention_Scores.ipynb`](Self_Attention_Scores.ipynb) — computes query/key attention scores and applies softmax to illustrate token-level attention.
- [`lstm_numerical_python.ipynb`](lstm_numerical_python.ipynb) — walks through an LSTM cell's gate and state calculations over a short numeric sequence.

## Data and Method

The notebooks use small, constructed examples rather than an external dataset. They focus on tracing intermediate calculations, not training or benchmarking production models.

## Technologies

Python and NumPy.

## Results and Evaluation

The notebooks display intermediate attention scores and LSTM states. There is no held-out dataset or benchmark metric.

## Run

Open either notebook in Jupyter or Google Colab and run the cells in order. Install NumPy if it is not already available:

```bash
python -m pip install numpy
```