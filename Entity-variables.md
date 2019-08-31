# Entity variables
Entity variables hold a selector. They allows you to avoid rewriting the same selector everywhere, and a descriptive variable's name will increase readability. 

## Declaration
Entity's variables are declared this way:
```python
players = @a
creepers = @e[type=creeper]
closest_skeleton = @e[type=skeleton,limit=1,sort=nearest]
```
Currently, the language does not support names and UUIDs as selectors. For example, the following examples are not entity variables:
```python
# This will not create an entity's selector, but just a static string.
themrzz = 'TheMrZZ'

# This will not compile at all.
themrzz = b14fe818-a855-01de-c917-2e8t2b103e08
```


## Selector's evaluation
Keep in mind that those selectors are evaluated at **runtime**.
For example, let's say two players are connected, "Dinnerbone" and "Jeb".

The following code:
```python
random_player = @r

def main():
    as random_player:
        /say Hello!
    as random_player:
        /say Hello!
```
Has 4 outputs possible:
* `<Dinnerbone> Hello!` two times
* `<Jeb> Hello!` two times
* `<Dinnerbone> Hello!` followed by `<Jeb> Hello!`
* `<Jeb> Hello!` followed by `<Dinnerbone> Hello!`

The reason is simple. Every time `random_player` is called, it calls the `@r` selector. 

It means that **entity variables can target different entities**, depending on the context, on the selector, on when they are called... Using the same entity variables at two different moments can give you different outputs. This feature can be handy:
```python
random_skeleton = @e[type=skeleton,limit=1,sort=random]

# This will kill a random skeleton each time you call this function.
def kill_one_skeleton():
    as random_skeleton:
        kill @s
```

If you need your selector to target the same entities, just tag them, or run another function as the selector.

## Target an entity with a certain score
You can target entities that correspond to an entity variable **and** to a score predicate. Just add the score predicate in square brackets, after the entity variable. Let's say you want to target the 10 closest players who died at least one time:
```python
deaths = score deathCount 'Number of deaths'

def target_players_who_died():
    players = @a[limit=10]
    
    # Targets only players who died at least once
    as players[deaths > 0]:
        /say I died at least once!
```

You can use `and` and `or` statements to check for complex predicates:
```python
deaths = score deathCount 'Number of deaths'
kills = score playerKillCount 'Number of kills'

def target_players():
    players = @a[limit=10]
    
    # Targets only players who died at least once, AND killed at least one player
    as players[deaths > 0 and kills > 0]:
        /say I died at least once, and I killed at least one player!
    
    # Targets only players who died at least once, OR killed one player
    as players[deaths > 0 or kills == 0]:
        /say I died at least once, or I killed exactly one player.
```
***

[↩ Previous Page - Score variables](https://github.com/TheMrZZ/mcs/wiki/Score-variables)

[↪ Next Page - None](https://github.com/TheMrZZ/mcs/wiki/)