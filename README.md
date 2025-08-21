# Restaurant Ratings Study

## Contents
- [Overview](#overview)
- [Dataset Information](#dataset-information)
- [Entity Relationship Diagram](#entity-relationship-diagram)
- [Data Preparation](#data-preparation)
- [Visualization & Dashboard](#visualization--dashboard)

---

## Overview
This project explores restaurant evaluations collected in Mexico during 2012. The dataset covers customer demographics, dining habits, restaurant features, cuisine preferences, and satisfaction ratings.

---

## Dataset Information
The dataset is structured into several key tables:

### Consumers
| Column                | Description                        |
|-----------------------|------------------------------------|
| Consumer_ID           | Unique identifier                  |
| City/State/Country    | Location details                   |
| Latitude & Longitude  | Geographic coordinates             |
| Smoker                | Smoking status                     |
| Drink_Level           | Drinking habit (abstemious, casual, social) |
| Transportation_Method | Walking, car, or public transport  |
| Marital_Status        | Single or married                  |
| Children              | Indicates dependents               |
| Age                   | Age of the individual              |
| Occupation            | Student, employed, unemployed      |
| Budget                | Spending category (low/medium/high)|

### Consumer_Preferences
- **Consumer_ID** – Link to consumers
- **Preferred_Cuisine** – Cuisine types liked

### Ratings
- **Consumer_ID** – Consumer identifier
- **Restaurant_ID** – Restaurant identifier
- **Overall_Rating** – General feedback (0=Poor, 1=Fair, 2=Excellent)
- **Food_Rating** – Quality of food
- **Service_Rating** – Quality of service

### Restaurants
| Column                | Description                        |
|-----------------------|------------------------------------|
| Restaurant_ID         | Unique identifier                  |
| Name                  | Restaurant name                    |
| City/State/Country/Zip_Code | Location details             |
| Latitude & Longitude  | Coordinates                        |
| Alcohol_Service       | None, wine & beer, full bar        |
| Smoking_Allowed       | Allowed, sections, bar, or none    |
| Price                 | Low, medium, high                  |
| Franchise             | Franchise status                   |
| Area                  | Indoor or outdoor                  |
| Parking               | None, available, public, valet     |

### Restaurant_Cuisines
- **Restaurant_ID** – Links to restaurant
- **Cuisine** – Type of cuisine served



---

## Data Preparation

### Importing and Expanding Dataset
1. Go to **Get Data → Folder** → Choose dataset folder
2. Load → Transform → Duplicate → Expand using **Binary**
3. Repeat for each dataset

### Derived Columns

#### Age Groups
```DAX
AgeGroup = 
SWITCH(
    TRUE(),
    consumers[Age] <= 18, "Children/Teens",
    consumers[Age] <= 30, "Young Adults",
    consumers[Age] <= 45, "Adults",
    consumers[Age] <= 60, "Middle-aged",
    "Senior Citizens"
)
```

#### Service Rating Category
```DAX
Service_Rating_Category = SWITCH(
    TRUE(),
    ratings[Service_Rating] = 0, "Unsatisfactory",
    ratings[Service_Rating] = 1, "Satisfactory",
    "Highly Satisfactory"
)
```

#### Overall Rating Category
```DAX
Overall_Rating_Category = SWITCH(
    TRUE(),
    ratings[Overall_Rating] = 0, "Unsatisfactory",
    ratings[Overall_Rating] = 1, "Satisfactory",
    "Highly Satisfactory"
)
```

#### Food Rating Category
```DAX
Food_Rating_Category = SWITCH(
    TRUE(),
    ratings[Food_Rating] = 0, "Unsatisfactory",
    ratings[Food_Rating] = 1, "Satisfactory",
    "Highly Satisfactory"
)
```

---

## Exploratory Analysis

### Local Demographics
- **By city/state:** Most consumers live in *San Luis Potosí*, followed by *Cuernavaca*.
- **Age groups:** Younger than 30 form the largest group; seniors (60+) are the second-largest in *San Luis Potosí* and *Morelos*.
- **Smoking:** Nearly all respondents are non-smokers. *Jiutepec* = 100% non-smokers; *Cuernavaca* = 25% smokers.
- **Parking availability:** Limited overall; valet appears in a few restaurants in *San Luis Potosí* and *Cuernavaca*.

---

### Dining Trends
- **Parking vs. price:** High-priced restaurants usually offer parking; cheaper restaurants rarely provide valet.
- **Restaurants by state:** *San Luis Potosí* = 84, *Morelos* = 23, *Tamaulipas* = 23.
- **Franchise vs. independent:** Both receive similar ratings across all categories.
- **Cuisine preferences:** Mexican food dominates, followed by American cuisine.

---

### Hospitality Patterns
- **Alcohol service:** ~67% none, 26% wine/beer, ~7% full bar.
- **Transport:** 61% use public transit, 27% cars, 11% walking.
- **Alcohol vs. ratings:** Non-alcohol-serving places still get the highest satisfaction counts.
- **Smoking rules:** 73% smoke-free, ~7% allow smoking, ~18% allow in sections.

---

### Consumer Behavior
- **Occupation by state:** *San Luis Potosí* & *Tamaulipas* mostly students (90%+). *Morelos* = balanced between students and employees.
- **Drinking by state:** *San Luis Potosí* has more social drinkers; *Morelos* leans abstemious; *Tamaulipas* is majority abstemious.
- **Marital status links:** Singles mostly non-smokers; smokers among singles lean social/casual. Married smokers tend to be social drinkers.
- **Budget vs. occupation:** Students lean medium budgets; employees also mostly medium.

---

### Review Insights
- **Top restaurants by food rating:** Tortas Locas Hipocampo, Puesto de Tacos, Cafeteria y Restaurante El Pacífico, Gorditas Doña Gloria, La Cantina Restaurante.
- **Top restaurants by service rating:** Same top 5 as food rating list.
- **Top restaurants by overall rating:** Tortas Locas Hipocampo, Puesto de Tacos, Cafeteria y Restaurante El Pacífico, La Cantina Restaurante, Restaurant la Chalita.

