_The reference package for fitting models is "MLR", (follow the link): https://mlr.mlr-org.com/. All standard Machine-Learning processes should be implementable there (Fitting models, Cross-Validation, Measuring performance etc...)_
For logistic-regression a.k.a "logit", and all other models availabre there have a look here: https://mlr.mlr-org.com/articles/tutorial/integrated_learners.html.

Before fitting a model it is super important to understand the Cross-Validation process. The logic behind "fitting/training" a model on a certain set of data and evaluating it on a "test" set. (the lectures dealt with that)

Here nice videos to understand the logit model and the cross validation process in a very intuitive way:
https://www.youtube.com/watch?v=fSytzGwwBVw)
https://www.youtube.com/watch?v=yIYKR4sgzI8
 
# Data Prep:

Data prep should be tackled in 2/ 3 steps

Step 1: changing variables globaly 
* remove or truncate "strange" data e.g outliers (for example income of 400 000 a month replaced by a maximum value of 20000 or something)
* assign variable types in accordance with model requirements ( integer / boolean etc....)

Step 2:missing values will be delt with inside the cross validation process (let's keep it simple here: "median" for numeric vars , "mode" for categorical vars)
*Needs to be  taken care of in the Cross Validation process, meaning that the median / mode / whatever replacement value should ONLY be based on the model training values (e.g median of the training values), not the test values. Otherwise some data would "leak" from the train to test set. (very straighforward with MLR)

Optionnaly: Step 3 
Additionaly we could then do some feature Engineering 
(transforming some variables) to get better results (e.g taking the variable "income" and the variable "debt" and compute a third variable "debt-to-income ratio")
