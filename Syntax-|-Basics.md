# Syntax - The Basics

The MCS language has a Python-like syntax. Mainly:
* Blocks are separated based on their indentation, and always follow a colon.
* Functions are defined the same way: they use the `def` keyword, take parameters and can return a value with the `return` keyword.
* Flow-control keywords are the same: `if`, `elif`, `else`, `while` and `for` loops are the same.

However, there are some differences:
* Beginning an expression with a forward slash `/` will create a Minecraft command.
* Variables declaration is slightly different. 
* You can't write all your code outside of functions. Only constant variables assignment is allowed there.
* `if` keyword has multiple uses. It can be used as the classical Python keyword, but can refer to the Minecraft `execute if` keyword.
* There are more keywords, all related to the `/execute` function : `as`, `at`, `if`, `unless`, `rotated`, `positioned`, `align`... These keywords can chain: `as @a if @s: /say hello!`.
* Finally, you don't need the `global` and `nonlocal` keywords to use global and nonlocal variables. Just use them as any variables.

***
[↩ Previous Page - Syntax](https://github.com/TheMrZZ/mcs/wiki/Syntax) 

[↪ Next Page - Functions](https://github.com/TheMrZZ/mcs/wiki/Syntax-|-Functions) 