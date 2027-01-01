# Altering dictionaries

## Summary

In this lesson, you'll explore how to effectively manage data within dictionaries. Key points include:

* Adding data: Use a new key as an index or the `update()` method with a dictionary, list of tuples, or keyword arguments.
* Removing data: Use `del` to delete keys, but be cautious of `KeyError`. The `pop()` method offers a safer alternative.

Here's a quick code example:

```python
art_galleries = {'10007': {'gallery1': 'Art House'}}
# Adding data
art_galleries['11234'] = {'gallery2': 'Modern Art'}
art_galleries.update({'10310': {'gallery3': 'Classic Art'}})

# Removing data
del art_galleries['11234']
popped_gallery = art_galleries.pop('10310', 'Not Found')

print(popped_gallery)
```

Now, let's apply these concepts in the exercises.
