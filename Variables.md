# Variables
MCS variables are divided in two categories: static and dynamic variables. Both of them can be created and assigned outside of a function. However, variables declared outside of a function are **constants**: their values can't be changed.

## Table of Content
* [Static variables](#static-variables)
* [Dynamic variables](#dynamic-variables)
  + [Score variables](#score-variables)
  + [Entity variables](#entity-variables)

## Static variables
Static variables are classical Python variables. They take a value, and will be evaluated **at compile time**. For example, the following script:
```python
def main():
    test = 0
    while test < 5:
        test += 1
        print('Hello!')
        /say Hello!
```
Will result in:
```mcfunction
##########################
# Function datapack:main #
##########################
say Hello!
say Hello!
say Hello!
say Hello!
say Hello!
```
Static variables act like Python variables. If you replaced `/say Hello!` by `print('Hello!')`, and run the previous code in a Python interpreter, it would print 5 times 'Hello!' in the Python console. Here, the same is happening, except that it doesn't print a string: it writes the command in the Minecraft function.

## Dynamic variables
MCS has a concept of **dynamic variables**, which currently can take two forms: a score or an entity variable. They are evaluated **at runtime**, which means when the function is actually called in Minecraft.

They are very light and powerful, but are unusual, since this concept does not exist in a classical programming language - or in Minecraft. Learn everything about them here:
* [Score variables](https://github.com/TheMrZZ/mcs/wiki/Score-variables)
* [Entity variables](https://github.com/TheMrZZ/mcs/wiki/Entity-variables)

***
[↩ Previous Page - Commands](https://github.com/TheMrZZ/mcs/wiki/Commands) 

[↪ Next Page - Score variables](https://github.com/TheMrZZ/mcs/wiki/Score-variables) 