# Abdulrahman Abu Alfoul

**MSc Data Science student at ELTE · Budapest, Hungary**

## About me

I am pursuing an MSc in Data Science at Eötvös Loránd University (ELTE) as a Stipendium Hungaricum scholar. I earned my BSc in Information Science from Al Hussein Technical University in Jordan. After graduating, I worked there as a Teaching and Research Assistant, delivering practical labs in machine learning, data analytics, and Python. My data science internships gave me experience with business dashboards, data analytics and machine learning models for various scenarios.

At ELTE, I led the financial fraud and anomaly detection project with the Data Science Club. My work includes preparing transaction data, creating chronological evaluation splits, and comparing classification and anomaly detection models. I also helped build a local Streamlit app that displays predictions and uses SHAP to explain individual fraud scores. In a separate research project, I compare traditional machine learning methods with tabular foundation models such as TabPFN and TabICL. I am particularly interested in how these models generalize when the data they encounter differs from the data used to train them.

During my master's, I plan to strengthen my research skills in experimental design, model evaluation, and explainable AI. After completing my MSc, I aspire to pursue and complete a PhD focused on applied machine learning, with an interest in making models more reliable and easier to interpret. My long-term goal is to contribute research and build tools that help people evaluate machine learning systems used in real decisions.

## Selected Projects

