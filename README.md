# IPL Auction Price Prediction Dashboard (2013)

This project analyzes the Indian Premier League (IPL) 2013 auction data and predicts player prices using Python. The results are visualized in an interactive **Tableau dashboard**.

---

## 📂 Project Structure

IPL-Auction-Project/
│
├─ notebooks/
│ └─ IPL_Price_Prediction.ipynb # Python notebook with data cleaning, EDA & prediction
├─ data/
│ └─ IPL_2013_Auction.csv # Raw dataset
├─ dashboard/
│ ├─ IPL_Dashboard.twb # Tableau workbook
│ └─ screenshots/
│ ├─ scatter_plot.png
│ ├─ top10_players.png
│ └─ avg_price_role.png
└─ README.md


---

## 🛠 Tools & Libraries

- **Python:** pandas, numpy, scikit-learn, matplotlib, seaborn  
- **Tableau Public:** for interactive dashboards  
- **GitHub:** project repository  

---

## 🔹 Project Workflow

1. **Data Preprocessing & Cleaning**  
   - Handle missing values  
   - Standardize player roles and teams  

2. **Exploratory Data Analysis (EDA)**  
   - Distribution of player prices  
   - Role-wise and team-wise insights  

3. **Price Prediction Model**  
   - Features used: Player Role, Base Price, Team, etc.  
   - Model: [e.g., Linear Regression / Random Forest]  
   - Performance metrics: RMSE, R²  

4. **Tableau Dashboard**  
   - **Scatter Plot:** Actual vs Predicted Player Prices  
   - **Bar Chart:** Top 10 Most Expensive Players  
   - **Average Price by Role:** Average auction price per player role  
   - Interactive filters by **Team** and **Role**  

---

## 📊 Tableau Public Dashboard

**Live Interactive Dashboard:** [(https://public.tableau.com/views/projectipl/Dashboard1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)]

![Scatter Plot](./dashboard/screenshots/scatter_plot.png)  
*Actual vs Predicted Prices*

![Bar Chart](./dashboard/screenshots/top10_players.png)  
*Top 10 Most Expensive Players*

![Average Price by Role](./dashboard/screenshots/avg_price_role.png)  
*Average Auction Price by Player Role*

---

## 📌 How to Run

1. Clone this repository:
```bash
git clone https://github.com/<prathvi-co>/IPL-Auction-Project.git
