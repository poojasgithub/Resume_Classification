# 🧠 Resume Classifier 

## 📘 Project Overview

The **Resume Classifier** is a machine learning-based project that automatically categorizes resumes into different professional domains such as **Data Science**, **HR**, **Software Engineer**, **Finance**, etc.

By analyzing the textual content of resumes, the model identifies relevant keywords, skills, and context — helping recruiters and HR teams quickly filter candidates based on job profiles.

---

## 🎯 Objective

To build a **text classification model** capable of:

* Automatically identifying the **job category** of a given resume.
* Reducing **manual screening time** for recruiters.
* Demonstrating the use of **Natural Language Processing (NLP)** and **Machine Learning** in HR tech.

---

## 🧩 Dataset

The dataset contains resumes labeled under various professional categories.
Each record includes:

* **Resume text** – Unstructured text data extracted from resumes.
* **Category** – Target label (e.g., Data Science, HR, Java Developer, Testing, etc.)

**Example:**

| Resume Text                                                      | Category     |
| ---------------------------------------------------------------- | ------------ |
| "Skilled in Python, Machine Learning, and Data Visualization..." | Data Science |

---

## 🧠 Methodology

### 1️⃣ Data Preprocessing

* Removal of special characters, punctuation, and stopwords.
* Tokenization and lemmatization using **NLTK**.
* Text normalization (lowercasing and cleaning).

### 2️⃣ Feature Extraction

* Text vectorization using **TF-IDF (Term Frequency–Inverse Document Frequency)**.
* Conversion of resume text into numerical vectors for model training.

### 3️⃣ Model Training

The following ML models were tested:

* **Multinomial Naive Bayes** ✅ *(Best performance)*
* Logistic Regression
* Support Vector Machine (SVM)
* Random Forest Classifier

The final model chosen was **Naive Bayes**, due to its high accuracy and speed in text classification tasks.

---

## 📊 Model Performance

| Metric    | Score |
| --------- | ----- |
| Accuracy  | ~96%  |
| Precision | 0.95  |
| Recall    | 0.94  |
| F1-Score  | 0.94  |

**Confusion Matrix** and **Classification Report** were used to analyze model performance per category.

---

## 🧰 Technologies & Libraries Used

| Category             | Tools                                                |
| -------------------- | ---------------------------------------------------- |
| Programming Language | Python 🐍                                            |
| Data Handling        | Pandas, NumPy                                        |
| Text Processing      | NLTK, re (Regex)                                     |
| Feature Extraction   | Scikit-learn TF-IDF Vectorizer                       |
| Machine Learning     | Scikit-learn (Naive Bayes, SVM, Logistic Regression) |
| Visualization        | Matplotlib, Seaborn                                  |
| Notebook             | Jupyter Notebook (.ipynb)                            |

---

## ⚙️ How to Run the Project

### 🔧 Prerequisites

Ensure you have Python 3.8+ and install dependencies:

```bash
pip install numpy pandas scikit-learn nltk seaborn matplotlib
```

### ▶️ Run the Notebook

1. Open the Jupyter Notebook:

   ```bash
   jupyter notebook "Resume classifier P325 5th Group.ipynb"
   ```
2. Run all cells in sequence.
3. The model will:

   * Preprocess the resume dataset.
   * Train and evaluate multiple classifiers.
   * Display accuracy, confusion matrix, and category predictions.

---

## 💡 Example Output

**Input:**

```
"Experienced data analyst skilled in Python, SQL, and Tableau with experience in predictive modeling and data visualization."
```

**Predicted Category:**

```
Data Science
```

---

## 🧾 Project Structure

```
Resume_Classifier/
│
├── Resume classifier P325 5th Group.ipynb   # Main Jupyter Notebook
├── dataset.csv                              # Resume dataset (if applicable)
├── README.md                                # Project documentation
└── requirements.txt                         # List of dependencies
```

---

## 🚀 Future Enhancements

* Integrate the model with a **Flask web app** for online resume uploads.
* Use **Word2Vec / BERT embeddings** for better contextual understanding.
* Implement **resume parsing** (extracting name, skills, experience automatically).

---

## 🏁 Conclusion

This project successfully demonstrates how **Natural Language Processing** and **Machine Learning** can automate resume screening — making recruitment faster, smarter, and more consistent.

---
