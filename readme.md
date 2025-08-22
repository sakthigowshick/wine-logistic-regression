# 🍷 Wine Quality Prediction

## 📌 Overview
This project predicts **wine quality** (ratings 3–8) using **multinomial logistic regression**.  
The dataset contains several chemical properties of wine such as **acidity, sugar, pH, alcohol, and density**, which are used to train the model.  

The goal is to:
- Classify wines into quality categories.  
- Evaluate model performance with accuracy, F1-scores, and a confusion matrix.  
- Identify which chemical property most influences wine quality.  

---

## 🚀 Usage
Open the `wine_quality.ipynb` notebook in Jupyter Notebook or JupyterLab.  
Run the cells sequentially to:  
1. Load and explore the dataset.  
2. Split into training (80%) and testing (20%) sets.  
3. Scale features for fair comparison.  
4. Train a **multinomial logistic regression model**.  
5. Evaluate using accuracy, macro-F1, weighted-F1, and a confusion matrix.  
6. Find the most important chemical property for quality prediction.  

---

## 📊 Results

🔹 **Model Performance**  
- Accuracy: ~ (to be filled after running model)  
- Macro-F1: ~ (to be filled after running model)  
- Weighted-F1: ~ (to be filled after running model)  

🔹 **Confusion Matrix**  
Shows how often each wine quality was predicted correctly vs. misclassified.  

🔹 **Feature Importance**  
Among the chemical properties, **alcohol** often has the strongest influence on predicting wine quality.  

---

## 🛠️ Technologies Used
- **Python 🐍**  
- **Pandas 📊**  
- **NumPy 🔢**  
- **Scikit-learn 🤖**  
- **Matplotlib 📈 / Seaborn 🎨**  

---

## 💡 Future Improvements
- Try other classifiers (Random Forest, XGBoost, Neural Networks).  
- Balance dataset (since some quality classes have fewer samples).  
- Add feature engineering (interaction terms, non-linear transformations).  
- Perform hyperparameter tuning to improve accuracy.  

---

## ✅ Conclusion
- Logistic Regression provides a **baseline model** for predicting wine quality.  
- **Alcohol content** is the most influential factor in wine classification.  
- While accuracy is moderate, the model can be improved using more advanced methods and balanced datasets.  
