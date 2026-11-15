# AI-101: Introduction to Artificial Intelligence — Machine Learning Assignment

## Student Identification
| Field | Information |
| :--- | :--- |
| **Student Name** | Muhammad Abdullah |
| **Roll Number** | 70178208 |
| **Section** | BSRAI Semester 5 Section C |
| **Course** | Introduction to Artificial Intelligence (AI-101) |
| **Department** | Department of Intelligent Systems |
| **Institution** | The University of Lahore |
| **Course Instructor** | Dr. Muhammad Awais (AI Architect) |
| **Submission Deadline** | Monday, 30 November 2026 |

---

## Tasks Summary
| Pool | Task ID | Task Description | Dataset | Primary Metric | Notebook Link | Report PDF |
| :--- | :---: | :--- | :--- | :--- | :---: | :---: |
| **Pool A (Numerical)** | **A1 (Primary Graded)** | Breast Cancer Diagnosis from Cell-Nucleus Measurements | Breast Cancer Wisconsin (Diagnostic) | Recall, F1, ROC-AUC | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70178208_A1_Report.pdf](A1_Breast_Cancer/report/70178208_A1_Report.pdf) |
| **Pool A (Numerical)** | **A2 (Bonus)** | Concrete Compressive Strength Prediction | UCI Concrete ($N=1,030$) | RMSE, $R^2$ | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70178208_A2_Report.pdf](A2_Concrete_Strength/report/70178208_A2_Report.pdf) |
| **Pool A (Numerical)** | **A3 (Bonus)** | Dry Bean Cultivar Multi-Class Recognition | UCI Dry Bean ($N=3,500$) | Accuracy, Macro-F1 | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70178208_A3_Report.pdf](A3_Dry_Bean/report/70178208_A3_Report.pdf) |
| **Pool B (Mixed: Num+Text)** | **B1 (Primary Graded)** | Fraudulent Job-Posting Detection | EMSCAD Kaggle Dataset ($N=17,880$) | F1 (Fraud), PR-AUC | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70178208_B1_Report.pdf](B1_Fake_Job_Postings/report/70178208_B1_Report.pdf) |
| **Pool B (Mixed: Num+Text)** | **B2 (Bonus)** | Wine Critic-Score Regression & Fusion | WineMag Benchmark ($N=5,000$) | RMSE, $R^2$ | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70178208_B2_Report.pdf](B2_Wine_Reviews/report/70178208_B2_Report.pdf) |
| **Pool B (Mixed: Num+Text)** | **B3 (Bonus)** | Clothing Review Star Ratings & Sentiment | Women's Clothing ($N=5,000$) | 3-Class Acc, Macro-F1 | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70178208_B3_Report.pdf](B3_Clothing_Reviews/report/70178208_B3_Report.pdf) |
| **Pool C (Seq2Seq)** | **C1 (Primary Graded)** | English-to-Urdu Neural Machine Translation | OPUS-100 (en-ur) Parallel Corpus | BLEU, chrF | [C1_notebook.ipynb](C1_En_Ur_Translation/C1_notebook.ipynb) | [70178208_C1_Report.pdf](C1_En_Ur_Translation/report/70178208_C1_Report.pdf) |
| **Pool C (Seq2Seq)** | **C2 (Bonus)** | Abstractive News Summarisation | BBC News / XSum ($N=2,500$) | ROUGE-1, ROUGE-2, ROUGE-L | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70178208_C2_Report.pdf](C2_News_Summarisation/report/70178208_C2_Report.pdf) |
| **Pool C (Seq2Seq)** | **C3 (Bonus)** | Multi-Reference Image Captioning | Flickr8k Benchmark ($N=2,000$) | BLEU-1, BLEU-4 | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70178208_C3_Report.pdf](C3_Image_Captioning/report/70178208_C3_Report.pdf) |

---

## Pedagogical & Theoretical Alignment
All implementations, preprocessing pipelines, training regimes, and error analyses follow the principles established in:
- **Module 01 — Introduction to AI:**
  - Inductive concept learning vs. deductive reasoning.
  - Exploratory Data Analysis (EDA): 5-number summaries, bivariate correlation matrices, and distribution skews.
  - Text feature engineering: tokenization, vocabulary mapping, n-grams, and TF-IDF representations.
  - Image and spatial feature extraction: pretrained convolutional backbones and high-dimensional embeddings.
