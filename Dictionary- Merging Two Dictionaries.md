## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges *two dictionaries* and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with key-value pairs.
2. Copy `dict1` into a new dictionary `merged`.
3. Update `merged` with `dict2` so any matching key gets the value from `dict2`.
4. Print the merged dictionary.

## 🧾 Program
```python
dict1 = {"a": 1, "b": 2, "c": 3}
dict2 = {"b": 20, "d": 4}

merged = dict1.copy()
merged.update(dict2)

print(merged)
```

## Output
```text
{'a': 1, 'b': 20, 'c': 3, 'd': 4}
```

## Result
Thus, the Python program to merge two dictionaries and combine their key-value pairs was written, executed, and verified successfully.
