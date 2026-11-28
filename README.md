# InvestiGuard NG 🇳🇬
### AI-Powered Fake Investment and Ponzi Scheme Detection System

## 1. Project Overview

InvestiGuard NG is an AI-powered project designed to help Nigerians identify potentially fraudulent investment opportunities, fake investment advertisements, and Ponzi schemes before they lose their money.

The system analyses investment-related messages, advertisements, promotional content, and other investment claims to identify suspicious patterns and potential warning signs.

It aims to make investment safety information more accessible to ordinary Nigerians through an easy-to-use technology solution.

## 2. Problem Statement

The increasing promotion of fake investment opportunities and Ponzi schemes through social media, messaging platforms, and online communities exposes Nigerians to financial losses.

Fraudulent promoters may attract unsuspecting individuals with unrealistic returns, guaranteed profits, referral-based rewards, recruitment requirements, and suspicious payment arrangements.

Many people find it difficult to distinguish legitimate investment opportunities from potentially fraudulent schemes.

InvestiGuard NG seeks to address this problem by developing an AI-based tool that analyses investment promotions and highlights potential risk indicators.

## 3. Project Objectives

The main objectives are to:

- Develop an AI-powered system for identifying potentially fraudulent investment promotions.
- Analyse investment-related text and promotional messages.
- Identify suspicious investment promises and unrealistic returns.
- Detect potential Ponzi scheme characteristics and recruitment patterns.
- Assess investment-related risk indicators.
- Provide understandable explanations for detected warning signs.
- Promote financial awareness and safer investment decisions in Nigeria.

## 4. How It Works

The proposed system follows this workflow:

1. A user submits an investment advertisement, message, or promotional text.
2. The system processes and analyses the submitted content.
3. The machine learning model examines relevant patterns and features.
4. The system generates a risk assessment.
5. The user receives a risk category and explanations of potential warning signs.

## 5. Expected Output

The system is expected to provide:

- Risk classification: Low, Medium, or High.
- Potential scam indicators.
- Suspicious investment promises.
- Unusual return claims.
- Recruitment-related warning signs.
- Relevant verification guidance.

The risk categories represent the system's assessment and are not definitive legal findings.

## 6. Technologies

The planned technologies include:

- Python
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- Machine Learning
- Jupyter Notebook
- Matplotlib
- Seaborn
- Git and GitHub

Additional technologies may be introduced as development progresses.

## 7. Dataset

The project requires a labelled dataset containing investment-related promotional messages and information about potentially fraudulent and legitimate investment opportunities.

The planned dataset fields include:

- id
- text
- language
- channel
- label
- scheme_type
- promised_roi_pct
- roi_period_days
- min_entry_ngn
- recruitment_required
- pay_to_personal_account
- sec_registered
- guaranteed_returns
- source_link
- date_collected
- incident_date_or_year
- supporting_evidence

Dataset records should include traceable sources and supporting evidence wherever available.

The dataset is currently under development and will be added to the repository after preparation, cleaning, and verification.

## 8. Machine Learning Approach

The initial modelling approach will explore:

- Text preprocessing and feature extraction.
- TF-IDF vectorisation.
- Logistic Regression as a baseline classification model.
- Comparison with other suitable machine learning approaches.
- Evaluation using appropriate classification metrics.

Further models, including transformer-based approaches, may be explored depending on dataset size and project resources.

## 9. Project Structure

```text
data/          - Dataset storage
notebooks/     - Data analysis and model development
src/           - Python source code
models/        - Trained model files
docs/          - Project documentation
tests/         - Testing files
```

## 10. Expected Impact

InvestiGuard NG aims to:

- Improve awareness of fake investment schemes.
- Help Nigerians recognise common investment warning signs.
- Encourage verification before making financial commitments.
- Support better-informed financial decisions.
- Contribute to financial literacy and digital safety in Nigeria.

## 11. Limitations and Disclaimer

InvestiGuard NG is a decision-support and awareness tool.

Its predictions do not constitute legal, financial, or investment advice.

A high-risk prediction does not independently establish that an investment is fraudulent, and a low-risk prediction does not guarantee that an investment is safe.

Users should independently verify investment operators and products through relevant regulatory and official sources, including the Securities and Exchange Commission (SEC) Nigeria.

## 12. Project Status

Development in progress.

Current activities include:

- Repository setup.
- Dataset collection and verification.
- Data preparation.
- Exploratory data analysis.
- Model development.
- Model evaluation.
- Application development.

## 13. Contributors

This project is being developed collaboratively by the InvestiGuard NG project team.

Contributors will be acknowledged as development progresses.

---

**InvestiGuard NG – Helping Nigerians identify investment warning signs before they lose money.**
