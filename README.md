# SyriaTel_churn_prediction
A model to predict whether SyriaTel customers will stop using the service (churn).
### Business understanding
- **This is a binary classification to predict if customers will churn(stop) doing business with SyriaTel company or not.
- ** The dataset of choice is from SyriaTel Customer churn, with features that will help to determine whether customers are lost or not.

### Solution
Two classification models are built and compared:
1. **Logistic Regression** - Linear model trained on scaled data
2. **Decision Tree** - Tree-based model trained on unscaled data
### Model Performance

#### Logistic Regression Results:
- **Accuracy:** ~86.2% 
- **What this means:** The model correctly predicts churn 86% of the time

#### Decision Tree Results:
- **Accuracy:** ~ 93.4% 
- **What this means:** The model correctly predicts churn 93.4% of the dataset
### Key Findings - Top Features Driving Churn

**From Feature Importance Analysis:**

 - From the feature importance analysis on both models. These are among the top features that will cause customers to churn:
 1. Total day Charge
 2. Customer Service call
 3. International plan
### Conclusion
 **Yes, we can predict churn with ~93.4 accuracy with Decision Tree Classifier**
- The models learned real patterns
- SyriaTel can use this considering feature importance to reduce customer loss

