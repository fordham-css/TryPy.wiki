Functions are used to specify a block of code to by a function name, which can they be used at other points in the program to execute the code defined in the function. Functions are a way to reuse the same chunk of code over and over again, which makes for fewer lines of code and an easier to read program. Functions can also take in parameters, which are values used in the context of the function. In this way a programmer can easily alter the behavior of the function using and allow for the function to operate on variables stored in program memory. Let's look at a simple example:

```python
>>> def add(num1, num2):
....    """Return the sum of two numbers"""
....    return num1 + num2
....
>>>
```

The first line defines a function named `add`, which accepts two parameters: `num1` and `num2`. The second line is referred to as a docstring, a comment explaining the behavior of the function. Docstrings are a way of documenting how code works, so future work on the same code is (relatively) painless.

You can call a function by writing `<func_name>(param1, param2, ...)`. In our case, our function name is `and`, and it takes two parameters. So we would call it by writing `add(<param1>, <param2>)`. `params` are the values we pass to the function.

The function `returns` the value of the two numbers added together, which exits the function and returns `2` to the point of the program where the function was called:

```python
>>> add(2, 2)
4
>>> # Can also take strings too!
>>> add("Hello ", " there!")
Hello there!
>>> x = 10
>>> y = 5
>>> # Store the return value from add in a variable
>>> # named sum
>>> sum = add(10, 5)
>>> print(sum)
15
```

Note that functions don't actually have to accept any arguments, or return anything. You can have a function that simply executes some commands and exits. In this case the function would technically return `None`, as shown:

```python
>>> def do_something_simple():
....    print('Doing something simple...')
....
>>> do_something_simple()
Doing something simple...
>>> ret_val = do_something_simple()
Doing something simple...
>>> type(ret_val)
None
```