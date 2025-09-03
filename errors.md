# Python Errors & Debugging Cheat Sheet

| Topic                 | Common Error Messages / Issues                     | Debugging Suggestions / Steps to Fix                                                                 |
|-----------------------|--------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| **Numeric Operations**| `ZeroDivisionError`                               | 1. Check the denominator before division.<br>2. Add a condition to avoid dividing by zero.<br>3. Print variable values before dividing. |
|                       | `TypeError: unsupported operand type(s)`        | 1. Check variable types with `type()`. <br>2. Ensure you are not adding, subtracting, or multiplying incompatible types (e.g., string + int). |
|                       | OverflowError                                     | 1. Check if numbers are too large.<br>2. Consider using `math` module functions or `decimal` module. |
| **Strings**           | `IndexError: string index out of range`          | 1. Check the string length with `len()`. <br>2. Verify the index you are accessing exists.<br>3. Use negative indices carefully. |
|                       | `TypeError: 'int' object is not iterable`       | 1. Ensure you are looping over a string, list, or tuple, not a number.<br>2. Convert to string if needed. |
|                       | `AttributeError: 'str' object has no attribute ...` | 1. Check spelling and case of the string method.<br>2. Make sure it’s a string, not another type. |
| **Lists**             | `IndexError: list index out of range`            | 1. Check the length of the list with `len()`. <br>2. Verify the index you are accessing exists.<br>3. Remember negative indices count from the end. |
|                       | `TypeError: 'int' object is not iterable`       | 1. Ensure you are looping over a list, not a single number.<br>2. Wrap number in a list if needed. |
|                       | Logic issues (unexpected order/output)          | 1. Print the list before and after operations.<br>2. Check if methods like `.append()`, `.insert()`, `.remove()` are used correctly.<br>3. Ensure you are not modifying a list while iterating over it. |
| **Conditions**        | `SyntaxError: invalid syntax`                    | 1. Check colons `:` after `if`, `elif`, `else`. <br>2. Ensure proper indentation. |
|                       | Logic not working (unexpected output)           | 1. Print variable values before condition.<br>2. Check operator precedence and boolean logic (`and`, `or`, `not`). |
|                       | `NameError: name 'x' is not defined`           | 1. Make sure the variable exists and is defined before use.<br>2. Check for typos. |
| **Loops**             | `IndentationError`                               | 1. Ensure consistent indentation (spaces or tabs).<br>2. Loops must have a block of code indented under them. |
|                       | Infinite loop                                    | 1. Check your loop condition.<br>2. Ensure variables in condition are updated inside the loop.<br>3. Use print statements to track progress. |
|                       | `TypeError: 'int' object is not iterable`       | 1. Ensure you loop over a list, tuple, or string, not a single number.<br>2. Wrap number in a list if needed. |
| **Dictionaries**      | `KeyError`                                       | 1. Check the key exists before accessing.<br>2. Use `dict.get(key, default)` to avoid errors.<br>3. Print keys to debug. |
|                       | `TypeError: unhashable type: 'list'`           | 1. Only use immutable types (string, int, tuple) as dictionary keys.<br>2. Convert lists to tuples if needed. |
|                       | `AttributeError: 'dict' object has no attribute ...` | 1. Check if you are using a valid dictionary method (`.keys()`, `.values()`, `.items()`).<br>2. Ensure the variable is actually a dictionary. |
| **Functions**         | `TypeError: missing required positional argument` | 1. Check function signature.<br>2. Ensure all required arguments are provided.<br>3. Use default parameters if needed. |
|                       | `TypeError: too many positional arguments`      | 1. Check how many arguments you are passing.<br>2. Match function signature exactly. |
|                       | `NameError: name 'function_name' is not defined` | 1. Check if the function is defined before calling.<br>2. Ensure correct spelling and case.<br>3. Ensure the function is in scope (inside same file or imported). |
|                       | Logic errors                                     | 1. Print intermediate results.<br>2. Break down function into smaller steps.<br>3. Test with different inputs. |
