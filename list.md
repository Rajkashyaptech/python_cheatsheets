# Lists (Python lists / arrays)

In Python, a list is a built-in data structure that can hold an ordered collection of items. Unlike arrays in some languages, Python lists are very flexible:

- Can contain duplicate items
- Mutable: items can be modified, replaced, or removed
- Ordered: maintains the order in which items are added
- Index-based: items are accessed using their position (starting from 0)
- Can store mixed data types (integers, strings, booleans, even other lists)

Reference:- [geeksforgeeks](https://www.geeksforgeeks.org/python/python-lists/)

---

## Create lists
```
a = []                         # empty
b = [1, 2, 3]
c = list([4, 5, 6])            # constructor
d = [1, "two", 3.0, True]      # mixed types allowed
```

---

## Indexing & slicing
```
x = [10,20,30,40,50]
x[0]       # 10
x[-1]      # 50
x[1:4]     # [20,30,40]
x[:3]      # [10,20,30]
x[::2]     # [10,30,50]
```

---

## Operators & common operations
```
[1,2] + [3,4]      # concatenation -> [1,2,3,4]
[1,2] * 2          # repetition -> [1,2,1,2]
3 in [1,2,3]       # True  (membership)
len([1,2,3])       # 3
```

---

## List methods
- `append(x)` — append single element
- `extend(iterable)` — extend by iterable (adds each element)
- `insert(i, x)` — insert at index i
- `remove(x)` — remove first occurrence of x (raises ValueError if not found)
- `pop([i])` — remove and return element at i (default last); raises IndexError if empty
- `clear()` — remove all elements
- `index(x[, start[, end]])` — index of first occurrence (raises ValueError if not found)
- `count(x)` — number of occurrences
- `sort(key=None, reverse=False)` — in-place sort
- `reverse()` — in-place reverse
- `copy()` — shallow copy

### Examples
```
a = [3,1,2]
a.append(4)        # [3,1,2,4]
a.extend([5,6])    # [3,1,2,4,5,6]
a.insert(1, 99)    # [3,99,1,2,4,5,6]
a.remove(99)       # [3,1,2,4,5,6]
val = a.pop()      # val = 6, a = [3,1,2,4,5]
a.sort()           # [1,2,3,4,5]
a.reverse()        # [5,4,3,2,1]
b = a.copy()       # shallow copy
```

---

## List comprehensions
```
squares = [x*x for x in range(6)]                # [0,1,4,9,16,25]
evens = [x for x in range(20) if x%2==0]         # condition
pairs = [(i,j) for i in range(3) for j in range(2)]  # nested loops
```

---

## Nested lists (2D arrays)
```
matrix = [[1,2,3], [4,5,6], [7,8,9]]
matrix[1][2]  # 6
# iterate
for row in matrix:
    for val in row:
        print(val)
```

---

## Shallow vs deep copy
```
import copy
L = [[1],[2]]
shallow = L.copy()            # inner lists are shared
deep = copy.deepcopy(L)       # fully independent
```

---

## Converting list-like types
```
tuple([1,2])    # (1,2)
list((1,2))     # [1,2]
list("abc")     # ['a','b','c']
```
