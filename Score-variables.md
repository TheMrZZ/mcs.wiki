# Score variables
Score variables are referencing a particular objective. They are a much easier way to manipulate scoreboard's values. You can use them to get or change values, make complex operations etc... In a clearer and simpler way.

## Declaration
Score variables are declared with the keyword `score`, followed by an [objective's criterion](https://minecraft.gamepedia.com/Scoreboard#Objectives), and a potential display name:
```python
# Keeps track of the number of right clicks made by a player
right_click = score minecraft.used:minecraft.carrot_on_a_stick

# Keep track of K/D ratio, in percentage. 1 kill 1 death = 50% K/D. 1 kill 2 deaths = 33% K/D.
kill_death_ratio = score dummy

# Needed to calculate K/D ratio. They will be displayed as "Number of deaths!" and "Number of kills!".
number_of_deaths = score deathCount 'Number of deaths!'
number_of_kills = score playerKillCount 'Number of kills!'

# Just a dummy score needed for the examples.
id = score dummy "Entity's ID"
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

***

[↩ Previous Page - Variables](https://github.com/TheMrZZ/mcs/wiki/Variables) 

[↪ Next Page - Entity variables](https://github.com/TheMrZZ/mcs/wiki/Entity-variables) 