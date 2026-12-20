# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
sorted(data) sorted the dictionary keys alphabetically ('apple', 'apricot', 'banana', 'cherry'), and sorted(data.values()) sorted the string values alphabetically ('crimson', 'orange', 'red', 'yellow'). Note that sorting values by themselves produces a sorted list of values, and pairing sorted keys with sorted values via zip() creates a new mapping rather than preserving original key-value pairs.
## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program

data = {

  "banana": "yellow",
  
 "apple": "red",
   
 "cherry": "crimson",
 
  "apricot": "orange",
}

sorted_by_value = dict(sorted(data.items(), key=lambda item: item[1]))

print(sorted_by_value)


## Output

{'cherry': 'crimson', 'apricot': 'orange', 'apple': 'red', 'banana': 'yellow'}


## Result
The dictionary is sorted A–Z by value (crimson, orange, red, yellow) while keeping each fruit matched to its original color.
