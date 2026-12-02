# Flight Delay Big Data Analysis

## 📊 Project Overview
Analyzed a massive dataset of **5.8 million flight records** from the USDOT 2015 Flight Delays dataset. The project utilized memory-optimized data engineering, multi-dimensional aggregation, and exploratory data analysis (EDA) to identify the primary drivers of flight delays and provide actionable recommendations for passengers, airlines, and regulators.

## 🛠️ Tools Used
*   **Python:** pandas and NumPy for memory-optimized data engineering (handling 5.8M+ rows) and data cleaning.
*   **Data Analysis:** Multi-dimensional aggregations, statistical analysis, and comprehensive data visualization.

## 💡 Key Insights
*   **Time of Day (Highest Impact):** There is a ~30 percentage point spread between the lowest delay rate at 5 AM (17.0%) and the highest at 7 PM (47.6%). Cascading delays are the primary mechanism—early morning flights depart with fresh aircraft before daily disruptions accumulate.
*   **Seasonality:** September has the lowest delay rate (28.6%), while June peaks at 43.4%, reflecting summer travel demand and thunderstorm impacts.
*   **Airline Performance:** SkyWest (29.6%) significantly outperforms United (50.3%), demonstrating that operational choices (hub design, fleet age, scheduling) heavily influence delays.
*   **Airport Infrastructure:** Chicago O'Hare (ORD) dominates the worst-delayed routes, indicating systemic runway or ATC constraints.

## 🎯 Business Recommendations
*   **For Airlines:** Build larger buffer times for afternoon/evening departures to absorb cascading delays. Implement predictive maintenance focused on late-aircraft-delay reduction.
*   **For Airports & Regulators:** Implement time-of-day pricing to shift demand away from the 6-8 PM peak window. Invest in advanced weather radar and infrastructure expansion at bottleneck hubs like ORD.
*   **For Passengers:** Book early morning flights (5-7 AM), avoid ORD if possible, and prefer airlines with <35% delay rates.
