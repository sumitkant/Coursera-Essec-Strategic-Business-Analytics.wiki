One of the main reason to use business analytics is to understand the relationship between causes and consequences. In order to be able to act efficiently, we need to be able to anticipate the consequences of our actions.

# Example 1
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

![Fitted vs actual credit score](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/fitted%20vs%20actual%20credit%20score.PNG)

2. **Significance of Effects** - 

![Summary](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/summary%20function.PNG)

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

![Rank table](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/rank%20table.PNG)

### More visual approach
Showing the plot of dependent variable and significant variables

![balance vs credit score](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/bal%20and%20dep%20var.PNG)

![Income vs credit score](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/Income%20and%20dep%20var.png)

But never forget, that it's only an "unconditional" result, meaning that you do not take into account the other effects here, where the regression does. But as long as it's consistent with rigorous statistical approaches, this type of representation should always be preferred in practice since it helps your audience to understand the message you want to pass. 

# Example 2

## HR analytics

## Problem
Attrition of employees. While finding groups we did analysis for those who left the company. Let's add other employees who did not leave the company measuring same variables. We find that 17% of employees left this year and this is huge.

## Variables
* Employee satisfaction
* Last project evaluation
* Number of collected projects
* Average number of hours worked per month
* time spent with company
* newborn in the last one year

## Apporach
### Correlation
Using `cor` in R. Each variable is considered separately and signs are evaluated whether they are positive or negative.

### Logistic Regression
Using `glm` function in R.
1. Assess the accuracy of model by identifying the correctly classified observations. However the accuracy is 95% on the loyal employees but 19% on the ones who left. This can be resolved by decreasing the _cutoff_.

### Significance values
![Summary HR](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/summary%20HR.PNG)

Here all seems to be significant. This is probably due to the fact that with 12,000 employees in the dataset, we have a lot of observations. And something that statisticians know very well is that, as the number of observations increases, the effects all tend to be significant. As a matter of fact, when you're dealing with very "big data", say millions of observations, statistical significance usually becomes meaningless. Because even for effects that have in practice no impact, a regression  will probably find it significant statistically.
So, let's focus instead on
1. How important they are
2. If the effect is positive or negative. 

![importance and sign](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/importance%20and%20sign.PNG)

We can use absolute value of the z-value column to assess the importance of the variables. As with the t-value for the linear regression in the case of a logistic regression, the larger the z-value, the more important the effect is. Here _satisfaction_ is the most important variable.

### reporting the effects

![reporting the effects](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/Reporting%20table.PNG)

### Endogeneity
Satisfaction certainly explains the fact that you want to stay or not with the company. But the relationship between your evaluations and staying at the company, for instance, may go two ways. The company may decide to fire an employee if she has poor evaluations. 
But if another employee decided to leave already, and that she's looking for the job, it may impact her performance. And there may be a delayed effect where the cause is the anticipated departure, leading to a decline in motivation, and the final consequence is a poor evaluation. This "loop of causality" will cause what we call "endogeneity" in statistics and it will result in your effects being estimated inaccurately.

## Model Free Approach
We looked at two most important effects explaining that the employees were leaving the company were the _satisfaction_ and the _number of years since the arrival of the employee_ in the company.

### Time spent vs Attrition
![time vs att non agg](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/time%20vs%20attrition%20non%20agg.PNG)

we obtain this plot and we directly see a problem. Since the variable is binary it's either 0 or 1 you have at least one, 1 and at least one0 for every year we considering from 2 to 6. Instead, We could aggregate the values and compute the mean attrition rate by years spent with the company. 

![mean att vs time spent](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/mean%20att%20vs%20time%20spent.PNG)

As time goes by employees are - as expected - more likely to leave the company. The attrition rate increases from year to year. Investigate why we cannot retain those employees. Is it because the salary doesn't increase steep enough? Is it because we fail to propose a decent career plan, it may exogenous, it may be somehow out of our hands.

There is a decrease after year 5, What does that mean? Could it be that there is a non linear and non monotonous effect? Meaning that it starts increasing and then it decreases. Or could it be that it's just noise in the data? To assess it we can compute the number of observations related to each dot. 

![obs in att vs time spent](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/obs%20in%20att%20vs%20time%20spent.PNG)

this last group has 512 observations. Even though it is the smaller one, we cannot really say that it should be disregarded. It may actually be an interesting case of self selection, those who stay even after passing threshold of 5 years are those who will stay even longer. 

### Satisfaction vs Attrition
So, to be able to plot it on a graph in the same fashion as what we did before, with the time spent, let's rank the satisfaction from the most satisfied employees to the least satisfied ones. And let's compute again the average attrition rate by groups of similar satisfaction ranking. 

![Satisfaction vs Attrition plot](https://github.com/sumitkant/Coursera-Essec-Strategic-Business-Analytics/blob/master/Week%202/images/attrition%20vs%20satisfaction.png)

Here we have 4 groups
1. The very satisfied employees. low risk of leaving the company
2. "it's okay" employees. low risk of leaving the company
3. The employees that are satisfied but still not enough seem to present a higher risk of leaving than other employees that are more or less satisfied. Good performers, but either they worked too hard and were burned out or they were probably recruited directly by the client.
4. Very unsatisfied employees. As expected, those guys report a very high level of attrition and we should do something about it. 

## Summary
1. Build a Reliable Model
2. Indeitify the most important factors
3. Report the relationship with outcome visually.
4. Use model free representation of results.
