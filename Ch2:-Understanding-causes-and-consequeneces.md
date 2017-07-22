One of the main reason to use business analytics is to understand the relationship between causes and consequences. In order to be able to act efficiently, we need to be able to anticipate the consequences of our actions.

## Example 1
### Problem
let's imagine that we are dealing with credit risk, and that we're in charge of selecting the customers, that may or may not be granted a loan. We are looking a way to understand how to measure the **credit score** of those applicants. And then, make a decision based on this scoring. The first step is hence to understand what is driving credit scores in a quantitative and robust way. 

### Variables
* yearly income,
* number of credit cards owned,
* age, 
* level of education, 
* gender, 
* student or not, 
* Marital Status,
* ethnicity,
* average credit card debt or balance

### Regression
A regression models the relationships between potential causes (the independent variables), and an outcome, (the dependent variable). In practice we should focus on 3 aspects.
1. **What's the explanatory power of the model? Or is the model really helpful in describing the situation?**

   This can be measured with a correlation between the values as recovered by the model and the actual ones. Or the number of correctly classified observations if we use a logistic regression. If the model explanatory power is weak, we can not say that the conclusions will be decisive. 

2. **If the model describes the situation well, we look for two: what are the significant factors?**

   The first outcome of a regression will be to identify the _statistically significant factors_ from those that are not. This will be assessed using the _p value of the effects_. Smaller the p value, the more significant the effect is estimated to be.

3. **if it is statistically significant, we can then look at three: the sign of the estimated effect. Is it positive? Is it negative? And what are the most important ones?**

Applying the above three concepts to the credit scoring data

1. **Assess the quality of the model** - Most rigorous way is to estimate **out of sample data**, but can also look at **in-sample accuracy** or fitted values and then compute the correlation between fitted values and actual credit score.
The correlation will give the quality. To do it visually plot the fitted values as a function of credit score.
_Be careful with correlations, because it may be driven by the most extreme observations._

![Fitted vs actual credit score]()

2. **Significance of Effects** - 

![Summary]()

The summary function provides all the relevant information about the model. In particular, it reports the level of statistical significance, with 
   * '***' = very strongly significant
   * '**' = significant
   * '*' = only one when it's weakly significant. 
   * '.' = significance level is very low.
   * 'No symbol' = not significant at all. 

we see that we have income, balance, and the fact that the applicant is a student or not that are very significant. 

3. **Looking at Significant drivers and their signs**
The problem is that the drivers are not directly comparable, some variables are zero or one, some are categories and some are continuous variables with different ranges. The _absolute value of the T-value column_ assesses the strength of the significance of a driver. The larger the absolute value, the better. We see that the most important driver is balance, then income, then the fact that the applicant is a student

### Reporting the information

By ranking them and categorizing them with colors, whether they are positive or negative we then get this table. 

![Rank table]()

### More visual approach
Showing the plot of dependent variable and significant variables

![balance vs credit score]()

![Income vs credit score]()

But never forget, that it's only an "unconditional" result, meaning that you do not take into account the other effects here, where the regression does. But as long as it's consistent with rigorous statistical approaches, this type of representation should always be preferred in practice since it helps your audience to understand the message you want to pass. 
