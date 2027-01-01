# Meet the tuples

## Summary

In this lesson, you'll dive into the world of tuples, a fundamental data structure in Python. Tuples are similar to lists but come with unique advantages.

* Tuples are immutable, ensuring data integrity.
* They are more memory efficient than lists.
* You can access elements using an index.
* Use the `zip` function to pair elements from different lists into tuples.
* Tuple unpacking allows you to assign tuple elements to variables, enhancing code readability.

Here's a quick example of tuple unpacking:

```python
top_pairs = [('Chocolate Chip', 'Butter Cookie')]
us_num_1, in_num_1 = top_pairs[0]
print(us_num_1, in_num_1)
```

Explore these features to leverage tuples effectively in your coding journey!

---

## Additional Notes

**Making tuples by accident**  

Tuples are very powerful and useful, and it's super easy to make one by accident. All you have to do is create a variable and follow the assignment with a comma. This becomes an error when you try to use the variable later expecting it to be a string or a number.

You can verify the data type of a variable with the `type()` function. In this exercise, you'll see for yourself how easy it is to make a tuple by accident.

```python
# Create the normal variable: normal
normal = "simple"

# Create the mistaken variable: error
error = "trailing comma",

# Print the types of the variables
print(type(normal))
print(type(error))
```
