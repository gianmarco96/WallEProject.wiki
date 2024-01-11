## __name__ module

In Python, `__name__` is a special built-in variable that is used to determine if the Python script is being run as the main program or if it is being imported as a module into another script. When a Python script is executed, the `__name__` variable is set to `"__main__"` if the script is the main program being run. If the script is being imported as a module into another script, then `__name__` is set to the name of the module.

Here's a common usage pattern:

```python
if __name__ == "__main__":
    # Code to be executed when the script is run as the main program
    # This block won't be executed if the script is imported as a module
```

This pattern is often used to include code that should only run when the script is executed directly, not when it's imported as a module. It allows you to have reusable modules that can be imported into other scripts without executing the code in the module unless explicitly intended.

For example:

```python
# module.py
def some_function():
    print("This function can be used in other scripts.")

if __name__ == "__main__":
    # Code that only runs when this script is executed directly
    print("This won't run if the script is imported.")
```

In another script:

```python
# main_program.py
import module

module.some_function()  # This will run the function in module.py
```

In this example, the code under `if __name__ == "__main__":` in `module.py` won't be executed when it's imported into `main_program.py`.