# Sets (unordered data with optimized logic operations)

## Summary

In this lesson, you'll dive into the world of sets and their powerful capabilities for handling unique data. Here's what you'll learn:

* **Creating Sets:** Transform lists into sets to store unique items.
* **Modifying Sets:** Use add and update to include new elements.
* **Removing Elements:** Safely remove items with `discard` and `pop`.
* **Set Operations:** Explore `union`, `intersection`, and `difference` for comparing data.

Code Example:

```python
# Creating a set from a list
cookies = ['chocolate chip', 'oatmeal', 'chocolate chip']
unique_cookies = set(cookies)

# Adding elements
unique_cookies.add('biscotti')

# Set operations
hugo_cookies = {'biscotti', 'macaron'}
all_cookies = unique_cookies.union(hugo_cookies)
common_cookies = unique_cookies.intersection(hugo_cookies)
```

Apply these concepts in the exercises to master set operations!
