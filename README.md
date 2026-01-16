# Seattle 911 Crime Dashboard (Power BI)

## Project Background

Seattle’s public safety operations rely heavily on 911 dispatch data to make data-informed decisions on patrol deployment and resource allocation. This project analyzes over **697,000 rows** of Seattle 911 shoplifting-related incidents from 2016 to uncover crime patterns and their correlation with **time of day**, **geographic location**, and **environmental conditions**. 

By integrating external weather data and designing a fully interactive Power BI dashboard, this report presents a narrative-driven tool to help the **Seattle Police Department (SPD)** focus resources where and when they are most needed.

## Data

### Data Sources
- **Seattle 911 Police Dispatch Data** (2016)
- **Seattle-Tacoma International Airport Weather Data** (NOAA)

### Data Preparation
- Filtered 911 dataset to include only shoplifting incidents.
- Created a new column to classify each call as "Day" (6am–6pm) or "Night" (6pm–6am).
- Cleaned district field (removed nulls and unknown codes).
- Joined incident data to weather data (one-to-many relationship) using date as the key.
- Filtered weather data to 2016 to match incident data timeline.

## Visualizations
![SeattleCrimeDashboard](https://github.com/user-attachments/assets/59a5384b-56dd-4b37-bc27-8f5ac5e7bcca)

1. **Day vs. Night Incidents (Pie Chart)**  
   - Shows the distribution of shoplifting between daytime and nighttime.
   - Insight: 57.4% of incidents occur during the day.
   - Implication: Patrols should be focused on business hours.

2. **Top Shoplifting Districts (Bar Chart)**  
   - Ranks all districts by daytime shoplifting count.
   - Insight: M, K, G, U, and L are significantly above average.

3. **Shoplifting vs. Max Temperature (Line Chart)**  
   - Displays average shoplifting count across temperature ranges.
   - Insight: Incidents peak between 55°F–75°F, suggesting weather-aware planning.

4. **Geographic Distribution (Map)**  
   - Pinpoints locations of shoplifting by district.
   - Insight: Helps SPD visually identify patrol zones and overlay data filters.

All charts are fully interactive and respond to slicer filters (District/Sector).

## Analytical Narrative & Project Objective

The central objective of this project is to help the Seattle Police Department (SPD) identify when, where, and under what environmental conditions shoplifting occurs most frequently, so they can proactively deploy resources rather than respond reactively. Using over 697,000 records from Seattle’s 911 dispatch system in 2016, this dashboard was designed to uncover actionable insights by integrating crime reports with environmental data, and by transforming static information into a dynamic decision-support tool.

The analysis begins by addressing the question of when shoplifting is most prevalent. After filtering the dataset to include only shoplifting-related incidents, a time-of-day classification was added to distinguish between “Day” (6 AM to 6 PM) and “Night” (6 PM to 6 AM). The results show that 57.4% of incidents occur during daytime hours, indicating that theft is strongly concentrated during business and shopping hours. This immediately suggests a potential imbalance in how patrol resources are distributed throughout the day.

Next, the dashboard explores **where** these incidents happen most frequently. A geographic breakdown reveals five districts—M, K, G, U, and L—as consistent hotspots. These areas span dense urban and commercial zones (Downtown, International District), residential neighborhoods (Maple Leaf, Central District), and university-adjacent communities (U District). Shoplifting in these areas is significantly above the citywide average, highlighting a need for focused enforcement in specific geographic zones.

To go beyond time and place, the project incorporates environmental context by joining the incident data with daily weather records from Seattle-Tacoma International Airport. By analyzing the correlation between maximum daily temperatures and shoplifting counts in the five hotspot districts, the dashboard reveals a distinct trend: shoplifting peaks when temperatures fall between 55°F and 75°F. Incidents drop in colder and hotter weather, suggesting that mild conditions lead to more foot traffic and higher crime opportunity. This connection offers a valuable predictive layer for SPD operations.

Each of these findings is visualized within an interactive Power BI dashboard, where users can slice the data by district, time of day, and temperature range. The charts respond dynamically, enabling SPD decision-makers to drill down into their own district’s patterns or anticipate risk during specific weather conditions.

In conclusion, the dashboard delivers on its objective: by triangulating shoplifting activity across time, geography, and temperature, SPD is equipped with a forward-looking tool for resource allocation. When daytime hours, hotspot districts, and favorable weather converge, the dashboard helps anticipate crime patterns. This allows law enforcement and retail stakeholders to respond strategically, focus patrols where they matter most, and shift from reactive response to predictive policing.
