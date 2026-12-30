# Defining a custom function

## Summary

In this lesson, you'll learn how to create custom functions in Python to perform specific tasks, like calculating the average of a list. This is useful when existing modules don't meet your needs.

Key Points:

* Use the **DRY** principle to avoid repetitive code.
* Define functions with `def`, name them descriptively, and include arguments.
* Calculate the average and round it to two decimal places.
* Use `return` to output results.
* Store function outputs in variables for later use.

Example Code:

```python
def average(values):
    total = sum(values)
    count = len(values)
    avg = total / count
    rounded_average = round(avg, 2)
    return rounded_average

preparation_times = [10, 20, 30]
average_time = average(preparation_times)
print(average_time)
```

Now, try creating your own function!
