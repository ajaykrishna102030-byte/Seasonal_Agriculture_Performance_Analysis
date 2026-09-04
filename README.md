# Seasonal Agriculture Performance Analysis

**VOIS AICTE Batch1 2026-2027 | Major Project – Data Analytics & Visualization**

---

## Project Overview

This project analyses agricultural performance across the three major Indian cropping seasons — **Kharif**, **Rabi**, and **Zaid** — using a real-world dataset of **4,000 farm records** from 8 states.

The goal is to identify meaningful seasonal patterns, trends, relationships, and differences in yield, resource usage, environmental conditions, and economic outcomes, and to provide evidence-based recommendations for better seasonal agricultural planning.

---

## Problem Statement

Agricultural activities are strongly influenced by seasonal variations in weather, resource availability, and market conditions. Raw data alone does not clearly show how performance changes across seasons or which factors drive profitability.

This project investigates:

- How agricultural performance varies across Kharif, Rabi, and Zaid
- Major seasonal patterns in yield, profit, water use, and disease risk
- Relationships between environmental conditions and agricultural outcomes
- Crop-wise and state-wise differences
- Practical insights for farmers, FPOs, and policy makers

---

## Dataset

| Attribute | Details |
|-----------|---------|
| Records | 4,000 farms |
| States | Andhra Pradesh, Telangana, Maharashtra, Madhya Pradesh, Karnataka, Gujarat, Tamil Nadu, Punjab |
| Seasons | Kharif (1,779), Rabi (1,627), Zaid (594) |
| Crops | Rice, Wheat, Maize, Cotton, Pulses, Groundnut, Chilli, Sugarcane |
| Features | 28 columns (environmental, soil, input, production, economic) |

**Key columns:** Season, Crop, Rainfall, Temperature, Humidity, Yield, Production, Profit, Water Used, Water Efficiency, Disease/Pest Risk, Irrigation Method, etc.

---

## Key Findings

1. **Kharif is the most profitable season**
   - Average profit ≈ ₹1.79 Lakh
   - 57.8% of farms make a profit
   - Highest yields and best water-use efficiency

2. **Zaid is the highest-risk season**
   - Average loss ≈ ₹24,800
   - Only 35.5% of farms are profitable
   - Lowest rainfall and highest temperatures

3. **Crop choice is critical**
   - Sugarcane and Chilli remain highly profitable across seasons
   - Wheat, Rice, and Maize show consistent average losses

4. **Environment drives outcomes**
   - Higher rainfall and soil moisture in Kharif align with better yields and profits
   - Disease risk is highest in Kharif (monsoon) but does not outweigh the economic advantage

5. **Profit correlates strongly with Revenue (0.89) and moderately with Yield / Water Efficiency (\~0.49)**

---

## Project Structure
---

## Technology Used

- **Python 3.x**
- **Pandas** – data loading, cleaning, aggregation
- **NumPy** – numerical operations
- **Matplotlib & Seaborn** – visualization
- **Jupyter Notebook** – exploratory analysis & documentation
- **PowerPoint** – final project presentation

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/ajaykrishna102030-byte/Seasonal_Agriculture_Performance_Analysis.git
cd Seasonal_Agriculture_Performance_Analysis
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/Seasonal_Agriculture_Performance_Analysis.ipynb
python analysis.py
## Author

**Ajay Krishna**  
College: [Institute of Finance and International Management]  
AICTE STU ID: [STU6a682c8d337f01785212045]  
VOIS AICTE Batch1 2026-2027  
Course: Data Visualization
