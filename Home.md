Welcome to the Data-Science-For-Business-Foster-Provost-and-Tom-Fawcett- wiki!

Summary and Notes of general principles in data science. 
Fundamental concepts are applied to business problems or to think data-analytically. Thinking data-analytically is aided by conceptual frameworks discussed throughout the book. 

# 1. Data-Analytic Thinking
## Introduces three types of concepts
- How data science fits into the organization, how data science leads to competitive advantage and illustrate tactical concepts for improving your projects. 
- think data analytically and introduce high-level data mining tasks 
- provide concepts for extracting knowledge from data

   > - **Lift**: used to judge the weight of evidence for or against one conclusion. How much more prevalent a pattern is than would be expected by chance. 

## Typical industries
- Marketing
    - targeted marketing
    - online advertising
    - recommendations for cross-selling
- Data mining in Finance
    - credit scoring 
    - trading 
    - fraud detection

## What is Data Science? What is Data Mining? 
It is a set of fundamental principles that guide the extraction of knowledge from **Data**.  
Data Mining is the extraction of knowledge from data, via knowledge that incorporates these principles.  
This book introduces these principles. Data mining techniques embody these principles.

> Churn: customers switch from one company to another. Companies like create incentives to attract more customers.  

Data Science in Telecommunication industry: it's more expensive to attract new customers than to retain existing customers.  Should devise plans, use vast data resources and decide which consumer should be offered special retention deal prior to the expiration of their contracts. 

**DDD: Data-Driven Decision Making**  
The major difference from traditional decision making: the decision is based on the analysis of data rather than purely on intuition.  1 SD higher on the DDD scale is associated with a 4~6% increase in productivity (return on assets, return on equity, asset utilization, and market value).   
**DDD types**
- Find unconventional relationships
- Increase predictive accuracy 

## How to invest in data assets very often pays off handsomely?
**Key strategic assets**: data and the capability to extract useful knowledge from data
  >The 1980s: credit cards essentially had uniform pricing, for two reasons: (1) the companies did not have adequate information systems to deal with differential pricing at massive scale, and (2) bank management believed customers would not stand for price discrimination. Modeling the probability of default (Data Science) had changed the industry from the personal assessment of the likelihood of default to strategies of massive scale and market share, which brought along concomitant economies of scale.
>Signet Bank’s management was convinced that modeling profitability, not just default probability, was the right strategy.  

>Martens and Provost (2011) examined sociodemographic data provide a substantial ability to model the sort of consumers that are more likely to purchase different products, but after a certain volume of sociodemographic data, no additional advantage is generated. But **customers’ individual (anonymized) transactions** improve performance substantially over just using sociodemographic data.  Bigger data assets may have an important strategic advantage for companies. 

# 2. Business Problems and Data Science Solutions
>A critical skill in data science is the ability to decompose a data-analytics problem into pieces such that each piece matches a known task for which tools are available. Recognizing familiar problems and their solutions avoids wasting time and resources reinventing the wheel. It also allows people to focus attention on more interesting parts of the process that require human involvement—parts that have not been automated, so human creativity and intelligence must come into play.   

## Nine Fundamental Problems
1. **Classification and class probability estimation attempt to predict, for each individual in a population, which of a (small) set of classes this individual belongs to.**

>Usually the classes are mutually exclusive. An example classification question would be: “Among all the customers, which are likely to respond to a given offer?” Two classes could be called will respond and will not respond.  
**A closely related task is scoring or class probability estimation**. A scoring model applied to an individual produces, instead of a class prediction, a score representing the probability (or some other quantification of likelihood) that individual belongs to each class.  

2. **Regression or “value estimation” attempts to estimate, for each individual, the numerical value of some variable for that individual.** 

>classification predicts whether something will happen, whereas regression predicts how much something will happen.

3. **Similarity matching attempts to identify similar individuals**.   
>IBM is interested in finding companies similar to their best business customers, in order to focus their sales force on the best opportunities. They use similarity matching based on “firmographic” data describing characteristics of the companies.  

**Similarity matching is the basis for one of the most popular methods for making product recommendations**. Similarity measures underlie certain solutions to other data mining tasks, such as classification, regression, and clustering. Will Discuss in Chapter 6.

4. **Clustering analysis attempts to group individuals in a population together by their similarity, but not driven by any specific purpose**. 
>(1)Clustering is useful in preliminary domain exploration to see which natural groups exist.
>(2)Clustering also is used as input to decision-making processes focusing on questions such as: What products should we offer or develop? How should our customer care teams (or sales teams) be structured? Discuss clustering in depth in Chapter 

