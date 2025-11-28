# Hotel Booking Analysis 🏨

Exploratory data analysis (EDA) project on hotel bookings data using **Python** and **pandas**.  
Goal: understand booking patterns, occupancy, revenue, and customer behaviour across cities and hotel types.

---

## 1. Project Overview

In this notebook I:

- Clean and combine multiple datasets (`fact_bookings`, `dim_hotels`, `dim_rooms`, `dim_date`).
- Handle missing values and incorrect records (e.g., bookings greater than capacity).
- Create new features such as **occupancy percentage**.
- Answer business questions using groupby, aggregation and visualization.

This project is part of my data-analytics / data-science learning journey.

---

## 2. Data

Folder: `datasets/`

Main tables:

- `fact_bookings.csv` – daily booking facts (dates, rooms, booking status, revenue).
- `dim_hotels.csv` – hotel information (name, city, category).
- `dim_rooms.csv` – room categories, capacity, class.
- `dim_date.csv` – calendar table (date, week number, weekday/weekend flag, etc.).

---

## 3. Key Questions Answered

Some examples of questions explored in `hotels_analysis.ipynb`:

1. What is the **overall occupancy** across properties?
2. How does **occupancy differ by weekday vs weekend**?
3. What is the **revenue realized per hotel type**?
4. Which **cities** have the highest average rating?
5. How many records had **bookings greater than capacity**, and how were they handled?

---

## 4. Tech Stack

- Python  
- pandas, NumPy  
- Matplotlib / pandas plotting  
- Jupyter Notebook

---

## 5. How to Run

1. Clone or download this repository.
2. Create a virtual environment (optional).
3. Install basic dependencies:

   ```bash
   pip install pandas numpy matplotlib jupyter
