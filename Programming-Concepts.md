This page will cover the various programming principles in each tutorial a bit more in depth. This is aimed for people with no experience in programming at all, and are learning Python as their first programming language. If you have experience with some basic programming syntax (loops, variables, functions, etc.) this might be a review for you, but if you need a quick reference for Python syntax you can refer to this guide.


## 1. Variables & Conditionals
### Variables
Variables are the way you store data in a program. They are referenced by a name and can be used to store various types of data. You can store integers (1, 47, -2), floating point numbers (0.25421, 68.21, -97.21123), strings ('John', 'apple', 'word'), and Boolean Values (True and False). Throughout the execution of your program, these values can change values AND types, meaning a variable can hold a string at one point in the code and later be used to hold an integer.


Declaring variables is easy in Python. Simply use the '=' operator to assign a name to a value.

```python
>>> x = 5
>>> print x  
5
>>> x = 'John'
>>> print('Hello {}!'.format(x))  
Hello John!
>>>
```
You can typecast a variable to force it to be an arbitrary type. Be warned this will raise a ValueError if the variable type is not able to be cast.  
```python
>>> x = '5'
>>> type(x)
<type 'str'>
>>> x = int(x)
>>> type(x)
<type 'int'>
>>> name = 'John'
>>> name = int(name)  # Can't convert a literal string to an int!
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: invalid literal for int() with base 10: 'John'
>>>
```
### Conditionals
Conditionals are the way you branch you program execution. You can set certain blocks of code to execute in certain cases and set flags to trigger certain blocks to execute. The basic idea behind conditionals is Boolean Logic, which consist of only two values: `True` & `False` (sometimes referred to as 1 and 0). A conditional expression that evaluates to True is executed, and one evaluated to False is not. You can chain operations together using three operands: 'and', 'or', and 'not'. Operations can include checks for equality (`==`), inequality (`!=`), differences (`>`; `<`; `>=`; `<=`), presence in a data structure (`is in`; `is not in`), and Boolean value (`True`/`False`). Operators are evaluated in order from `not` to `and` to `or`.

#### Not
Simple as the name implies, 'not' negates the value of the Boolean variable, flipping it from True to False and vice versa. You can use the `not` operator to negate a value, and the `!=` in a conditional


```python
>>> flag = True
>>> if flag:  # Will execute, as flag is set to True
...     print('flag is True')
...
flag is True
>>> flag = not flag  # flag = False 
>>> if not flag:  # !flag = !False = True
...     print('Got here!')
...
Got here!
>>>
```
#### And
And requires both operands to be True for the expression to be true. Same as `not`, you can use the `and` operator to evaluate if multiple operands are all `True`. As many operands you pass, ALL must be true for an `and` operator to evaluate to `True`.


```python
>>> flag1 = True
>>> flag2 = True
>>> if flag1 and flag2:  # True and True -> True
...     print('Made it!')
...
Made it!
>>> flag2 = False
>>> if flag1 and flag2:  # True and False -> False
...     print('Won't do anything...')
...
>>> 
```
#### Or
`or` works much like `and`, but only requires one of the values to be `True` for the expression to be `True`. 

```python
>>> flag1 = True
>>> flag2 = False
>>> if flag1 or flag2:  # True or False -> True
...     print('Still got here!')
...
Still got here!
>>>
```

#### Equality Operations
Just like in your elementary math classes, equality operators work quite similarly in programming

```python
>>> x = 5
>>> if x > 2:
...     print('x is greater than 2')
...
x is greater than 2
>>> if x < 10:
...     print('x is less than 10')
...
x is less than 10
>>> if x == 5:
...     print('x equals 5')
...
x equals 5
>>> if x != 7:
...     print('x does not equal 7')
...
x does not equal 7
>>>
```

## 2. Lists & Loops
### Lists

Lists are the way to store a collection of variables in Python. If you've used an array in C++, lists work very much the same way. They are 0-indexed, meaning the first element in the list is referred to by the [0] position in the list. They are initialized using the `[]` operator, and have many built in functions that can help you shuttle data around your program.

```python
>>> myList = []
>>> myList.append(1)  # Will add 1 to the end of the list
>>> print myList
[1]
>>> mylist.insert(0, 10)  # Will insert 10 into the 0-position in the list
>>> print myList
[10, 1]
```

 