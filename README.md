
## **Introduction:**
This project is a capstone project for the Google Data Analytics Professional Certification on Coursera. 


**Scenario** - 
You are a junior data analyst working on the marketing analyst team at Bellabeat, a high-tech manufacturer of health-focused
products for women. Bellabeat is a successful small company, but they have the potential to become a larger player in the
global smart device market. Urška Sršen, cofounder and Chief Creative Officer of Bellabeat, believes that analyzing smart
device fitness data could help unlock new growth opportunities for the company. You have been asked to focus on one of
Bellabeat’s products and analyze smart device data to gain insight into how consumers are using their smart devices. The
insights you discover will then help guide marketing strategy for the company. You will present your analysis to the Bellabeat
executive team along with your high-level recommendations for Bellabeat’s marketing strategy.

*[For further information, refer to the file [here](How-can-a-wellness-technology-company-play-it-smart.pdf).]*

## **Report Roadmap -**

### **STEP 1: ASK**

**1. What is the problem you are trying to solve?**

\- We are trying to figure out the trends in smart device usage by analyzing how consumers use non-Bellabeat smart devices. These insights are to be applied to a selected Bellabeat product (The Bellabeat Leaf Tracker).

\- These trends could apply to Bellabeat customers since they are also smart device users, even though the data corresponds to non-Bellabeat smart devices. Historical data can help us find important trends which could shape our perspective significantly.

\- These trends could be a significant driving factor for Bellabeat's marketing strategy because they can help bring comparison and hence help shape the marketing strategy.

**2. How can your insights drive business decisions?**

\- Our insights from this analysis can help us drive business decisions by shaping our marketing strategy to fit our customer demographic better.

**Business Task:**

\- To analyze smart device usage data in order to gain insight into how consumers use non-Bellabeat smart devices in order to find common trends and hence apply them to Bellabeat customers. These trends will then be used to suggest changes in Bellabeat's marketing strategies.

**Key Stakeholders:**

\- Urška Sršen: Bellabeat’s cofounder and Chief Creative Officer

\- Sando Mur: Mathematician and Bellabeat’s cofounder; key member of the Bellabeat executive team

\- Bellabeat marketing analytics team: A team of data analysts responsible for collecting, analyzing, and reportingn data that helps guide Bellabeat’s marketing strategy.

\- Customers using Bellabeat products.

**Selected Product:** Bellabeat Leaf Tracker (Bellabeat’s classic wellness tracker can be worn as a bracelet, necklace, or clip. The Leaf tracker connects to the Bellabeat app to track activity, sleep, and stress.)

### **STEP 2: PREPARE**

* **Data sources used:** Third-party data (public data that explores smart device users' daily habits, dataset from Fitbit Fitness Tracker, made available through Mobius) in csv format.
* The Kaggle data set contains personal fitness tracker from thirty fitbit users. Thirty eligible Fitbit users consented to the submission of personal tracker data, including minute-level output for physical activity, heart rate, and sleep monitoring. It includes information about daily activity, steps, and heart rate that can be used to explore users’ habits.
* The data is in long format.
* We verified the data integrity by checking for consistency, missing values, duplicates or outliers/anomalies.

[*Find the dataset [here](https://www.kaggle.com/datasets/arashnic/fitbit)*.]

* **ROCCC data:**

1. Reliable: Less likely. Since it is obtained from third-party sources, we cannot verify its trustworthiness.
2. Original: No. It is obtained from a third-party source (Fitbit Fitness Tracker, made available through Mobius), it does not come from a primary source.
3. Comprehensive: Moderate, since data regarding stress levels was not available, neither was data regarding water intake or user subscriptions/memberships.
4. Current: No, since the dataset is from 2016.
5. Cited: Yes.

### **STEP 3: PREPARE**

In this part of the data analysis process, we cleaned and manipulated the raw data to make it useful for analysis. For this step, we performed the following key tasks:

* Checked the data for errors, and corrected them to ensure a smooth process.
* Imported pandas, numpy and datetime libraries of the Python programming language, and we also imported matplotlib.pyplot for the visualization/share part of the process (step 5).
* Transformed the data to ensure we can use it effectively.
* Documented the cleaning process.

*\[For more details about this step, refer to the file [here](CaseStudy.ipynb).]* 

### **STEP 4: ANALYZE**

* After thorough data cleaning and manipulation, we moved on to the analysis process, where we found the count, mean, minimum, maximum, 25%, 50%, 75% and standard deviation of all the columns using the describe() method.
* Then we used the groupby() method to calculate the average daily usage per user for all values which were in numeric datatypes.
* We also found the total steps, total minutes, and total calories by the day of the week using the groupby() method.
* We checked the distribution of user engagement by categorizing them by activity levels.

*\[For more details about this step, refer to the file [here](CaseStudy.ipynb).]* 

### **STEP 5: SHARE**

* We visualized the distribution of users by their activity levels using a bar chart. We found that 10 users were classified as "Very Active", 8 as "Lightly Active", 8 users as "Active" and 7 users as "Sedentary".
* We visualized this further as a pie chart as an overall distribution of time spent in different types of activity, when aggregated across all users. This helped us find that a large portion of the users' measured time was 'Sedentary' or inactive.
* Then we visualized the Total Minutes Distribution using a Histogram, which suggested that many users wear their devices almost continuously throughout the day, while the remaining users may have worn their devices for shorter periods, may not have worn them at all, or had limited recorded activity.
* We checked for daily trends by days of the week, which we visualized using a bar chart. This showed us that the highest activity was observed on Saturdays, while the lowest activity was observed on Fridays.

*\[For more details about this step, refer to the file [here](CaseStudy.ipynb).]* 

### **STEP 6: ACT**

In the **Act Phase**, we translate our data-driven insights into a high-level strategic roadmap. The goal is to apply the behaviors observed in non-Bellabeat users to Bellabeat’s unique ecosystem, ensuring the company can capture market share by addressing the pain points identified in the analysis.

**1) Marketing Strategy Recommendations -** 

The analysis shows a massive gap between "wearing a device" and "meaningful movement." Bellabeat should position its products as the solution to this "Sedentary Gap."

* **Insight:** Users spend **81.6%** of their day sedentary.
* **Action:** Launch a marketing campaign that shifts the focus from the "10,000 steps" milestone to the importance of breaking up sedentary time. Highlight Bellabeat’s ability to track "Active Hours" and "Movement Breaks" rather than just daily totals.

* **Capitalize on Weekly Trends:**

i) **Friday/Saturday Push:** Since activity peaks on Saturdays, send motivational marketing notifications on Friday evenings to encourage challenges.

ii) **The Sunday Reset:** Since Sundays have the lowest activity, market the **Bellabeat App’s** meditation, yoga, and cycle-tracking features on this day. They can rebrand Sunday as a "Recovery and Prep" day to reduce the pressure of high step counts.

**2) Product Development \& Enhancements -** 

* **Incentivized Engagement:** Introduce a **Reward System** where users earn "Wellness Points" for consistent device usage during low-activity periods (Sundays) or for reaching "Very Active" minute goals, rather than just step counts.

#### **Final Verdict for Stakeholders -** 

Bellabeat should address the high sedentary rates found in the analysis through **personalized nudges** and **insights**, Bellabeat can differentiate itself from generic fitness trackers and foster long-term loyalty.