- **Module 02 — Basics of Machine Learning:**
  - Mathematical formulation of concept learning: finding hypothesis $h \approx f$ from samples $D = \{(x_i, y_i)\}.$
  - The 4-Phase Machine Learning Cycle: Training Phase, Testing Phase (disjoint data constraint), Application Phase, and Feedback Phase.
  - Prevention of data leakage: encapsulation of scalers and vectorizers strictly inside `sklearn.pipeline.Pipeline` fitted solely on training folds; strict omission of target-collinear features (`Recommended IND`).
  - Clinical decision threshold calibration for severe asymmetric classification costs.
  - Inference search algorithms: Greedy decoding vs. Beam search decoding with width parameter $k$.

---

## Repository Structure
```text
AI101-ML-Assignment-70178208/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A1_Breast_Cancer/
│   ├── A1_notebook.ipynb
│   ├── data/
│   │   └── README.md
│   └── report/
│       ├── 70178208_A1_Report.pdf
│       ├── figures/
│       └── source/
│           ├── main.tex
│           ├── 70178208_A1_Report.tex
│           └── 70178208_A1_Report.md
├── A2_Concrete_Strength/
│   ├── A2_notebook.ipynb
│   ├── data/
│   │   └── README.md
│   └── report/
│       ├── 70178208_A2_Report.pdf
│       ├── figures/
│       └── source/
│           ├── main.tex
│           ├── 70178208_A2_Report.tex
│           └── 70178208_A2_Report.md
├── A3_Dry_Bean/
│   ├── A3_notebook.ipynb
│   ├── data/
│   │   └── README.md
│   └── report/
│       ├── 70178208_A3_Report.pdf
│       ├── figures/
│       └── source/
│           ├── main.tex
│           ├── 70178208_A3_Report.tex
│           └── 70178208_A3_Report.md
├── B1_Fake_Job_Postings/
│   ├── B1_notebook.ipynb
│   ├── data/
│   │   └── README.md
│   └── report/
│       ├── 70178208_B1_Report.pdf
│       ├── figures/
│       └── source/
│           ├── main.tex
│           ├── 70178208_B1_Report.tex
│           └── 70178208_B1_Report.md
├── B2_Wine_Reviews/
│   ├── B2_notebook.ipynb
│   ├── data/
│   │   └── README.md
│   └── report/
│       ├── 70178208_B2_Report.pdf
│       ├── figures/
│       └── source/
│           ├── main.tex
│           ├── 70178208_B2_Report.tex
│           └── 70178208_B2_Report.md
├── B3_Clothing_Reviews/
│   ├── B3_notebook.ipynb
│   ├── data/
│   │   └── README.md
│   └── report/
│       ├── 70178208_B3_Report.pdf
│       ├── figures/
│       └── source/
│           ├── main.tex
│           ├── 70178208_B3_Report.tex
│           └── 70178208_B3_Report.md
├── C1_En_Ur_Translation/
│   ├── C1_notebook.ipynb
│   ├── data/
│   │   └── README.md
│   └── report/
│       ├── 70178208_C1_Report.pdf
│       ├── figures/
│       └── source/
│           ├── main.tex
│           ├── 70178208_C1_Report.tex
│           └── 70178208_C1_Report.md
├── C2_News_Summarisation/
│   ├── C2_notebook.ipynb
│   ├── data/
│   │   └── README.md
│   └── report/
│       ├── 70178208_C2_Report.pdf
│       ├── figures/
│       └── source/
│           ├── main.tex
│           ├── 70178208_C2_Report.tex
│           └── 70178208_C2_Report.md
└── C3_Image_Captioning/
    ├── C3_notebook.ipynb
    ├── data/
    │   └── README.md
    └── report/
        ├── 70178208_C3_Report.pdf
        ├── figures/
        └── source/
            ├── main.tex
            ├── 70178208_C3_Report.tex
            └── 70178208_C3_Report.md
```

---

## Instructions to Reproduce
1. **Clone the repository:**
   ```bash
   git clone https://github.com/MuhammadaAbdullah70178208/AI101-ML-Assignment-70178208.git
   cd AI101-ML-Assignment-70178208
   ```
2. **Install environment dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Execute any notebook:**
   ```bash
   jupyter nbconvert --to notebook --execute --inplace A1_Breast_Cancer/A1_notebook.ipynb
   ```
