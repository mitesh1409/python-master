# Using iterators to load large files into memory

## Summary

In this lesson, you'll explore how to handle large datasets efficiently using iterators. When dealing with data too large for memory, iterators can process data in manageable chunks. Here's a practical approach using pandas:

* Use `read_csv` with `chunksize` to load data in chunks.
* Iterate over each chunk with a for loop.
* Compute and store the sum of a specific column in each chunk.
* Aggregate results for a total sum.

Example code snippet:

```python
import pandas as pd

result = []
for chunk in pd.read_csv('large_file.csv', chunksize=1000):
    result.append(chunk['x'].sum())

total_sum = sum(result)
print(total_sum)
```

Iterators make handling large data seamless.

---

## Additional Notes

**Processing large amounts of Twitter data**  

Sometimes, the data we have to process reaches a size that is too much for a computer's memory to handle. This is a common problem faced by data scientists. A solution to this is to process an entire data source chunk by chunk, instead of a single go all at once.

In this exercise, you will do just that. You will process a large csv file 'tweets.csv' of Twitter data, working on it in chunks of 10 entries at a time.

The pandas package has been imported as `pd` and the file 'tweets.csv' is in your current directory for your use.

Be aware that this is real data from Twitter and as such there is always a risk that it may contain profanity or other offensive content (in this exercise, and any following exercises that also use real Twitter data).

Code example:  

```python
# Initialize an empty dictionary: counts_dict
counts_dict = {}

# Iterate over the file chunk by chunk
for chunk in pd.read_csv("tweets.csv", chunksize=10):

    # Iterate over the column in DataFrame
    for entry in chunk['lang']:
        if entry in counts_dict.keys():
            counts_dict[entry] += 1
        else:
            counts_dict[entry] = 1

# Print the populated dictionary
print(counts_dict)
```

---

**Extracting information for large amounts of Twitter data**  

Great job chunking out that file in the previous exercise. You now know how to deal with situations where you need to process a very large file and that's a very useful skill to have!

It's good to know how to process a file in smaller, more manageable chunks, but it can become very tedious having to write and rewrite the same code for the same task each time. In this exercise, you will be making your code more reusable by putting your work in the last exercise in a function definition.

The pandas package has been imported as `pd` and the file 'tweets.csv' is in your current directory for your use.

Code example:  

```python
# Define count_entries()
def count_entries(csv_file, chunk_size, colname):
    """Counts occurrences of values of a given column in the CSV file. Returns results in a dictionary format."""
    
    # Initialize an empty dictionary: counts_dict
    counts_dict = {}

    # Iterate over the file chunk by chunk
    for chunk in pd.read_csv(csv_file, chunksize=chunk_size):

        # Iterate over the column in DataFrame
        for entry in chunk[colname]:
            if entry in counts_dict.keys():
                counts_dict[entry] += 1
            else:
                counts_dict[entry] = 1

    # Return counts_dict
    return counts_dict

# Call count_entries(): result_counts
result_counts = count_entries("tweets.csv", 10, "lang")

# Print result_counts
print(result_counts)
```
