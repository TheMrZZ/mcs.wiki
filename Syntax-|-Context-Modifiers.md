# Context Modifiers (/execute)
## Overview
Arguably, the most important function in Minecraft is `/execute`. It allows you to change the context of a command's execution, and to put conditions on it.

The importance of this command led MCS create a new syntax to support context modification.

## Syntax
Context Modifiers can change the execution context of a block of commands. You directly write the modifiers `as`, `at`, `if`, `unless` etc... followed by their arguments. Then, you write a new indented block of code.

Let's take an example. If you want to execute a function as a random player:
```python
def main():
    as @r:
        /say I'm a random player!
```

Executing the `main()` function will make a random player say "I'm a random player!". You can write multiple commands after a context modifier, and you can even write classical code:
```python
number_of_chosen_player = score 0 # Anonymous score initialized at 0

def main():
    as @r:
        /say I'm a random player!
        if number_of_chosen_player < 10:
            /say I've been chosen!
            number_of_chosen_player += 1
```

The first 10 people targeted by the `as @r` modifier will say both "I'm a random player!" and "I've been chosen !", while the following players will only say "I'm a random player!".

## Chaining
You can chain multiple modifiers, **but you cannot chain a modifier with a classical `if`, `else`, `while` or `for`.

Let's see an example of chaining modifiers:
```py
def main():
    as @r at @s if block ~ ~-1 ~ minecraft:dirt:
        /say I'm on a dirt block, let's replace it!
        /setblock ~ ~-1 ~ minecraft:diamond_block
```

Let's see **an incorrect** example:
```py
def main():
    condition = True

    # IMPOSSIBLE
    if condition as @r:
        pass 
    
    # IMPOSSIBLE TOO
    as @r if condition:
        pass
```

**Note**: as a side-effect of this limitation, you **cannot** chain a score test and a context modifier. For example, the following example is incorrect:
```py
number_of_function_calls = score 0 # Arbitrary score

def main():
    number_of_function_calls += 1
    
    # IMPOSSIBLE
    as @r if number_of_function_calls < 10:
        /say I've been chosen!
```

You'll have to split the condition in two:
```py
# ...
    as @r:
        if number_of_function_calls < 10:
            /say I've been chosen!
```

## Note
Context modifiers work with all Python's keywords. This means that all modifiers are hard-coded in MCS compiler. If a snapshot adds a new `/execute` subcommand, it won't be instantly added to MCS. You can create an issue on Github to ask for the addition of this new modifier.

## A few examples
Let's look at a few context modifier examples:
```py
# Makes a random player face a sheep
def face_a_sheep():
    as @r at @s facing @e[type=sheep,limit=1,sort=nearest]:
        /tp @s ~ ~ ~ ~ ~
```

***
[↩ Previous Page - Special Variables](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Special-variables) 