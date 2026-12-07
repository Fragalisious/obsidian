#grouping-note 

Relevant to: [[_ ISI - Inteligentné systémy v informatike]]

Index:
[[Preprocessing]]
[[Model tuning and validation]]
[[Supervised learning]]
[[Unsupervised learning]]
[[Search without information]]
[[Search with information]]

---

## General
#### Typical flow
- preprocessing -> learning -> evaluation -> prediction

#### Hyperparameter
- parameter that is not learned but passed to the model beforehand
	- has to be ***tuned*** to get best results

#### Bagging
- bootstrap aggregating
- tied to ***ensemble learning*** (combining multiple weaker classifiers)
- ***randomly*** chooses ***attributes*** and ***samples*** for training

#### Curse of dimensionality
- when feature space becomes too sparse at higher dimensions

#### Transformers
- `fit()` and `transform()` methods
- both can be called together with `fit_transform()` 
- fit learns the parameters from training data
- transform uses the learned parameters to transform all the data
- data that is to be transformed has to have the same amount of features as the data that was used to fit them

#### Ordinal vs nominal features
- ordinal - categorical values (not numbers) that can be sorted (eg. shirt size)
- nominal - categorical values that imply no order (eg. color)

---

# Learning
## Types
### Supervised learning
- model learns using ***labelled*** training data - set of samples where the desired output signals are known
- predicts ***unseen or future data***

- #### Classification
	- goal is to predict ***categorical class labels*** (categorize objects into known classes)
	- class labels are ***discrete*** (finite amount of values with gaps between), unordered values
	- binary classification - only 2 possible class values (eg. spam and non-spam)
	
- #### Regression
	- predicting ***continuous values*** (infinite amount of values on a smooth scale)
	- pairs of ***predictors/explanatory variables*** (x axis) and ***response variables*** (y axis)
	- regression tries to describe the relationship between the predictor and the response variable
	- trying to find a ***regression line*** (best-fitting straight line) through sample points
		- polynomial regression - regression variant that fits a curved line

### Unsupervised learning
- unlabelled data or data with unknown structure
- structure of data is explored to ***extract meaningful information***

- #### Clustering
	- organising data into ***meaningful subgroups***
	- groups share a certain degree of similarity while being more dissimilar to objects in other groups

- #### Dimensionality reduction
	- each observation has high number of measurements
	- removes noise from data and leaves only the ***most relevant information***
	- better visualisation of data
	- useful in preprocessing

### Reinforcement learning
- goal is developing an ***agent*** whose performance is improved based on interactions with its ***environment***
- state of the environment includes a ***reward signal*** that is then given to the agent

---

# Searching
- environment model is given, not learned
- uses ***agents***
- agent searches for ***sequence of steps*** that lead to the goal
- quick and precise ***planning*** is essential
- states are only generated when they are ***expanded*** by the algorithm

## Agent
- entity that captures environment with ***sensors*** and acts on it by ***actuators*** (akčné členy)
- agent/environment border - agent ends where we stop being able to change things, then it becomes environment
- state space - combinations of possible states of the agent and the environment

#### What decides the agent design
- is the environment ***fully observable*** or only ***partially***?
- ***one or more*** agents?
- are states ***deterministic*** (fully given by current state and action) or ***stochastic***?
- are decisions ***episodic*** (independent) or ***sequential*** (each decision shapes the next ones)?
- is environment ***static*** or ***dynamic***?
- is state space ***discrete*** (finite amount of states) or ***continuous***?
- does agent ***know*** states of environment rules or does it have to ***learn*** them?

#### Agent function
- input - sequence of observations
- output - action
- agent program is the ***final implementation*** of agent functions

### Reflex agent
- simplest agent architecture
- action is picked only based on the ***current observation***
- no memory or environment modes
- doesn't model action consequences nor environment evolution
- fast and light on memory
- fails in more complicated environments

### Goal-based agent
- can only distinguish between goal state and a non-goal state
- is able to find the solution but not compare solutions
- plans before executing the first step
- BFS, DFS, IDS

### Utility-based agent
- assigns numbers to states and thus is able to compare solutions
- uses traversal cost as a metric
- assigns cost to a sequence of decisions and searches for the most cost-efficient one
- UCS, A*, Greedy

#### Rationality of an agent
- agent is rational if for any sequence of sensor measurements picks action that ***maximizes the expected usefulness***
- for agent to be rational, it needs to know
	- usefulness metric (set by us)
	- built-in knowledge of the environment
	- set of possible actions
	- history of sensor measurements

#### Agent metrics
- completeness - does it always find a solution?
- optimality - does it always find the most cost-efficient solution?
- time complexity - how many nodes does it need to expand?
- space complexity - how many nodes does it need to hold in memory at the same time?

## Representation

### Tree
- not a state space
- a ***record*** of nodes that were explored by the algorithm so far, paths as sequences
- state can be in a tree ***however many times***
- not feasible to generate in it's entirety, goal is to generate as little as possible but still find the goal
- one node holds the information of the ***entire path*** that leads to it
- infinite cycles can form, we need memory for visited states to avoid them

#### Tree search
- tree is ***generated as we traverse*** the state space
- nodes waiting to be expanded wait in a ***stack*** and are picked based on the chosen ***strategy***

### Graph
- mathematical representation of a search problem
- object that exists, not one that we are building
- represents the ***entire*** state space
- each state ***only once***
- usually too large to construct in it's entirety

#### Graph search
- same as tree search, but a set of ***already expanded states*** is added
	- used to check if a state is not being expanded multiple times
- ***complete***, amount of expansions has an ***upper bound*** of the amount of states
- can lose ***optimality***
	- optimality will be regained if a [[Search with information#Heuristic | heuristic is consistent]], or if a node can be ***reopened*** if a ***shorter*** path to an ***already closed*** node is found

