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

# Define a function to merge them using the ** unpacking operator
def merge(d1, d2):
    return {**d1, **d2}
merged_dict = merge(dict1, dict2)
print("Merged Dictionary:", merged_dict)
~~~

## Output
<img width="623" height="122" alt="Screenshot 2026-12-18 202031" src="https://github.com/user-attachments/assets/1a0af4ba-ad99-44c1-9b09-017bbb6801f8" />

## Result
Thus , the given program was completed successfully.
