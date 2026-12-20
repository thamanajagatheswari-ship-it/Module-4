# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program

data = {

 "banana": "yellow",
 
   "apple": "red",
   
   "cherry": "crimson",
   
 "apricot": "orange",
 
}


sorted_by_keys = {k: data[k] for k in sorted(data)}


sorted_values = sorted(data.values())


sorted_keys_and_values = {

 k: v for k, v in zip(sorted(data), sorted(data.values()))
 
}

print("Original dictionary:", data)

print("Dictionary sorted by keys:", sorted_by_keys)

print("Values sorted alphabetically:", sorted_values)

print("Keys sorted with values sorted:", sorted_keys_and_values)


## Sample Output

Original dictionary: {'banana': 'yellow', 'apple': 'red', 'cherry': 'crimson', 'apricot': 'orange'}

Dictionary sorted by keys: {'apple': 'red', 'apricot': 'orange', 'banana': 'yellow', 'cherry': 'crimson'}

Values sorted alphabetically: ['crimson', 'orange', 'red', 'yellow']

Keys sorted with values sorted: {'apple': 'crimson', 'apricot': 'orange', 'banana': 'red', 'cherry': 'yellow'}


## Result
sorted(data) sorted the dictionary keys alphabetically ('apple', 'apricot', 'banana', 'cherry'), and sorted(data.values()) sorted the string values alphabetically ('crimson', 'orange', 'red', 'yellow'). Note that sorting values by themselves produces a sorted list of values, and pairing sorted keys with sorted values via zip() creates a new mapping rather than preserving original key-value pairs.

