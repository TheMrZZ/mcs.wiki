# Syntax - Commands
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


[↩ Previous Page - Basics](https://github.com/TheMrZZ/mcs/wiki/Basics) 

[↪ Next Page - Variables](https://github.com/TheMrZZ/mcs/wiki/Variables) 