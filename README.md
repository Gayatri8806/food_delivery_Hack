# Food_Delivery_Hack

##  Project Overview

This project demonstrates how to integrate and analyze data from
multiple real-world sources in different formats (**CSV, JSON, SQL**)
using **Python and Pandas**.\
The aim is to create a unified dataset and perform business-focused
analysis for a food delivery system.



##  Datasets


  File              Format                Description

  orders.csv        CSV                   Transactional order data

  users.json        JSON                  User master data (city,
                                          membership, etc.)

  restaurants.sql   SQL                   Restaurant master data (name,
                                          cuisine, rating)



##  Data Integration

**Join Keys** - orders.user_id → users.user_id\
- orders.restaurant_id → restaurants.restaurant_id

**Join Type:** Left Join (retains all orders)

**Final Output:**\
final_food_delivery_dataset.csv


##  Technologies Used

-   Python\
-   Pandas\
-   SQLite\
-   Google Colab



##  Workflow

1.  Load CSV data\
2.  Load JSON data\
3.  Execute SQL file\
4.  Convert SQL table to DataFrame\
5.  Merge datasets using pd.merge()\
6.  Export final dataset



##  Analysis Performed

-   Order trends over time\
-   City-wise & cuisine-wise revenue\
-   Gold vs Regular membership comparison\
-   Restaurant rating vs revenue\
-   High-value users & restaurants\
-   Revenue seasonality


##  Project Structure

Food-Delivery-Data-Integration/ ├── data/ │ ├── raw/ │ └── processed/
├── notebooks/ ├── scripts/ ├── outputs/ ├── README.md └──
requirements.txt


##  Learning Outcomes

-   Handling multiple data formats\
-   Performing joins and merges\
-   Data cleaning & transformation\
-   GroupBy and aggregation operations\
-   Business data analysis

------------------------------------------------------------------------

##  Author

Gayatri

