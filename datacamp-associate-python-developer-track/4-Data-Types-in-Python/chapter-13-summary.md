# namedtuple

## Summary

In this lesson, you'll explore how to use Python's `namedtuple` from the `collections` module to handle data more efficiently than with dictionaries. Namedtuples provide a way to give names to each position in a tuple, making your code clearer and more readable without the overhead of a dictionary or a Pandas dataframe.

Key Points:

* Understand the use of `namedtuple` for structured data.
* Learn to define and create `namedtuples`.
* Access fields using attributes for clearer code.

Example Code:

```python
from collections import namedtuple

Eatery = namedtuple('Eatery', ['name', 'park_id', 'location'])
nyc_eateries = [Eatery('Central Park Cafe', 101, 'Central Park'), Eatery('Riverside Deli', 102, 'Riverside Park')]

print(nyc_eateries[0].name, nyc_eateries[0].park_id, nyc_eateries[0].location)
```

Practice by creating your own namedtuples and accessing their fields.

---

**Creating namedtuples for storing data**  

Often times when working with data, you will use a dictionary just so you can use key names to make reading the code and accessing the data easier to understand. Python has another container called a `namedtuple` that is a tuple, but has names for each position of the tuple. You create one by passing a name for the tuple type and a list of field names.

For example, `Cookie = namedtuple("Cookie", ['name', 'quantity'])` will create a container, and you can create new ones of the type using `Cookie('chocolate chip', 1)` where you can access the name using the `name` attribute, and then get the quantity using the `quantity` attribute.

In this exercise, you're going to restructure the penguin weight log data you've been working with into namedtuples for more descriptive code.

```python
# Import namedtuple from collections
from collections import namedtuple

weight_log = [('Gentoo', 'MALE', 5500.0), ('Chinstrap', 'MALE', 4300.0), ('Adlie', 'MALE', 3800.0), ('Gentoo', 'MALE', 5800.0), ('Chinstrap', 'MALE', 4100.0), ('Adlie', 'MALE', 3975.0), ('Gentoo', 'MALE', 5400.0), ('Chinstrap', 'MALE', 4800.0), ('Chinstrap', 'FEMALE', 3800.0), ('Adlie', 'FEMALE', 3450.0), ('Chinstrap', 'MALE', 3950.0), ('Gentoo', 'MALE', 5250.0), ('Gentoo', 'FEMALE', 4300.0), ('Gentoo', 'MALE', 4925.0), ('Adlie', 'FEMALE', 3550.0), ('Adlie', 'MALE', 3950.0), ('Chinstrap', 'MALE', 3800.0), ('Chinstrap', 'MALE', 4050.0), ('Adlie', 'MALE', 3650.0), ('Adlie', 'FEMALE', 3175.0)]

# Create the namedtuple: SpeciesDetails
SpeciesDetails = namedtuple("SpeciesDetails", ['species', 'sex', 'body_mass'])

# Create the empty list: labeled_entries
labeled_entries = []

# Iterate over the weight_log entries
for species, sex, body_mass in weight_log:
    # Append a new SpeciesDetails namedtuple instance for each entry to labeled_entries
    labeled_entries.append(SpeciesDetails(species, sex, body_mass))

print(labeled_entries[:5])
```

---

**Leveraging attributes on namedtuples**  

Once you have a namedtuple, you can write more expressive code that is easier to understand. Remember, you can access the elements in the tuple by their name as an attribute. For example, you can access the species of the namedtuples in the previous exercise using the `.species` attribute.

Here, you'll use the tuples you made in the previous exercise to see how this works.

```python
# Iterate over the first twenty entries in labeled_entries
for entry in labeled_entries[:20]:
    # if the entry's species equals Chinstrap
    if entry.species == "Chinstrap":
      # Print each entry's sex and body_mass seperated by a colon
      print(f'{entry.sex}:{entry.body_mass}')
```
