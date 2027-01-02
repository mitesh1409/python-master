# Counting made easy

## Summary

In this lesson, you'll explore the collections module in Python, focusing on the `Counter` class. `Counter` is a specialized dictionary that counts occurrences of elements in a list. Here's what you'll learn:

* How to create and use a `Counter` to count list elements
* Accessing counts using dictionary-like indexing
* Using the `most_common()` method to find frequently occurring items

Example Code:

```python
from collections import Counter

nyc_eatery_types = ['Restaurant', 'Cafe', 'Diner', 'Restaurant', 'Cafe']
eatery_counter = Counter(nyc_eatery_types)

print(eatery_counter)
print(eatery_counter['Restaurant'])
print(eatery_counter.most_common(3))
```

Dive into these exercises to apply what you've learned!
