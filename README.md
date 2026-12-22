# Bank Loan Performance Report

A two-page Excel report analysing approved loans by their performance, identifying good and bad loans, and exploring the factors associated with their classification.

## Overview

A bank cannot approve a loan based on trust alone. Before approving a loan, it needs to assess the borrower's financial position and ability to repay. However, the bank's responsibility does not end after the loan is approved. It also needs to monitor repayment behaviour and identify loans that may become difficult to recover. Understanding the characteristics of good and bad loans can help the bank examine repayment patterns and identify areas that may require closer attention.

## Business Problem

Collecting monthly loan instalments is important, but the bank also needs to understand which borrowers are making their repayments on time, which are falling behind on their dues, and what factors may be contributing to these delays.

Questions I answered

1.	How did the number of issued loans change throughout 2021? Were there any noticeable monthly or seasonal patterns?

2.	Were loan approvals concentrated in a few states, or were they distributed more evenly across the country?

3.	Which loan term was more preferred by borrowers: 3 years or 5 years?

4.	How much of the total disbursed amount was associated with charged-off loans, and what percentage of issued loans were charged off?

5.	Were loans mostly taken by newly employed customers or by customers with longer employment histories?

6.	What other customer characteristics, such as home ownership and loan purpose, were associated with higher numbers of issued loans?

## Key Findings

•	Out of 38,576 issued loans, 86.2% were either fully paid or still current.

•	Although only 5,333 loans were charged off, nearly 45% of their disbursed amount remained unpaid.

•	California, Florida, New York, and Texas together accounted for 41% of issued loans, with California alone contributing 17%.

•	Nearly 75% of issued loans had a 5-year term, while approximately 92% of borrowers either rented their homes or had a mortgage.

•	Debt consolidation was the most common loan purpose, accounting for 47% of issued loans.

•	Customers with over 10 years of employment history accounted for the highest share of issued loans (22%), followed by those with less than one year and 2–4 years of employment

•	The average interest rate for charged-off loans was 2.3 percentage points higher than that of fully paid loans.

•	The number of issued loans increased consistently throughout 2021.

## Recommendations

•	Market Concentration: Investigate why loan activity is concentrated in four states and whether population or income differences contribute to it.

•	Risk Evaluation: Examine whether customers taking loans for debt consolidation have a higher charged-off rate than those borrowing for other purposes.

•	Loan Amount vs Interest Rate: Compare loan amounts and interest rates between charged-off and fully paid loans to identify possible differences in repayment risk.

## Data source

Data tutorial YT

It contains approximately 39,000 of approved loan applications across the whole year of 2021 including the customer’s details, and application information from details require to understand customer’s financial situation and all the other details related to a loan.

## Tech Stack

Microsoft Excel: Used as the primary environment for data validation, data summarization, and report development.

Pivot Tables: Used to summarize the dataset and prepare calculations for analysis.

Pivot Charts: Used to present the summarized data and calculations visually.

## Key Terms Used

Issued Loans: The total number of loans approved during the year 2021.

Disbursed Amount: The total amount of money released by the bank to borrowers.

Amount Repaid: The total amount received by the bank from borrowers over the period.

Interest Rate: Average rate of interest charged on a borrower's loan.

Debt-to-Income (DTI) Rate: Average of the measure of a borrower's existing monthly debt payments in relation to their monthly income.

Good Loans: Loans that are currently active or being fully repaid.

Bad Loans: Applications who have been charged off.

## Workflow

Dataset Understanding

Understood the meaning of loan-related terms used in banking procedures and their importance in assessing borrowers before loan approval and monitoring loans during the repayment period.

Data Summarization

Converted the flat dataset into a structured table, examined each column for potential data quality issues, and prepared the required calculations.

Data Visualization

Developed a two-page Excel report consisting of an Overview and a Detail View to present the numbers in visual form navigating through multiple pages of the report.

## Report Pages

Overview

Presented key financial metrics, including issued loan count, disbursed amount, repaid amount, interest rate, and debt-to-income (DTI) rate. The KPIs include month-over-month and month-to-date comparisons. The page also compares good and bad loans by count and amount, with metrics displayed by loan status. Users can filter the report by customer grade and loan purpose.

![Dashboard Preview](https://github.com/Biswas014/Bank-Loan-Performance-Report/blob/main/Snapshots/overview.PNG)

Detail View

Presented the same key financial metrics as the Overview page, with approved loan counts broken down by month, customer employment length, state, loan purpose, loan term, and residential status. Users can filter the report by customer grade and loan purpose.

![Dashboard Preview](https://github.com/Biswas014/Bank-Loan-Performance-Report/blob/main/Snapshots/Detail%20View.PNG)

## Supporting Pages

Dataset: An overview of the raw dataset converted into an Excel table structure.
![Dashboard Preview](https://github.com/Biswas014/Bank-Loan-Performance-Report/blob/main/Snapshots/Dataset.PNG)

Calculations: An overview of the Pivot Tables used to prepare the calculations and supporting data for the report visuals.
![Dashboard Preview](https://github.com/Biswas014/Bank-Loan-Performance-Report/blob/main/Snapshots/Calculations.PNG)

Findings & Recommendations: Presents the key findings from the analysis along with recommendations for further investigation.
![Dashboard Preview](https://github.com/Biswas014/Bank-Loan-Performance-Report/blob/main/Snapshots/Found%20%26%20Next.PNG)

## Approach

The overall data analysis process, including data exploration, data summarization, and data visualization, was followed with guidance from the project tutorial.

I also used an AI chatbot to understand certain aspects of the loan workflow. However, identifying patterns and exploring possible areas for further investigation were part of my own analysis.
