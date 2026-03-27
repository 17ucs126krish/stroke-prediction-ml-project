# Stroke Prediction using Machine Learning

This project was developed as part of my Data Mining coursework (ALY6040) and focuses on analyzing a healthcare dataset to understand stroke risk patterns, 
especially under class imbalance conditions.

## Project Overview
- Worked on a real-world healthcare dataset containing 5,000+ records
- Addressed class imbalance using oversampling techniques:
  - SMOTE (Python)
  - ROSE (R)
- Applied both supervised and unsupervised machine learning techniques to analyze the data

## Team Contribution
This was a group-based academic project completed in collaboration with team members.

- Supervised learning models (Decision Tree, SVM, Random Forest, Boosting, etc.) were implemented by teammates
- My primary contribution focused on **unsupervised learning (clustering) using Python**

## My Contribution (Unsupervised Learning)
- Implemented clustering algorithms:
  - K-Means
  - PAM (Partitioning Around Medoids)
  - DBSCAN
- Determined optimal clusters using:
  - Elbow Method
  - Silhouette Analysis
  - NbClust
- Performed:
  - Data preprocessing
  - Feature scaling
  - Exploratory data analysis
- Analyzed clustering results to identify hidden patterns in patient data

## Model Evaluation
- Evaluated clustering performance using silhouette scores
- Compared clustering algorithms to understand data structure and separation
- Identified meaningful groupings based on patient features such as age and glucose levels

## Tech Stack
- Python
- Pandas
- Scikit-learn
- Matplotlib

## Project Report
The complete project report (including methodology, model comparison, and results) is available here:

[View Full Report](report/stroke-prediction-ml-report.pdf)

##  Note
The original implementation notebooks were part of a collaborative academic project and are not included in this repository. This repository focuses on
documenting my contribution and the final outcomes.

## Outcome
- Gained hands-on experience with unsupervised learning techniques
- Learned clustering evaluation using silhouette analysis
- Understood real-world ML challenges such as class imbalance in healthcare datasets
- Developed skills in analyzing and interpreting structured data

---
