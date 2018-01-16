### Lists

Lists are the way to store a collection of variables in Python. If you've used an array in C++, lists work very much the same way. They are 0-indexed, meaning the first element in the list is referred to by the [0] position in the list. They are initialized using the `[]` operator, and can be either assigned empty or populated with elements. They can store a variety of data types at once, meaning you can store string, integers, and other objects in the same list just fine.

```python
>>> myList = []  # Start with an empty list
>>> len(myList)  ## Returns the number of elements in the list
0
>>> myList = ['apple', 'banana', 2]  # Start with a populated list
>>> len(myList)
3
>>> # Careful! Not the first element in the list, but the element at position 1
>>> print(myList[1])
banana
>>> print(myList[0])
apple
```

You can join two lists together with the `+` operator like so:

```python
>>> list1 = ['My', 'name', 'is']
>>> list2 = ['Kevin']
>>> list3 = list1 + list2
>>> list3
['My', 'name', 'is', 'Kevin']
```

You can remove elements from the list using the `del` keyword, if you know the index of the element. Note that if you try to delete an index with no value, an `IndexError` is raised:

```python
>>> del list3[3]  # From example list above
>>> list3
['My', 'name', 'is']
>>> del list3[3]  # No more element in this index!
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list assignment index out of range
```

