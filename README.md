# Google Playstore Apps Rating Prediction

This project focuses on predicting **app ratings** from the Google Playstore dataset using a combination of
**Data Analysis (DA)**, **Feature Analysis (FA)**, **Machine Learning (ML)**, and **SQL-based exploration**.

---

## 📌 Project Overview
- **Objective**: Build a pipeline to predict app ratings and uncover key drivers influencing high/low ratings.
- **Dataset**: Google Playstore scraped dataset (`googleplaystore.csv`), containing metadata such as:
  - App, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres.
- **Approach**:
  1. Data Cleaning & Preprocessing
  2. Exploratory Data Analysis (EDA)
  3. Feature Engineering
  4. SQL-based queries for summarization and aggregation
  5. Machine Learning model building and evaluation

---

## 🗂 Dataset Information
- **Rows**: ~10,000+
- **Columns**: 13+
- **Key Features**:
  - `App` – Name of the application  
  - `Category` – Type of app (e.g., GAME, BUSINESS, TOOLS)  
  - `Rating` – Target variable (0–5)  
  - `Reviews` – Number of user reviews  
  - `Size` – Size of the app (MB/KB)  
  - `Installs` – Number of installs (parsed to integer)  
  - `Type` – Free/Paid  
  - `Price` – Price in USD  
  - `Content Rating` – Age group suitability  
  - `Genres` – Sub-category  

---

## ⚙️ Data Preprocessing
- Removed missing and invalid ratings.  
- Converted categorical variables into numeric encodings.  
- Cleaned fields like **Installs**, **Price**, and **Size**.  
- Created engineered features (log-transformed installs/reviews, binary `IsFree`).  

---

## 📊 Exploratory Data Analysis (EDA)
Key insights from EDA:  
- Ratings are **left-skewed**, with most apps rated between 4.0–4.5.  
- Certain categories (e.g., **Education, Books, Lifestyle**) tend to have higher ratings.  
- Apps with more installs and reviews generally achieve higher ratings.  
- Free vs Paid apps: Free apps dominate, but Paid apps show competitive ratings.  
- Content rating segmentation reveals differences across **Teen, Everyone, Mature 17+**.  

Visuals included in the PPT:  
- Rating distribution  
- Top categories by median rating  
- Installs vs rating (log scale)  
- Free vs Paid – rating distribution  
- Content rating vs rating  
- Reviews vs rating (log scale)  

---

## 🛠 SQL Analysis
SQL queries were used to:  
- Aggregate ratings by category and content rating.  
- Identify **top-performing categories** by installs and median ratings.  
- Compare Free vs Paid apps on rating averages.  
- Spot outliers using group and window functions.

---

## 🤖 Machine Learning Models
- **Baseline models**: Linear Regression, Logistic Regression.  
- **Tree-based models**: Random Forest, Gradient Boosting (XGBoost).  
- **Evaluation metrics**: Accuracy, MAE, RMSE, R² depending on task framing.  

Findings:  
- **Tree-based models** outperform linear baselines.  
- Features like **Reviews, Installs, Category, IsFree** are among the most important.  

---

## ✅ Results & Insights
- Distributional and categorical patterns explain variation in app ratings.  
- Paid apps show niche but strong performance in some categories.  
- EDA and ML reveal that **user engagement (installs & reviews)** drives rating success.  
- SQL exploration adds **aggregation clarity** for business-friendly insights.  

---

## 🚀 Future Work
- Include **text mining** of app descriptions and user reviews.  
- Incorporate **temporal effects** (e.g., recent installs, rating trends).  
- Perform **advanced hyperparameter tuning** for boosting models.  
- Deploy as a web app/dashboard for real-time predictions.  

---

## 📂 Repository Structure
