# 🎬 IMDB Movie Review Sentiment Analysis
### Deep Learning | ANN • SimpleRNN • LSTM • GRU

<p align="center">
  <b>A Comparative Study of Recurrent Neural Networks for Natural Language Processing</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?logo=python" />
  <img src="https://img.shields.io/badge/TensorFlow-Keras-orange?logo=tensorflow" />
  <img src="https://img.shields.io/badge/Deep%20Learning-RNN%20%7C%20LSTM%20%7C%20GRU-purple" />
  <img src="https://img.shields.io/badge/Domain-NLP-green" />
  <img src="https://img.shields.io/badge/Project-Completed-success" />
</p>

---

## 📌 Project Overview

This project explores **Sentiment Analysis using Deep Learning** on the IMDB Movie Reviews Dataset.

The main objective is to classify movie reviews into two sentiment categories:

- 🟢 Positive
- 🔴 Negative

Five neural network architectures are implemented and evaluated to understand how different architectures learn sequential information from textual data.

The project also investigates important Deep Learning concepts such as vanishing gradients, exploding gradients, Backpropagation Through Time (BPTT), gradient clipping and long-term dependency learning.

Rather than focusing only on model accuracy, this project provides a practical comparison of architecture complexity, parameter count, training performance and sequence-length robustness.

## 🏗️ Project Architecture & Workflow

The following architecture diagram illustrates the complete workflow of the IMDB Sentiment Analysis project, from raw movie reviews to model evaluation and final recommendation.

<p align="center">
  <img src="assets/project-architecture.png" alt="IMDB Sentiment Analysis Project Architecture" width="100%">
</p>

**Workflow Overview:**

1. **Dataset Input:** Load the IMDB movie review dataset.
2. **Text Preprocessing:** Clean reviews, tokenize text and prepare padded sequences.
3. **Model Training:** Train ANN, SimpleRNN, LSTM, Stacked LSTM and GRU architectures.
4. **Experiments:** Analyze gradient flow, sequence length and hidden-unit sensitivity.
5. **Evaluation:** Compare models using Accuracy, Precision, Recall, F1-Score and ROC-AUC.
6. **Final Analysis:** Perform error analysis, custom predictions and model recommendation.

