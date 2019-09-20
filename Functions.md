# Functions
MCS functions are just like Python functions, with a little difference: they translate to `.mcfunction` files.

## Declaration
To declare a function, use the keyword `def`:
```python
def main():
    # This is the "main" function.
```
This code will create a Minecraft Function named `main`, doing nothing. Everything following a **`#`** is a comment, and will be added to the `.mcfunction` file.

You can create multiple functions in a single MCS file:
```python
def first_function():
    # This is the first function

def second_function():
    # This is the second function
```

## Statements
Inside functions, you can dot a lot of things:
* Write logical statements
* Write commands
* Comment lines
* Take parameters
* Return a value

Any command written in a function will be added to the `.mcfunction` file:
```python
def main():
    /say Inside the "main" function!
```
This code will result in the following `.mcfunction` file:
```mcfunction
##########################
## File main.mcfunction ##
##########################
say Inside the "main" function!
```

## Calling a function
In MCS, you can call functions from other functions:
```python
def main():
    /say Inside the "main" function!

def other_function():
    main()
```

This will result in the following files:
```mcfunction
##########################
## File main.mcfunction ##
##########################
say Inside the "main" function!

####################################
## File other_function.mcfunction ##
####################################
function datapack:main
```

## Empty function
Sometimes, you want to create a function that does nothing. Sadly, because of syntax limitations, you can't just create an empty function:
```python
def invalid():

def second_function():
    invalid()
```
This is **invalid**: the "main" function must have a body.

To create an empty function, you can either:
- Use a comment in the body
- Use the `pass` keyword, which does absolutely nothing, but makes the syntax valid

For example, the two following functions are empty but valid:
```python
def valid():
    pass

def valid_2():
    # This is valid!
```