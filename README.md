# Movie Data Analysis – Box Office Insights  

This project explores the financial dynamics of the film industry by analyzing a dataset of movies containing **budget, gross revenue, production company, and release date information**. The goal was to uncover insights into what drives box office success.  

---

## Tools & Technologies  
- **Python:** Pandas, NumPy, Matplotlib, Seaborn  
- **SQL:** For querying and structured exploration  
- **Data Cleaning & Visualization**  

---

## Project Workflow  

### 1. Data Cleaning  
- Handled missing values in budget and gross revenue fields.  
- Converted numeric columns (e.g., budget, gross) to proper datatypes.  
- Standardized categorical features such as production company and release date.  

### 2. Exploratory Data Analysis (EDA)  
- Generated descriptive statistics to understand dataset distribution.  
- Created scatterplots to visualize relationships between **budget vs. gross revenue**.  
- Built correlation heatmaps to detect relationships among multiple features.  

### 3. Correlation Analysis  
- Encoded categorical variables for correlation matrix computation.  
- Discovered a **strong positive correlation** between movie budget and gross revenue.  
- Identified additional trends:  
  - Certain production companies consistently released high-grossing films.  
  - Seasonal trends (holiday releases vs. off-season) impacted box office performance.  

---

## Insights  
- **Higher-budget films generally generate higher gross revenue**, supporting the investment logic in blockbuster productions.  
- **Production company reputation matters** — top studios showed consistent financial returns.  
- **Release timing influences outcomes** — films released during summer and holiday seasons performed better.  

---

## Files  
- `Movie_Data_Analysis.ipynb` – Full Python notebook with data cleaning, EDA, and visualization.  
- `movies.csv` – Dataset used (Kaggle movie dataset or similar).  
- `README.md` – Project documentation (this file).  

---

## Learning Outcome  
This project demonstrates end-to-end **data cleaning, EDA, and correlation analysis** skills, using Python and SQL to derive **actionable insights** into the film industry’s financial performance.  

It serves as a practical example of applying **data analytics to business decision-making** in entertainment.  

---
