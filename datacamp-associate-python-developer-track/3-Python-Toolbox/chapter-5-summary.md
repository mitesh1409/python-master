# Advanced comprehensions

## Summary

In this lesson, you'll explore advanced list and dictionary comprehensions in Python, focusing on conditionals and the modulo operator. Key points include:

* **Conditional List Comprehensions:** Filter list outputs using conditions. Example: `[x**2 for x in range(10) if x % 2 == 0]` squares even numbers.
* **Modulo Operator:** Understand `%` for determining even numbers.
* **Output Conditioning:** Use else for alternative outputs, e.g., `[x**2 if x % 2 == 0 else 0 for x in range(10)]`.
* **Dictionary Comprehensions:** Create dictionaries with `{key: value}` syntax, e.g., `{x: -x for x in range(1, 6)}` for mapping positives to negatives.

Time to practice these concepts!

---

## Additional Notes

**Using conditionals in comprehensions**  

You've been using list comprehensions to build lists of values, sometimes using operations to create these values.

An interesting mechanism in list comprehensions is that you can also create lists with values that meet only a certain condition. One way of doing this is by using conditionals on iterator variables. In this exercise, you will do exactly that!

Recall from the video that you can apply a conditional statement to test the iterator variable by adding an `if` statement in the optional predicate expression part after the `for` statement in the comprehension:

[ output expression `for` iterator variable `in` iterable `if` predicate expression ].

You will use this recipe to write a list comprehension for this exercise. You are given a list of strings `fellowship` and, using a list comprehension, you will create a list that only includes the members of `fellowship` that have 7 characters or more.

```python
# Create a list of strings: fellowship
fellowship = ['frodo', 'samwise', 'merry', 'aragorn', 'legolas', 'boromir', 'gimli']

# Create list comprehension: new_fellowship
new_fellowship = [member for member in fellowship if len(member) >= 7]

# Print the new list
print(new_fellowship)
```

In the previous exercise, you used an `if` conditional statement in the predicate expression part of a list comprehension to evaluate an iterator variable. In this exercise, you will use an `if-else` statement on the output expression of the list.

You will work on the same list, `fellowship` and, using a list comprehension and an `if-else` conditional statement in the output expression, create a list that keeps members of `fellowship` with 7 or more characters and replaces others with an empty string. Use `member` as the iterator variable in the list comprehension.

```python
# Create a list of strings: fellowship
fellowship = ['frodo', 'samwise', 'merry', 'aragorn', 'legolas', 'boromir', 'gimli']

# Create list comprehension: new_fellowship
new_fellowship = [member if len(member) >= 7 else "" for member in fellowship]

# Print the new list
print(new_fellowship)
```

----

**Dict comprehensions**  

Comprehensions aren't relegated merely to the world of lists. There are many other objects you can build using comprehensions, such as dictionaries, pervasive objects in Data Science. You will create a dictionary using the comprehension syntax for this exercise. In this case, the comprehension is called a dict comprehension.

Recall that the main difference between a list comprehension and a dict comprehension is the use of curly braces `{}` instead of `[]`. Additionally, members of the dictionary are created using a colon `:`, as in `<key> : <value>`.

You are given a list of strings `fellowship` and, using a dict comprehension, create a dictionary with the members of the list as the keys and the length of each string as the corresponding values.

```python
fellowship = ['frodo', 'samwise', 'merry', 'aragorn', 'legolas', 'boromir', 'gimli']

result = {member: len(member) for member in fellowship}

print(result)
```
