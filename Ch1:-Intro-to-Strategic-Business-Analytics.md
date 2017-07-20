Strategic Business Analytics involves developing skills in IT, Analytics, Business and Communications in different functions and sectors. This course focuses on finding What is the actual problem we want to solve? And how can we make our conclusions really convincing, actionable, and efficient? The main focus of this course will be to create value by making actionable recommendations based on data analysis to solve current business issues.

## Finding Groups within Data
Finding groups within data and distinguishing observation in your data set that are similar from those that are different. 

### Why is it important?
he objective is to find the right **balance between similarities and differences**. On the one hand we want to treat similar cases in a similar way to benefit from economies of scale. But on the other hand, we want to treat different cases in a different way to improve your actions' effectiveness. Doing so we **improve the business efficiency**.

### Examples
1. Product manager, willing to understand better how to serve your customers. 
2. Supply and logistics manager was willing to organize his company's stock management more efficiently.
3. HR manager wiling to see whether there are patterns in the behavior of the employees leaving your company. 

## Basic Clustering
### Problem
Imagine that you're working as a supply and logistics manager, and want to organize your supply chain more efficiently. 
You realize that you have some products, with sales that are more variable than others. It's impacting your ability to deliver the right goods at the right time. 

### Options
On the one hand, you could decide to maintain huge stocks for all your products, and you would ensure product availability by doing so. But it would be really expensive to implement in practice. On the other hand, you could wait up to the last minute, before deciding on the production which would be cheaper, but your ability to deliver the product on time would be negatively impacted. 

### Simplistic Approach
Analyze the question along two dimensions. Plot the _average daily sales_ of SKU, as a function of the _volatility of daily sales_ of this SKU. The volatility can be measured with coefficient of variation which is standard deviation of sales, divided by the mean sales for this SKU. Now we can cluster the groups into three cases.
1. Horses: SKUs with high sales and low variability
2. Bulls: SKUs with high sales and high variability
3. Cricket: Low sales & low variability. They are small but can jump unexpectedly.

