# Fast Food Sales Prediction

**Name:** Ahraz Ertisam Aurio | **ID:** 23104044 | **Course:** MIS444, Predictive Analytics in Business

## Project Overview
This project predicts the bill amount (`transaction_amount`) of a fast food order.

## Dataset
- Source: [Fast Food Sales Report (Kaggle)](https://www.kaggle.com/datasets/rajatsurana979/fast-food-sales-report)
- Records: 1,000 orders (April 2022 to March 2023), no duplicates
- Columns: 10
- Missing values: 107 in `transaction_type`, filled with "Unknown"
- Target variable: `transaction_amount`
- Problem type: Regression
- Train-test split: 80:20

## Methodology
- Data cleaning and date formatting
- Outlier check (IQR method): 44 high bills kept, as they are treated as real large orders
- Exploratory data analysis
- One-hot encoding and feature scaling
- Feature selection using correlation and Random Forest importance (`quantity` and `item_price` kept)
- Model training: Linear Regression, Decision Tree, Random Forest, SVR
- Hyperparameter tuning using GridSearchCV (5-fold cross-validation)
- Model evaluation

## Model Performance on Test Data
| Model | R² before tuning | R² after tuning |
|---|---:|---:|
| Linear Regression | 0.9035 | not tuned |
| Decision Tree | 1.0000 | 1.0000 |
| Random Forest | 1.0000* | 1.0000* |
| SVR | 0.9999 | 1.0000* |

\* Rounded to four decimals.

## Best Model: Tuned Decision Tree
Chosen by cross-validation score.

| Metric | Result |
|---|---:|
| MAE | 0.00 |
| MAPE | 0.00% |
| MSE | 0.00 |
| RMSE | 0.00 |
| R² | 1.0000 |

**Why is the score perfect?** The bill is price × quantity, and both are inputs. The model learned this billing rule; it does not forecast future demand.

## Business Insights
- Quantity and item price determine the bill.
- Top items by sales: Sandwich (65,820), Frankie (57,500), Cold coffee (54,440).
- Night has the highest sales and Midnight the lowest, which can guide staff planning.
- Combo offers could increase the quantity per order.

## How to Run
1. Download `Fast_Food_Sales_Prediction.ipynb` and `Balaji_Fast_Food_Sales.csv`.
2. Open the notebook in Google Colab.
3. Upload the CSV file.
4. Select Runtime > Run all.

## Limitations
- Data covers only 1,000 orders over one year.
- There is no information on holidays, weather or discounts.
- Tree models cannot predict bills beyond the range seen in training.

## AI Usage
AI tools were used in this project, including drafting the notebook code and this README.
