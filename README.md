# Programming-Assignment-4
This project uses Python (Pandas and Matplotlib) to perform data wrangling and visualization on the ECE Board Exam 2 dataset.   The goal is to create filtered DataFrames and meaningful visualizations that answer the given requirements through data storytelling

## The Problems

### 1. Creating Data Frames

**Task:** Create specific data frames from the given dataset (`board2.csv`) by applying filtering conditions.  

- **Example Given in Manual:**  
  `Vis = ["Name", "Gender", "Track", "Math<70"]` where *Hometown = Visayas*.  
  Output includes only students from Visayas with Math scores less than 70.

- **Required Data Frames:**  
  - **Instru** → `["Name", "GEAS", "Electronics >70"]`  
    Conditions: Track = Instrumentation, Hometown = Luzon  
  - **Mindy** → `["Name", "Track", "Electronics", "Average >=55"]`  
    Conditions: Hometown = Mindanao, Gender = Female  

**Solution Approach:**  
- Used **pandas** for data manipulation.  
- `read_csv()` to load the dataset.  
- Created an **Average** column using `.mean(axis=1)`.  
- Applied conditional filtering (`&`) to generate specific data frames.  
- Extracted the necessary columns with indexing `[[]]`.  

---

### 2. Visualizations

**Task:** Show how different features contribute to **average grade**.  
Specifically: Does **Track, Gender, or Hometown** affect the average score?

**Solution Approach:**  
- Used **matplotlib.pyplot** to create bar charts.  
- Created three separate bar graphs:  
  1. Average grade vs Track  
  2. Average grade vs Gender  
  3. Average grade vs Hometown  
- Adjusted canvas size with `plt.figure(figsize=(5,5))`.  
- Used `plt.bar(x, y)` for plotting.  

---

## 🔧 Tools & Functions Used

- **pandas** → Data wrangling  
  - `read_csv()` for loading data  
  - `.mean()` for calculating averages  
  - Conditional filtering with logical operators (`&`)  
  - Column selection with `[[]]`  

- **matplotlib** → Data visualization  
  - `plt.figure()` for setting graph size  
  - `plt.bar()` for bar plots  

---

## ✨ Storytelling Insight

- Students from **Visayas** with Math < 70 were identified successfully.  
- The **Instru DataFrame** showed Luzon Instrumentation students with high Electronics scores.  
- The **Mindy DataFrame** highlighted female students from Mindanao with consistently strong average grades.  
- Visualizations revealed that **Track and Hometown** had a more noticeable impact on average grades compared to gender.


*There are comments in the code proper for better understanding!*
