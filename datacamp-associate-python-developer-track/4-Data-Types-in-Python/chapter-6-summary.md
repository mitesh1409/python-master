# Pythonically using dictionaries

## Summary

In this lesson, explore more efficient and Pythonic ways to work with dictionaries. Enhance your skills with these key points:

* Use the `items()` method to iterate over dictionaries as key/value tuples.
* Apply tuple unpacking to easily access dictionary components.
* Utilize the `in` operator to check for the presence of keys, returning a boolean value.

Here's a quick example:

```python
art_galleries = {'MOMA': '212-708-9400', 'Louvre': '33-1-40-20-50-50'}
for gallery, phone in art_galleries.items():
    print(f"{gallery}: {phone}")

if 'MOMA' in art_galleries:
    print("MOMA found!")
```

Dive into these techniques to handle dictionaries effectively.
