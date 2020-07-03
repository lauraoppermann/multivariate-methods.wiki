

# Predicting loan defaults. A comparison of several approaches for minimizing costs.  

# Data:
https://www.kaggle.com/mamtadhaker/lt-vehicle-loan-default-prediction
(NB: nice to have a look at the already made "notebooks" for that dataset on kaggle. Those have already a lot of plots / results etc... for inspiration)

# Abstract:

In this seminar paper, we will take the perspective of a bank that is in the position of deciding whether it should provide loans to given applicatns . For taking this decision, the bank will try to predict which customers will likely default, and which not. This strategy should help the bank maximize profit, by identifying „good payers“ and „bad payers“. However, it should also take into account the asymmetric error-costs associated with missclassifying them. Indeed, providing a loan to a „bad payer“ will likely be much more costly than not providing a loan to a „good payer“. In this seminar Paper, we will apply and compare several methods to account for these asymmetric error-costs. The final goal will be to propose a well performing strategy for handling asymmetric costs in the given context of credit-card loans. The performance of the two different approaches will be measured by the average weighted error-costs on a final test set.  

# Preliminary Structure:

## 1.	Introduction (1-2 pages)
### 1.1 Problem set. 
* Brief data set description (Source, type of data etc…)
* Decision framework in the present setting (a bank giving loans, asymetric error- costs, give details about decision to make, if possible even sources 
 for that).

### 1.2 Goal:

Choosing a well performing strategy for handling asymmetric costs in the given context of credit-card loans. Two methods will be compared for different cost factors. Best = Cost minimizing

### 1.3 Structure of the seminar paper

## 2.	Theoretical background (7 Pages)
### 2.1 Bayes optimal decision rule, expected cost-minimization (1-2 Pages)
_Source_: Elkan 2001 foundation of cost sensitive learning (the complicated part about their model to deal with that issue at the end is irrelevant)

### 2.2	Choosing the cost-minimizing probability threshold (1 Page)
* For calibrated models 
* For poorly calibrated models, such as RF --> Threshold as a meta-parameter (treating the decision threshold probability (e.g „bad payer“ if p > 0.75) as a meta-parameter tuned to minimize costs)

_Sources_: 

SHENG_LING_2006_Thresholding for Making Classifiers Cost-sensitive 

Other source: https://link.springer.com/referenceworkentry/10.1007/978-0-387-30164-8_181 


### 2.4	Describe Logit, and Random Forest shortly, with focus on calibration of probabilities and ranking capability (2-3 pages)
* Logistic Regression 

* Random Forest 

_Sources_
NICULESCU_CARUANA_2005 On the Calibration of Random Forests

DORFMANN2019_Calibration of probability predictions from machine-learning

### 2.5 Present chosen strategies to be compared and fitting protocol


## 3.	Application (7 Pages)
### 3.1 More in depth dataset description (2 pages)
* Explorative Data Analysis (Ask if relevant), Summary statistics, plots etc...
* Present variable transformation, feature engineering, replacing outliers etc... ?

### 3.2 Details of the fitting process (3 pages)
* Parameter tuning
* Cross-Validation
* Variable Selection
* Optimal probability picking

## 4.	Present results: (2 pages)
* Plots for calibration of models
* Compare models for different cost ratios (maybe 1:4 ; 1:16; 1:64): Base line models + adapted models.




