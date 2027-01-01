# Mixed data types in dictionaries

## Summary

In this lesson, you'll explore working with mixed data types in dictionaries, focusing on nesting dictionaries to organize data effectively.

Key Points:

* Understand how to nest dictionaries for hierarchical data organization.
* Learn to use the `keys()` method to access dictionary keys.
* Practice accessing nested dictionary values using multiple indices or the `get` method.

Example Code:

```python
# Nested dictionary example
galleries = {
    '90210': {
        'Modern Art Gallery': '555-1234',
        'Classic Art Gallery': '555-5678'
    }
}

# Accessing a nested value
phone_number = galleries['90210']['Modern Art Gallery']
print(phone_number)  # Output: 555-1234
```

Now, it's your turn to practice!
