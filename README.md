# wifi-load-analysis-gdsc

Predicting Hostel Wi-Fi Congestion Using Usage Data
Problem Statement

The objective of this project is to analyze hostel internet usage data to understand how Wi-Fi load varies throughout the day. Using exploratory data analysis (EDA) and a regression model, the goal is to identify peak congestion hours and suggest suitable time windows for bandwidth-intensive activities such as streaming or large downloads.

Dataset Description

The dataset consists of session-level internet usage logs containing information such as user details, IP address, MAC address, session start time, usage duration, and total data transferred.

For this analysis, only the following features were used:

Session start time

Session duration

Total data transferred

Device-specific details such as IP and MAC addresses were excluded, as they do not contribute to understanding network congestion patterns.

Why This Is a Regression Problem

This problem is modeled as a regression task because the target variable represents Wi-Fi load, which is numerical and continuous. Regression helps analyze relationships between variables and is suitable for identifying usage trends rather than predicting exact internet speed values.

Feature Engineering

To better represent network behavior, the following features were engineered:

Hour of the day, extracted from the session start time, to analyze time-based congestion patterns

Usage duration in minutes, converted from session time

Transfer rate, calculated as total data transferred per unit time, used as a proxy for Wi-Fi load

Session duration alone does not accurately represent network load, as longer sessions may involve idle or background usage, while shorter sessions can be highly data-intensive. Transfer rate better captures usage intensity.

Exploratory Data Analysis (EDA)

EDA revealed that Wi-Fi usage peaks during evening hours, particularly after 6 PM. Additionally, there is no strong positive relationship between session duration and total data transferred, indicating that longer sessions do not necessarily result in higher data usage. This highlights the importance of considering usage intensity rather than duration alone when analyzing network congestion.

Regression Model

A Linear Regression model was used as a baseline to study the relationship between time of day, session duration, and Wi-Fi load. The dataset was split into training and testing sets to evaluate the model on unseen data.

Model Evaluation

The model was evaluated using Mean Absolute Error (MAE) and R² score. The MAE appears high due to the large scale of data transfer values, and the low R² score is expected because Wi-Fi usage depends on many unobserved factors such as concurrent users and application-level behavior. This behavior is common in real-world usage data.

Results and Interpretation

The model does not aim to predict exact internet speed. Instead, it helps identify congestion trends throughout the day and supports EDA findings by highlighting peak usage periods and times of higher network load.

Limitations

Limited number of features

No information on concurrent users

No application-level usage data

Conclusion

Using exploratory data analysis and a regression approach, this project analyzes hostel Wi-Fi congestion patterns and identifies peak usage hours. Although the model has limitations, it provides useful insights into network behavior and helps suggest better time windows for bandwidth-intensive activities.

