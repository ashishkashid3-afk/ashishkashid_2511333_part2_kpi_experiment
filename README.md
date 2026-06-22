# Business Problem
- A subsription based digital product company launched new onboarding and activation campaign to improve user conversion and early engagement.
- User were randomly assigned into:
- Control Group : Existing onboarding experience
- Treatment Group : New Onboarding Campaign
## Decision to be Made
The business needs to determine whether the new onboarding experience should :
- Be launched to all users
- Be launched only to specific user segments
- Continue Testing
- Be Rejected
## Stakeholders Impacted 
The Decision Impatc:
- New User entering the product
- Product and growth teams
- Customer and Support teams
- Comapny Leadership
## Primary Objective
The primary objective is to improve the Paid Conversion Rate while maintaining healthy user experience and revenue quality.
## Risk to Monitor
The treatment should not create negative effects on:
- Refund Rate
- Suport Ticket Rate
- Engagement Score
- Days to Convert
- Revenue quality
- Segment Level performance
## Evidence Required
Before making recommendation, the following evidence is required:
1. Control vs Treatment experiment summary
2. Statistical significance testing results
3. Guardrail metric analysis
4. Segment level performance analysis
5. Revenue Impact assesment
- The Final recommendation will be based on both business impact and statistical evidence.

# North Star Metric
## Paid Conversion Rate
-Paid Conversion rate measures the percentage of users who become paying customers after experiencing the onboarding flow.
### Why it is selected as North Star Metric
- The onboard campaign is designed to increase customer acquistion.
- Paid conversion directly contribute to comapny revenue.
- It represent the final outcome of the onboarding funnel.
- Leadership's rollout decision depends primarily on whether more user become paying customers.
### Supporting Metrics
The following metrics support the North Star metric but are not the primary sucess metric:
- Landing page Visit Rate
- Trial Start Rate
- Onboarding Completion Rate
- Average Revenue per user
- Engagement Score
### How this metric connects to business growth
Higher Paid conversion rate leads to:
- More Paying Subscribers
- Increased recurring revenue
- Better return on marketing investment
- Faster business growth
### Risk of Optimizing Blindly
Focusing only on Conversion may create unintended consequences such as:
- Higher refund rates
- Increased support tickets
- Lower user satisfaction
- Poor Revenue quality
- Negative impact on specific customer segments

# KPI Tree Summary
The North Star Metric for this experiment is Paid Conversion Rate.
- The KPI tree breaks conversion performance into three primary drivers:
1. Acquisition Efeectiveness
   - Landing Page Visit Rate
   - Trial Start Rate
2. Onboarding Success
   - Onboarding Completion Rate
   - Engagement Score
3. Monetization Performance
   - Average Revenue per User
   - Average Revenue per Converted User

- To ensure business sustainability, the experiment alo monitor guardrail metrics including Refund Rate, Support Tickets, and Average Days to Convert.

# Data Cleaning and Preparation
The Dataset reviewed before analysis.
## Checks Performed
### Missing Values
- device_type: 18 missing Values
- Traffic_source: 24 missing values
- engagement_score: 14 missing values
- days_to_convert: 1336 missing values
Days to covert was expected to contain missing values because it applies only to converted users
### Duplicate User IDs
8 duplicate user IDs were identified and reviewed before analysis.
These 8 Duplicate user IDs removed from the analysis data set to avoid double counting users.
### Group Count
- Control: 693 users
- Treatment: 715 users
The experiment group is balanced.
### Revenue Outliers
Revenue was highly right skewed due to small number of high value cutomers. Outliers were retained because they represent legitimate business outcomes.
### Segment Distribution
Region, Device type , Traffic Source and plan type were reviewed and found balanced across experiment groups.

# Experiment Analysis Approach
The Experiment was analyzed using a Control Vs Treatment Framework.

## Analysis Step
1. Data quality Checks and cleaning
2. KPI defination and North Star Metric selection.
3. Experiment Summary creation
4. Segment Level analysis
5. Hypothesis testing
6. Guradrail metric Evaluation
7. Final Recommendation

The analysis focused on determining whther the Treatment onbaording experience improved paid conversion rate while maintaining acceptable business performance.

# Experiment Summary
| Metric | Control | Treatment | Difference |
| ------ | ------- | --------- | ---------- |
| User Count | 690 | 710 | 20 |
| Landing page visit rate | 63.62% | 72.39% | 8.77% |
| Trial start rate | 25.07% | 29.01% | 3.94% |
| Onboarding completion rate | 15.65% | 21.13% | 5.47% |
| Paid conversion rate | 3.19% | 7.04% | 3.85% |
| Average revenue per user | 51.97 | 54.25 | 2.28 |
| Average engagement score | 57.03 | 62.94 | 5.91 |
| Average days to convert | 8.86 | 6.40 | -2.46 |
| Refund Rate | 0.00% | 0.42% | 0.42% |
| Support Ticket Rate | 14.78% | 24.79% | 10.01% |
| Average Revenue per Converted User | 1630.10 | 770.41 | -859.69 |

# Hypothesis Test Summary
## Experiment Type
A/B Test

## Primary Metric Tested

Paid Conversion Rate

# Hypothesis
H0 : There is no difference in Paid Conversion Rate between Control and Treatment Groups.

H1 : The Treatment group has higher Paid Conversion Rate than the Control group.

## Results
| Metric | Control |
| ------ | ------- |
| Control user | 690 |
| Treatment user | 710 |
| Control Conversion | 22 |
| Treatment Conversion | 50 |
| Z Score | 3.264 |
| p-Value | 0.00549 |

## Decision
Since the p value below 0.05, the null hypothesis is rejected.
The improvement in Paid Conversion Rate is Statistically significant.

# Guardrail Metrics Considered
The following guardrail metrics were evaluated before making rollout recommendation :

- Refund Rate 
  - Control =0.00%
  - Treatment =0.42%
Refund activity increased slightly.

- Support ticket Rate
  - Control =14.78%
  - Treatment =24.79%
Support requests increased substantially under the Treatment experience and should be monitored closely after launch.

- Average Days to Convert
  - Control : 8.86
  - Treatment : 6.40
User converted faster under the Treatment experience.

- Enagagement Score
  - Control : 57.03
  - Treatment : 62.94
User engagement improved significantly.

## Final recommendation:
Launch to all Users.
### Supporting Reasons
1. Paid Conversion Rate increased significantly from 3.19% to 7.04%.
2. Statistical testing confirmed the result is significant.
3. Engagement Improved.
4. User Converted Faster.
5. Revenue per user increased.
6. Segment Analysis showed consitent improvement across user group.

The rollout should be accompnied by monitoring of Support Ticket Rate, Refund Rate, and Revenue quality.

# Assumptions and Limitations

## Assumptions
- User were randomly assigned to Control and Treatment Group.
- Revenue values represent valid business transactions.
- Removed duplicate user do not affect experiment result directly.

## Limitations
- Results are based on a singlr experiment period.
- Long-retention was not measured.
- Revenue quality requires additional investigation due to the decline in Average Revenue per Converted user.
- Increased Support ticket volume may impact operational cost after rollout.

# Screenshots
The Repository include the following Screen Shots
1. summary_metrics.png
2. hypothesis_test_output.png
3. kpi_tree_preview.png




