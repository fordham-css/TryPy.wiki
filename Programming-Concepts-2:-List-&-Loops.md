## Lists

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

To change the value stored in a list index, you can assign the index of the list to a new value. To add another element to the list, you can use the `append` built in method for strings. This will add the element to the end of the list. If you want to put the element in a different position, you can use the `insert` built in to specify an index to put the new element in:

```python
>>> # From example list above
>>> myList[0] = 'grapes'
>>> myList
['grapes', 'banana', 2]
>>> myList[2] += 1
>>> myList
['grapes', 'banana', 3]
>>> myList.append('kiwi')  # Will assign to index 4
>>> len(myList)
4
>>> myList
['grapes', 'banana', 3, 'kiwi']
>>> # insert 'strawberries' into index 1
>>> # slide every element one index higher 
>>> myList.insert(1, 'strawberries')
['grapes', 'strawberries', 'banana', 3, 'kiwi']
```

Beyond specifying a specific index in a list, you can "slice" the list by passing a range of values:

```python
>>> dopeList = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
>>> dopeList[3]
3
>>> # Return elements from index 3 inclusive to index 6 exclusive
>>> dopeList[3:6]
[3, 4, 5]
>>> # Return elements from index 0 inclusive to index 4 exclusive
>>> dopeList[:4]
[0, 1, 2, 3]
>>> # Returns elements from index 2 inclusive to the end of the list
[2, 3, 4, 5, 6, 7, 8, 9]
>>> # Returns whole list
>>> dopeList[:]
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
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
>>> # From example list above
>>> del list3[3]
>>> list3
['My', 'name', 'is']
>>> del list3[3]  # No more element in this index!
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list assignment index out of range
```

If you want to remove a value from the list, but you don't know the index of the value, you can use the built in `remove` method lists have. Note that `remove` will raise a `ValueError` if the value is not found:

```python
>>> newList = ['socks', 'mittens', 'hat', 'gloves', 'shorts']
>>> newList.remove('shorts')
>>> newList
['socks', 'mittens', 'hat', 'gloves']
>>> newList.remove('jacket')  # !!
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: list.remove(x): x not in list
```

If you want to check if an value is in a list, you can use the `in` built in to check if the value you pass it is present in the list:

```python
>>> admins = ['Nick', 'Fry', 'Morty']
>>> 'Nick' in admins
True
>>> 'Bender' in admins
False
>>> 'Hacker' not in admins
True  # hopefuly...
``` 

## Loops
Loops make programming fun! Instead of tediously typing out a number of commands in sequence, you can write a loop that will execute the block of code it contains an arbitrary number of times. The two main loops used in programming are `while` and `for` loops. They act in a similar manner, but the way they are controlled differs slightly. Each loop is appropriate for different types of work.

### While
`while` loops will execute a block of code if a conditional is true, and will continue to execute until the conditional is false. This can be thought of as a "conditional loop", an `if` statement that will continue to execute so long as the statement evaluates to true:

```python
>>> i = 0
>>> while i < 10:
....    print('i: ' + str(i))
....    i += 1
i: 0
i: 1
i: 2
i: 3
i: 4
i: 5
i: 6
i: 7
i: 8
i: 9
>>> # Once i == 10, conditional is no longer true
>>> # Loop will not execute and program execution continues
```

A common design pattern is to set a boolean variable to control the loop. This is known as a "flag", and is set to true before the loop is executed to ensure the loop is run the first time. The body of the loop contains logic to set the flag to false if some condition is met. In this way the flag is switched, the loop is no longer executed, and we go on our way:

```python
>>> flag = True
>>> while flag:
....    option = raw_input('Please select an option, or enter break to exit: ')
....    option = option.lower()
....    if option == 'foo':
....        # Do something here
....    elif option == 'bar':
....        # Do some other stuff here
....    elif option == 'break':
....        flag = False  # Loop will not be executed again
....    else:
....        print('Enter a valid input')
```

This can be useful for checking user input from the command line, to ensure a proper value is entered. For example, assume you have a prompt that asks the user to enter in a weekend day:

```python
>>> weekends = ['saturday', 'sunday']
>>> day = raw_input('What day of the weekend works for you? ') 
>>> while day.lower() not in weekends:
....    day = raw_input("That's not a day of the weekend. Try again: ") 
```

Be warned! Your while loop will continue as long as the conditional is true, so if the conditional is never evaluated to false the loop will never end, causing an infinite loop:

```python
>>> while True:  # Will never get set to False; infinite loop!
....    print("Help! I'm trapped in a while loop!")
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
Help! I'm trapped in a while loop!
# ...
# You get the idea
```
 
### For
`for` loops also execute a block of code an arbitrary amount of times, but with a slight difference. These kinds of loops are given a range of values and loop over them. Each time the block executes, the next value in the range is used in the block. This process is known as "iteration", where you iterate over a range of elements:

```python
>>> # `range` returns a list of numbers, which is what
>>> # we will iterate over. Like index splicing, we
>>> # pass it an inclusive start value and an exclusive
>>> # stop value
>>> for i in range(0, 10):
....    print(i)
0
1
2
3
4
5
6
7
8
9
```

Many data structures in Python have built in iterators that allow you to loop over them. For example, to iterate over the contents of a list:

```python
>>> names = ['Sarah', 'Abbie', 'Lisa', 'Jane']
>>> # The loop starts with the first element in the
>>> # list as the context variable `name`. On the next
>>> # iteration the next element from the list is used,
>>> # and so on...
>>> for name in names:
....    print('Hi ' + name + ' !')
Hi Sarah!
Hi Abbie!
Hi Lisa!
Hi Jane!
```

