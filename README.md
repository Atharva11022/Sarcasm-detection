# 🎭 Context-Aware Sarcasm Detection Engine

A specialized text classification model integrated with a Django REST backend to detect sarcasm in news headlines, explicitly addressing ambiguity challenges in standard sentiment analysis.

### 🧠 Architecture & Approach
* **Data Processing:** Engineered robust preprocessing pipelines to clean and tokenize news headline datasets, removing noise and standardized text encodings.
* **Feature Extraction:** Implemented **GloVe word embeddings** to translate textual data into dense numerical vectors, capturing deep contextual relationships.
* **Modeling:** Experimented with Logistic Regression, SVM, and Random Forest, ultimately deploying a Deep Learning model (`.h5`) for optimized inference.
* **Serving:** Deployed the inference engine via a **Django** backend for real-time text analysis.

### 🛠️ Tech Stack
* **Machine Learning:** Python, TensorFlow/Keras, Scikit-Learn, GloVe, Pandas
* **Backend:** Django
* **Deployment:** Docker

## 🚀 Local Setup (Using Docker)

```bash
# 1. Clone the repository
git clone [https://github.com/Atharva11022/Sarcasm-detection.git](https://github.com/Atharva11022/Sarcasm-detection.git)
cd Sarcasm-detection

# 2. Download newModel_v2.h5 from the Releases tab and place it in the root directory

# 3. Build and run the Docker container
docker build -t sarcasm-engine .
docker run -p 8000:8000 sarcasm-engine
