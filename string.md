# Strings

Python string is a sequence of Unicode characters that is enclosed in quotation marks. In this article, we will discuss the in-built string functions i.e. the functions provided by Python to operate on strings.

References:- [geeksforgeeks](https://www.geeksforgeeks.org/python/python-string-methods/), [w3school](https://www.w3schools.com/python/python_ref_string.asp)

---

## Create & basic
```
s = "hello"
s2 = 'world'
multi = """multi-line
string"""
```

---

## Indexing & slicing (strings are immutable)
```
s = "python"
s[0]      # 'p'
s[-1]     # 'n'
s[1:4]    # 'yth'
s[::-1]   # reversed string
```

## Important methods (big checklist + examples)
- `s.lower()` / `s.upper()` / `s.title()` / `s.capitalize()` / `s.swapcase()`
- `s.strip()` / `s.lstrip()` / `s.rstrip()` — remove whitespace (or chars)
- `s.split(sep=None, maxsplit=-1)` — split into list
- `sep.join(iterable)` — join list into string
- `s.replace(old, new[, count])` — replace occurrences
- `s.find(sub[, start[, end]])` — index or -1 if not found
- `s.index(sub[, start[, end]])` — index or ValueError
- `s.startswith(prefix)` / `s.endswith(suffix)`
- `s.count(sub)` — occurrences count
- `s.isalpha()`, `s.isdigit()`, `s.isalnum()`, `s.isspace()` — tests
- `s.format(...)` / f-strings (see below)
- `s.partition(sep)` / `s.rpartition(sep)` — split into (head, sep, tail)
- `s.zfill(width)` — pad with leading zeros
- `s.center(width)` / `s.ljust(width)` / `s.rjust(width)`
- `s.translate(table)` & `str.maketrans()` — advanced replace mapping
- `s.encode(encoding='utf-8')` — bytes

### Examples:
```
s = "  Hello, World!  "
s.strip()                 # "Hello, World!"
s.lower()                 # "  hello, world!  "
" ".join(["a","b","c"])   # "a b c"
"one,two,three".split(",")# ["one","two","three"]
"banana".count("a")       # 3
"abc123".isalnum()        # True
"Hello {}".format("Raj")  # "Hello Raj"
f"Score: {95}"            # "Score: 95"
```

---

## Formatting
- f-strings (Python 3.6+): `name = 'Raj'; f"Hello, {name.upper()}!`"
- `str.format()`: `"Hello {0}, score {1:.2f}".format(name, score)`
- Format specifiers inside braces: alignment, width, precision, type:
`f"{value:>10.2f}"` (right align width 10, 2 decimal places)

--

## Common string tasks
- Replace multiple characters: s`.translate(str.maketrans({'a':'@','e':'3'}))`
- Remove punctuation: use `str.translate` with `string.punctuation` (import `string`)
- Tokenize splitting by whitespace: `s.split()`.

---

## Useful combos & patterns

### Convert between types
```
list("abc")         # ['a','b','c']
"".join(['a','b'])  # 'ab'
dict(zip(keys, values))
```

### Iterate with indices
```
for i, val in enumerate(mylist, start=1):
    print(i, val)
```

### Iterate two lists in parallel
```
for a,b in zip(list1, list2):
    ...
```

### Filter & map (comprehension preferred)
```
# filter evens
evens = [x for x in seq if x%2==0]

# apply function
squares = [x*x for x in seq]

# equivalent using built-ins
squares = list(map(lambda x: x*x, seq))
```

### Sorting custom keys
```
students = [{'name':'A','score':90}, {'name':'B','score':85}]
students.sort(key=lambda s: s['score'], reverse=True)
```

### One-liners
- Flatten 2D list: `flat = [x for row in matrix for x in row]`
- Unique in order:
    ```
    seen = set(); unique = [x for x in seq if not (x in seen or seen.add(x))]
    ``
