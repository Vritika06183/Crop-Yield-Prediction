# 🌾 CropSight — Crop Yield Prediction Using Climate Data

<div align="center">

!\[Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge\&logo=python\&logoColor=white)
!\[Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=for-the-badge\&logo=scikit-learn\&logoColor=white)
!\[Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=for-the-badge\&logo=googlecolab\&logoColor=white)
!\[License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**AI-Powered Crop Yield Intelligence using Machine Learning \& Random Forest**

*Introduction to Data Science | PBL MTE Assessment — Presentation 2*

[📓 View Notebook](https://colab.research.google.com/drive/1dI9OTP8p6h7BGc-s01JFH5XSdeDNbHes#scrollTo=ndwgi-I2N5k-) · [📊 Dataset (Kaggle)](https://www.kaggle.com/code/swapnasubhamdas1993/crop-yield-prediction-97-accuracy/input) · [🌐Live Demo](https://25d5b3841720152628.gradio.live)

</div>

\---

## 📌 Overview

**CropSight** is an end-to-end machine learning project that predicts crop yield based on climate and agricultural data from Indian states. Using a dataset of **19,000+ records (1997–2018)**, the model achieves **94.42% accuracy (R²)** with a Random Forest model.

> Submitted by: \*\*Ritika Pandey\*\* | Roll No.: `25SCS1003004150`
> Submitted To: \*\*Dr. Ashish Sharma\*\* | Associate Professor, SCSE

\---

## 🏆 Key Results

|Metric|Value|
|-|-|
|📈 R² Score|**0.9442 (94.42%)**|
|📉 MAE|**0.7653 t/ha**|
|📊 RMSE|**2.5878 t/ha**|
|🗂️ Dataset Size|19,000+ records|
|📅 Time Span|1997 – 2018|
|🤖 Final Model|Random Forest|

\---

## 📂 Project Structure

```
crop-yield-prediction/
│
├── 📓 CropYieldPrediction.ipynb     # Main Colab notebook
├── 📊 data/
│   └── crop\_yield.csv               # Kaggle dataset
├── 📈 visuals/
│   ├── actual\_vs\_predicted.png
│   ├── feature\_importance.png
│   └── correlation\_heatmap.png
├── 📋 presentation/
│   └── Ritika\_CropYield\_Presentation.pptx
├── requirements.txt
├── LICENSE
└── README.md
```

\---

## ⚙️ Methodology

```
Dataset → Cleaning → EDA → Feature Selection → Model Training → Testing → Prediction
```

### Step-by-Step Pipeline

|Step|Description|
|-|-|
|**1. Data Collection**|Kaggle dataset — 19,000+ Indian agricultural records (1997–2018)|
|**2. Data Cleaning**|Handled missing values, removed duplicates|
|**3. EDA**|Exploratory Data Analysis using Matplotlib \& Seaborn|
|**4. Feature Selection**|Identified key predictors: Crop Type, Season, State, Rainfall, etc.|
|**5. Model Training**|Trained Linear Regression, Decision Tree, Random Forest|
|**6. Testing**|70:30 train-test split + cross-validation|
|**7. Prediction**|Generated yield predictions in tonnes/hectare|

\---

## 🤖 Model Comparison

|Model|R² Score|MAE|RMSE|Result|
|-|-|-|-|-|
|Linear Regression|0.1182|4.9305|10.2869|❌ Baseline|
|Gradient Boosting|0.8005|2.1216|4.8931|⚠️ Good|
|**Random Forest**|**0.9442**|**0.7653**|**2.5878**|🏆 Best|

\---

## 🔍 Input Features

|Feature|Description|
|-|-|
|**Crop Type**|Most dominant predictor in Random Forest|
|**Season**|Whole Year / Kharif / Rabi etc.|
|**State**|Indian state of cultivation|
|**Area**|Farm area in hectares|
|**Annual Rainfall**|Rainfall in mm|
|**Fertilizer Used**|Quantity in kg|
|**Pesticide Used**|Quantity in kg|
|**Production**|Output in tonnes|

\---

## 📊 Key Insights

* **Crop Type** is the top yield predictor, dominating Random Forest feature importance
* **Area ↔ Fertilizer** correlation: **0.97** (larger farms use more fertilizer)
* **Area ↔ Pesticide** correlation: **0.97** (inputs scale with farm size)
* **Annual Rainfall** has surprisingly low correlation with yield (-0.02)
* **Sugarcane** records the highest average yield (\~47 t/ha)
* **Whole Year season** crops show highest average yield (\~11 t/ha)

\---

## 🛠️ Tech Stack

|Tool|Purpose|
|-|-|
|!\[Python](https://img.shields.io/badge/-Python-3776AB?logo=python\&logoColor=white)|Core programming language|
|!\[Pandas](https://img.shields.io/badge/-Pandas-150458?logo=pandas\&logoColor=white)|Data manipulation|
|!\[NumPy](https://img.shields.io/badge/-NumPy-013243?logo=numpy\&logoColor=white)|Numerical operations|
|!\[Matplotlib](https://img.shields.io/badge/-Matplotlib-11557C)|Data visualization|
|!\[Seaborn](https://img.shields.io/badge/-Seaborn-4C72B0)|Statistical plots \& heatmaps|
|!\[Scikit-learn](https://img.shields.io/badge/-Scikit--learn-F7931E?logo=scikit-learn\&logoColor=white)|ML models \& pipelines|
|!\[Colab](https://img.shields.io/badge/-Google%20Colab-F9AB00?logo=googlecolab\&logoColor=white)|Cloud notebook environment|

\---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run Locally

```bash
# Clone the repository
git clone https://github.com/your-username/crop-yield-prediction.git
cd crop-yield-prediction

# Open the notebook
jupyter notebook CropYieldPrediction.ipynb
```

### Run on Google Colab

Click the badge below to open directly in Colab:

[!\[Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](#)

\---

## 🔮 Future Enhancements

* \[ ] 🌐 Integrate OpenWeatherMap / IMD API for real-time climate data
* \[ ] 📱 Build Android/iOS app with vernacular language support for farmers
* \[ ] 🗺️ State-wise crop recommendation system
* \[ ] 🛰️ NDVI satellite imagery for crop health monitoring
* \[ ] 🔄 Automated retraining pipelines with new seasonal data
* \[ ] 🌍 Multi-language support (Hindi, Tamil, Telugu, etc.)

\---

## 📚 References

* [Kaggle Crop Yield Dataset](#) — Indian Agriculture Crop Production Data (1997–2018)
* [data.gov.in](https://desagri.gov.in) — Government Open Data Portal India
* [Scikit-learn Documentation](https://scikit-learn.org/stable/) — ML in Python

\---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

\---

<div align="center">

Made with ❤️ by **Ritika Pandey** | SCSE

*School of Computer Science and Engineering*

</div>