🔗 **Explore the Interactive Architecture:** [View Project Diagram](https://gitdiagram.com/dhorajiyamisri/dl_pr5-sentiment-analysis)

## 🎯 Project Objectives

- Understand the fundamentals of sequential text processing.
- Perform text preprocessing and tokenization.
- Build an ANN baseline model.
- Implement SimpleRNN, LSTM, Stacked LSTM and GRU.
- Understand forward propagation and Backpropagation Through Time.
- Experiment with vanishing and exploding gradients.
- Compare gradient flow across recurrent architectures.
- Evaluate models using multiple classification metrics.
- Analyze performance across different review lengths.
- Build a reusable sentiment prediction function.

## 🔍 Explore Codebase

Want to explore the complete project structure and source code?

Use the following tools to understand the project visually and inspect its codebase.

| Tool | Purpose | Link |
|---|---|---|
| GitDiagram | Visual project architecture and file relationships | [View Diagram](https://gitdiagram.com/dhorajiyamisri/dl_pr5-sentiment-analysis) |
| Gitingest | Repository summary, directory structure and source code digest | [Explore Codebase](https://gitingest.com/dhorajiyamisri/DL_PR5-Sentiment-Analysis) |

**Why explore with Gitingest?**

- Understand the repository directory structure.
- Inspect the source files in a consolidated format.
- Review the overall codebase more easily.
- Generate a code digest suitable for AI-assisted code understanding.



## 📂 Dataset

**Dataset:** IMDB Movie Reviews Dataset

| Attribute | Details |
|---|---|
| Original records | 50,000 |
| Features | Review, Sentiment |
| Target classes | Positive, Negative |
| Original class distribution | 25,000 each |
| Cleaned dataset | 49,582 reviews |
| Training split | 80% |
| Testing split | 20% |

**Preprocessing techniques:**
- Removed duplicate records.
- Removed HTML tags.
- Converted text to lowercase.
- Removed unwanted characters and extra spaces.
- Converted text into numerical sequences.
- Applied padding and truncation.
- Used an OOV token for unseen words.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Deep Learning | TensorFlow, Keras |
| Data Processing | NumPy, Pandas |
| Machine Learning | Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Development | Jupyter Notebook, VS Code |
| Version Control | GitHub |

## 🧠 Model Architectures

### 1. ANN – Baseline Model

An Artificial Neural Network is implemented as a baseline for comparison with recurrent models.

**Architecture:**

Embedding → Flatten → Dense → Output

### 2. SimpleRNN

SimpleRNN processes sequential information using a hidden state that carries information from previous time steps.

**Architecture:**

Embedding → SimpleRNN → Dense → Output

### 3. LSTM – Long Short-Term Memory

LSTM uses forget, input and output gates along with a cell state to manage long-term dependencies and reduce the vanishing gradient problem.

**Architecture:**

Embedding → LSTM → Dense → Output

### 4. Stacked LSTM

A multi-layer recurrent architecture is implemented to investigate whether additional recurrent depth improves sentiment classification.

**Architecture:**

Embedding → LSTM → LSTM → Dense → Output

### 5. GRU – Gated Recurrent Unit

GRU uses update and reset gates to control information flow. It provides a simpler gated architecture than LSTM.

**Architecture:**

Embedding → GRU → Dense → Output

## 🔬 Deep Learning Experiments

This project includes practical experiments beyond basic model training.

**1. RNN Forward Propagation**
- Manual NumPy implementation.
- Hidden-state calculations across time steps.
- Comparison with Keras output.

**2. Backpropagation Through Time**
- Understanding gradient flow through recurrent time steps.
- Studying vanishing and exploding gradients.

**3. Gradient Clipping**
- Experimenting with unstable gradients.
- Comparing training behavior before and after clipping.

**4. Gradient Flow Comparison**
- SimpleRNN vs LSTM vs GRU.
- Per-time-step gradient norm analysis.

**5. Hidden Unit Sensitivity**
- LSTM and GRU with 32, 64 and 128 units.
- Comparing accuracy and parameter counts.

**6. Sequence-Length Robustness**
- Short reviews: less than 100 words.
- Medium reviews: 100–250 words.
- Long reviews: more than 250 words.

## 📊 Model Evaluation

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

Additional analysis includes:
- ROC curve comparison.
- Training and validation loss.
- Training and validation accuracy.
- Model parameter comparison.
- Training time per epoch.

## 📈 Visualizations

The `plots/` directory contains the generated project visualizations, including:

- Training loss and accuracy curves.
- Gradient flow comparison.
- Hidden-unit sensitivity analysis.
- Parameter comparison.
- ROC curve comparison.
- Sequence-length robustness.
- Confusion matrices.
- Custom sentiment prediction results.

## 🏆 Model Performance Comparison

The final comparison includes all five architectures.

| Model | Parameters | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| ANN | From CSV | From CSV | From CSV | From CSV | From CSV | From CSV |
| SimpleRNN | From CSV | From CSV | From CSV | From CSV | From CSV | From CSV |
| LSTM | From CSV | From CSV | From CSV | From CSV | From CSV | From CSV |
| Stacked LSTM | From CSV | From CSV | From CSV | From CSV | From CSV | From CSV |
| GRU | From CSV | From CSV | From CSV | From CSV | From CSV | From CSV |

*Replace these placeholders with the actual values from `plots/full_model_comparison.csv`.*

## 🔍 Error Analysis

Eight misclassified movie reviews are examined:

- False Positives
- False Negatives

Common challenges investigated:
- Sarcasm
- Negation
- Mixed opinions
- Long reviews
- Context-dependent words

## 🚀 Custom Sentiment Prediction

A reusable `predict_sentiment()` function is developed to classify new movie reviews.

**Example:**

```python
predict_sentiment(
    "This movie was absolutely amazing!"
)
```

The function:
1. Cleans the input review.
2. Converts text into numerical sequences.
3. Applies padding.
4. Predicts sentiment using the selected trained model.
5. Returns the predicted label and positive probability.

## 📁 Project Structure

```text
DL_PR5-Sentiment-Analysis/
│
├── DL_PR5.ipynb
├── DL_PR5.html
├── requirements.txt
├── README.md
│
└── plots/
    ├── training_loss.png
    ├── training_accuracy.png
    ├── gradient_comparison.png
    ├── hidden_units_accuracy.png
    ├── hidden_units_parameters.png
    ├── roc_curve_comparison.png
    ├── sequence_length_robustness.png
    ├── full_model_comparison.csv
    └── custom_sentiment_predictions.csv
```

*The filenames above illustrate the expected outputs; keep the actual filenames generated by your notebook.*

## ⚙️ Installation & Execution

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Open the project folder**

```bash
cd DL_PR5-Sentiment-Analysis
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook DL_PR5.ipynb
```

## ⚠️ Limitations

- The models are trained on the available IMDB dataset.
- No pretrained language model knowledge is used.
- Standard recurrent architectures process text in one direction.
- Sarcasm and context-dependent expressions remain challenging.
- Performance may vary with review length and wording.

## 🔮 Future Improvements

- Implement Bidirectional LSTM and GRU.
- Experiment with pretrained word embeddings.
- Explore attention mechanisms.
- Compare with Transformer-based models.
- Deploy the best-performing model through a web application.

## 📚 References

- IMDB Movie Reviews Dataset – add the original dataset source URL here.
- TensorFlow Documentation: https://www.tensorflow.org/
- Keras Documentation: https://keras.io/
- Scikit-learn Documentation: https://scikit-learn.org/

## 👩‍💻 Author

**Misari Dhorajiya**

Aspiring Data Scientist | AI & ML Learner

- GitHub: https://github.com/dhorajiyamisri

---

<p align="center">
  <b>Built with Python, Deep Learning and curiosity to understand how machines learn from language.</b>
</p>
