# Thyroid Disease Detection Using Machine Learning

A comprehensive machine learning application designed to detect thyroid disorders using clinical data and multiple classification algorithms. This project implements a GUI-based system that allows users to upload thyroid datasets, preprocess data, train machine learning models, and make predictions on new data.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Machine Learning Algorithms](#machine-learning-algorithms)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Performance Metrics](#performance-metrics)
- [GUI Interface](#gui-interface)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

Thyroid disorders are common health conditions that affect millions of people worldwide. Early and accurate detection is crucial for effective treatment. This project leverages machine learning algorithms to predict thyroid disease presence based on clinical laboratory measurements including:

- **Age**
- **TSH (Thyroid Stimulating Hormone)**
- **T3 (Triiodothyronine)**
- **TT4 (Total Thyroxine)**
- **T4U (Thyroxine Uptake)**
- **FTI (Free Thyroxine Index)**

The system compares the performance of three popular machine learning algorithms and provides an interactive interface for data analysis and prediction.

## ✨ Features

### Core Functionality
- **Dataset Upload**: Load thyroid disease datasets in CSV format
- **Data Visualization**: View dataset distribution and class balance with interactive graphs
- **Data Preprocessing**: Automatic handling of missing values, type conversion, and categorical encoding
- **Data Normalization**: Standard scaling to prepare data for machine learning models
- **Class Balancing**: SMOTE (Synthetic Minority Over-sampling Technique) to handle class imbalance

### Machine Learning Models
- **Naive Bayes Classifier**: Fast probabilistic approach
- **Support Vector Machine (SVM)**: Powerful kernel-based classifier
- **Random Forest Classifier**: Ensemble method for robust predictions

### Performance Analysis
- **Accuracy Scoring**: Measures overall model correctness
- **Precision Calculation**: Tracks false positive rates
- **Recall Measurement**: Identifies true positive rates
- **F1-Score**: Harmonic mean of precision and recall
- **Confusion Matrix**: Visualizes model predictions with heatmaps
- **Comparative Analysis**: Side-by-side algorithm comparison graphs

### Prediction
- **Batch Predictions**: Process multiple test cases at once
- **Detailed Output**: Shows both raw predictions and human-readable interpretations
- **Binary Classification**: Classifies cases as "Normal" or "Thyroid Detected"

## 📊 Dataset

The project includes sample datasets:

- **hypothyroid.csv**: Main training and validation dataset with thyroid disease records
- **testData.csv**: Sample test dataset for prediction demonstrations

### Dataset Format
The CSV files should contain the following columns:
- `age`: Patient age (float)
- `TSH`: TSH level measurement (float)
- `T3`: T3 level measurement (float)
- `TT4`: TT4 level measurement (float)
- `T4U`: T4U level measurement (float)
- `FTI`: FTI level measurement (float)
- `binaryClass`: Target variable - "P" for Positive (Thyroid) or "N" for Negative (Normal)
- Additional categorical features (automatically encoded)

## 🤖 Machine Learning Algorithms

### 1. Naive Bayes Classifier
- **Type**: Probabilistic classifier based on Bayes' theorem
- **Advantages**: Fast, works well with small datasets, handles multi-class problems
- **Use Case**: Quick baseline predictions

### 2. Support Vector Machine (SVM)
- **Type**: Kernel-based binary classifier
- **Advantages**: Excellent for high-dimensional data, robust to outliers
- **Use Case**: Complex decision boundaries

### 3. Random Forest Classifier
- **Type**: Ensemble learning method (collection of decision trees)
- **Advantages**: Handles feature importance, reduces overfitting, robust performance
- **Use Case**: Best overall performance for this project

## 📁 Project Structure

```
Thyroid_Detection_Using_Machine_Learning/
│
├── README.md                              # Project documentation
├── hypothyroid.csv                        # Training dataset
├── testData.csv                           # Test dataset
├── thyroidcode                            # Legacy implementation
│
└── ThyroidDisease/
    ├── ThyroidDiseaseDetection.py        # Main GUI application
    ├── requirements.txt                   # Package dependencies
    ├── requirements3.txt                  # Alternative Python 3 requirements
    ├── run.bat                           # Windows batch script to run the app
    └── Dataset/                          # Directory for additional datasets
```

## 📦 Requirements

### System Requirements
- **Python**: 3.7 or higher
- **Operating System**: Windows, macOS, or Linux
- **RAM**: Minimum 2GB
- **Disk Space**: 500MB

### Python Dependencies
```
imbalanced-learn==0.11.0
matplotlib==3.6.0
numpy==1.26.4
pandas==2.2.0
scikit-learn==1.1.3
seaborn==0.13.2
```

## 🚀 Installation

### Step 1: Clone the Repository
```bash
git clone https://github.com/saikrishnauggi/Thyroid_Detection_Using_Machine_Learning.git
cd Thyroid_Detection_Using_Machine_Learning
```

### Step 2: Create Virtual Environment (Recommended)
```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
# Navigate to the ThyroidDisease directory
cd ThyroidDisease

# Install required packages
pip install -r requirements.txt
```

### Step 4: Verify Installation
```bash
python -c "import pandas, numpy, sklearn, matplotlib; print('All packages installed successfully!')"
```

## 💻 Usage

### Running the Application

#### Option 1: Direct Python Command
```bash
cd ThyroidDisease
python ThyroidDiseaseDetection.py
```

#### Option 2: Windows Batch Script
```bash
cd ThyroidDisease
run.bat
```

#### Option 3: From Repository Root
```bash
python ThyroidDisease/ThyroidDiseaseDetection.py
```

### GUI Walkthrough

After launching the application, you'll see a window with the following buttons:

1. **Upload Thyroid Dataset**
   - Click to load a CSV file containing thyroid data
   - Displays the dataset and creates a bar chart showing class distribution
   - Supports files in the `Dataset` folder

2. **Preprocess Dataset**
   - Cleans and prepares the data for model training
   - Handles missing values by filling with 0
   - Converts categorical variables to numeric using Label Encoding
   - Normalizes numeric features using StandardScaler
   - Applies SMOTE for class balancing
   - Splits data: 80% training, 20% testing

3. **Run Naive Bayes Algorithm**
   - Trains Gaussian Naive Bayes classifier
   - Displays performance metrics (Accuracy, Precision, Recall, F1-Score)
   - Shows confusion matrix visualization

4. **Run SVM Algorithm**
   - Trains Support Vector Machine classifier
   - Displays performance metrics
   - Shows confusion matrix with prediction details

5. **Run Random Forest Algorithm**
   - Trains Random Forest classifier
   - Displays performance metrics
   - Shows confusion matrix visualization

6. **Comparison Graph**
   - Visualizes performance metrics of all three algorithms
   - Bar chart comparing Accuracy, Precision, Recall, and F1-Score
   - Helps identify the best performing algorithm

7. **Predict Disease from Test Data**
   - Load a test CSV file with new patient data
   - Uses the trained Random Forest model for predictions
   - Displays predictions for each patient as "Normal" or "Thyroid Detected"

## 🔧 How It Works

### Data Processing Pipeline

```
CSV Input → Upload → Visualization
                ↓
           Preprocessing
           (Fill NaN, Encode, Scale)
                ↓
           SMOTE Balancing
                ↓
           Train-Test Split (80-20)
                ↓
        Model Training & Testing
                ↓
        Performance Evaluation
                ↓
           Visualization & Metrics
```

### Model Training Process

1. **Data Preparation**
   - Missing values filled with 0
   - Numeric columns type-converted (TSH, T3, TT4, T4U, FTI, age)
   - Categorical features encoded to numeric values

2. **Feature Scaling**
   - StandardScaler applied to all features
   - Data shuffled randomly for better training

3. **Class Balancing**
   - SMOTE generates synthetic samples for minority class
   - Ensures balanced representation in training data

4. **Model Training**
   - 80% of data used for training
   - 20% reserved for testing

5. **Performance Evaluation**
   - Predictions made on test set
   - Metrics calculated (Accuracy, Precision, Recall, F1-Score)
   - Confusion matrix generated and visualized

## 📈 Performance Metrics Explained

- **Accuracy**: (TP + TN) / Total - Overall correctness of predictions
- **Precision**: TP / (TP + FP) - Correctly identified positive cases out of all predicted positives
- **Recall**: TP / (TP + FN) - Correctly identified positive cases out of all actual positives
- **F1-Score**: 2 * (Precision × Recall) / (Precision + Recall) - Harmonic mean of precision and recall

Where:
- **TP** = True Positives (correctly predicted thyroid cases)
- **TN** = True Negatives (correctly predicted normal cases)
- **FP** = False Positives (normal cases predicted as thyroid)
- **FN** = False Negatives (thyroid cases predicted as normal)

## 🖥️ GUI Interface

The application features a clean, intuitive graphical interface built with Tkinter:

- **Title Bar**: Displays application name and purpose
- **Output Panel**: Large text area showing dataset information, preprocessing details, and metrics
- **Control Buttons**: Organized buttons for each operation
- **Color-Coded UI**: Visual distinction between different functional areas
  - Title: Firebrick background with Dodger Blue text
  - Buttons: Attractive color scheme (#ffb3fe pink)
  - Main Window: LightSalmon background

## 🛠️ Troubleshooting

### Common Issues

**Issue**: "No module named 'tkinter'"
- **Solution**: Tkinter is usually included with Python. If not, install it:
  - Ubuntu/Debian: `sudo apt-get install python3-tk`
  - macOS: Included with Python installer
  - Windows: Included with Python installer

**Issue**: "ModuleNotFoundError" for other packages
- **Solution**: Ensure all packages are installed: `pip install -r requirements.txt`

**Issue**: GUI doesn't appear
- **Solution**: 
  - Check that you're running a graphical environment
  - Try running from terminal/command prompt
  - Ensure X11 is available on Linux systems

**Issue**: Dataset not loading
- **Solution**:
  - Verify CSV file format and column names
  - Ensure file path is correct
  - Check that required columns (age, TSH, T3, TT4, T4U, FTI, binaryClass) are present

**Issue**: Memory error with large datasets
- **Solution**: 
  - Use a smaller dataset for initial testing
  - Increase system RAM or use dataset sampling
  - Process data in batches

## 📊 Expected Outcomes

When running the application successfully, you can expect:

1. **Preprocessing Output**: Dataset statistics and record counts
2. **Model Metrics**: Accuracy typically ranges from 85-98% depending on the dataset
3. **Visual Comparisons**: Graphs showing which algorithm performs best
4. **Predictions**: Clear classification of test cases as Normal or Thyroid Detected

## 🔍 Model Selection

Based on typical performance:
- **Random Forest**: Usually shows the best accuracy (recommended for production)
- **SVM**: Strong performance, good for complex boundaries
- **Naive Bayes**: Fastest training, acceptable accuracy

## 📚 Learning Resources

- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Machine Learning Basics](https://scikit-learn.org/stable/modules/cross_validation.html)
- [SMOTE Technique](https://imbalanced-learn.org/stable/references/generated/imblearn.over_sampling.SMOTE.html)
- [Confusion Matrix](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html)

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 Potential Enhancements

- [ ] Add cross-validation support
- [ ] Implement hyperparameter tuning
- [ ] Add more machine learning algorithms (KNN, Logistic Regression, Gradient Boosting)
- [ ] Create command-line interface for batch processing
- [ ] Add model persistence (save/load trained models)
- [ ] Implement feature importance analysis
- [ ] Add REST API for remote predictions
- [ ] Expand to multi-class classification
- [ ] Add data validation and error handling
- [ ] Create web-based interface with Flask/Django

## ⚠️ Disclaimer

This project is for educational and demonstration purposes only. It should not be used as a substitute for professional medical diagnosis. Always consult with qualified healthcare professionals for medical decisions.

## 📄 License

This project is open source and available under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

**Sai Krishna Auggi**
- GitHub: [@saikrishnauggi](https://github.com/saikrishnauggi)

## 📧 Contact

For questions, suggestions, or issues, please open an issue on the GitHub repository.

## 🙏 Acknowledgments

- Scikit-learn and pandas communities for excellent ML libraries
- Clinical thyroid disease datasets used for training
- Contributors and users who provide feedback and improvements

---

**Last Updated**: 2025
**Status**: Active Development

---

## Quick Start Checklist

- [ ] Clone repository
- [ ] Create virtual environment
- [ ] Install requirements
- [ ] Run ThyroidDiseaseDetection.py
- [ ] Upload hypothyroid.csv
- [ ] Click Preprocess Dataset
- [ ] Run all three algorithms
- [ ] View Comparison Graph
- [ ] Test with testData.csv

Happy Machine Learning! 🚀
