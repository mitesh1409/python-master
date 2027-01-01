# List comprehensions

## Summary

Dive into the world of list comprehensions and transform your coding approach. This lesson focuses on simplifying list creation with concise syntax.

Key Points:

* Learn to replace for loops with list comprehensions for efficiency.
* Understand the basic structure: [output_expression for item in iterable].
* Explore list comprehensions with various iterables, not just lists.
* Discover how to handle nested loops with list comprehensions.

Example Code:

```python
# Increment each number in a list by 1
nums = [1, 2, 3, 4]
new_nums = [num + 1 for num in nums]
```

Embrace list comprehensions to write cleaner, more efficient code. Now, it's your turn to practice!

---

## Additional Notes

**Write a basic list comprehension**  

In this exercise, you will practice what you've learned from the video about writing list comprehensions. You will write a list comprehension and identify the output that will be produced.

The following list has been pre-loaded in the environment.

```python
doctor = ['house', 'cuddy', 'chase', 'thirteen', 'wilson']
```

How would a list comprehension that produces a list of the first character of each string in doctor look like? Note that the list comprehension uses `doc` as the iterator variable. What will the output be?

---

**List comprehension over iterables**  

You know that list comprehensions can be built over iterables. Given the following objects below, which of these can we build list comprehensions over?

```python
doctor = ['house', 'cuddy', 'chase', 'thirteen', 'wilson']

range(50)

underwood = 'After all, we are nothing more or less than what we choose to reveal.'

jean = '24601'

flash = ['jay garrick', 'barry allen', 'wally west', 'bart allen']

valjean = 24601
```

You can build list comprehensions over all the objects except the integer object `valjean`.

---

**Writing list comprehensions**  

You now have all the knowledge necessary to begin writing list comprehensions! Your job in this exercise is to write a list comprehension that produces a list of the squares of the numbers ranging from 0 to 9.

```python
result = [num**2 for num in range(10)]
print(result)
```

---

**Nested list comprehensions**  

Great! At this point, you have a good grasp of the basic syntax of list comprehensions. Let's push your code-writing skills a little further. In this exercise, you will be writing a list comprehension within another list comprehension, or nested list comprehensions. It sounds a little tricky, but you can do it!

Let's step aside for a while from strings. One of the ways in which lists can be used are in representing multi-dimension objects such as matrices. Matrices can be represented as a list of lists in Python. For example a 5 x 5 matrix with values 0 to 4 in each row can be written as:

```python
matrix = [[0, 1, 2, 3, 4],
          [0, 1, 2, 3, 4],
          [0, 1, 2, 3, 4],
          [0, 1, 2, 3, 4],
          [0, 1, 2, 3, 4]]
```

Your task is to recreate this matrix by using nested listed comprehensions. Recall that you can create one of the rows of the matrix with a single list comprehension. To create the list of lists, you simply have to supply the list comprehension as the output expression of the overall list comprehension:

[[output expression] for iterator variable in iterable]

Note that here, the output expression is itself a list comprehension.

```python
matrix = [[col for col in range(5)] for _ in range(5)]
print(matrix)
```
