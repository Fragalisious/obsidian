Under [[_ Machine learning]]

---

#### Note to time complexity
- ***b*** - amount of nodes on one tree level
- ***m*** - amount of tree levels
- ***d*** - depth
- **$C^*/\epsilon$** - number of "cost levels"

## Depth-first search
- expand the deepest node in the stack
- stack is implemented as ***LIFO***
- ***ignores cost*** of edges
- can be implemented both as ***recursive*** and as ***iterative***
- completeness - no, can fall into infinite cycle (yes, if we implement a memory that holds previously expanded states)
- optimality - no, returns the ***first, leftmost*** solution in the tree
- time complexity - O($b^m$)
- space complexity - O($b.m$) - one branch (*m* nodes) and each level has *b - 1* waiting sibling nodes
- infinite cycles can be prevented by setting a ***limit on branch depth***
- useful with deep trees and limited memory

## Breadth-first search
- expands the most shallow node in the stack
- ***FIFO*** stack
- expands the ***entire tree level***, only then moves deeper
- completeness - yes
- optimal - yes (if all edges have the same cost)
- time complexity - O($b^d$)
- space complexity - O($b^d$)
- useful when number of steps matters or the tree is shallow

## Iterative deepening search
- idea is to combine the ***optimality of BFS*** with ***memory efficiency of DFS***
- DFS is repeated with incrementing limit until goal is not found
- repeated traversal of the same nodes is, counterintuitively, not a big problem
- optimal - yes (if all edges have the same cost)
- time complexity - O($b^d$)
- space complexity - O($b.d$)
- useful when number of steps matters or the tree is shallow
- best choice when state space is large and goal depth is unknown

## Bi-directional search
- two trees of depth *d/2*, waiting for them to meet
- we need to know the ***goal state*** and the ***inverse of the traversal*** function (from which states we can get to the current one)
- after expanding a node we need to check whether it wasn't already in the second direction
- time complexity O($b^{d/2}$)

## Uniform cost search
- in contrast to previous algorithms, it doesn't ignore ***weights*** of the edges - ***utility based*** agent
- stack is ordered by ***cumulative cost*** of edges
- expands everything under the cumulative cost of the goal
- completeness - yes, with positive values of edge costs
- optimality - yes, the first expanded goal state has the ***lowest cost***
- time complexity - O($b^{1+C^*/\epsilon}$), can be worse than O($b^d$) when edges have a low cost
- space complexity - O($b^{1+C^*/\epsilon}$), priority holds the entire node contour
