
# Intelligent Resume and Job Suitability Prediction System

## 1. Project Overview

This project uses Machine Learning and Natural Language Processing
to evaluate how well a candidate's resume matches a job description.

The system analyzes skills, experience and text similarity to
estimate candidate-job suitability.

## 2. Main Features

- Resume input through text or PDF upload
- Job description input
- Match score from 0 to 100
- Suitability classification:
  - Suitable
  - Partially Suitable
  - Unsuitable
- Matched skills identification
- Missing skills identification
- Experience assessment
- Qualification assessment
- Prediction explanation
- Gradio-based user interface

## 3. Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- TF-IDF
- Natural Language Processing
- Matplotlib and Seaborn
- PDFPlumber
- Gradio
- Google Colab

## 4. Dataset

A synthetic dataset containing 600 resume-job description
examples was generated for this project.

It includes:
- Resume text
- Job description
- Candidate experience
- Required experience
- Qualification
- Job role
- Candidate skills
- Required skills
- Suitability label

The dataset is synthetic and does not represent real hiring decisions.

## 5. Machine Learning Workflow

1. Dataset generation
2. Exploratory Data Analysis
3. Text preprocessing
4. Feature engineering
5. Training and validation
6. Model comparison
7. Final model evaluation
8. Error analysis
9. Candidate prediction
10. Gradio interface development

## 6. Engineered Features

- Skill overlap
- Experience ratio
- Experience gap
- TF-IDF text similarity

## 7. Model Evaluation

Three classification models were compared:
- Logistic Regression
- Random Forest
- Support Vector Classifier (SVC)

Models were compared using validation Macro F1 score.
The selected model was evaluated on a separate test dataset.

Refer to `results/model_comparison.csv` and the final project
report for the actual evaluation results.

## 8. Project Structure

CampusPe_AI_ML/
- data/
  - raw/
  - processed/
- notebooks/
- models/
- src/
- results/
- reports/
- README.md

## 9. How to Run

1. Open the project notebook in Google Colab.
2. Mount Google Drive.
3. Install the required Python libraries.
4. Run the notebook cells in order.
5. Launch the Gradio interface.
6. Enter a resume and job description or upload a PDF resume.

## 10. Limitations

- The dataset is synthetic and relatively small.
- The suitability labels are generated using predefined rules.
- The dataset has class imbalance.
- Skill recognition depends on a predefined vocabulary.
- Qualification assessment uses basic keyword matching.
- The match score is not the probability of getting hired.

## 11. Future Improvements

- Use larger, real-world and diverse datasets.
- Improve recognition of unseen skills.
- Add qualification matching as an explicit model feature.
- Improve PDF extraction for scanned resumes.
- Evaluate generalization on independent real-world data.
- Add explainable AI techniques.

## 12. AI Assistance Disclosure

AI tools were used to assist with parts of the development,
including code guidance and documentation. The project,
testing, review and final submission should be checked and
understood by the student.

## 13. Conclusion

The project demonstrates an end-to-end machine learning
workflow for resume and job description matching, including
data preparation, model comparison, evaluation, prediction
and a simple user interface.
