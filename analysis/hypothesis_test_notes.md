# Hypothesis Test Notes
## Objective
Determine whether the new onboarding campaign (Treatment) significantly improved paid conversion comapred with the existing onboarding experience(Control).
## Metric Being Tested
Paid Conversion Rate

Paid Conversion Rate= Converted User/Toatal User

It is selected because it is North Star Metric and directly impacts business revenue.
## Null Hypothesis (H0)
There is no difference in Paid Conversion Rate between Control and Treatment Groups.
H0 : p_treatment=p_control
## Alternativ Hypothesis (H1)
The Treatment group has higher Paid Conversion Rate than the Control group.
H1 : p_treatment>p_control
## Test Type
A/B Test
- Control Group : Exiting Onboarding Experience
- Treatment Group : New Onboarding Campaign
### Statistical Method
The A/B test was evaluated using two proportion Z-Test because the primary metric is binary (converted vs non-converted) and then objective is to compare conversion rates between two independent groups.
# Significance Level
α = 0.05
# Decision Rule
- If p-value < 0.05:
  - Reject the null hypothesis
  - Conclude that the Treatment significantly improves Paid Conversion Rate
- If p-value > 0.05:
  - Fail to reject the null hypothesis
  - Conclude that there is insufficient evidence that Treatment Improves Paid Conversion Rate
# Interpretation Logic
The treatment should be recommended only if:
1. The improvement in Paid Conversion Rate is Statistically significant.
2. Guardrail Metrics do not introduce unacceptable Business Risk.
3. Segment level analysis supports the rollout decision.

## Secondary Analysis : Engagement Score
To further evaluate the impact of the new onboarding experience, a secondary statistical test was performed on engagement score.
### Test Method
Two Sample t-test assuming unequal variance
### Results
| Metric | Control | Treatment |
| ------ | ------- | --------- |
| Mean | 57.03 | 62.94 |

t-statistic= -7.93
p-value(two-tail)= 4.55e-15
Significance level α = 0.05
### Interpretation 
Since the p value below 0.05, the null hypothesis is rejected.
### Conclusion
The Treatment group acheived a statistically significant improvment in engagement score compared with the control group.This provides additional evidence that new onboarding experience not only improves conversion but also increase user engagement. 




