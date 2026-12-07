Under [[_ Python]]

---

## Lists
### Manipulation
- extendable by function `extend()` or by adding `[list_1] + [list_2]`
	- adds another list to the end of the list that the function is called on
	- usage: `base_list.extend(another_list)`

### Sorting
- `list.sort()` sorts based on the primary attribute (alphabetic sorting for strings, lowest to highest for ints...)
- reversible with parameter `reverse=True`
- sorting with a lambda function when using a chosen attribute
	- `list.sort(key = lambda s: s.attribute)`