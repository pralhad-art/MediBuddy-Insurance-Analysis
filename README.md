# MediBuddy Insurance Analysis (Capstone Project)

**Pralhad Jitendra Rajbhar**, M.Sc. Data Science

Analysis of 1,338 health insurance policies to find what drives claim amounts, and a model to predict them.

## Files
- `MediBuddy_Project.ipynb`: analysis and model, with outputs
- `MediBuddy_Report.docx`: project report
- `MediBuddy_Presentation.pptx`: slides
- `medibuddy_model.pkl`: trained model (apply the notebook's `add_features` to inputs first)
- Two `.xlsx` files: price and personal details datasets

## Key findings
- Average spend per policy: ₹13,270
- Smokers cost about 3.8 times as much as non-smokers
- Charges rise with age; high BMI matters most for smokers
- Model: linear regression with engineered features, test R² 0.883, MAE ₹2,313

## How to run
```
pip install pandas numpy matplotlib seaborn scipy scikit-learn openpyxl joblib
```
Open the notebook in the same folder as the two datasets and run all cells.
