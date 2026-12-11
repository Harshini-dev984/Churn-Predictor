cd Desktop/ai-engineer
mkdir churn-predictor
cd churn-predictor
python -m venv venv
venv\Scripts\activate
pip install pandas numpy scikit-learn xgboost matplotlib seaborn jupyter
pip freeze > requirements.txt