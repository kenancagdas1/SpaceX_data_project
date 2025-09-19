# 🚀 SpaceX Falcon 9 Launch Success Prediction

A comprehensive machine learning project that predicts SpaceX Falcon 9 first stage landing success using multiple data sources and advanced ensemble learning techniques.

## 📊 Project Overview

This project combines data collection from multiple sources, web scraping, data visualization, and machine learning to predict whether a SpaceX Falcon 9 rocket's first stage will successfully land. The analysis includes:

- **API Data Collection**: SpaceX API integration for launch data
- **Web Scraping**: Wikipedia data extraction for historical launches
- **Data Visualization**: Comprehensive analysis with Seaborn and Matplotlib
- **Machine Learning**: Multiple algorithms with ensemble learning
- **Model Comparison**: Performance evaluation across different approaches

## 🎯 Key Results

- **Best Model Performance**: 83.33% accuracy
- **Data Sources**: 90+ API records + 121 web-scraped records
- **Models Tested**: Logistic Regression, SVM, Decision Tree, KNN, Voting Classifier
- **Ensemble Learning**: Majority voting classifier implementation

## 📈 Model Performance Summary

| Model | Test Accuracy | Best Parameters |
|-------|---------------|-----------------|
| **Logistic Regression** | **83.33%** | C=1, penalty='l2', solver='lbfgs' |
| **Support Vector Machine** | **83.33%** | C=1.0, gamma=0.032, kernel='sigmoid' |
| **Decision Tree** | 77.78% | max_depth=4, min_samples_leaf=4 |
| **K-Nearest Neighbors** | **83.33%** | n_neighbors=6, algorithm='auto' |
| **Voting Classifier** | **83.33%** | Ensemble of all models |

## 🛠️ Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Scikit-learn** - Machine learning algorithms
- **BeautifulSoup** - Web scraping
- **Seaborn/Matplotlib** - Data visualization
- **Requests** - API integration

## 📁 Project Structure

```
SpaceX_Combined_Project/
├── SpaceX_Combined_Project.ipynb    # Main analysis notebook
├── README.md                        # This file
├── requirements.txt                 # Python dependencies
├── .gitignore                       # Git ignore file
└── LICENSE                          # MIT License
```

## 🚀 Getting Started

### Prerequisites

- Python 3.7 or higher
- Jupyter Notebook or JupyterLab

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/spacex-falcon9-prediction.git
cd spacex-falcon9-prediction
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `SpaceX_Combined_Project.ipynb` and run all cells

## 📊 Data Sources

### 1. SpaceX API
- **Endpoint**: `https://api.spacexdata.com/v4/launches/past`
- **Data**: Launch records, rocket specifications, payload information
- **Records**: 90+ historical launches

### 2. Wikipedia Web Scraping
- **Source**: List of Falcon 9 and Falcon Heavy launches
- **Data**: Launch outcomes, booster versions, landing results
- **Records**: 121 scraped launch records

## 🔬 Methodology

### Data Collection
1. **API Integration**: Automated data collection from SpaceX API
2. **Web Scraping**: BeautifulSoup-based extraction from Wikipedia
3. **Data Cleaning**: Handling missing values and data standardization

### Feature Engineering
- One-hot encoding for categorical variables
- StandardScaler for numerical features
- Feature selection and correlation analysis

### Machine Learning Pipeline
1. **Data Splitting**: 80% training, 20% testing
2. **Hyperparameter Tuning**: GridSearchCV with 10-fold cross-validation
3. **Model Training**: 4 different algorithms
4. **Ensemble Learning**: VotingClassifier with majority voting
5. **Performance Evaluation**: Accuracy, confusion matrix, classification report

## 📈 Key Findings

1. **Success Rate**: Overall Falcon 9 landing success rate is approximately 83%
2. **Best Features**: Payload mass, launch site, and orbit type are key predictors
3. **Model Performance**: Logistic Regression, SVM, and KNN perform equally well
4. **Ensemble Benefit**: Voting classifier provides robust predictions

## 🎨 Visualizations

The project includes comprehensive visualizations:
- Payload mass vs. flight number relationships
- Launch site success rate analysis
- Orbit type impact on landing success
- Yearly success rate trends
- Model performance comparisons

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Kenan** - Data Science Enthusiast

## 🙏 Acknowledgments

- SpaceX for providing the API
- Wikipedia for the comprehensive launch data
- IBM Skills Network for the educational framework
- Scikit-learn community for the excellent ML library

## 📞 Contact

If you have any questions or suggestions, please feel free to reach out!

---

⭐ **Star this repository if you found it helpful!**
