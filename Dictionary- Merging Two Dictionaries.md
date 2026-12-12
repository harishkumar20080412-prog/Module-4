## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
~~~
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 3, 'c': 4}

def merge(d1, d2):
    return {**d1, **d2}

merged_dict = merge(dict1, dict2)
print("Merged dictionary:", merged_dict)
~~~
## Output

<img width="605" height="107" alt="image" src="https://github.com/user-attachments/assets/f25ee81e-55ff-4c19-95e0-bc3db55cc47e" />

## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator has been written and executed successfully, and the output was verified.