| Project | My contribution | Highlight |
| --- | --- | --- |
| **[Financial Fraud & Anomaly Detection](https://github.com/Data-Science-Club-ELTE/Financial-fraud-detection)** | Led the ELTE Data Science Club team and built a chronological data preparation and evaluation pipeline for 590,540 IEEE-CIS transactions. Compared Logistic Regression, XGBoost, and Isolation Forest. | XGBoost achieved **0.897 ROC-AUC** and **0.521 average precision** on the held-out test set. A local Streamlit app displays fraud scores, anomaly scores, and individual SHAP explanations for fraud predictions. |
|**[Traditional ML vs. Tabular Foundation Models](https://github.com/Abdulrahman-Abu-Elfoul/traditional-ml-vs-tfms)**| Designed an independent benchmark comparing three traditional ML baselines with TabICL v2, TabPFN v3.5, and Drift-Resilient TabPFN across four datasets. | The best model depended on the dataset and test split. On Lending Club, TabICL v2 led the IID test, the MLP led the 2017 test, and TabPFN v3.5 led the 2018 test by average precision. |
| **[ADR Hazard Sign Detection on Logistics Trucks](https://github.com/Abdulrahman-Abu-Elfoul/ADR-signs-Detection)** | Prepared bounding-box annotations, trained a YOLOv8m detector, and used OpenCV to produce annotated video footage for a logistics use case in Aqaba, Jordan. | Achieved **96.3% precision**, **49.7% recall**, and **54.7% mAP@50** on 165 validation images. |
| **[Room Occupancy Estimation](https://github.com/Abdulrahman-Abu-Elfoul/Room-Occupancy)** | Compared four classifiers that estimate whether a room contains 0–3 people using temperature, light, sound, CO₂, and motion sensor data. | Gradient Boosting and XGBoost tied at **99.70% accuracy** and **99.18% macro F₁** on a random held-out test split. |

## Project Results

<details>
<summary><strong>Financial Fraud &amp; Anomaly Detection — held-out test results</strong></summary>

The chronological test set contained 88,581 transactions, including 3,083 fraud cases. Average precision was the primary ranking metric. Precision, recall, and F₂ use decision thresholds selected on the validation set.

| Model | Average precision | ROC-AUC | Precision | Recall | F₂ |
| --- | ---: | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.168 | 0.833 | 18.6% | 54.9% | 0.395 |
| **XGBoost** | **0.521** | **0.897** | **32.9%** | **61.1%** | **0.522** |
| Isolation Forest | 0.092 | 0.755 | 11.3% | 24.3% | 0.198 |

XGBoost flagged 1,883 of the 3,083 fraud cases while sending 6.45% of test transactions for review. Isolation Forest was trained on legitimate transactions to provide a separate anomaly score.

</details>

<details>
<summary><strong>Traditional ML vs. Tabular Foundation Models — benchmark results</strong></summary>

Compared Decision Tree, XGBoost, a three-hidden-layer MLP, TabICL v2, TabPFN v3.5, and Drift-Resilient TabPFN. The table shows the leading models by average precision on the in-distribution (IID) and out-of-distribution (OOD) test sets.

| Dataset | Test design | Best IID result | Best OOD result |
| --- | --- | --- | --- |
| **LCLD / Lending Club** | Training and IID test data from 2012–2015, validation in 2016, and separate future-year tests in 2017 and 2018 | TabICL v2 · **0.693** | 2017: MLP · **0.679**. 2018: TabPFN v3.5 · **0.585** |
| **Phishing URLs** | Feature-shift test on URLs longer than 71 characters | TabPFN v3.5 · **0.991** | TabPFN v3.5 · **0.997** |
| **UNSW-NB15** | Feature-shift test on records above the upper quartile of the `rate` feature | TabPFN v3.5 · **0.981** | XGBoost, TabICL v2, and Drift-Resilient TabPFN · **0.998** each at the displayed precision |
| **CTU Botnet Traffic** | Feature-shift test on the longest-duration 20% of retained traffic patterns after deduplication and removal of conflicting labels | Drift-Resilient TabPFN · **0.990** | TabICL v2 · **0.988** |

Average precision depends on the positive-class rate, which varied across splits. Training or context sizes also varied in some runs. Interpret each score alongside its split and training setup.

</details>

<details>
<summary><strong>ADR Hazard Sign Detection — validation results</strong></summary>

Evaluated YOLOv8m on 165 validation images containing 211 labeled objects. The class-level object counts show how much evidence each validation score is based on.

| Class | Labeled objects | Precision | Recall | mAP@50 | mAP@50–95 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Overall** | **211** | **96.3%** | **49.7%** | **54.7%** | **34.5%** |
| ADR | 39 | 90.1% | 23.3% | 29.8% | 20.6% |
| ADR2 | 2 | 99.8% | 100.0% | 99.5% | 56.7% |
| Placard | 170 | 99.2% | 25.9% | 34.8% | 26.3% |

The detector showed high precision, with room to improve recall for ADR signs and placards. ADR2 appeared in only one validation image, so its score provides limited evidence about performance on new footage.

</details>

<details>
<summary><strong>Room Occupancy Estimation — model comparison</strong></summary>

Evaluated on 2,026 observations from a random 80/20 train/test split. Macro metrics give equal weight to all four occupancy classes, including the less common occupied-room classes.

| Model | Accuracy | Macro precision | Macro recall | Macro F₁ |
| --- | ---: | ---: | ---: | ---: |
| Random Forest | 99.61% | 98.73% | 98.84% | 98.78% |
| SVM | 99.26% | 97.72% | 97.94% | 97.83% |
| **Gradient Boosting** | **99.70%** | **99.38%** | **98.98%** | **99.18%** |
| **XGBoost** | **99.70%** | **99.38%** | **98.98%** | **99.18%** |

Gradient Boosting and XGBoost tied on this split. A chronological holdout would help assess how well they generalize to later recording periods.

</details>

## Technical Skills

| Area | Tools and methods |
| --- | --- |
| **Programming & data analysis** | Python, SQL, pandas, NumPy, PySpark, Matplotlib, Seaborn, Power BI |
| **Machine learning & anomaly detection** | scikit-learn, XGBoost, PyTorch, TensorFlow, classification, Isolation Forest, tabular foundation models (TabICL, TabPFN) |
| **Model evaluation & explainability** | Chronological splitting, IID and OOD evaluation, average precision, ROC-AUC, macro F₁, SHAP |
| **Computer vision** | Ultralytics YOLOv8, OpenCV, object detection, bounding-box annotation, video inference |
| **Applied AI & development** | LLMs, RAG, LangChain, Hugging Face, Streamlit, FastAPI, Docker, Git/GitHub, Linux |
