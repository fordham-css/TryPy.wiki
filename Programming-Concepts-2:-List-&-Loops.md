### Lists

Lists are the way to store a collection of variables in Python. If you've used an array in C++, lists work very much the same way. They are 0-indexed, meaning the first element in the list is referred to by the [0] position in the list. They are initialized using the `[]` operator, and can be either assigned empty or populated with elements. They can store a variety of data types at once, meaning you can store string, integers, and other objects in the same list just fine.

```python
>>> myList = []  # Start with an empty list
>>> len(myList)  ## Returns the number of elements in the list
0
>>> myList = ['apple', 'banana', 'orange']  # Start with a populated list
>>> len(myList)
3
>>> # Careful! Not the first element in the list, but the element at position 1
>>> print(myList[1])
banana
>>> print(myList[0])
apple
```
