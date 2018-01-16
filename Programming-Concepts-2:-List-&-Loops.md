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