🚕 Uber Ride Booking Analysis: Customer Behaviour and Business Insights

📌 Project Overview

This project focuses on analysing Uber ride booking data from the National Capital Region (NCR) to understand customer booking behaviour, ride patterns, booking performance and operational challenges.

The project involves exploring and preprocessing the dataset using Python and Pandas to prepare reliable data for further Exploratory Data Analysis (EDA), visualization and business insight generation.

The analysis aims to understand booking trends, cancellation patterns, vehicle preferences and ride-related metrics to identify opportunities for improving operational efficiency and customer experience.

🎯 Project Objectives

Analyse overall Uber ride booking patterns.

Understand booking status and ride completion trends.

Examine customer and driver cancellation patterns.

Identify customer preferences across different vehicle types.

Analyse booking values and ride distances.

Explore customer and driver ratings.

Identify factors associated with incomplete rides.

Generate meaningful business insights to support operational decision-making.

📂 Dataset Information

Attribute

Details

Dataset

NCR Ride Bookings

Source

Kaggle

Total Records

150,000

Original Columns

21

Data Period

2024

Data Format

CSV

Domain

Transportation / Ride-Hailing

The dataset contains information about booking dates, times, customer IDs, vehicle types, pickup and drop locations, booking statuses, cancellations, incomplete rides, booking values, ride distances, ratings and payment methods.

🛠️ Tools and Technologies

Python – Data analysis and preprocessing.

Pandas – Data manipulation and cleaning.

NumPy – Numerical operations.

Matplotlib – Data visualization.

Seaborn – Statistical data visualization.

Google Colab – Development environment.

GitHub – Project documentation and version control.

⚙️ Project Workflow

1. Data Loading and Initial Exploration

Imported the required Python libraries.

Loaded the original CSV dataset using Pandas.

Examined the first and last records using head() and tail().

Checked dataset dimensions using shape.

Inspected column names and data types.

Generated descriptive statistics using describe().

2. Data Preprocessing

A. Handling Missing Values

Identified missing values using isnull() and sum().

Calculated missing-value percentages for individual columns.

Investigated missing values based on booking status.

Replaced missing numerical values with appropriate indicators based on the nature of the columns.

Replaced unavailable ratings with -1.

Replaced missing categorical values with Not Applicable.

Verified that the cleaned dataset contained zero null values.

B. Removing Duplicate Records

Checked for completely duplicated rows.

Identified repeated Booking IDs.

Investigated repeated IDs to understand differences in booking information.

Found no completely identical duplicate rows.

Retained repeated Booking IDs because their associated records contained different booking details.

The repeated Booking IDs were documented as a data consistency issue rather than automatically deleted.

C. Correcting Data Types

Converted the Date column from object to datetime format.

Converted cancellation and incomplete ride indicator columns from float to integer.

Verified the updated data types using dtypes and info().

3. Creating Derived Columns

Created nine additional features using the existing Date and Time columns.

Derived Column

Description

Booking DateTime

Combines booking date and time

Year

Extracts booking year

Month

Extracts numerical month

Month Name

Extracts month name

Day

Extracts day of the month

Day Name

Identifies the weekday

Day Type

Classifies bookings as Weekday or Weekend

Booking Hour

Extracts booking hour

Time Period

Categorises bookings into Morning, Afternoon, Evening and Night

These features will support time-based booking analysis.

4. Filtering and Aggregating Data

Performed filtering and aggregation operations to summarise booking information.

Filtering operations:

Completed bookings.

Cancelled bookings.

Bike bookings.

Aggregation operations:

Booking counts by booking status.

Total bookings by vehicle type.

Total booking value by vehicle type.

Average ride distance by vehicle type.

Monthly booking counts.

Monthly booking value summaries.

📊 Initial Analysis Findings

Based on the aggregation performed during preprocessing:

Booking Status Distribution

Booking Status

Total Bookings

Completed

93,000

Cancelled by Driver

27,000

Cancelled by Customer

10,500

No Driver Found

10,500

Incomplete

9,000

Total

150,000

Vehicle Type Distribution

Vehicle Type

Total Bookings

Auto

37,419

Go Mini

29,806

Go Sedan

27,141

Bike

22,517

Premier Sedan

18,111

eBike

10,557

Uber XL

4,449

Key Observations

Completed bookings represent the largest booking category.

Driver cancellations account for a considerable portion of unsuccessful bookings.

Auto is the most frequently booked vehicle category.

Uber XL has the lowest booking count.

Monthly booking activity remains relatively consistent throughout 2024.
