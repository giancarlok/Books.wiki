# Approaching machine learning 

* First set goal 
* Think of a measure of success
* Think of what a success would imply in the big picture (eg. revenue for company)
* Fine-tuning models not always most important: collecting more or different data, changing task formulation may be more meaningful.   
* Analysing mistakes done by model is often a great idea
* Consider how humans intervene: sometimes immediate decisions, or high levels of precision are needed. 

# From Prototype to production

* Python and scikit-learn is widely used, but not always best fit (cf. complex infrastructure) 
* Production teams usually work with Go, Scala, C++, Java to build robust, simple and scalable systems 
* Common practice is to _reimplement_ solution (found with Python or R by analytics team) in high-performance language inside a larger framework. 
* Article about: creating vs maintaining ML software in production at large scale. http://static.googleusercontent.com/media/research.google.com/en//pubs/archive/43146.pdf   
 
# Testing production systems 

One mainly distinguishes between _offline testing_ and _online testing_.

* _offline testing_, is evaluating predictions on a test set collected beforehand.
* _online testing_, is done when being user-faced. Users interact with the learning system on a ongoing basis auch as a website, which allows one to employ _A/B testing_, selecting a portion of users when running algorithm A, evaluated against the other portion of users when running Algorithm B. One can further refine the strategy and match algorithms to segments of users in an optimal way. For further reading: http://shop.oreilly.com/product/0636920027393.do     
 

 