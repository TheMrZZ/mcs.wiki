# Pseudo Random Number Generator
### Objective
Let's make a Pseudo Random Number Generator (PRNG), more specifically a [Linear Congruential Generator](https://en.wikipedia.org/wiki/Linear_congruential_generator). They are the easiest one to implement: take a number, multiply it by a constant `a`, add a constant `c`, then take the modulus by `m`. You get a new, pseudo-random number.

We'll take a modulus of 8 388 608 (2^23), so our numbers will be between 0 and 2^23.
Our multiplier `a` will be 65 793, and we'll take an increment `c` of 4 282 663.

### The code
```python
random = score random dummy 'Pseudo-Random Number Generator'
a = 988569
c = 14785
m = 2**23

def prng():
    # If there is no seed, take the gametime as a seed
    if random['seed'] == None:
        random['seed'] = /time query gametime
    
    # If a player specifies a seed before starting the PRNG, we use this seed as the first random number.
    if random['result'] == None:
        random['result'] = random['seed']
    
    random['result'] = (random['result'] * a + c) % m
```

### Explanation
Let's detail this example.

```python
random = score random dummy 'Pseudo-Random Number Generator'
```
First, we declare our score `random`. It's a dummy score, will be called `random` in-game, and will be displayed as "Pseudo-Random Number Generator" in the sidebar.

```python
a = 988569
c = 14785
m = 2**23
```
Then, we declare our algorithm constants. They don't need to be in a score, since we don't want the players to modify them.

```python
def prng():
    # If there is no seed, take the gametime as a seed
    if random['seed'] == None:
        random['seed'] = /time query gametime
```
Then we declare our function. For a PRNG, we need a *seed*: it's a number that will be used as a *base* for the random number generation. The player can specify the seed himself. If he didn't, then the seed won't be set. If the seed isn't set, we take the gametime as the seed.

```python
    # If a player specifies a seed before starting the PRNG, we use this seed as the first random number.
    if random['result'] == None:
        random['result'] = random['seed']
```
If it's the first time the player runs the algorithm, the result is not yet set. In that case, we set it to the seed, to use it in our algorithm.

```python
    random['result'] = (random['result'] * a + c) % m
```
Finally, we run the actual equation, in only one line. 

After each iteration, the result can be accessed with this *vanilla command*: `/scoreboard players get result random`.

In MCS, you just access the result by calling `random['result']`.