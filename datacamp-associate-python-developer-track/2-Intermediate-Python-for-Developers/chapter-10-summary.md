# Error handling

## Summary

In this lesson, you'll dive into error handling in custom functions, focusing on using `try-except` blocks and the `raise` keyword. These tools help manage errors like `KeyError` and `TypeError`, making your code robust and user-friendly.

Key Points:

* Use `try-except` to handle errors gracefully without stopping the program.
* Employ `raise` to generate custom error messages for better debugging.
* Anticipate user input and guide them with clear error messages.

Example Code:

```python
def custom_average(data):
    try:
        # Attempt to calculate average
        return sum(data) / len(data)
    except TypeError:
        # Handle incorrect data type
        raise TypeError("Please provide a list or set of numbers.")
```

Explore these techniques to enhance your coding skills!
