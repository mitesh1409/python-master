# Arbitrary arguments

## Summary

In this lesson, you'll explore enhancing custom functions with arbitrary arguments for greater flexibility.

* Learn to handle multiple positional arguments using `*args`
* Discover how to manage keyword arguments with `**kwargs`
* Understand the use of tuples and dictionaries in function inputs

Here's a quick example to illustrate:

```python
def average(*args, **kwargs):
    total = sum(args) + sum(kwargs.values())
    count = len(args) + len(kwargs)
    return total / count if count else 0

print(average(10, 20, 30, a=40, b=50))  # Output: 30.0
```

This approach allows you to pass any number of arguments, making your functions more adaptable and robust.
