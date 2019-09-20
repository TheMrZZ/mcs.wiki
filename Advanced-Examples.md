# Advanced Examples

## Make a Random Number Generator
Let's make a Pseudo Random Number Generator (PRNG), more specifically a [Linear Congruential Generator](https://en.wikipedia.org/wiki/Linear_congruential_generator). They are the easiest one to implement: take a number, multiply it by a constant `a`, add a constant `c`, then take the modulus by `m`. You get a new, pseudo-random number.

We'll take a modulus of 8 388 608 (2^23), so our numbers will be between 0 and 2^23.
Our multiplier `a` will be 65 793, and we'll take an increment `c` of 4 282 663.

```python
random = score random dummy 'Pseudo-Random Number Generator'
a = 988569
c = 14785
m = 2**23

def prng():
    if random['seed'] == None:
        random['seed'] = /time query gametime
    
    if random['result'] == None:
        random['result'] = random['seed']
    
    random['result'] = (random['result'] * a + c) % m
```

## Raycast
Let's code a raycast. The rules will be the following:
* An area effect cloud will be used as the raycast marker.
* The function will be called as the player itself.
* The raycast will have a precision of 0.1 block.
* The raycast will stop:
  + On the first dirt block it finds. This is a success.
  + After a given number of iterations with no success. This is a failure. The number of iterations can be changed in-game, with a score `max_iterations` on the objective `config`.
* On a success, the dirt block will be replaced by a diamond block, and the player will be teleported to this block.
* On a failure, the player will be killed.

Let's code it:
```py
config = score dummy config
target_block = "minecraft:dirt"
new_block = "minecraft:diamond_block"

# This raycast replaces the first dirt block in sight by a diamond block.
def raycast():
    # Rotate as the player
    rotated as @s anchored eyes positionned ^ ^ ^:
        # Summon the area effect cloud, with a specific tag
        marker_tag = "raycast_marker"
        /summon minecraft:area_effect_cloud{Tags:["$marker_tag"]}
        
        # Create an anonymous score holding the number of iterations
        iterations = score 0
        # Create another anonymous score, holding true if a dirt block was found, false otherwise.
        success = score false
        
        # Loop a maximum of 50 times, and stops on dirt block.
        as @e[type=minecraft:area_effect_cloud,distance=..1,tag=$marker_tag,limit=1]:
            while not success and iterations < config["max_iterations"]:
                at ^ ^ ^0.1: 
                    success = single_raycast_iteration()
          
def single_raycast_iteration():
    # If the block is what we want
    if block ~ ~ ~ $target_block:
        /setblock ~ ~ ~ $new_block
        /tp @s ~ ~ ~
        return true
    
    return false
        
```