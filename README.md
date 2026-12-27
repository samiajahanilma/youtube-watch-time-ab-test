# YouTube Watch Time A/B Test

An A/B test analysis that uses Python and hypothesis testing to decide whether a change shown to a treatment group should be launched, based on its effect on watch time.

## Table of Contents
- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Dataset](#dataset)
- [Data Preparation](#data-preparation)
- [Experiment Design](#experiment-design)
- [Checking the Groups](#checking-the-groups)
- [Checking Assumptions](#checking-assumptions)
- [Hypothesis Testing](#hypothesis-testing)
- [Validating the Result](#validating-the-result)
- [Key Insights](#key-insights)
- [Business Recommendations](#business-recommendations)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Project Limitations](#project-limitations)
- [Skills Demonstrated](#skills-demonstrated)
- [Author](#author)

---

## Project Overview
This project analyzes an A/B test with 999 customers and 19,960 watch time records from 2018. The control group saw the existing version and the treatment group saw a change. The average watch time of both groups is compared using a t-test, confidence interval, and effect size, and the result is checked in several ways before making a launch recommendation.

**Result:** the treatment group watched **15.4% less** than the control group, so the change should not be launched for now.

---

## Business Problem
Before launching a change to all users, a company needs to know whether it improves watch time or hurts it. A simple comparison of two averages is not enough, because some difference will always appear by chance. The groups may also differ in ways that have nothing to do with the change.

This project tests whether the difference is statistically significant, how large it is, and how far the experiment can be trusted.

---

## Project Objectives
The main objective is to decide whether the change should be launched, based on its effect on watch time.

### Key Questions Answered
- Is the average watch time different between the control and treatment groups?
- How large is the difference, and what is its confidence interval?
- Are the two groups comparable, and were customers assigned randomly?
- Is the result the same for premium and non-premium days?
- Does the difference stay the same through the year?
- Was the test large enough to detect a small difference?

---

## Dataset
Each row is one customer on one day.

| Column | Meaning |
|---|---|
| `date` | Date of the record |
| `customer_id` | ID of the customer |
| `premium` | 1 if it was a premium day for the customer, otherwise 0 |
| `watch_time_hrs` | Hours watched on that day |
| `customer_segmnt` | Test group: control or treatment |

### Dataset Summary
- **Size:** 19,960 rows × 5 columns
- **Customers:** 999 (500 control and 499 treatment)
- **Average watch time per row:** 3.33 hours, with a minimum of 0.16 and a maximum of 21.36
- **Source:** a practice dataset from a data science course. The notebook downloads it automatically.

---

## Data Preparation

### Basic Checks

| What was checked | Result |
|---|---|
| Missing values | 0 |
| Same customer twice on the same date | 0 |
| Watch time above 24 hours in a day | 0 |
| Customers present in both groups | 0 |

The last check matters most for an A/B test. If a customer had seen both versions, it would not be clear which version affected their watch time.

### One Average per Customer
Each customer has around 20 rows. A t-test needs independent samples, but 20 rows from the same customer are not 20 different people. So the data was grouped to get **one average watch time per customer**, and the test was run on 999 customers instead of 19,960 rows.

---

## Experiment Design

| Item | Choice |
|---|---|
| Control group | 500 customers |
| Treatment group | 499 customers |
| Metric | Average watch time per customer, in hours per day watched |
| Null hypothesis (Ho) | Mean watch time is the same in both groups |
| Alternative hypothesis (Ha) | Mean watch time is different |
| Significance level | 0.05 |
| Main test | Two-sample t-test with unequal variances (Welch's t-test) |

A two-sided test was used first, because a change can either increase or decrease watch time.

![Watch Time Distribution](images/watch_time_distribution.png)

Both groups have a similar shape, but the treatment group is shifted to the left, which means lower watch time.

---

## Checking the Groups
In a fair test, the two groups should be alike in everything except the change they saw.

| | Control | Treatment | p-value | Reading |
|---|---|---|---|---|
| Customers | 500 | 499 | | Balanced |
| Average days watched | 19.95 | 20.01 | 0.80 | Similar |
| Share of premium days | 15% | 20% | < 0.001 | Different |

- **Premium days:** the treatment group has more premium days. So premium and non-premium days were also compared separately in [Validating the Result](#validating-the-result).
- **Assignment:** customers with ID 0 to 499 are all in control, and 501 to 999 are all in treatment. So the customers were divided by ID and **not randomly**. If IDs follow the order of joining, for example, older and newer customers would be in different groups.
- **ID and watch time:** to see if this could explain the result, the correlation between customer ID and watch time was checked inside each group. It is 0.05 in control (p = 0.29) and -0.05 in treatment (p = 0.23), so watch time does not go up or down with ID.

The last check is a good sign, but it cannot replace random assignment.

---

## Checking Assumptions

| Assumption | Test | p-value | What it means |
|---|---|---|---|
| Data is normal | Shapiro-Wilk | 0.0002 in both groups | Not perfectly normal, slightly right-skewed |
| Variances are equal | Levene's test | 0.00002 | Variances are different |

- **Normality:** the t-test compares averages. With around 500 customers in each group, the Central Limit Theorem makes the sample means close to normal, so the t-test can still be used.
- **Variance:** the standard deviation is 0.61 in control and 0.48 in treatment. So the t-test was run with `equal_var = False`, which does not assume equal variances.

---

## Hypothesis Testing

| | Control | Treatment |
|---|---|---|
| Mean watch time (hours) | 3.61 | 3.05 |
| Median watch time (hours) | 3.57 | 3.00 |
| Standard deviation | 0.61 | 0.48 |

### Two-sided Test
**Ho:** mean watch time of the control group = treatment group

- **T-statistic:** 16.10
- **P-value:** less than 0.001
- **Difference:** 0.56 hours
- **95% confidence interval:** 0.49 to 0.63 hours

Ho is rejected. A difference this large would be very unlikely if the change had no effect and the groups were otherwise the same.

### Right-tailed Test
**Ho:** mean watch time of the control group ≤ treatment group

The p-value is again less than 0.001, so Ho is rejected. The watch time of the control group is significantly **higher** than the treatment group.

### Size of the Difference
A small p-value only shows that a difference exists, not that it is important. Here the treatment group watched **0.56 hours less**, which is about 33 minutes on each day watched, or a **15.4% drop**. This is large enough to matter for the business.

---

## Validating the Result

### Box-Cox Transformation
The averages are slightly skewed, so the t-test was repeated after a Box-Cox transformation. One lambda was used for both groups, so that they stay on the same scale. The result is still significant (p < 0.001).

### Power of the Test
With this sample size, the test has an 80% chance of detecting a difference of only **0.10 hours** (about 6 minutes). The actual difference is more than 5 times larger, so the sample size was enough.

### Premium and Non-premium Days
The treatment group has more premium days, so the two types of days were compared separately.

| | Control | Treatment | 95% confidence interval of the difference |
|---|---|---|---|
| Non-premium days | 3.61 | 3.07 | 0.47 to 0.62 |
| Premium days | 3.55 | 3.02 | 0.33 to 0.73 |

The drop is almost the same in both, so the higher share of premium days does not explain the result. The interval is wider for premium days because there are fewer of them.

### Monthly Watch Time
![Monthly Watch Time](images/monthly_watch_time.png)

The treatment group stays below the control group in every month. If customers were only getting used to something new, the gap would be expected to close over time, but it does not.

---

## Key Insights
- The treatment group watched **3.05 hours** on average, against **3.61 hours** in the control group
- This is a drop of **15.4%**, with a 95% confidence interval of 0.49 to 0.63 hours
- The result stays the same after a Box-Cox transformation, and on both premium and non-premium days
- The drop appears in all 12 months and does not fade
- Both groups watched on a similar number of days (around 20), so the drop comes from **shorter watch time per day**, not fewer days
- Premium days are 20% in treatment and 15% in control
- Customers were divided by ID and not randomly, so the change cannot be proven as the cause

---

## Business Recommendations
1. **Do not launch the change for now**  
   Watch time is lower in the treatment group in every check. Launching it to everyone risks losing about 15% of watch time.

2. **Repeat the test with random assignment**  
   Each customer should have an equal chance of being in either group. Only then can the difference be linked to the change with confidence.

3. **Collect data before the test starts**  
   A few weeks of watch time from before the change would show whether the two groups were already different.

4. **Check the premium result separately**  
   The treatment group has more premium days. If the change caused this, the extra revenue should be compared with the lost watch time before rejecting the idea completely.

5. **Decide the metric and sample size in advance**  
   Agreeing on the main metric, the smallest difference that matters, and the test duration before starting makes the final decision easier to trust.

---

## Tech Stack
- **Python**
- **Pandas**
- **NumPy**
- **SciPy**
- **Statsmodels**
- **Matplotlib**
- **Seaborn**
- **Google Colab**

---

## Project Structure

```bash
youtube-watch-time-ab-test/
│
├── images/
│   ├── monthly_watch_time.png
│   └── watch_time_distribution.png
│
├── notebook/
│   └── Watch_Time_AB_Test.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/samiajahanilma/youtube-watch-time-ab-test.git
```

### 2. Navigate to the project directory
```bash
cd youtube-watch-time-ab-test
```

### 3. Install required dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the notebook
Open the notebook below in Google Colab or Jupyter Notebook:

```bash
notebook/Watch_Time_AB_Test.ipynb
```

Run the cells in order. The first code cell downloads the dataset using `wget`, which is already available in Google Colab.

---

## Project Limitations
- Customers were divided by ID and **not randomly**, so the result shows a strong association, not proof of cause
- There is no data from before the test, so it is not known whether the groups were already different
- The dataset does not say what change the treatment group saw
- Watch time is the only outcome measured. Revenue, satisfaction, and retention are not included
- This is a practice dataset, so the numbers should not be read as real YouTube performance

---

## Skills Demonstrated
- A/B test analysis
- Data quality checks
- Choosing the correct unit of analysis
- Checking whether test groups are comparable
- Hypothesis testing with one-sided and two-sided t-tests
- Confidence intervals and effect size
- Shapiro-Wilk and Levene's tests
- Box-Cox transformation
- Power analysis
- Segment analysis
- Turning statistical results into a launch recommendation

---

## Author
**Samia Jahan Ilma**  
Data Analytics & Business Intelligence | Python | SQL | Pandas | Data Visualization  
GitHub: https://github.com/samiajahanilma | LinkedIn: https://www.linkedin.com/in/samia-jahan-ilma/
