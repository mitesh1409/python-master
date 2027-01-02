# Dataclasses

## Summary

In this lesson, you'll explore the power of Python dataclasses, a versatile way to handle complex data. Think of them as enhanced namedtuples with added benefits.

* Set default values for fields
* Convert to dictionaries or tuples with `asdict()` and `astuple()`
* Create custom properties using `@property`
* Make immutable instances with `frozen=True`

Here's a quick example:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Cookie:
    name: str
    quantity: int = 0
    cost: float = 0.0

    @property
    def value_of_goods(self):
        return self.cost * self.quantity

cookie = Cookie(name="Peanut", quantity=10, cost=1.5)
print(cookie.value_of_goods)
```

Dive into the full potential of dataclasses and enhance your coding skills!

---

## Additional Notes

**Creating a dataclass**  

Dataclasses can provide even richer ways of storing and working with data. Previously we used a namedtuple on weight log entries to make a nice easy to use data structure. In this code, we're going to use a dataclass to do the same thing, but add a custom property to return the body mass to flipper length ratio. Dataclasses start with a collection of fields and their types. Then you define any properties, which are functions on the dataclass that operate on itself to return additional information about the data. For example, a person dataclass might have a property that calculates someone's current age based on their birthday and the current date.

```python
# Import dataclass
from dataclasses import dataclass

@dataclass
class WeightEntry:
    # Define the fields on the class
    species: str
    body_mass: int
    flipper_length: int
    sex: str

    # Define a property that returns the body_mass / flipper_length
    @property
    def mass_to_flipper_length_ratio(self):
        return self.body_mass / self.flipper_length
```

Using dataclasses  

Let's put our `WeightEntry` dataclass we created in the prior exercise to use. We'll create an instance of the `WeightEntry` for each entry in the `weight_log` and then use the `mass_to_flipper_length_ratio` property we added to perform the calculation.

```python
# Create the empty list: labeled_entries
labeled_entries = []

weight_log = [('Gentoo', 230.0, 5500.0, 'MALE'), ('Gentoo', 229.0, 5800.0, 'MALE'), ('Gentoo', 225.0, 5400.0, 'MALE'), ('Gentoo', 219.0, 5250.0, 'MALE'), ('Gentoo', 210.0, 4300.0, 'FEMALE'), ('Gentoo', 216.0, 4925.0, 'MALE')]

# Iterate over the weight_log entries
for species, flipper_length, body_mass, sex in weight_log:
    # Append a new WeightEntry instance to labeled_entries
    labeled_entries.append(WeightEntry(species, flipper_length, body_mass, sex))

# Print a list of the first 5 mass_to_flipper_length_ratio values
print([entry.mass_to_flipper_length_ratio for entry in labeled_entries[:5]])
```
