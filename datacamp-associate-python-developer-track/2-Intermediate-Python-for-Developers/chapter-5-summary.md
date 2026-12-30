# Default and keyword arguments

## Summary

In this lesson, we explore how to enhance custom functions by using different types of arguments in Python.

* Understand positional vs. keyword arguments
* Learn about default arguments and their benefits
* Discover how to use the `help()` function for insights

Here's a code snippet to illustrate:

```python
def average(values, rounded=False):
    avg = sum(values) / len(values)
    if rounded:
        return round(avg, 2)
    return avg

# Example usage:
prep_times = [30, 45, 60]
print(average(prep_times))  # Without rounding
print(average(prep_times, rounded=True))  # With rounding
```

This approach allows for flexible and clear function calls, improving usability and readability.
