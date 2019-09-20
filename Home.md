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

In this situation, we want to check every tick if a player killed another player. We'll create a `kills` scoreboard objective for this purpose. If he killed somone, we want him to say "Hello! I just killed someone.", then we want to reset his `kills` score back to 0.

**MCS**:
```python
# Keeps the number of players' kills
kills = score kills playerKillCount 'Number of kills'

@minecraft:tick # This allows the function "main" to run every tick
def main():     # We create a function named "main"
    # This executes the next lines as all players with a number of kills greater than 0
    as @a[kills > 0]:
        /say Hello! I just killed someone.  # Make the player say something
        kills[@s] = 0                       # Reset current entity's "kills" to 0
```

**Result**:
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
# Keeps the number of players' kills
scoreboard objectives add kills playerKillCount

#------------------------#
# Function datapack:main #
#------------------------#
# We create a function named "main"

# This executes the next lines as all players with a number of kills greater than 0
execute as @a if score @s kills matches 1.. run function datapack:main_as1

#----------------------------#
# Function datapack:main_as1 #
#----------------------------#
# Make the player say something
say Hello! I just killed someone.

# Reset current entity's "kills" to 0
scoreboard players set @s kills 0
```

If you want to try MCS, go to our [Getting Started](https://github.com/TheMrZZ/mcs/wiki/Getting-Started) page.

***

[↪ Next Page - Getting Started](https://github.com/TheMrZZ/mcs/wiki/Getting-Started)