# Credit Card Fraud Detection Using Machine Learning and Deep Learning

## Project Overview
This project focuses on identifying unusual credit card customer transactions using Machine Learning and Deep Learning techniques. It applies two unsupervised anomaly detection approaches to identify potentially fraudulent activities.

## Author
**Misha Hindocha**

## Dataset
- **File Name:** `Credit Card_Customer_Data.csv`
- Contains credit card customer information and transaction behaviour.
- Used for customer behaviour analysis and anomaly detection.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## Machine Learning Techniques

### 1. Isolation Forest
- Detects unusual customer behaviour.
- Identifies potential anomalies.
- Uses unsupervised machine learning.

### 2. Deep Learning Autoencoder
- Learns patterns in customer transaction data.
- Uses reconstruction error to identify unusual activities.
- Built using TensorFlow and Keras.

## Project Workflow
1. Import required libraries.
2. Load the credit card customer dataset.
3. Perform data preprocessing.
4. Handle missing values.
5. Apply feature scaling.
6. Split the dataset into training and testing sets.
7. Implement Isolation Forest.
8. Build and train an Autoencoder.
9. Compare anomaly detection results.

## Model Performance

| Model | Fraud Detection Recall |
|---|---:|
| Isolation Forest | 45% |
| Autoencoder | 61% |

The Autoencoder achieved higher recall than Isolation Forest in the notebook's reported evaluation.

## Key Learning Outcomes
- Understanding anomaly detection.
- Applying machine learning in financial services.
- Learning deep learning with TensorFlow.
- Identifying unusual transaction patterns.
- Comparing machine learning models.

## How to Run
1. Download or clone this repository.
2. Upload the dataset `Credit Card_Customer_Data.csv`.
3. Open `LAB_3_1.ipynb` in Google Colab.
4. Install the required libraries if necessary.
5. Run all notebook cells.

## Conclusion
This project demonstrates how Machine Learning and Deep Learning can support anomaly detection in financial services. The comparison shows how an Autoencoder can identify unusual patterns that traditional anomaly detection methods may miss.

---
**Developed by Misha Hindocha**
