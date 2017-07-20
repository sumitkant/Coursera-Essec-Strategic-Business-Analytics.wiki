# Introduction

Strategic Business Analytics involves developing skills in IT, Analytics, Business and Communications in different functions and sectors. This course focuses on finding What is the actual problem we want to solve? And how can we make our conclusions really convincing, actionable, and efficient? The main focus of this course will be to create value by making actionable recommendations based on data analysis to solve current business issues.

# Finding Groups within Data
## 1. What is it?
Finding groups within data and distinguishing observation in your data set that are similar from those that are different. 

### 1.1 Why is it important?
he objective is to find the right **balance between similarities and differences**. On the one hand we want to treat similar cases in a similar way to benefit from economies of scale. But on the other hand, we want to treat different cases in a different way to improve your actions' effectiveness. Doing so we **improve the business efficiency**.

### 1.2 Examples
1. Product manager, willing to understand better how to serve your customers. 
2. Supply and logistics manager was willing to organize his company's stock management more efficiently.
3. HR manager wiling to see whether there are patterns in the behavior of the employees leaving your company. 

## 2. Basic Clustering
### 2.1 Problem
Imagine that you're working as a supply and logistics manager, and want to organize your supply chain more efficiently. 
You realize that you have some products, with sales that are more variable than others. It's impacting your ability to deliver the right goods at the right time. 

### 2.2 Options
On the one hand, you could decide to maintain huge stocks for all your products, and you would ensure product availability by doing so. But it would be really expensive to implement in practice. On the other hand, you could wait up to the last minute, before deciding on the production which would be cheaper, but your ability to deliver the product on time would be negatively impacted. 

### 2.3 Simplistic Approach
Analyze the question along two dimensions. Plot the _average daily sales_ of SKU, as a function of the _volatility of daily sales_ of this SKU. The volatility can be measured with coefficient of variation which is standard deviation of sales, divided by the mean sales for this SKU. Now we can cluster the groups into three cases.
1. **Horses**: SKUs with high sales and low variability
2. **Bulls**: SKUs with high sales and high variability
3. **Cricket**: Low sales & low variability. They are small but can jump unexpectedly.

In order to achieve max efficiency these three categories will be produced and stocked diffrently. For instance
1. Horses supply chain will be organized as _"make to stock"_. They'll be made quickly available for sales by forecasting the demands, and preparing the production in advance. It may seem expensive to keep everything in stock, but the benefits cover largely the costs. Because sales are expected to be high, and the risk of inaccurate forecast is low
2. Crickets supply chain, will be _"made to order"_. We'll wait to have an order before starting the production process. Since the sales are small so we want to reduce the risks by producing the goods, only if the order is made by the end of the chain
3. Bulls will be treated on a _case by case basis_. It's okay because there are only a few of them. Things may difficult to anticipate, but their return may be high.

## 3. Hierarchical Clustering

It is important to find the right balance between treating similar cases similarly, and different cases specifically. From a clustering perspective, we want to maximize the similarity within the clusters, and maximize the dissimilarity between clusters. In statistics, the similarity is very often measured with the distance between observations, for instance, Euclidean distance. `hclust` in R, for a given number of groups identifies the optimal clusters. It can easily handle multiple dimensions.

### 3.1 Optimal number of Clusters?
1. Selecting the number of groups as a parameter of `hclust`
2. Rely on common sense and business criteria to decide on the number of clusters, while ensuring that clusters you pick are still statistically relevant. For example, in supply chain example,we decided to keep only three groups because the splits along those axes are easy to communicate.

### 3.2 Example
**Problem**

You're an HR manager of a big consulting company. and that you're concerned by the number of employees leaving the firm. As an HR manager, you want to retain your best employees within the company but you cannot follow-up with each one of them too often as that would be very time consuming.

**Variables Collected during Exit Interview**

* Employee satisfaction
* Last project evaluation
* Number of collected projects
* Average number of hours worked per month
* time spent with company
* newborn in the last one year

Normalize the variables by mean centering and diving by standard deviation. and apply `hclust`.

** Interpreting the Results** 

We can do ANOVA (Analysis of Variance) by let's try to notice the most prominent differences and cluster them
1. **Low Performance**: didn't do many projects on average and was underutilized. Spent lower tenure in the company
2. **Burned Ones**: The second segment has a low level of satisfaction. The good evaluations worked on lot of project, has a good utilization rate, and has been in the company for a long time. 
3. **High Potential**: very similar to the second segment, with good evaluations and high utilization. But in contrast, they are very satisfied.
4. **Misc Segment**: doesn't have any distinctive characteristics

** Comment on Actionable Variables **

* _newborn_: This variable is not actionable as the company cannot do control a newborn. This is an exogenous variable and should not have been included in the first place. On the other hand, company can try to develop some parental policies to help the employees cope with work and newborn simultaneously.
* _satisfaction level_: This variable is a consequence of all other factors. So it has to be seen as a consequence and not as the driver of managerial impact. 
* _number of projects done_ or the _utilization_, for instance, can directly be acted upon 

** Conclusions **

* **Low performers**: It is may not be the priority to retain them
* **Burned Out**: Something needs to be done quickly. The manager should have anticipated the situation and helped those employees to take a step a back proactively.
* **High Potential**; Those employees have probably been hired by the client. We can always try to give them a raise, or promotion, or better projects, but it's always difficult to retain those employees that are happy but want to leave nonetheless.

