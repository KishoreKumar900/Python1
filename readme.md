# Python Day2 session

Session 1: Lists, Tuples & Sets
## 1) Lists
 - What they are: Ordered, mutable collections. Allow duplicates.
 - When to use: Need order, indexing/slicing, in-place edits.
 - Common ops: append, extend, insert, pop, remove, index, count, sort, reverse, slicing, list comprehension.

### Program 1 — CRUD & slicing

## Create
```
marks = [72, 91, 85, 72]
print("start:", marks)
```
## Read (index/slice)
```
print("first:", marks[0], "last two:", marks[-2:])
```
## Update
```
marks[1] = 95
print("after update:", marks)
```
## Delete
```
removed = marks.pop()         # removes last
marks.remove(72)              # removes first matching
print("after deletes:", marks, "removed:", removed)
```

### Program 2 — Insert vs Extend vs Append
```
nums = [1, 2, 3]
nums.append([4, 5])      # adds list as one item
print(nums)              # [1, 2, 3, [4, 5]]

nums = [1, 2, 3]
nums.extend([4, 5])      # flattens into the list
print(nums)              # [1, 2, 3, 4, 5]

nums.insert(1, 99)       # insert at index
print(nums)              # [1, 99, 2, 3, 4, 5]
```

*Why:* Students often confuse append/extend.

### Program 3 — Sorting variants
```
names = ["zara", "Aman", "rohan", "aman"]
print(sorted(names))                              # default (lexicographic, uppercase first)
print(sorted(names, key=str.lower))               # case-insensitive
print(sorted(names, key=len))                     # by length
names.sort(reverse=True)                          # in-place, descending
print(names)
```
**Why:** Shows sorted vs list.sort, key, reverse.

### Program 4 — List comprehension patterns
**![practice]**
```
nums = [1, 2, 3, 4, 5, 6]
squares = [x*x for x in nums]
evens   = [x for x in nums if x % 2 == 0]
pairs   = [(a, b) for a in [1,2] for b in ['x','y']]
print(squares, evens, pairs)
```
* picture1 
**![Reference_Image](/Execution.JPG)**
