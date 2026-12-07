Under [[_ Machine learning]]

---

# Classification
## Perceptron
- ***linear classifier*** - dividing classes with a ***decision boundary*** (a line) by computing a linear combination ([[Math foundations#Dot product | dot product]]) 
- based on neurons (brain cells)
- set of ***inputs with weights and a binary output*** (whether the neutron fires or not)
- [[Math foundations#Dot product | dot product]] of input values and weight vectors
	- if the result exceeds a defined ***threshold*** then result is 1, otherwise -1
- disadvantage
	- only ***converges*** (gets to 0 miscalculations) if values are separable by a line, if not, algorithm runs endlessly if limit is not set

#### Algorithm
1. Initialize weights to 0 or small random numbers
2. For each training sample
	1. Compute output value
	2. Update weights (only on errors)

---

## Support vector machines (SVM)
- similar to perceptron
- tries to maximize the ***margin*** - distance between decision boundary and ***support vectors*** (training samples closest to it)
- lower generalization error => less prone to overfitting
- introducing a ***slack variable*** solves perceptron's problem with convergence
	- changing this variable controls penalty for misclassification
		- if slack variable is low, the fitting is more strict and the margin becomes lower
		- if slack variable is high, then margin becomes higher but allows for misclassification of outlier values
- can be ***kernelized*** to also be able to classify ***linearly inseparable*** data
	- kernelization - function between a pair of samples that tells how similar they are (range 0 to 1)
	- projects the values into ***higher dimensions*** so that it can be split with a hyperplane

---

## Decision tree
- great ***interpretability***
- dividing data based on asking a series of questions
- starts at tree ***root*** and splits the data that results in the largest ***information gain***
- a limit to the ***tree depth*** has to be set to avoid overfitting
- when visualised, it divides the feature space into rectangles

## Random forest
- an ensemble of decision trees
- combining ***weak learners*** to create a ***strong learner***

#### Algorithm
1. Get a random ***bootstrap*** sample (choose n samples from the training set, with replacement)
2. Grow a decision tree from this sample, at each node:
	1. Randomly select some features, with replacement
	2. Split the node using the feature that provides best information gain
3. Repeat steps 1. and 2.
4. Aggregate predictions by each tree to assign class label by ***majority vote***

---

## K-nearest neighbors (KNN)
- ***lazy learning*** algorithm
	- no training is involved
	- doesn't learn a function to separate data, but instead ***memorizes the training data themselves***
	- ***instance-based*** learning
- advantage
	- classifier immediately adapts when new training data is added
- disadvantage
	- computational complexity grows with the number of samples
	- susceptible to [[_ Machine learning#General#Curse of dimensionality | curse of dimensionality]]

#### Algorithm
1. Choose number *k* and a ***distance metric*** (a metric that judges the distance between the samples)
2. Find the *k* nearest neighbors of the sample we want to classify
3. Assign class label by ***majority vote*** (in case of a draw, algorithm will pick neighbors with a closer distance)

---

# Regression

### Exploratory data analysis
- (not a regression algorithm but related to regression algorithms)
- good practice to explore the dataset before starting to work with it
- we can create a matrix of graphs that show relationships between all combinations of features
- correlation matrix
	- contains ***Pearson product-moment correlation coefficients*** - measures dependence between each pair of features
	- visualized as a heatmap
	- -1 means negative correlation, 0 means no correlation, 1 means positive correlation
	- helps us find the best [[_ Machine learning#Supervised learning | exploratory variable]]

## Logistic regression
- uses weights to map a linear combination of inputs and get a ***probability between 0 and 1***
- `LogisticRegression()`

## Decision trees & random forest
- see [[Supervised learning#Decision tree | Decision tree]] and [[Supervised learning#Random forest| Random forest]]
- works the same but with numerical values

# K-nearest neighbors
- see [[Supervised learning#K-nearest neighbors (KNN) | KNN]]
- works the same