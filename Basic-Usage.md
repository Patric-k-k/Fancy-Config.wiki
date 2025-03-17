# Reading a value

There are many ways to use Fancy Config, but here is a basic example:

Example.py
```python
from fancy_config import read_data`
print(read_data("FOOD","./example.fconfig")) # Example usage of the function`
print(read_data("FNUM","./example.fconfig"))`
```
Example.fconfig
```
# This is a comment in the .fconfig format. This doesn't have to be this format, but in this example it is for clarity.
FOOD| What is your favorite food? <Pizza>
FNUM|INT| What is your favorite amount of food? <3.14159>
```