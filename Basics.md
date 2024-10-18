# Scripting basics
## Editing scripts
You can edit your scripts in any text editor. Pick whatever you're most comfortable with. Changes in script can be tested immediately after saving, no reloading is necessary.

## Basic syntax overview
Every script is a collection of expressions. Just like commands every expression can succeed or fail. Your script will parse and execute expressions in order until an expression fails (parsing errors also count as expression failure) or there's no more expressions left. There are only two types of expressions: commands and directives.

Command expressions are easy to use since they follow the same syntax rules as standard in-game console commands. 
```
bc 5 This is an example command
```
In their simplest form scripts look and behave just like a collection of commands consumed by console line-by-line.
> [!NOTE]
> Command names are case insensitive. For example `bc` gives the same results as `bC`.
```
bc 5 Hello World
cassie hello
forcestart
```
Of course certain commands require more space than others. Every line can be extended by putting a backslash `\` before a new line.
```
bc 4 this is \
a very long \
booooiiiiiiiiiiiiiiiiiiiiiiii
```
If you find it not easy to read you can alternatively put your command inside a directive expression. Directives use square brackets to determine their length and are automatically extended until they're closed. Putting backslashes before new lines in directives also works but is redundant.
```
[bc 4 this is
a very long
booooiiiiiiiiiiiiiiiiiiiiiiii]
```
The only difference between these two approaches is that inside directives language keywords must be prefixed with a backslash if you want to use them as command arguments.
```
[bc 5 \if backslash is missing then a parsing error occurs ]
```
Comments can be added to your script for documentation purposes or for fun. They are ignored by the language. To start a comment place a `#` symbol after a whitespace or at the beggining of a line. 
```
# This is a comment
bc 3 This is a command
bc 3 Example t#xt #This is not visible
```
If you want to include `#` at the start of your command arguments you need to prefix them with a backslash.
```
bc 3 This #creates a comment
bc 3 Th#is is visible
bc 3 This is \#also visible
```
Comment lines can also be extended with backslashes.
```
bc 3 test \
# This is a multi
# line comment

bc 3 test \
# This is also a multi \
line comment
```
One of the coolest feautures of SLCS is that it can seamlessly borrow syntax extensions from other installed plugins. If your server has plugins extending command syntax in consoles then those syntax extensions are also available for use in your scripts. The following examples were created with [Axwabo.CommandSystem](https://github.com/Axwabo/CommandSystem) plugin installed.
```
# @a is a custom selector provided by Axwabo's plugin
forceclass @a Scp173
# or
[forceclass @a Scp173]

# Square brackets must be prefixed with backslash since square brackets are used to define directive expressions
forceclass @a\[alive\] Scp173
# or
[forceclass @a\[alive\] Scp173]
```

## Scripts as commands
## Expressions injection