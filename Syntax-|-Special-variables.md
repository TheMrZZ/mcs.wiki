# Special variables
Special variables are variables created automatically by MCS. You cannot change their value, but they can be very useful in several situations.

## \_\_blocks\_\_
The `__blocks__` variables is a static array, containing all the blocks of the target version.

Let's take an example:
```python
def main():
    for block in __blocks__:
        if block ~ ~ ~ $block:
            /say I'm in the block $block
```
Calling `main()` on a player will display the block he's in. The resulting code is:
```mcfunction
execute if block ~ ~ ~ minecraft:dirt run /say I'm in the block minecraft:dirt
execute if block ~ ~ ~ minecraft:sand run /say I'm in the block minecraft:sand
# ...
execute if block ~ ~ ~ minecraft:glass run /say I'm in the block minecraft:glass
execute if block ~ ~ ~ minecraft:snow_block run /say I'm in the block minecraft:snow_block
```

## \_\_datapack\_\_
This variable holds the name of the datapack. Let's take an example:
```python
def main():
    /say This function is in the datapack $__datapack__
```

When compiling MCS files, you need to give a name to your datapack. If you name it "random_datapack", this example will display "This function is in the datapack random_datapack".


***
[↩ Previous Page - Score Variables](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Score-variables) 

[↪ Next Page - Context Modifiers (/execute)](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Context-Modifiers)