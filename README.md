# AtliQo Bank Credit Card Project – Phase 1 & Phase 2

This project was developed to analyze the feasibility of launching a new **credit card** at AtliQo Bank.  
The analysis was divided into two phases:  

- **Phase 1:** Identify the right **customer segments** to target for the launch.  
- **Phase 2:** Evaluate **campaign effectiveness** through A/B testing and decide whether to proceed with a large-scale launch.  

# Overview
AtliQo Bank wanted to expand its product portfolio with a new credit card. However, management faced two challenges:  
1. **Who should be targeted** for the initial launch.  
2. **Whether the campaign is effective enough** to justify a full rollout.  

This project answers both using customer data, transaction analysis, and campaign A/B testing.

# Problem Statement
- Difficulties in finding high-potential **customer groups** for credit card adoption.  
- Need to validate **business assumptions** before nationwide launch.  
- Avoiding high campaign costs by **focusing on promising segments only**.  
- Ensure product is positioned correctly for maximum adoption.  

# Tasks
### Phase 1 – Customer Analysis
- Analyze customer demographics (age, gender, income, occupation, location).  
- Study transaction behavior across platforms and product categories.  
- Identify segments with higher probability of credit card adoption.  

### Phase 2 – Campaign Effectiveness
- Design and run an **A/B test** with control and test groups.  
- Calculate required **sample size** using statistical power and effect size.  
- Evaluate campaign performance by age groups, income brackets, and spending patterns.  
- Recommend whether to launch the card.  

# Data Model / Workflow
<p align="center">
    <img src="https://via.placeholder.com/800x400.png?text=Data+Pipeline+Workflow" height="400">
</p>

# Phase 1 – Customer Insights
- Younger segments (18–30 years) showed **higher transaction activity** in categories like **Fashion, Electronics, and Personal Care**.  
- Customers in urban areas with occupations such as **Consultants and Business Owners** had **higher annual income and transaction value**.  
- Married customers in mid-age groups (30–45 years) demonstrated **stable income and frequent card usage potential**.  
- Transaction analysis revealed that **credit card penetration was low**, indicating growth opportunity.  

<p align="center">
    <img src="https://via.placeholder.com/600x300.png?text=Customer+Segmentation+Charts" height="300">
</p>

# Phase 2 – Campaign Insights
- **Focus group (18–25 years)** accounts for ~25% of the customer base.  
- However, they show:  
  - Average annual income **< 50k**.  
  - **Low credit history and lower credit scores**.  
  - Lower max credit limits.  
  - Low transaction amounts with credit cards compared to other groups.  
- **Top 3 product categories** used by this group: Electronics, Fashion & Apparel, Beauty & Personal Care.  

<p align="center">
    <img src="analysis.png" height="300">
</p>

- **Pre-Campaign Setup:**  
  - Used A/B testing with control and test groups.  
  - Calculated required sample size using **power analysis (α=0.05, power=0.8, effect size=0.2)**.  
- **Campaign Result:**  
  - Campaign showed **moderate engagement**, but lower-than-expected adoption in younger low-income groups.  
  - Higher income, urban customers responded **more positively**.  

# Important Insights
- Not all age groups are equally suitable:  
  - Young customers (18–25) are less profitable due to low income & limited credit history.  
  - Mid-income, urban customers show **stronger adoption potential**.  
- Campaign proved the need for **segmented targeting** instead of mass-market launch.  
- By focusing on **income and occupation-based groups**, AtliQo can **maximize adoption and minimize campaign costs**.  

# Conclusion
AtliQo Bank should launch the credit card, but with **focused targeting**:
- Avoid heavy spending on younger, low-income groups.  
- Focus on **urban professionals, mid-income, and frequent transaction customers**.  
- Scale campaign gradually with **data-backed targeting strategy**.  

# Learnt Things
- Customer segmentation and clustering with demographic & transaction data.  
- End-to-end A/B testing setup with **sample size calculation, control/test group design, and hypothesis testing**.  
- Visualization of transaction behavior across product categories.  
- Real-world decision-making: **Phase 1 → identify → Phase 2 → validate → Launch decision**.  
- Tools & Libraries: Pandas, Matplotlib, Seaborn, Statsmodels, Scikit-learn, MySQL.  
