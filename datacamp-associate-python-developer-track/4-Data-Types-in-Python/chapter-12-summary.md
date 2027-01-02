# Dictionaries of unknown structure - defaultdict

## Summary

In this lesson, you'll explore how to manage data with unknown keys using Python's `defaultdict`. This approach simplifies storing complex structures under keys, such as lists or counters. Here's what you'll learn:

* Initialize a `defaultdict` to automatically handle missing keys.
* Use `defaultdict` to group data, like eateries by park ID.
* Implement `defaultdict` as a counter for specific attributes in data.

Example code snippet:

```python
from collections import defaultdict

# Grouping eateries by park ID
eateries_by_park = defaultdict(list)
for park_id, name in nyc_eateries:
    eateries_by_park[park_id].append(name)

# Counting attributes
attribute_count = defaultdict(int)
for eatery in nyc_eateries:
    if eatery['phone']:
        attribute_count['phones'] += 1
    if eatery['website']:
        attribute_count['websites'] += 1

print(eateries_by_park['M010'])  # Central Park eateries
print(attribute_count)
```

By the end, you'll be able to efficiently manage and analyze data collections.

---

## Additional Notes

**Creating dictionaries of an unknown structure**  

Occasionally, you'll need a structure to hold nested data, and you may not be certain that the keys will all actually exist. This can be an issue if you're trying to append items to a list for that key. You might remember the NYC data that we explored in the video. In order to solve the problem with a regular dictionary, you'll need to test that the key exists in the dictionary, and if not, add it with an empty list.

You'll be working with a list of entries that contains species, flipper length, body mass, and sex of the female penguins in our study. You're going to solve this same type of problem with a much easier solution in the next exercise.

```python
# Create an empty dictionary: female_penguin_weights
female_penguin_weights = {}

weight_log = [('Chinstrap', 'FEMALE', 3800.0), ('Adlie', 'FEMALE', 3450.0), ('Gentoo', 'FEMALE', 4300.0), ('Adlie', 'FEMALE', 3550.0), ('Adlie', 'FEMALE', 3175.0)]

# Iterate over the weight_log entries
for species, sex, body_mass in weight_log:
    # Check to see if species is already in the dictionary
    if species not in female_penguin_weights:
        # Create an empty list for any missing species
        female_penguin_weights[species] = []
    # Append the sex and body_mass as a tuple to the species keys list
    female_penguin_weights[species].append((sex, body_mass))

# Print the weights for 'Adlie'
print(female_penguin_weights["Adlie"])
```

---

**Safely appending to a key's value list**  

Often when working with dictionaries, you will need to initialize a data type before you can use it. A prime example of this is a list, which has to be initialized on each key before you can append to that list.

A `defaultdict` allows you to define what each uninitialized key will contain. When establishing a `defaultdict`, you pass it the type you want it to be, such as a `list`, `tuple`, `set`, `int`, `string`, `dictionary` or any other valid type object.

You'll be working with the same weight log as last exercise, but with the male penguins in our study.

```python
# Import defaultdict
from collections import defaultdict

# Create a defaultdict with a default type of list: male_penguin_weights
male_penguin_weights = defaultdict(list)

weight_log = [('Gentoo', 'MALE', 5500.0), ('Chinstrap', 'MALE', 4300.0), ('Adlie', 'MALE', 3800.0), ('Gentoo', 'MALE', 5800.0), ('Chinstrap', 'MALE', 4100.0), ('Adlie', 'MALE', 3975.0), ('Gentoo', 'MALE', 5400.0), ('Chinstrap', 'MALE', 4800.0), ('Chinstrap', 'MALE', 3950.0), ('Gentoo', 'MALE', 5250.0), ('Gentoo', 'MALE', 4925.0), ('Adlie', 'MALE', 3950.0), ('Chinstrap', 'MALE', 3800.0), ('Chinstrap', 'MALE', 4050.0), ('Adlie', 'MALE', 3650.0)]

# Iterate over the weight_log entries
for species, sex, body_mass in weight_log:
    # Use the species as the key, and append the body_mass to it
    male_penguin_weights[species].append(body_mass)

print(male_penguin_weights)
print(list(male_penguin_weights.items())[:2])

# Print the first 2 items of the male_penguin_weights dictionary
# print(male_penguin_weights.items()[:2])
```
