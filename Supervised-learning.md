# k-Nearest Neighbor

For small datasets, good as baseline, easy to explain

## k-Neighbors Classification

## k -Neighbors Regression  

# Linear Models 

Good first-try algorithm, good for large datasets, good for very high-dimensional data 

## Linear Regression (OLS)

## Ridge Regression 

## Lasso 

## Linear models for Classification

## Linear Models for multi-class classification 

# Naive Bayes Classifiers 

Only for classification. Faster than linear models, good for very large, high-dimensional data. Often less accurate than linear models. 

# Decision Trees 

Very fast, don't need scaling of the data, can be visualized and easily explained.    

# Ensembles of Decision Trees

## Random Forests 

Nearly always perform better than a single decision tree, very robust and powerful. Don't need scaling of data. Not good for very high-dimensional sparse data. 

## Gradient Boosting 

Often slightly more accurate than random forest. Slower to train but faster to predict than random forest, and smaller in memory. Need more parameter tuning than random forest. 

# Kernelized Support Vector Machines 

Powerful for medium-sized datasets of features with similar meaning. Needs scaling of data, sensitive to parameters. 

# Neural Networks 

Can build very complex models, in particular for large datasets. Sensitive to scaling of the data, and to the choice of parameters. Large models need a long time to train.  

# Uncertainty estimates from classifiers    

# General recipe 

Start with: 
* linear model  
* naive Bayes 
* nearest neighbours

See how far you can get. Continue with:
* random forest
* gradient boosting
* SVM
* neural networks  