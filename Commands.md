# Syntax - Command
## Declaration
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

You **cannot** write commands outside of a function. This will result in an error, because the MCS compiler doesn't know where these commands should be written.
```python
# This will raise an error, because where should this command be?
/say Hello!

# But this will work fine, and create a main.mcfunction with the right command inside.
def main():
  /say Hello!
```

## Parameters
Commands can take parameters. These parameters can either be statics or dynamics variables, depending on the context.

```python
def main():
    item = "minecraft:dirt"
    count = 64
    
    players = entity @a[tag=need_dirt]
    kills = score playerKillCount
    
    /give players[kills > 0] :item count
```

***

[↩ Previous Page - Basics](https://github.com/TheMrZZ/mcs/wiki/Basics) 

[↪ Next Page - Variables](https://github.com/TheMrZZ/mcs/wiki/Variables) 