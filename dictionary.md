# Dictionaries (maps / hash tables)

Python Dictionary is like a map that is used to store data in the form of a key: value pair. Python provides various built-in functions to deal with dictionaries. In this article, we will see a list of all the functions provided by Python to work with dictionaries.

Reference:- [geeksforgeeks](https://www.geeksforgeeks.org/python/python-dictionary-methods/)

---

## Create dictionaries
```
d = {}                         # empty
d = {'a': 1, 'b': 2}
d = dict(a=1, b=2)             # constructor form
```

## Access & add
```
d['a']            # 1  (KeyError if missing)
d.get('c')        # None if missing
d.get('c', 0)     # default value if missing
d['c'] = 3        # add / update
```

## Methods
- `keys()` — view of keys
- `values()` — view of values
- `items()` — view of (key, value) pairs
- `get(key, default=None)` — safe get
- `pop(key[, default])` — remove and return value for key
- `popitem()` — remove and return last inserted (Py3.7+)
- `clear()` — remove all items
- `update(other)` — merge another dict / iterable
- `setdefault(key[, default])` — return key value if exists, else set to default and return default
- `copy()` — shallow copy
- `fromkeys(iterable, value=None)` — class method to create dict with same value

### Examples:
```
d = {'x': 1, 'y': 2}
d.keys()           # dict_keys(['x','y'])
d.items()          # dict_items([('x',1), ('y',2)])
d.get('z', 0)      # 0
val = d.pop('x')   # val=1, now d={'y':2}
d.update({'y':20,'z':30})  # {'y':20,'z':30}
d.setdefault('w', [])     # returns [] and sets d['w']=[]
```

---

## Iteration patterns
```
for k in d:                # iterates keys
    print(k, d[k])

for k,v in d.items():
    print(k, v)

# sort by key or value (returns list)
sorted_by_key = sorted(d.items())                      # list of tuples
sorted_by_value = sorted(d.items(), key=lambda kv: kv[1])
```

---

## Common idioms
- Count frequencies:
    ```
    freq = {}
    for x in seq:
        freq[x] = freq.get(x, 0) + 1
    ```
- Group by key (collect lists):
    ```
    groups = {}
f   or k, v in pairs:
        groups.setdefault(k, []).append(v)
    ```
- Swap keys & values (values must be unique / hashable):
    ```
    swapped = {v:k for k,v in d.items()}
    ```

---

## Merging dictionaries
```
d3 = {**d1, **d2}           # d2 values overwrite d1
# or
d1.update(d2)               # in-place
```
