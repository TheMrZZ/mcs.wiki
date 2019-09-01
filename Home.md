# MCS - Minecraft Script
[↪ Next Page - Getting Started](https://github.com/TheMrZZ/mcs/wiki/Getting-Started)

MCS - shorthand for "Minecraft Script" - is a new language, aimed to easily create powerful Minecraft Datapacks. MCS is both a language and a compiler. The compiler transform your scripts into a fully-fledged datapack.

### Values
The core values of the language are:
* **Simplicity**: MCS is easy to understand, for anyone already knowing Minecraft commands.
* **Readability**: MCS is based on Python's syntax, a language widely praised for its readability, and accessibility toward beginners.
* **Maintainability**: MCS different features were thought around best practices. They allow you to write [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) code, with a clear structure and a better file organization.
* **Speed**: A MCS script is way faster to write than Minecraft functions. You can reuse most parts of your code, and convenient features allow developers to code at a fast pace.

### A small example
Here is a small example, showing the strength of MCS.

MCS:
```python
# Keeps the number of players' right clicks (on a carrot on a stick).
right_click = score minecraft.used:minecraft.carrot_on_a_stick

@minecraft:tick
def main():
    # This function runs each tick
    as @a if right_click[@s] > 0:
        /say Hello! I'm right clicking.
        right_click[@s] = 0
```

Result:
```python
#----------------------------------------#
# File datapack/tags/functions/tick.json #
#----------------------------------------#
{
    "values": [
        "datapack:main"
    ]
}

#----------------------------------------#
# File datapack/tags/functions/load.json #
#----------------------------------------#
{
    "values": [
        "datapack:load"
    ]
}

#------------------------#
# Function datapack:load #
#------------------------#
# Keeps the number of players right clicks on a carrot on a stick.
scoreboard objectives add right_click minecraft.used:minecraft.carrot_on_a_stick

#------------------------#
# Function datapack:main #
#------------------------#
# This function runs each tick
execute as @a if score @s right_click matches 1.. run function datapack:main_as1

#----------------------------#
# Function datapack:main_as1 #
#----------------------------#
say Hello! I'm right clicking.
scoreboard players set @s right_click 0
```

If you want to try MCS, go to our [Getting Started](https://github.com/TheMrZZ/mcs/wiki/Getting-Started) page.

***

[↪ Next Page - Getting Started](https://github.com/TheMrZZ/mcs/wiki/Getting-Started)