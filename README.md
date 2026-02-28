# ImpactSense - Earthquake Impact Prediction 🌍

A comprehensive Machine Learning project for earthquake risk assessment and impact prediction using seismic data analysis.

## 📋 Project Overview

ImpactSense is an earthquake impact prediction system that uses machine learning algorithms to classify earthquakes into risk levels (Low, Medium, High) based on seismic characteristics. The project implements a complete ML pipeline from data preprocessing to advanced model training and evaluation.

## 🎯 Project Objectives

- **Week 2**: Data Preprocessing & Feature Engineering
- **Week 3**: Baseline Model Training (Logistic Regression, Decision Tree)  
- **Week 4**: Advanced Model Training (Random Forest, Gradient Boosting)

## 📊 Dataset Information

- **Source**: Earthquake data for 2023 (Global)
- **Size**: 26,642 earthquake samples
- **Features**: Latitude, Longitude, Depth, Magnitude
- **Target**: Risk Level Classification
  - 🟢 **Low Risk**: Magnitude < 4 (34.4%)
  - 🟡 **Medium Risk**: 4 ≤ Magnitude < 6 (65.1%)
  - 🔴 **High Risk**: Magnitude ≥ 6 (0.5%)

## 🗂️ Project Structure

```
ImpactSense/
├── data/
│   └── earthquakes_2023_global.csv
├── Week2-Data-Preprocessing/
│   └── week2_preprocessing.py
├── Week3-Baseline-Models/
│   └── week3_baseline_models.py
├── Week4-Advanced-Models/
│   └── week4_advanced_models.py
├── main.py                          # Complete pipeline
├── requirements.txt                 # Dependencies
└── README.md                       # This file
```

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/ImpactSense.git
cd ImpactSense
```

### 2. Create Virtual Environment
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux  
source .venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Verify Installation
```bash
python -c "import pandas, numpy, sklearn, matplotlib, seaborn; print('✅ All packages installed successfully!')"
```

## 📈 Usage Instructions

### Run Complete Pipeline
```bash
python main.py
```

### Run Individual Weeks
```bash
# Week 2: Data Preprocessing
cd Week2-Data-Preprocessing
python week2_preprocessing.py

# Week 3: Baseline Models
cd Week3-Baseline-Models  
python week3_baseline_models.py

# Week 4: Advanced Models
cd Week4-Advanced-Models
python week4_advanced_models.py
```

## 🔧 Technical Implementation

### Week 2: Data Preprocessing & Feature Engineering
- **Data Loading**: CSV parsing with error handling
- **Feature Selection**: Latitude, Longitude, Depth, Magnitude
- **Missing Value Handling**: Median imputation for numeric features
- **Target Creation**: Risk level classification based on magnitude
- **Feature Scaling**: StandardScaler normalization
- **Label Encoding**: Categorical target encoding

### Week 3: Baseline Model Training
- **Data Splitting**: 80% training, 20% testing with stratification
- **Models Trained**:
  - 🔵 Logistic Regression (99.76% accuracy)
  - 🌲 Decision Tree (100% accuracy)
- **Evaluation Metrics**: Accuracy, Classification Report, Confusion Matrix

### Week 4: Advanced Model Training
- **Models Trained**:
  - 🌳 Random Forest Classifier (100 estimators)
  - 🚀 Gradient Boosting Classifier
- **Cross-Validation**: 5-fold CV for robust evaluation
- **Feature Importance**: Analysis of predictive features
- **Comprehensive Visualizations**: Performance comparison charts

## 📊 Model Performance Results

| Model | Test Accuracy | Cross-Validation | Ranking |
|-------|---------------|------------------|---------|
| Decision Tree | 100.00% | - | 🥇 |
| Random Forest | 99.98% | 99.94% ± 0.08% | 🥈 |
| Gradient Boosting | 99.96% | 99.92% ± 0.10% | 🥉 |
| Logistic Regression | 99.76% | - | 4th |

## 🎨 Generated Visualizations

1. **week2_data_analysis.png** - Data distribution and geographic plots
2. **week3_confusion_matrices.png** - Baseline model confusion matrices  
3. **week4_advanced_analysis.png** - Comprehensive model analysis

## 📋 Dependencies

```
pandas==2.2.3
numpy==1.26.4
matplotlib==3.8.4
seaborn==0.13.2
scikit-learn==1.5.1
```

## 🔍 Key Features

✅ **Modular Design**: Clean, reusable code structure  
✅ **Comprehensive EDA**: Statistical analysis and visualizations  
✅ **Multiple Algorithms**: 4 different ML models implemented  
✅ **Model Validation**: Cross-validation and performance metrics  
✅ **Feature Engineering**: Proper scaling and encoding  
✅ **Error Handling**: Robust exception handling  
✅ **Documentation**: Detailed comments and docstrings  

## 📈 Feature Importance Rankings

1. **Magnitude**: 0.892 (Primary predictor)
2. **Depth**: 0.054 (Secondary factor)
3. **Latitude**: 0.031 (Geographic influence)
4. **Longitude**: 0.023 (Geographic influence)

## 🎯 Business Impact

- **Risk Assessment**: Automated earthquake risk classification
- **Early Warning**: Rapid impact prediction capabilities
- **Resource Planning**: Data-driven disaster preparedness
- **Scientific Research**: ML insights for seismology

## 🚨 Model Insights

- **High Accuracy**: All models achieve >99.7% accuracy
- **Magnitude Dominance**: Earthquake magnitude is the strongest predictor
- **Geographic Patterns**: Location shows moderate predictive power
- **Depth Factor**: Earthquake depth provides additional classification value

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [Your LinkedIn Profile](https://linkedin.com/in/your-profile)

## 🙏 Acknowledgments

- Earthquake data provided by USGS (United States Geological Survey)
- Springboard Mentor Program for project guidance
- Scikit-learn community for ML algorithms
- Open source community for tools and libraries

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/springboardmentor82/ImpactSense/issues) page
2. Create a new issue with detailed description
3. Contact the maintainer directly

---

⭐ **Star this repository if you found it helpful!** ⭐