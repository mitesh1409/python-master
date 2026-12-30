# Modules

## Summary

In this lesson, we explore Python modules, a key part of the Python ecosystem that allows you to reuse code. Modules are scripts with a .py extension containing functions and attributes. We'll focus on two popular modules: `os` and `string`.

* **`os` Module:** Interacts with the operating system.
    * `os.getcwd()`: Retrieves the current working directory.
    * `os.chdir(path)`: Changes the current directory.
    * `os.environ`: Accesses environment variables.

* **`string` Module:** Simplifies text processing.
    * `ascii_lowercase`: Returns all lowercase letters.
    * `digits`: Provides numbers 0-9.
    * `punctuation`: Lists special characters.

```python
import os

# Get current working directory
work_dir = os.getcwd()
print("Current Directory:", work_dir)

# Change directory
os.chdir('/new/path')
print("New Directory:", os.getcwd())
```

Use these modules to streamline your coding tasks!
