# FUTURE_ML_03
Machine Learning-based Resume Screening and Candidate Ranking System using NLP and Python.
# Resume Screening and Candidate Ranking System

## Project Overview
This project uses Machine Learning and Natural Language Processing (NLP) to automatically screen and rank resumes based on a given job role.

The system compares candidate resumes with a job description, identifies matching skills, calculates similarity scores, and ranks candidates based on their job suitability.

## Objective
- Automate resume screening.
- Extract relevant skills from resumes.
- Match resumes with job descriptions.
- Rank candidates based on their matching scores.
- Identify missing skills in each resume.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- NLTK / NLP concepts
- Jupyter Notebook

## Dataset
**Dataset Name:** Resume Dataset

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset

The dataset contains resume text and job categories. The resume text is used for skill extraction and job description matching.

## Project Workflow
1. Load the resume dataset.
2. Clean and preprocess resume text.
3. Define the target job role and required skills.
4. Extract matching skills from resumes.
5. Calculate TF-IDF and cosine similarity scores.
6. Calculate the final candidate matching score.
7. Rank candidates based on their scores.
8. Identify missing skills.
9. Visualize candidate rankings and skill gaps.
10. Export candidate ranking results.

## Scoring Method
The final score is calculated using:

Final Score = (60% × Skill Match Score) + (40% × Similarity Score)

## Project Files
- `resume_screening.ipynb` – Complete project implementation.
- `candidate_rankings.csv` – Ranked candidate results.
- `required_skills.pkl` – Saved required skills.
- `resume_tfidf_vectorizer.pkl` – Saved TF-IDF vectorizer.

## Results
The system screened 2,484 resumes for the Data Scientist role and generated candidate rankings based on skill matching and text similarity.

## Note
This project is a prototype decision-support tool. Its rankings should not be used as the sole basis for hiring decisions. The system focuses on job-related resume content and does not validate candidate qualifications independently.

## Author
Shaheen Tasneem

Machine Learning Intern – Future Interns
