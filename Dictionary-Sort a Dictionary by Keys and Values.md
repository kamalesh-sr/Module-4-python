# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

## 🧠 Algorithm

1. *Start the program.*
2. *Define* a dictionary with key-value pairs.
3. *Sort by Keys* :
- Use sorted(dictionary.items())
- Convert the result to a dictionary using dict()
4. *Sort by Values* :
- Use sorted(dictionary.items(), key=lambda item: item[1])
- Convert the result to a dictionary using dict()
5. *Display* the original and sorted dictionaries.
6. *End the program.*

## 🧪Program

```python
data = {
    "cherry": "red",
    "apple": "green",
    "banana": "yellow",
    "date": "brown",
}

keysdict = dict(sorted(data.items()))
valuesdict = dict(sorted(data.items(), key=lambda item: item[1]))

print("Original dictionary:", data)
print("Sorted by keys:", keysdict)
print("Sorted by values:", valuesdict)
```

## Sample Output

```text
Original dictionary: {'cherry': 'red', 'apple': 'green', 'banana': 'yellow', 'date': 'brown'}
Sorted by keys: {'apple': 'green', 'banana': 'yellow', 'cherry': 'red', 'date': 'brown'}
Sorted by values: {'date': 'brown', 'apple': 'green', 'cherry': 'red', 'banana': 'yellow'}
```

## Result

Thus, the Python program to sort a dictionary alphabetically by keys and by values was written, executed, and verified successfully.
