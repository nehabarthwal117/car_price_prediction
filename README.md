# car_price_prediction

This project focuses on predicting car prices using data from Quikr car listings. The goal is to build a reliable machine learning model that can estimate car prices based on features such as brand, model, year, kilometers driven, and fuel type.

 Dataset Information
Source: quikr_car.csv

Initial Records: 892 entries

Features:

name - Car model name

company - Manufacturer

year - Manufacturing year

Price - Selling price

kms_driven - Kilometers driven

fuel_type - Type of fuel (Petrol/Diesel/LPG)
 
# Data Cleaning & Preprocessing
Issues Identified:
Year column: Contained non-year values (object type → integer)

Price column: Contained "Ask For Price" entries and was stored as object

kms_driven: Included units ("kms"), contained commas and NaN values

fuel_type: Missing values (NaN)

name column: Needed simplification (first 3 words only)

Cleaning Steps:
Year:

Filtered numeric years only

Converted to integer type

Price:

Removed "Ask For Price" entries

Removed commas and converted to integer

kms_driven:

Removed "kms" and commas

Filtered numeric values only

Converted to integer

fuel_type:

Removed NaN values

name:

Kept only first 3 words for consistency

Outlier Removal:

Removed cars priced above ₹6,000,000

Final Cleaned Data:
Records: 815 (from original 892)

Features: All cleaned and properly typed

No missing values in final dataset

Exploratory Data Analysis
Visualizations:
Price Distribution by Company:

Boxplot showing price ranges across different car manufacturers

Helps identify brand-based price trends and outliers

Key Statistics:
Average Year: 2012

Average Price: ₹411,717

Average Kilometers Driven: 46,275

Price Range: ₹30,000 to ₹6,000,000 (after outlier removal)


Next Steps (Implied from Notebook)
Feature Engineering:

Create age of car from year

Possibly create price per km driven

Model Building:

Split data into training and testing sets

Apply regression models (Linear Regression, Random Forest, etc.)

Evaluate model performance

Deployment:

Create a prediction interface

Deploy as a web application