5. **Co-occurrence grouping (also known as frequent itemset mining, association rule discovery, and market-basket analysis) attempts to find associations between entities based on transactions involving them**. What items are commonly purchased together? While clustering looks at the similarity between objects based on the objects’ attributes, **co-occurrence** grouping considers the similarity of objects based on their appearing together in transactions.

>Analyzing purchase records from a supermarket may uncover that ground meat is purchased together with hot sauce much more frequently than we might expect. It could suggest a special promotion, product display, or combination offer. 

**Co-occurrence of products in purchases is a common type of grouping known as market-basket analysis**. Recommendation systems also perform a type of affinity grouping by finding, for example, people who bought X also bought Y. The result of co-occurrence grouping is a description of items that occur together. These descriptions usually include statistics on the frequency of the co-occurrence and an estimate of how surprising it is.

6. **Profiling or behavior description characterizes the typical behavior of an individual, group, or population**.
>What is the typical cell phone usage of this customer segment? Behavior may not have a simple description; profiling cell phone usage might require a complex description of night and weekend airtime averages, international usage, roaming charges, text minutes, and so on. Behavior can be described generally over an entire population, or down to the level of small groups or even individuals.

Profiling is often used to establish behavioral norms for anomaly detection applications such as fraud detection and monitoring for intrusions to computer systems (such as someone breaking into your iTunes account). For example, if we know what kind of purchases a person typically makes on a credit card, we can determine whether a new charge on the card fits that profile or not. We can use the degree of the mismatch as a suspicion score and issue an alarm if it is too high.

7. **Link prediction attempts to predict connections between data items, usually by suggesting that a link should exist and possibly also estimating the strength of the link**. Link prediction is common in social networking systems(friends recommendations), and prediction can also estimate the strength of a link. 
>For recommending movies to customers, one can think of a graph between customers and the movies they’ve watched or rated. Within the graph, we search for links that do not exist between customers and movies, but that we predict should exist and should be strong. These links form the basis for recommendations.

8. **Data reduction: take a large set of data and replace it with a smaller set of data that contains much of the important information in the larger set**. The smaller dataset may be easier to deal with or to process and may better reveal the information. 
>A massive dataset on consumer movie-viewing preferences may be reduced to a much smaller dataset revealing the consumer taste preferences that are latent in the viewing data (for example, viewer genre preferences).What is important is the trade-off for improved insight.

9. **Causal modeling attempts to help us understand what events or actions actually influence others**. 
>For example, consider that we use predictive modeling to target advertisements to consumers, and we observe that indeed the targeted consumers purchase at a higher rate subsequent to having been targeted. **Was this because the advertisements influenced the consumers to purchase? Or did the predictive models simply do a good job of identifying those consumers who would have purchased anyway**?

>Techniques for causal modeling: randomized controlled experiments (e.g., so-called “A/B tests”), as well as sophisticated methods for drawing causal conclusions from observational data. 

Both experimental and observational methods for causal modeling generally can be viewed as “**counterfactual**” analysis: try to **understand what would be the difference between the situations—which cannot both happen—where the “treatment” event (e.g., showing an advertisement to a particular individual) were to happen, and were not to happen**. 

It's very important to weigh the trade-off of **increasing investment to reduce the assumptions made**, versus **deciding that the conclusions are good enough given the assumptions**. 

### Nine Typical Problems and Supervised & Unsupervised methods 
**Classification, regression, and causal modeling generally are solved with supervised methods. Similarity matching, link prediction, and data reduction could be either. Clustering, co-occurrence grouping, and profiling generally are unsupervised**. Two main subclasses of supervised data mining, classification and regression, are distinguished by the type of target. For business applications, we often want a numerical prediction over a categorical target. 
>In the churn example, a basic yes/no prediction of whether a customer is likely to continue to subscribe to the service may not be sufficient; we want to **model the probability that the customer will continue**. This is still considered classification modeling rather than regression because **the underlying target is categorical**. Where necessary for clarity, this is called “**class probability estimation.**”

## Data Mining VS Its Results
In the churn example, consider the deployment scenario in which the results will be used. We want to use the model to predict which of our customers will leave. Assume that data mining has created a class probability estimation model M. 
- Use of Data mining results: the model is applied to a new, unseen case and it generates a probability estimate for it.
- Data Mining: The data mining produces the model M from some other, often historical, data.
**Cross Industry Standard Process for Data Mining (CRISP-DM; Shearer, 2000)**



