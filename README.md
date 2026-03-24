# 📊 Data Analyst Job Market Analysis — India

> A Python-based end-to-end data analysis project uncovering the most in-demand skills, salary trends, and optimal career paths for Data Analysts in India.

---

## 🧭 Project Overview

This project was built as part of a **Python for Data Analysis** learning journey. It transforms real-world job posting data into actionable career insights for aspiring Data Analysts in India.

By combining data cleaning, transformation, exploratory analysis, and visualization, this project answers practical job-market questions to support smarter career planning.

---

## 🎯 Objectives

This analysis focuses on five core questions:

| # | Question |
|---|----------|
| 1 | 🔍 **EDA Introduction** — What does the dataset look like and what can it tell us? |
| 2 | 📌 **Skill Demand** — Which skills are most frequently requested for Data Analyst roles in India? |
| 3 | 📈 **Trending Skills** — How does skill demand change month by month? |
| 4 | 💰 **Salary Analysis** — Which skills are linked to higher salaries? |
| 5 | 🏆 **Optimal Skills** — Which skills offer the best combination of demand AND salary? |

---

## 📁 Project Structure
```
1_Basics
2_Advance
3_Finale_Project/

```
---

## 📦 Dataset

**Source:** [`lukebarousse/data_jobs`](https://huggingface.co/datasets/lukebarousse/data_jobs)

The dataset contains real job posting data including:

- 🏢 Job title, company name, location
- 📅 Posted date
- 💼 Skills required
- 💵 Salary information
- 🏠 Work-from-home and benefits data

**Filters Applied for This Project:**
- ✅ Job Role: **Data Analyst**
- ✅ Country: **India**

---

## 🛠️ Tools & Libraries Used

| Tool | Purpose |
|------|---------|
| 🐍 Python | Core programming language |
| 🐼 Pandas | Data cleaning, transformation, grouping, merging |
| 📊 Matplotlib | Data visualization |
| 🎨 Seaborn | Styled and enhanced visualizations |
| 🔤 AST | Converting skill strings to Python lists |
| 🏷️ adjustText | Improving scatter plot label readability |
| 📓 Jupyter Notebook | Interactive analysis environment |

---

## ⚙️ Workflow

### 1️⃣ Data Loading & Cleaning
- Converted `job_posted_date` to datetime format
- Parsed `job_skills` from string into actual Python lists using `AST`
- Filtered for **Data Analyst** roles in **India**
- Handled missing salary values appropriately
- Exploded the `job_skills` column for skill-level analysis

### 2️⃣ Exploratory Data Analysis
- Explored available columns, data types, and missing values
- Analyzed job role, company, and location distributions
- Investigated work-from-home, degree requirements, and insurance patterns

### 3️⃣ Skill-Level Analysis
- Used `explode()` to separate multiple skills per job into individual rows
- Applied `groupby()` and `size()` to count skill frequency
- Built `pivot_table()` for monthly skill-demand matrices
- Used `merge()` to combine demand counts with total job counts
- Calculated **percentage-based demand** for fair cross-month comparison

### 4️⃣ Salary Analysis
- Filtered out rows with missing salary values
- Grouped skills by salary count and median salary
- Compared **high-paying** vs **highly demanded** skills
- Converted salary values from **USD → INR** for local relevance

### 5️⃣ Visualization
Charts and plots used across notebooks:
- 📊 Horizontal bar charts
- 🥧 Pie charts
- 📈 Line plots
- 🔵 Scatter plots with technology-based color coding

---

## 💡 Key Insights

- 🔑 Certain **core skills consistently dominate** Data Analyst job postings in India
- 📉 Skill demand is better interpreted using **percentages** rather than raw counts, as monthly job volumes vary
- 💸 **High-paying skills ≠ High-demand skills** — they are often different sets
- ⚖️ The **most optimal skills** sit at the intersection of strong demand and strong salary potential
- 🌐 Some tools show high demand but moderate salary, while others show niche demand with premium pay

---

## 💱 Salary Note

> The original salary data in the dataset is in **USD**.
> For this project, values were converted to **INR** using an assumed exchange rate to make the analysis more relevant for the Indian job market.

---

## 🚀 How to Run This Project

### 1. Clone the Repository
```bash
git clone https://github.com/samruddhikhedkar2004/Python-For-Data-Analysis.git
cd Python-For-Data-Analysis
```

### 2. Create and Activate a Virtual Environment

**Windows PowerShell:**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install Required Libraries
```bash
pip install pandas matplotlib seaborn jupyter datasets adjustText
```

### 4. Launch Jupyter Notebook
```bash
jupyter notebook
```

### 5. Open Notebooks in Order

| Order | Notebook |
|-------|----------|
| 1️⃣ | `1_EDA_intro.ipynb` |
| 2️⃣ | `2_Skill_Demand.ipynb` |
| 3️⃣ | `3_Trending_Skills.ipynb` |
| 4️⃣ | `4_Salary_Analysis.ipynb` |
| 5️⃣ | `5_Optimal_Skills.ipynb` |

---

## 📚 Learning Outcomes

Through this project, the following skills were strengthened:

- ✅ Data cleaning and preprocessing
- ✅ Exploratory data analysis
- ✅ Skill extraction and transformation
- ✅ Working with dates and time-based analysis
- ✅ Grouping, pivoting, and merging in Pandas
- ✅ Professional plotting with Matplotlib and Seaborn
- ✅ Converting analysis into portfolio-ready documentation

---

## ✅ Conclusion

This project demonstrates how Python can be used to transform raw job posting data into **actionable career insights** for Data Analysts in India. By combining demand analysis, trend tracking, salary evaluation, and skill optimization, it provides a practical view of the Indian Data Analyst job market — making it an essential reference for anyone looking to build a stronger, more market-relevant Data Analyst profile.

---

## 👩‍💻 Author

**Samruddhi Khedkar**
Final-year BTech Student | Electronics & Telecommunication Engineering
🎯 Aspiring Data Analyst

[![GitHub](https://github.com/samruddhikhedkar2004)
[![LinkedIn](https://www.linkedin.com/in/samruddhi-khedkar-7572a2294/)

---

## 📄 License

This project is intended for **learning and portfolio purposes** only.
