Often, unsupervised learning is used in a exploratory setting, when the data scientist wants to understand or visualize the data better. 

Another common way to use unsupervised learning is as a preprocessing step for supervised learning. Better representations of the data can improve accuracy, time and memory consumption.  

It's hard to tell whether an unsupervised learning algorithm "did well".

Types of unsupervised learning: 

* _unsupervised transformations_, is creation of a new representation of the dataset, which is easier to understand and visualise. An example is _dimensionality reduction_, which takes high-dimensional data and finds a way to represent it in fewer dimensions summarising the main characteristics. Another example is _topic extraction_ in text documents, which tries to find unknown topics that are talked about in each document. 
   
* _clustering algorithms_, is the partitioning of the data into distinct groups of similar items or characteristics.    

#  Preprocessing and scaling 

There are four common ways to transform the data:

* `StandardScaler`: each feature being reduced to mean zero, and variance one. However this does not ensure any particular minimum and maximum values for the features.

* `RobustScaler`: similar to `StandardScaler`, uses median and quantiles, instead of mean and variance. It tends to ignore points that are very different from the rest, aka _outliers_.

* `MinMaxScaler`: shifts data so that all features are between 0 and 1.

* `Normalizer`: scales each data point so that the feature vector has euclidean norm 1. Thus every data point is scaled by a different number. You can see it as every vector being pulled back onto the unit circle, thus preserving only the direction of the vector. Mainly used when only direction matters.    

it goes without saying that one should apply the same transformation to test as well as training set. 


# Dimensionality reduction, Feature extraction and Manifold learning

## PCA (Principal Component Analysis)

## NMF (Non-negative Matrix Factorization) 

## Manifold learning with t-SNE

# Clustering 

## k-Means clustering 

Starts with randomly choosing `n_clusters` cluster centres, then alternating between the following two steps:

* assign each data point to closest cluster centre.
* update cluster centre to the mean of the data points that are assigned to it.
 
An interesting perspective of k-Means, is to view it as a decomposition method, where each point is represented by a single component only, which is given by the cluster centre. This representation is called _vector quantization_. One can for example use many more clusters than input dimensions and then use a linear model to separate the data. 

_Advantages_: 

* easy to understand and implement 
* runs quickly 
* scales easily 

_Disadvantages_:

* relies on random initialization 
* requires to specify the number of clusters 
* restrictive assumptions made on the shape of clusters. each cluster is a convex hull, thus k-Means can only capture convex shapes, performs poorly on complex shapes such as `two_moon` dataset.
* treats every direction the same: it always draws the boundary between clusters to be in the middle between cluster centres, sometimes leads to surprising results, especially when not all directions are of same importance. 


## Agglomerative clustering 

Refers to collection of clustering algorithms built on the same principle:
* First, declare each point being its own cluster.
* Then, merge the two most similar clusters until some stopping criterion (usually the number of clusters).

The way agglomerative clustering algorithms differ is the way they measure "similarity" (_linkage_ criterion):
* _ward_, default choice. Picks two clusters to merge, if when merged the variance within clusters increases the least. 
* _average_, merges two clusters that have smallest average distance between all their points. 
* _complete_, merges two clusters that have smallest maximum distance between their points. 

_Ward_  works on most datasets, whereas _average_ or _complete_ might work better if clusters have very dissimilar number of members.  

## DBSCAN 