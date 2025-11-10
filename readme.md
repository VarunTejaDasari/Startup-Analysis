🧠 Startup Analysis Dashboard

Description:
This project is an interactive Startup Analysis Dashboard built using Python and Streamlit. It helps users explore and analyze startup data—such as funding trends, investor behavior, and sector performance—through intuitive visualizations and filters.

🚀 Features

📊 Dynamic Data Visualization: View key metrics like total funding, number of startups, and average deal size.

🏙 Sector & City Insights: Analyze funding distribution across industries and locations.

💰 Investor Analysis: Explore top investors, their portfolios, and investment trends.

⏳ Time-Based Trends: Understand how startup funding has evolved over the years.

🔍 Interactive Filters: Filter data by year, sector, city, or investor for customized insights.

🛠 Tech Stack

Python — Core programming language

Streamlit — Web app framework for interactive dashboards

Pandas — Data cleaning and analysis

Matplotlib / Plotly / Seaborn — Data visualization

Excel/CSV Dataset — Startup funding data source

📁 Project Structure
startup-analysis/
│
├── app.py                 # Main Streamlit application
├── data/
│   └── startup_funding.csv # Dataset used for analysis
├── requirements.txt       # Python dependencies
├── README.md              # Project documentation
└── images/                # Screenshots or charts (optional)

⚙ How to Run Locally

Clone the repository:

git clone https://github.com/VarunTejaDasari/Startup-Analysis.git
cd Startup-Analysis


Install dependencies:

pip install -r requirements.txt


Run the Streamlit app:

streamlit run app.py

📈 Sample Insights

FinTech and HealthTech are the fastest-growing sectors.

Bengaluru leads in startup funding volume.

Funding peaked in 2021 with record-breaking investments.

📬 Future Enhancements

Add predictive modeling for funding trends.

Integrate real-time startup data APIs.

Include investor network graphs using NetworkX.