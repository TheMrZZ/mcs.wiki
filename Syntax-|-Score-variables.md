# Score variables
Score variables are referencing a particular objective. They are a much easier way to manipulate scoreboard's values. You can use them to get or change values, make complex operations etc... In a clearer and simpler way.

## Declaration
Score variables are declared with the keyword `score`, followed by an objective's name, an [objective's criterion](https://minecraft.gamepedia.com/Scoreboard#Objectives), and a potential display name:
```python
# Keeps track of the number of right clicks made by a player
right_click = score rightclick minecraft.used:minecraft.carrot_on_a_stick

# Keep track of K/D ratio, in percentage. 1 kill 1 death = 50% K/D. 1 kill 2 deaths = 33% K/D.
kill_death_ratio = score kd_ratio dummy

# Needed to calculate K/D ratio. They will be displayed as "Number of deaths!" and "Number of kills!".
number_of_deaths = score deaths deathCount 'Number of deaths!'
number_of_kills = score kills playerKillCount 'Number of kills!'

# Just a dummy score needed for the examples.
id = score id dummy "Entity's ID"
```
These variables will be added in a Minecraft function, which will automatically create the objectives when the user starts a world, or reload the datapack.

## Targeting an entity's score
To target an entity's score, just add the selector in square brackets right after the variable's name: 
```python
# Get current entity's right clicks
right_click[@s]

# Get a random player's right clicks
right_click[@r]

# Get TheMrZZ's right clicks
right_click['TheMrZZ']

# Get an arbitrary skeleton's ID
id[@e[type=skeleton,limit=1,sort=arbitrary]]
```

## Operations
You can act on a score value with classical Python's operator:
```python
def calculate_kd():
    # Kill/Death ratio is the number of kills divided by the sum of kills and deaths. 1 kill 1 death = 0.5 K/D ratio.
    execute as @a:
        kill_death_ratio[@s] = 100 * number_of_kills[@s] / (number_of_kills[@s] + number_of_deaths[@s])

def double_kills():
    number_of_kills[@a] *= 2

def reset_random_player_kills():
    number_of_kills[@r] = 0

def remove_one_kill():
    number_of_kills[@a] -= 1

def add_two_kills():
    number_of_kills[@a] += 2
```
As you can see, changing scores in MCS is both lighter and clearer than changing scores in Minecraft Functions.

## Checking scores
### Against a constant
One of the most aspect of scores is to check them against a certain value. In MCS, you check a score's value like you would check any variable value:

```python
def print_random_stuff():
    if right_click[@a] > 0:
        /say Someone right clicked!
    
    if number_of_deaths['TheMrZZ'] <= 5:
        /say TheMrZZ died 5 times or least.
    
    if number_of_kills['jeb_'] == 0:
        /say jeb_ didn't kill anyone.
```
### Against another score
You can test a score against another score too:
```python
def print_random_stuff_2():
    as @a:
        if number_of_kills[@s] > number_of_deaths[@s]:
              /say I've got more kills than deaths.
        
        if number_of_kills[@s] >= number_of_kills[@a]:
              /say I'm the one who killed the most people (but maybe someone killed as many players as me).
```

### Checking if the score is not set
Sometimes, you need to check if a score is not set. When a score is not set, it doesn't even appear on the sidebar.

To check for an unset score, just check if it's equal to None:
```python
def print_random_stuff_again():
    if number_of_kills['Dinnerbone']:
        /say Dinnerbone does not have a "kills" score.
```

_To achieve this check, MCS will check if the score doesn't match anything. That is, if the score doesn't match `0..`, and doesn't match `..0` either._

## Anonymous scores
### Overview
Sometimes, you need a dummy score just to hold a value, and make operations on it. You don't need it to be read by players, and you don't want to create a new objective just for it. That's where anonymous scores can help.

Anonymous score are dynamic variables, holding an integer. They are not accessible in-game (at least not easily), but have several advantages:
- You don't need to create a new objective for it
- You don't need to give it any name, or objective criterion
- They're created and initialized in one line
- They're as performant as normal scores

### Declaration
To declare an anonymous score, just create a score with no name, no criterion, but with a value:
```python
def main():
    anonymous_score = score 0   # This creates an anonymous score, initialized at 0
```
If you declare an anonymous score outside of a function's scope, it will be initialized when the datapack is reloaded, or when the world is launched.

### Usage
Anonymous score are used like any other variable, and can be passed as function's arguments. Let's take an example. We want to teleport the player executing the function to where he's looking, 1 block at a time. We stop if the players gets teleported on a diamond_ore, or if we already teleported him 50 times.
```python
def tp_to_diamond():
    teleportations = score 0
    while teleportations < 50 and not block ~ ~ ~ diamond_ore:
        /tp @s ^ ^ ^1
        /teleportations += 1
```
Anonymous scores are especially useful in iterations, to hold functions' return values, and to hold intermediate operations results.
***
[↩ Previous Page - Variables](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Variables) 

[↪ Next Page - Entity variables](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Entity-variables) 