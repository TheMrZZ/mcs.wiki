# Syntax - Functions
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

To learn more about statements, visit the following links:
- [[Logical Statements | Logical-Statements]]
- [[Commands | Commands]]
- [Parameters](#Parameters)
- [Return values](#Returning-Values)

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

## Parameters
Functions can take several parameters. Those parameters are either [static variables](https://github.com/TheMrZZ/mcs/wiki/Variables#static-variables), [entity variables](https://github.com/TheMrZZ/mcs/wiki/Entity-variables) or [player's scores](https://github.com/TheMrZZ/mcs/wiki/Score-variables).

You should learn about [Commands](https://github.com/TheMrZZ/mcs/wiki/Commands) and [Variables](https://github.com/TheMrZZ/mcs/wiki/Variables) before reading this section.

### Overview
Parameters can be used to change a function's behavior, without writing a new function. They are really useful in all kind of situations. 

To declare parameters, just add their names between the parenthesis of a function's definition:
```python
def say_my_name(name):
    /say I am $name

def say_something(name, message):
    /say $name wanted to say the following message: $message.

def main():
    say_my_name("_jeb")
    say_my_name("Dinnerbone")
    say_something("_jeb", "I am a genius.")
    say_something("Dinnerbone", "Hey, so am I!") 
```
Here, we have 2 functions with parameters:
- `say_my_name`, which takes 1 parameter `name`
- `say_something`, which takes 2 parameters, `name` and `message`.

If you run the `main` function, it will say (in order):
- "I am _jeb"
- "I am Dinnerbone"
- "_jeb wanted to say the following message: I am a genius."
- "Dinnerbone wanted to say the following message: Hey, so am I!"

As you can see, we get different outputs by calling the same function, with different parameters.

### Static parameters
Static parameters behave **exactly** like [[static variables | Variables#static-variables]]. They are evaluated at **build time**, and can take directly any value accepted for a static variable.

For example, in the following example, `main_1` and `main_2` do exactly the same thing:
```python
def say(message):
    /say $message

def main_1():
    message = "It's a simple message"
    say(message)

def main_2():
    say("It's a simple message")
```

### Dynamic parameters
Dynamic parameters behave **slightly differently** than dynamic variables. Here are the differences.

#### Entity variables
Entities are **tagged** when passed as parameters. This means that, in a function, the entity parameter will **always target the same entities**. Let's take the following example:
```python
def print_random_player(player):
    as player:
        /say Hello!
    as player:
        /say Hello!

def main():
    print_random_player(@r)
```
Let's say 2 players are connected, Dinnerbone and jeb_. Running the `main` function can only have 2 different outputs:
- `<Dinnerbone> Hello!` two times
- `<jeb_> Hello!` two times

You can see that the `player` parameter will target the same entity, two times in a row. This is vastly different from the example shown in [Entity variables](https://github.com/TheMrZZ/mcs/wiki/Entity-variables#selectors-evaluation).

#### Score variables
You can use a **specific** score as a parameter, but you can't use a whole score. For example:
```python
kills = score kills playerKillCount

# A random function with one parameter
def random_function(parameter):
    pass

# That's correct
def correct():
    kills['jeb_'] = 0
    random_function(kills['jeb_'])

# That's NOT correct.
def incorrect():
    random_function(kills)
```

The score will be passed **by copy** to the function. This means that changing the score in the called function **will not** change the score in the original function:
```python
def set_to_one(player_kills):
    player_kills = 1
    if player_kills == 1:
         /say [set_to_one]: player_kills is equal to 1.

kills = score kills playerKillCount
def main():
    kills['Searge'] = 0
    set_to_one(kills['Searge'])
    
    if kills['Searge'] == 0:
        /say [main]: kills['Searge'] is equal to ZERO

    if kills['Searge'] == 1:
        /say [main]: kills['Searge'] is equal to ONE
```
Running the `main` function will display the following messages:

> `[set_to_one]: player_kills is equal to 1`

> `[main]: kills['Searge'] is equal to ZERO`

This behavior is easy to understand. The score `kills` for the player `Searge` is first evaluated to 0, then this zero is passed to the function. The function doesn't know this zero represents the kills of Searge, so when setting it to 1, this does not change the `kills` score of `Searge`.

## Returning Values
### Overview
In MCS, functions can return a value. You can return the same values a parameter can take: static variables, tagged entities, or specific scores.

### Syntax
To return a value, use the `return` keyword, followed by the value you want to return.

```python
kills = score kills playerKillCount
deaths = score deaths deathCount

def get_kd_ratio(player_kills, player_deaths):
    # This function returns the Kill/Death Ratio (K/D Ratio) of a player, in percentage
    # K/D is equal to number of kills divided by number of deaths + number of kills.
    # For example, 4 kills and 2 deaths = 4 / (4 + 2) = 4 / 6 = 2/3 = 66% K/D ratio
    return 100 * player_kills / (player_kills + player_deaths)

def main():
    searge_kd_ratio = get_kd_ratio(kills['Searge'], deaths['Searge'])
```

In this example, the `searge_kd_ratio` will hold Searge's K/D ratio in percentage.

***
[↩ Previous Page - Basics](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Basics) 

[↪ Next Page - Function Tags](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Function-tags) 