# Syntax - The Basics

## Table of Content
* [Overview](#overview)
* [Commands](#commands)
* [Variables](#variables)
  + [Static variables](#static-variables)
  + [Dynamic variables](#dynamic-variables)

## Overview

The MCS language has a Python-like syntax. Mainly:
* Blocks are separated based on their indentation, and always follow a colon.
* Functions are defined the same way: they use the `def` keyword, take parameters and can return a value with the `return` keyword.
* Flow-control keywords are the same: `if`, `elif`, `else`, `while` and `for` loops are the same.

However, there are some differences:
* Beginning an expression with a forward slash `/` will create a Minecraft command.
* Variables declaration is slightly different. 
* You can't write all your code outside of functions. Only constant variables assignment is allowed there.
* `if` keyword has multiple uses. It can be used as the classical Python keyword, but can refer to the Minecraft `execute if` keyword.
* There are more keywords, all related to the `/execute` function : `as`, `at`, `if`, `unless`, `rotated`, `positioned`, `align`... These keywords can chain: `as @a if @s: /say hello!`.

## Commands
In MCS, you can directly write commands by starting an expression with a forward slash `/`:
```python
def main():
    /say Hello!
    /give @a dirt 64
    /tp @a 0 0 0
    /tellraw @a [{"text":"abc"}]
```
Will result in the following Minecraft function:
```mcfunction
##########################
# Function datapack:main #
##########################
say Hello!
give @a dirt 64
tp @a 0 0 0
tellraw @a [{"text":"abc"}]
```

## Variables
MCS variables are divided in two categories: static and dynamic variables. Both of them can be created and assigned outside of a function. However, variables declared outside of a function are **constants**: their values can't be changed.

### Static variables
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

### Dynamic variables
MCS has a concept of **dynamic variables**, which currently can take two forms: a score or an entity variable. They are evaluated **at runtime**, which means when the function is actually called in Minecraft.

#### Score variables
Score variables are referencing a particular objective. They are a much easier way to manipulate scoreboard's values. You can use them to get or change values, make complex operations etc... In a clearer and simpler way.

Score variables are declared with the keyword `score`, followed by an [objective's criterion](https://minecraft.gamepedia.com/Scoreboard#Objectives), and a potential display name:
```python
# Keeps track of the number of right clicks made by a player
right_click = score minecraft.used:minecraft.carrot_on_a_stick
kill_death_ratio = score dummy
number_of_deaths = score deathCount 'Number of deaths !'
number_of_kills = score playerKillCount 'Number of kills !'
```
These variables will be added in a Minecraft function, which will automatically create the objectives when the user starts a world, or reload the datapack.

To check a player's score, just add the selector in square brackets right after the score: `right_click[@s]`, `right_click[@r]`, `right_click['TheMrZZ']`, `right_click[@a[name='TheMrZZ',limit=1]]`.

You can act on a score value with classical Python's operator:
```python
def calculate_kd():
    # Kill/Death ratio is the number of kills divided by the sum of kills and deaths. 1 kill 1 death = 0.5 K/D ratio.
    execute as @a:
        kill_death_ratio[@s] = 100 * number_of_kills[@s] / (number_of_kills[@s] + number_of_deaths[@s])
```

Finally, you could
#### Entity variables    
```

They are declared this way:
```mcfunction
# Score variables
right_click = score minecraft.
```