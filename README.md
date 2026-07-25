# ShadowFox AI/ML Internship Portfolio

Welcome to my portfolio for the **ShadowFox AI/ML Internship**. This repository contains a collection of projects covering Natural Language Processing (NLP), Computer Vision, Machine Learning Regression, and exploratory Data Analysis (EDA). 

Each project is located in its respective subdirectory with its own dataset, notebook, and execution requirements.

---

## 📌 Project Directory Summary

| # | Project Name | Type | Key Technologies | Directory Link |
|---|--------------|------|------------------|----------------|
| 1 | **BERT NLP Analysis** | Natural Language Processing | PyTorch, Hugging Face Transformers, BERT | [Advanced Task NLP project BERT](./Advanced%20Task%20NLP%20project%20BERT) |
| 2 | **Autocorrect Keyboard System** | Natural Language Processing | Python, `pyspellchecker` | [Autocorrect Keyboard System](./Autocorrect%20Keyboard%20System) |
| 3 | **Boston Housing Price Prediction** | Machine Learning (Regression) | Scikit-Learn, Gradient Boosting, GridSearchCV | [Boston Housing Price Prediction](./Boston%20Housing%20Price%20Prediction) |
| 4 | **Car Price Prediction** | Machine Learning (Regression) | Scikit-Learn, Random Forest, RandomizedSearchCV | [Car Price Prediction](./CAR-PRICE-PREDICTION) |
| 5 | **Image Tagging (CIFAR-10)** | Computer Vision (CNN) | TensorFlow, Keras, CNN | [Image Tagging With Tensorflow](./Image%20Tagging%20With%20Tensorflow) |
| 6 | **Store Sales & Profit Analysis** | Data Analysis & Visualization | Pandas, Plotly, Jupyter Notebooks | [Store Sales & Profit Analysis](./store%20sales%20and%20profit%20analysis%20task) |

---

## 🔍 Detailed Project Descriptions

### 1. BERT NLP Analysis (Advanced Task)
* **Goal**: Explore BERT (`bert-base-uncased`) and two of its fine-tuned variants across four foundational Natural Language Processing (NLP) tasks.
* **Key Tasks Evaluated**:
  1. **Masked Language Modeling (MLM)** using `bert-base-uncased`.
  2. **Sentiment Analysis** using `distilbert-base-uncased-finetuned-sst-2-english`.
  3. **Named Entity Recognition (NER)** using `dslim/bert-base-NER`.
  4. **Semantic Similarity** via `[CLS]` token embeddings.
* **Methodology**: Evaluated model robustness on standard and adversarial inputs (sarcasm, negation, code-mixed text, medical jargon). Includes a self-analysis section answering key research questions.
* **Folder Location**: [`/Advanced Task NLP project BERT`](./Advanced%20Task%20NLP%20project%20BERT)

### 2. Autocorrect Keyboard System
* **Goal**: Build a real-time spelling correction system that detects misspelled words in user inputs and recommends suggestions.
* **Implementation Details**: Uses edit-distance and word-frequency weighted correction algorithms via the `pyspellchecker` library.
* **Evaluation**: Rigorous testing against Peter Norvig’s spelling error corpus (real-world dataset containing children's handwriting distortions), yielding 35% accuracy on severe multi-letter typos.
* **Folder Location**: [`/Autocorrect Keyboard System`](./Autocorrect%20Keyboard%20System)

### 3. Boston Housing Price Prediction
* **Goal**: Predict real estate values in Boston using socio-economic and structural features.
* **Pipeline Highlights**:
  * **EDA & Preprocessing**: Advanced outlier mitigation using Interquartile Range (IQR) capping, log transforms (`np.log1p`), and custom feature engineering (`ROOM_AGE_RATIO` and `TAX_PER_DIS`).
  * **Model Comparison**: Linear Regression, Decision Trees, and Gradient Boosting Regressor evaluated across a 5-Fold Cross-Validation setup.
  * **Hyperparameter Tuning**: Optimized Gradient Boosting hyperparameters using `GridSearchCV`.
* **Folder Location**: [`/Boston Housing Price Prediction`](./Boston%20Housing%20Price%20Prediction)

### 4. Car Price Prediction
* **Goal**: Estimate resale prices of cars using historical data from CarDekho.
* **Pipeline Highlights**:
  * **Feature Engineering**: Features extracted include `Car_Age` and one-hot encoded categorical variables.
  * **Models Trained**: Evaluated Linear Regression, Ridge, Random Forest, Gradient Boosting, and XGBoost.
  * **Hyperparameter Tuning**: Randomized search (`RandomizedSearchCV`) on the best baseline model (Random Forest Regressor) to optimize parameters.
  * **Serialization**: Best model saved as `model.pkl` for deployment.
* **Folder Location**: [`/CAR-PRICE-PREDICTION`](./CAR-PRICE-PREDICTION)

### 5. Image Tagging with TensorFlow
* **Goal**: Train a deep learning model to tag/classify images from the CIFAR-10 dataset (50,000 training images, 10 classes).
* **Network Architecture**: 
  * Custom Convolutional Neural Network (CNN) built in TensorFlow/Keras.
  * Incorporates data augmentation blocks (random rotation, translation, flips), Batch Normalization, Max Pooling, and Dropout.
  * L2 Regularization applied to prevent overfitting.
  * Training callbacks used: `EarlyStopping` and `ReduceLROnPlateau` scheduler.
* **Folder Location**: [`/Image Tagging With Tensorflow`](./Image%20Tagging%20With%20Tensorflow)

### 6. Store Sales & Profit Analysis
* **Goal**: Analyze retail order transaction data to distinguish high-revenue drivers from actual profit leaders.
* **Analysis & Visualizations**:
  * Cleaned missing fields and capped extreme transaction values.
  * Evaluated sales and profit growth/losses over time and geographic regions.
  * Detailed analysis of customer segments (Consumer, Corporate, Home Office).
  * Interactive Plotly charts for dynamic data exploration.
* **Folder Location**: [`/store sales and profit analysis task`](./store%20sales%20and%20profit%20analysis%20task)

---

## 🛠️ How to Run Locally

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Pratyush117799/ShadowFox.git
   cd ShadowFox
   ```

2. **Setup Dependencies**:
   Each project directory has a `requirements.txt` file (or can be run directly in Google Colab). To run locally, create a virtual environment and install dependencies for the project you want to run. For example:
   ```bash
   pip install -r "Advanced Task NLP project BERT/requirements.txt"
   ```

3. **Run Notebooks**:
   Open Jupyter Notebook or JupyterLab to execute the `.ipynb` files:
   ```bash
   jupyter notebook
   ```
