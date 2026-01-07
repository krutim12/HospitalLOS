# Hospital Length of Stay Modelling

## Overview
This project explores the problem of predicting hospital **Length of Stay (LOS)** using administrative admission data from two public hospitals. Accurate LOS estimation is important for hospital resource planning, bed management, and patient flow optimisation.

The analysis focuses on understanding the structure of LOS data, identifying key drivers available at admission time, and evaluating the limits of predictive modelling for this task.

---

## Data
The dataset contains one year of hospital admissions for two cities (City A and City B), with variables available at the time of admission, including:

- Patient age and gender  
- Health specialty and event type  
- Area-level deprivation index  
- Admission and discharge dates  
- Length of stay (response variable)

Only variables known at admission are used for prediction, reflecting a realistic operational setting.

---

## Methods
The project follows a structured analytical workflow:

- **Exploratory Data Analysis (EDA)**  
  - Visualisation and summary of LOS distributions  
  - Comparison of patient mix and hospital behaviour across cities  
  - Identification of strong right-skew and long-tail behaviour  

- **Feature Engineering**  
  - Log transformation of LOS to address skewness  
  - Weekend vs weekday admission indicators  
  - Temporal and operational insights derived from bed occupancy patterns  

- **Modelling**  
  - Separate linear regression models for each hospital  
  - Models trained using admission-time variables only  
  - Evaluation via 100 repeated 90/10 train–test splits  
  - Performance measured using Root Relative Squared Error (RRSE)  

- **Diagnosis-Specific Analysis**  
  - Focused modelling for a high-frequency diagnosis (pneumonia)  
  - Assessment of whether localisation improves predictability  

---

## Results
- LOS distributions are highly skewed, with most patients staying only a few days and a small number remaining for extended periods.
- Global linear models achieve **moderate but stable performance**, improving on a naïve mean predictor but leaving much variation unexplained.
- Diagnosis-specific models do **not** substantially improve predictive accuracy, highlighting persistent heterogeneity.
- Results suggest that LOS is difficult to predict accurately using administrative data alone.

---

## Key Insights
- Hospital LOS is influenced by complex, partly unobserved factors such as disease severity, complications, and discharge constraints.
- Operational effects (e.g. weekend admissions and bed pressure) play an important role.
- Predicting exact LOS is challenging; **local models** or **long-stay risk classification** may be more practical for decision-making.
- A single global model is unlikely to perform well across different hospitals or regions.

---

## Tools
- R  
- Linear regression  
- Exploratory data analysis  
- Repeated train–test validation  

---

## Notes
This project was completed as part of an advanced data science course and reflects realistic constraints faced in healthcare modelling, where data availability and interpretability are critical considerations.
