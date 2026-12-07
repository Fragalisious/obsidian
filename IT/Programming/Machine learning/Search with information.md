Under [[_ Machine learning]]

---

### Heuristic
- a ***limited information*** about the goal state
	- analogy - standing in a city, I know a general direction towards a building because I can see the roof in the distance, my road could still be suboptimal
- labelled *h(n)*
- condition of ***admissibility*** - value of the heuristic has to be ***optimistic*** - it can't have a higher value than the actual path to the goal state
- condition of ***consistency*** - estimated cost to reach the goal state from node *n* is never greater than the cost of moving from *n* to a successor n' plus the estimated cost from n' to the goal
	- analogy - "vzdušná čiara" (heuristic) <= actual distance
- ***g(n)*** - cost of ***already travelled path***
- ***h(n)*** - ***heuristic guess*** of the cost of the cheapest path to the goal state
- ***h\*(n)*** - ***actual value*** of the cost of the cheapest path to the goal state, ***unknown***
- ***f(n) = g(n) + h(n)*** - guess of the cost of the ***entire solution*** going through node *n*
- should be ***informative*** (as close to *h\*(n)* as possible) and ***cheap*** (quickly computable)

#### Measuring distance
- ***Manhattan*** distance - distance on a 4-directional grid
- ***Euclidean*** distance - "vzdušná čiara"

#### How to pick a heuristic
- ***relaxation***
	- omit a restriction from the problem
	- solution of the original problem is ***always*** also a solution of the relaxed one, thus optimal solution of the relaxed problem ***can't be more expensive***
	- the ***less restrictions*** we omit, the ***stronger*** the heuristic, but also the ***more difficult*** to find the ***relaxed solution*** (a compromise has to be found)
- a heuristic $h_2$ is ***dominant*** when for each node $h_2(n) >= h_1(n)$
- ***effective branching factor***
	- how many incorrect paths we expand at each level
- Manhattan distance
- Euclidean distance

## Greedy algorithm
- expand what ***seems to be the closest*** to the goal - simplest heuristic
- distance already travelled ***isn't*** taken into consideration
- usually ***quick*** and expands a ***little amount of nodes***, but not most ***cost efficient***
- useful when we need an answer quickly and it needs to be "good enough"
-  completeness - not in tree search (can fall into an infinite cycle), yes in graph search
 - optimality - no
 - time complexity - O($b^m$) in worst case (entire tree), good heuristic dramatically lowers it 
 - space complexity - O($b^m$), all expanded nodes are held in stack

## A* algorithm
- combines advantages of Greedy algorithm and [[Search without information#Uniform cost search | UCS]]
- takes ***g(n) + h(n)*** into consideration when picking a node to expand
- test, if node is goal is only run after the node is ***picked from the stack***, not immediately when it is discovered
- contour is an ***elipse*** stretched towards the goal state
- completeness - yes, with optimistic heuristic
- optimality
	- for [[_ Machine learning#Tree search | tree search]] - yes, if heuristic is ***admissible***
	- for [[_ Machine learning#Graph search | graph search]] - yes, if heuristic is ***consistent***
- time complexity - O($b^d$) in worst case, good heuristic can lower it
- bottleneck is ***memory***, O($b^d$), because it needs to hold all ***to be expanded nodes***

### Iterative deepening A* (IDA*)
- similar to [[Search without information#Iterative deepening search | IDS]], but limit is not depth, but ***value of f(n)***
- space complexity falls to O($b.d$)
- optimality is ***retained*** with good heuristic, but some nodes may have to be expanded ***multiple times***

### Weighted A*
- heuristic *h(n)* is multiplied by a ***weight w > 1***
- heuristic becomes overweighted
- ***optimality is lost***, but solution is usually found ***faster***
- with increasing *w*, the algorithm slowly shifts from A* to greedy
	- ratio between ***speed*** and ***quality*** continuously changes
