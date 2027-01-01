# Using dictionaries

## Summary

In this lesson, we explore the power of dictionaries in Python, a versatile container type for storing key/value pairs.

* Understand how dictionaries store data in key/value pairs
* Learn to create dictionaries using `dict()` or braces `{}`
* Discover how to nest dictionaries for hierarchical data
* Iterate over keys, values, and items (key/value tuples)
* Safely access dictionary values using the `get()` method

Here's a quick code example:

```python
art_galleries = {}
galleries_list = [('MoMA', '10019'), ('Guggenheim', '10128')]

for name, zip_code in galleries_list:
    art_galleries[name] = zip_code

print(art_galleries.get('Louvre', 'Not Found'))  # Output: Not Found
```

Now, it's your turn to practice!
