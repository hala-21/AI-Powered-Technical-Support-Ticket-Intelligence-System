# AI-Powered Technical Support Ticket Intelligence System (Beginner Track)

## Project Overview

This project is part of an AI/ML mentorship program focused on developing an AI-Powered Technical Support Ticket Intelligence System using customer support ticket data.

The objective of this phase is to perform data preprocessing, exploratory data analysis (EDA), visualization, and business insight generation to better understand customer support operations and identify common issue patterns.

Dataset Source:

Customer Support Ticket Dataset (Kaggle)

https://www.kaggle.com/datasets/suraj520/customer-support-ticket-dataset

---

## Beginner Track Objectives

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Data Visualization
* Business Reporting
* Common Issue Pattern Identification

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* NLTK

---

## Data Preprocessing

### 1. Column Removal

The Ticket ID column was removed since it does not provide predictive value for analysis.

### 2. Duplicate Handling

Duplicate records were identified and removed.

### 3. Datetime Conversion

The following columns were converted into datetime format:

* Date of Purchase
* First Response Time
* Time to Resolution

Invalid values were safely converted to NaT using:

```python
pd.to_datetime(errors="coerce")
```

### 4. Missing Value Handling

#### Datetime Columns

Instead of replacing missing datetime values directly, feature engineering was performed by extracting:

* Year
* Month
* Day
* Day of Week
* Hour

Missing values in these extracted features were replaced using the mode of each feature.

#### Customer Satisfaction Rating

Missing values were replaced using the median value.

#### Text Columns

Rows containing missing values in:

* Ticket Description
* Resolution

were removed to preserve text quality.

### 5. Resolution Time Feature

A new feature called:

Resolution Time in Hours

was created by calculating the difference between:

* First Response Time
* Time to Resolution

This feature is later used for business analysis.

---

## Text Processing Pipeline

The following Natural Language Processing (NLP) preprocessing steps were applied:

### Normalization

* Lowercasing
* HTML tag removal
* URL removal

### Social Media Processing

* Contraction expansion

Examples:

* can't → cannot
* don't → do not

### Vocabulary Reduction

* Tokenization
* Lemmatization

NLTK WordNet Lemmatizer was used to normalize words into their base forms.

---

## Exploratory Data Analysis (EDA)

The following categorical features were analyzed:

* Customer Gender
* Product Purchased
* Ticket Type
* Ticket Subject
* Ticket Status
* Ticket Priority
* Ticket Channel

Distribution plots were generated for each category.

Correlation analysis was also performed on numerical features using a heatmap.

---

## Business Insights Generated

### Insight 1

Percentage of High and Critical Priority Tickets.

### Insight 2

Percentage of Technical Issue Tickets.

### Insight 3

Average Resolution Time by Ticket Channel.

### Insight 4

Relationship Between Resolution Time and Customer Satisfaction.

Tickets exceeding 48 hours were compared against tickets resolved within 48 hours.

---

## Visualizations

The project includes:

* Pie Charts
* Bar Charts
* Count Plots
* Correlation Heatmaps

These visualizations support business decision-making and operational analysis.

---

## Pattern Discovery

The project identifies:

* Most common product generating support tickets
* Most frequent ticket type
* Most used support channel
* Ticket status distribution
* Priority distribution
* Relationship between resolution time and customer satisfaction

---

## Future Work (Intermediate Track)

The next phase will focus on Machine Learning tasks:

### Planned Features

* Ticket Classification
* Priority Prediction
* Sentiment Analysis
* Resolution Time Prediction

### Feature Encoding

One-Hot Encoding will be applied to:

* Customer Gender
* Product Purchased
* Ticket Type
* Ticket Status
* Ticket Priority
* Ticket Channel

Text columns such as Ticket Description and Resolution will be processed using NLP techniques instead of One-Hot Encoding.

---

## Project Structure

```text
AI_Project_L1/

├── customer_support_tickets.csv
├── ai_project_l1.py
├── README.md
└── visualizations/
```

---

## Key Learning Outcomes

* Real-world data cleaning techniques
* Datetime feature engineering
* Missing value treatment strategies
* NLP preprocessing fundamentals
* Exploratory Data Analysis
* Business insight generation
* Data visualization best practices
* Preparing datasets for machine learning workflows

---

## Hala Abdeen


