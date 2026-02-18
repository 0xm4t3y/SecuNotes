#py #programming 

# Some Default Terms

- **Declaring** = setting a value 
- **String** - Used for combinations of characters, such as letters or symbols
- **Integer** - Whole numbers
- **Float** - Numbers that contain decimal points or for fractions
- **Boolean** - Used for data that is restricted to True or False options
- **List** - Series of different data types stored in a collection
- **Colon** - Marks the end of some statements (class, def, for, while, if)

![[Pasted image 20231102193918.png]]

# Mathematical Operators

`10 * 10 = 100` multiplication
`10 / 2 = 5` division
`10 % 2 = 0` modulus
`5**2  = 25 (5(on the secound))` exponent
`=` declaring
`==`equal to
`!=` or `not` not equal to
`>=` Greater than or equal to
`<=` Less than or equal to
`or` if we set 2 statements and at least one is true, it will give back true
`and` both of statements needs to be true

''' When setting a variable and want to add to it some more, we can use `title = title + added_stuff`, or we can simply use `title += added_stuff`'''

# While and For

## While

```python
i = 1
while i <= 10:
     print(i)
     i = i + 1
```

## For

Basically, when we set a `for` loop, we declaring the definition of the words as well in the main `for` line, in our case, this would be **i**. 

```python
for i in range(10):  
     print(i)
```



# Functions

## Def

Sets the definition:
```python
name = input("What's your name?")   
def sayHello(name):  
    print("Hello " + name + "! Nice to meet you.")  
  
sayHello("Bozo")
```
If a code is getting complex, it is easier to set a definition, or function.

# Open Files Via Python

The `f` would mean file, and you can set a parameter to it, that which file should it use and what should it do it. It can read, append or write.
```python
f = open("file.txt", "r")
print(f.read())
```

This was the read, here are the others:
```python
f = open("demofile1.txt", "a") # Append to an existing file
f.write("The file will include more text..")
f.close()

f = open("demofile2.txt", "w") # Creating and writing to a new file
f.write("demofile2 file created, with this content in!")
f.close()
```

# Pip and Imports

When using a module which is not in python by default, you have to import it first. You can do it via the command `import <libary>`. If a library is not installed yet, you can do it via the program called **pip**. Pip is like a package manager for python, it installs the python libraries via the command `pip install <library>`.