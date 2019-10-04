# Syntax - Commands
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
Commands can take parameters. These command parameters can either be statics or dynamics variables, depending on the context.
To learn more about variables, check the [Syntax - Variables](https://github.com/TheMrZZ/mcs/wiki/Variables) page.

Command parameters allow you to change the behaviour of a command, without writing it over and over. You can use dynamic variables for a clearer, more readable command. 

In order to use command parameters, you need to prepend them with a **dollar** `$`. This is true for both static and dynamic variables.

### Static parameters
Let's see a basic example, using static variables as parameters.
```js
def main():
    count = 64
    /give @a minecraft:dirt $count
    /say Everyone just got $count dirts!
```

This will give everyone 64 dirts, and display in the chat
> Everyone just got 64 dirts!

If you want to change the number of dirts, you just have to change it **once**. Avoiding duplication is a very good programming practice.

### Dynamic variables
You can use dynamic variables as command parameters too. Let's look at an example using score and entity variables. Let's say we have 2 teams of players (red and blue). We want to know which players killed more than 3 opponents.
```python
kills = score kills playerKillCount 'Number of kills'

def main():
    reds = entity @a[team=red]
    blues = entity @a[team=blue]
    
    /say In the red team, the players with more than 3 kills are: $reds[kills > 3]
    /say In the blue team, the players with 0 kill are: $blues[kills == 0]
```

### Both at the same time
Let's see a more advanced (and useful) example. We'll create a script that gives 64 diamonds to the player whose rank is n°1, 32 for the second player etc...
```js
# This scores stores the rank of each player
rank = score dummy

def give_rewards():
    # We suppose the ranks are already set
    reward = "minecraft:diamond"
    count = 64
    rank = 1
    players = entity @a

    while count > 0:
        /give $players[rank == $rank] $reward $count
        rank += 1
        count /= 2
```
This will generate the following function:
```mcfunction
# We suppose the ranks are already set
give @a[scores={rank=1}] minecraft:diamond 64
give @a[scores={rank=2}] minecraft:diamond 32
give @a[scores={rank=3}] minecraft:diamond 16
give @a[scores={rank=4}] minecraft:diamond 8
give @a[scores={rank=5}] minecraft:diamond 4
give @a[scores={rank=6}] minecraft:diamond 2
give @a[scores={rank=7}] minecraft:diamond 1
```
***

[↩ Previous Page - Function Tags](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Function-Tags) 

[↪ Next Page - Score Variables](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Score-Variables)