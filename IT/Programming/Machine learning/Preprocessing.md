Under: [[_ Machine learning]]

---

## Dealing with missing values
- missing values usually represented as ***NaN*** in the data
- simplest method is to ***remove*** the entire row (sample) or column (feature) from the data completely
	- removing columns is only reasonable when many values from the same one are missing
	- we have to determine whether removing data is a good trade-off

### Imputing missing numerical values
- missing values get calculated from other values in the column
- simplest - calculating the ***mean, median*** or replacing empty values with the ***most frequent*** one
- `Imputer()` or `SimpleImputer()`

### Handling categorical data
- not numerical values, so it is impossible to calculate from the rest of the column

#### Mapping [[_ Machine learning#Ordinal vs nominal features | ordinal]] features
- converting from string values to integers
- mapping function has to be ***defined manually***

#### Encoding class labels
- good practice to also map class labels (the result values that we want to learn to predict) to integers
- class labels are [[_ Machine learning#Ordinal vs nominal features | nominal]] so it doesn't matter what integer is assigned to a label
- `LabelEncoder()`

### One hot encoding
- mapping nominal data to integers creates ***additional information*** that can be misinterpreted by the model
	- eg. mapping blue to 0 and red to 1 ***could*** make the model assume that red is larger than blue
	- results could still be correct but would be suboptimal
- creating a dummy feature for each unique nominal value in the column
	- the new column of the value of a sample is then set to 1 and others are set to 0
	- becomes unfeasible with too many unique values
- `OneHotEncoder()`

### Partitioning a dataset
- dividing it into training and test sets
- 60:40, 70:30, 80:20 are commonly used for smaller datasets
- 90:10 and 99:1 are used with big datasets
- `train_test_split()`

### Feature scaling
- transforming features to a ***common range or distribution***
- makes sure that no sample dominates just by being a big outlier
- has to be ***fit*** only on ***training data*** and then be used to ***transform all data*** 
- standardization - centers data to have a ***mean value of 0*** and ***standard deviation of 1***, so normal distribution is achieved
- normalization - rescales values to a ***fixed range*** (usually 0 to 1)
- not needed for decision trees and random forests
- `StandardScaler()`

### Selecting meaningful features
- too many features is a common cause of ***overfitting***
	- model performs well on the training dataset but fails to generalize well to real data
- reducing generalization error
	- collect more training data
	- introduce a penalty for complexity via regularization
	- choose a simpler model with fewer parameters
	- reduce the dimensionality of the data

## Principal component analysis
- algorithm for dimensionality reduction
- unsupervised
- identifies patterns in data based on the correlation between features
- finds directions of maximum variance and projects the data to lower dimensions
