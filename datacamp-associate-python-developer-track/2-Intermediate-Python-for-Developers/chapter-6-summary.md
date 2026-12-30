# Docstrings

## Summary

In this lesson, you'll learn how to enhance your custom functions with docstrings, making them easier to understand and use. Docstrings are essential for documenting what a function does and can be accessed using the `help()` function or the dunder-doc attribute. Here's how you can add and modify docstrings:

* Use triple quotes right after the function definition for a one-line or multi-line docstring.
* Include a summary, arguments, and return values in multi-line docstrings.
* Modify docstrings by assigning a new value to the dunder-doc attribute.

```python
def average(numbers):
    """Calculate the average of a list of numbers."""
    return sum(numbers) / len(numbers)
```

Let's practice adding docstrings to your functions!
