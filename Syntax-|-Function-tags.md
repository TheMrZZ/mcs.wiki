# Function tags
## Overview
In Minecraft, you can **tag** functions to group them. The two main tags are `minecraft:tick` and `minecraft:load`. The first one allow a function to run each tick, while the second one allow a function to run when the server start, or when the `/reload` command is issued. 

Tagging function in vanilla is complicated: it's a separate JSON file, containing an array of strings with the name of functions. The main problem is that information is divided across your datapack. **MCS ease this process**.

## Declaration
To tag a function in MCS, you just need to add a `@` sign above the function, followed by your tag name. For example:
```python
@minecraft:tick
def main():
    /say This function runs each tick!
```
This example will display `This function runs each tick!` each tick in the game chat.

The following example kills all creepers when the world start, or the datapack is reloaded:
```python
@minecraft:load
def kill_creepers():
    /kill @e[type=creepers]
```

As you can see, the tag has **4 parts**:
- A `@` sign
- The namespace of the function tag
- A colon (`:`)
- The name of the function tag

Let's take a last example. Let's suppose you have a `entity_killer` datapack, which provide different functions to kill entities. You want to tag functions killing animals, functions killing monsters, etc. Here's how you would do it in MCS:
```python
# ...
@entity_killer:animal
def kill_cows():
    /kill @e[type=cow]

@entity_killer:animal
def kill_sheeps():
    /kill @e[type=sheeps]

@entity_killer:monster
def kill_creepers():
    /kill @e[type=creeper]

@entity_killer:monster
def kill_skeletons():
    /kill @e[type=skeletons]
# ...
```
You can now kill all monsters with the command `/function #entity_killer:monster`, and all animals with the command `/function #entity_killer:animal`.

## Local Declaration
This syntax has a problem: **you need to know your datapack's name**. Let's say you change your namespace from `entity_killers` to `killer`: you would need to update all tags individually.

That's why MCS has an alternative syntax for tagging functions, called **local function tagging**. You can simply avoid the namespace and the colon (`:`), and MCS will suppose this tag belongs to your namespace. Let's update the previous example:
```python
# ...
@animal
def kill_cows():
    /kill @e[type=cow]

@animal
def kill_sheeps():
    /kill @e[type=sheeps]

@monster
def kill_creepers():
    /kill @e[type=creeper]

@monster
def kill_skeletons():
    /kill @e[type=skeletons]
# ...
```
This way, you won't need to change all your tags if you change your datapack's namespace. However, if you want to specify **another** namespace, like the `minecraft` one, you will have to use the normal syntax. The local one only works for tags inside your datapack's namespace.

## Multiple tags
It is likely you will need to give several tags to one function. To achieve this in MCS, just put several lines with one tag each above the function:
```python
@minecraft:load
@animal
def kill_cows():
    /kill @e[type=cow]

@minecraft:tick
@animal
def kill_sheeps():
    /kill @e[type=sheep]
```

In this example, sheeps will be killed each tick. On reload, cows will be killed. By calling `/function #killers:animal`, you will kill both cows and sheeps. You monster.


***
[↩ Previous Page - Functions](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Functions) 

[↪ Next Page - Commands](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Commands)