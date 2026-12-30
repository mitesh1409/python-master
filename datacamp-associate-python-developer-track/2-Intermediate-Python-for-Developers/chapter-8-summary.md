# Lambda functions

## Summary

In this lesson, you'll learn how to use lambda functions to simplify your code. These are quick, anonymous functions that don't require a full function definition. Here's what you'll cover:

* Lambda Syntax: `lambda arguments: expression`
* Single Argument Example: Calculate the average of a list.
* Storing Lambda: Save as a variable for reuse.
* Multiple Arguments: Perform operations like raising x to the power of y.
* Using with Iterables: Apply lambda in a map function to modify lists.

Example code:

```python
average = lambda x: sum(x) / len(x)
print(average([3, 6, 9]))  # Output: 6
```

Use lambda for simple, one-time tasks, and custom functions for complex or repeated use.
