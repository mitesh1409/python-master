# Introduction to iterators

## Summary

Dive into the world of iterables and iterators in Python. This lesson unpacks these essential components, helping you understand how they work behind the scenes.

* Learn how iterables like lists, strings, and range objects function.
* Discover how to create and use iterators with `iter()` and `next()`.
* Explore the `*` operator to unpack iterables.
* Understand iterating over dictionaries and file connections.

Here's a quick code snippet to create an iterator:

```python
# Create an iterable
my_list = [1, 2, 3]

# Create an iterator from the iterable
my_iterator = iter(my_list)

# Get the first value
print(next(my_iterator))  # Output: 1
```

Enjoy mastering these Python tools!

---

## Additional Notes

> Iterable --> `iter()` --> Iterator

Code example:  

```python
# Create a list of strings: flash
# flash is an iterable
flash = ['jay garrick', 'barry allen', 'wally west', 'bart allen']

# Print each list item in flash using a for loop
for item in flash:
    print(item)

# Create an iterator for flash: superhero
# flash is an iterable, we pass it to iter() to get an iterator
# Iterable --> `iter()` --> Iterator
superhero = iter(flash)

# Print each item from the iterator
print(next(superhero))
print(next(superhero))
print(next(superhero))
print(next(superhero))
```

---

**Iterating over iterables**  

One of the things you learned about in this chapter is that not all iterables are actual lists. A couple of examples that we looked at are strings and the use of the `range()` function. In this exercise, we will focus on the `range()` function.

You can use `range()` in a for loop as if it's a list to be iterated over:

```python
for i in range(5):
    print(i)
```

Recall that `range()` doesn't actually create the list; instead, it creates a range object with an iterator that produces the values until it reaches the limit (in the example, until the value 4). If `range()` created the actual list, calling it with a value of "10 raised to the power of 100" (Googol) may not work, especially since a number as big as that may go over a regular computer's memory. The value "10 raised to the power of 100" is actually what's called a Googol which is a 1 followed by a hundred 0s. That's a huge number!

Your task for this exercise is to show that calling `range()` with "10 raised to the power of 100" won't actually pre-create the list.

Code example:  

```python
# Create an iterator for range(3): small_value
small_value = iter(range(3))

# Print the values in small_value
print(next(small_value))
print(next(small_value))
print(next(small_value))

# Loop over range(3) and print the values
for value in range(3):
    print(value)

# Create an iterator for range(10 ** 100): googol
googol = iter(range(10**100))

# # Print the first 5 values from googol
print(next(googol))
print(next(googol))
print(next(googol))
print(next(googol))
print(next(googol))
```

---

**Iterators as function arguments**  

You've been using the `iter()` function to get an iterator object, as well as the `next()` function to retrieve the values one by one from the iterator object.

There are also functions that take iterators and iterables as arguments. For example, the `list()` and `sum()` functions return a list and the sum of elements, respectively.

In this exercise, you will use these functions by passing an iterable from `range()` and then printing the results of the function calls.

Code example:  

```python
# Create a range object: values
values = range(10, 21)

# Print the range object
print(values)

# Create a list of integers: values_list
values_list = list(values)

# Print values_list
print(values_list)

# Get the sum of values: values_sum
values_sum = sum(values)

# Print values_sum
print(values_sum)
```
