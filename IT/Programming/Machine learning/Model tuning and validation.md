Under [[_ Machine learning]]

---

## Pipelines
- fitting a model together with ***any number of transformation steps*** and apply it to make predictions about new data
- `Pipeline()`

## Cross validation
- helps us find model's generalization error - how well the model performs on ***unseen data***
- `cross_val_score()` - getting result scores

### Holdout method
- we want to tune the [[_ Machine learning#Hyperparameter | hyperparameters]] of a model
- repeatedly training the model, testing with a test set and then repeating with different hyperparameters ***leaks the test set information*** into this process
- better approach is to split the dataset into train, ***validation*** and test sets
	- training and validation sets are used for hyperparameter tuning
	- test set is only used for the final testing
- sensitive to partitioning and the concrete samples in the sets

### K-fold cross validation
- repeating the holdout method *k* times on *k* subsets of training data
- training dataset is split into *k* folds without replacement
	- *k - 1* folds are used for model training and 1 is used for testing
- result is *k* models and performance estimates which are then used to calculate an average performance
- standard value of *k* is 10, and can be lower with large datasets and higher with small datasets (counterintuitive - more folds means more data is used for training, which is beneficial for smaller datasets)
- `KFold()`, `StratifiedKFold()`

## Learning curves
- used to detect ***underfitting and overfitting*** by plotting accuracies against ***test set size***
- determined by looking at graphs of training, validation and desired accuracy
	- if training and validation accuracies are ***low*** - underfitting
		- solution - add more attributes
	- if there is a ***large gap*** between training and validation accuracies - overfitting
		- solution - get more training data or lower model complexity
- `learning_curve()`

## Validation curves
- similar to learning curves, but instead plotted against ***hyperparameters***
- `validation_curve()`

## Grid search
- used to fine-tune parameters
- finding the optimal hyperparameter ***combination***
- brute-force - we specify a list of values for different hyperparameters and try all combinations
- `GridSearchCV()`
- less computationally heavy approach is `RandomizedSearchCV()`

### Nested cross-validation
- k-fold cross validation together with grid search
- outer loop goes through data split into folds and inner loop tunes parameters

## Performance evaluation metrics
#### Confusion matrix
- table showcasing the numbers of true positives, true negatives, false positives and false negatives
- `confusion_matrix()`

#### Other useful metrics
- error
- accuracy
- true positive rate
- false positive rate
- precision - how many predicted positives are actual positives
- recall - how many actual positives the modes successfully finds
- F1-score - combination of precision and recall

#### Receiver operating characteristics
- tool for selecting models for classification based on their performance with respect to the false positive and true positive rates
- plotted to a graph where main diagonal shows the performance of ***random guessing***
	- performance is then shown by how much the actual model curve is above the main diagonal (calculated by area under the curve)
- `roc_acu_score()`