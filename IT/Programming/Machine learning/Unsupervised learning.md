Under [[_ Machine learning]]

---

# Clustering
- grouping similar features together
- cluster representation
	- centroid - the ***average*** sample from the cluster
	- medoid - most ***representative*** (most frequent)
- hard clustering - each sample is assigned to exactly one cluster
- soft (fuzzy) clustering - sample can be in one or more clusters

## K means
- similarity - opposite of distance
	- distance here is understood as squared Euclidean distance between two points
- advantage - simple and computationally efficient
- disadvantage - number of clusters *k* has to be specified before the algorithm runs, initial centroid choice can negatively impact performance
- `KMeans()`

#### Algorithm
1. Randomly pick *k* centroids as initial cluster centers
2. Assign all samples to the nearest centroid
3. Move the centroid to the ***middle*** of the samples assigned to it
4. Repeat steps 2. and 3. until the cluster assignments stop changing or a user-defined limit of iterations is reached

#### Elbow method
- finding the optimal number of clusters
- if *k* increases, distortion decreases because samples will be closer to the centroids they are assigned to
- finds the *k* at which the distortion stops to rapidly decrease and only decreases mildly for increasing *k*

## K-means++
- same as K-means, but initial centroids are chosen far apart from each other instead of randomly
- better and more consistent results but computationally heavier

## DBSCAN
- locating regions with ***high density***, which enables it to find clusters of arbitrary shapes
- density - number of points within a specified radius $\epsilon$
- labels are assigned to each point
	- core point - at least *MinPts* of neighboring points are inside of $\epsilon$
	- border point - less than *MinPts* neighbors, but lies within $\epsilon$ of a core point
	- noise point - all other points
- advantage - doesn't assume spherical shape of clusters, can remove noise points
- disadvantage - susceptible to [[_ Machine learning#Curse of dimensionality | curse of dimensionality]], *MinPts* and $\epsilon$ have to be optimized

#### Algorithm
1. Form a separate cluster for each core point or a connected group of core points (core points whose radiuses overlap)
2. Assign each border point to the clusters of its corresponding core point 