---
date updated: '2021-10-14T21:38:04+02:00'

---

Python is an interpreted language

Naming convention ⇒ lowercase letters and underscores for spaces.

Zen of python ⇒ python community's philosophy type in shell "import this".

Developed end of 1980s by Guido van Rossum who was a big fan of Monty Python

Code Snippets of C can be implemented

Python 3 ist zu Python 2 nicht abwärtskompatibel.
Zum Beispiel: 5 / 2 = 2 (Python2) vs 5 / 2 = 2.5 (Python3)

## Statement

A Statement is a command or instruction.

## Multi-line statement

If a statement should be extended to a second line a Backslash \ can be used.

```python
message = "This message will generate an error because
  it was split by using the enter button on your
  keyboard"

message = "This will not \\
generate an error"

message = '''triple
quotes
will
span
multiple lines
without
errors'''
```

## One line multi-statement

Semicolons can be used to split multiple statements on one line.

```python
print("foo"); print("bar")
```

# Comments

The symbol # indicates a comment

```python
print("Hello, World!") #This is a comment
#This is a comment
print("Hello, World!")
```

## Docstrings

A docstring is a string literal that occurs as the first statement in a module, function, class, or method definition. Such a docstring becomes the "**doc**" special attribute of that object.

```python
def multiply(i, j):
		""" Multiplies the number i with the number j"""

help(multiply)
# Outputs:
# Help on function multiply in module __main__:
# multiply(i, j)
#     Multiplies the number i with the number j
```

# Operators

[Python Operators](https://www.w3schools.com/python/python_operators.asp)

## Arithmetic

```python
x = 5
y = 3
print(x + y) # Addition = 8
print(x - y) # Subtraction = 2
print(x * y) # Multiplication = 15
print(x / y) # Division = 1.6666666666666667
print(x % y) # Modulus = 2
print(x ** y) # Exponentiation = 125
print(x // y) # Floor division rounds down to the nearest whole number = 1 
```

## Assignment

```python
x = 5
print(x += 3) # same as x = x + 3
print(x -= 3) # same as x = x - 3
print(x *= 3) # same as x = x * 3
print(x %= 3) # same as x = x % 3
print(x //= 3) # same as x = x // 3
print(x **= 3) # same as x = x ** 3
print(x &= 3) # same as x = x & 3
print(x |= 3) # same as x = x | 3
print(x ^= 3) # same as x = x ^ 3
print(x >>= 3) # same as x = x >> 3
print(x <<= 3) # same as x = x << 3

```

## Comparison

```python
x = 5
y = 3
print(x == y) # Equals = False
print(x != y) # Not equal = True
print(x > y) # Greater than = True
print(x < y) # Less than = False
print(x >= y) # Greater than or equal to = True
print(x <= y) # Less than or equal to = False
```

## Logical

```python
x = 5
# and, returns True if both statements are true
print(x > 3 and x < 10) # True
# or, returns True if one of the statements is true
print(x < 5 or x < 4) # False
# not, reverse the result, returns False if the result is true
print(not(x < 5 and x < 10)) # False
```

### Identity

```python
x = ["apple", "banana"]
y = ["apple", "banana"]
z = x
# is, returns True if both variables are the same object
print(x is z) # True, referencing the same object
print(x is y) # False, same content but not same object
print(x == y) # True
print(x is not y) # True
```

## Membership

```python
x = ["apple", "banana"]
# in, returns True if a specified value is present in the object
print("banana" in x) # True
print("banana" not in x) # False

```

## Bitwise

& = AND ⇒ Sets each bit to 1 if both bits are 1

| = OR ⇒ Sets each bit to 1 if one of two bits is 1

^ = XOR ⇒ Sets each bit to 1 if only one of two bits is 1

~ = NOT ⇒ Inverts all the bits

<< = Zero fill left shift ⇒ Shift left by pushing zeros in from the right and let the leftmost bits fall off

`>>` = Signed right shift ⇒ Shift right by pushing copies of the leftmost bit in from the left, and let the rightmost bits fall off

# Variables

Python doesn't have constant type but programmers write constants all in CAPS.

Variable names can contain only letters, numbers and underscores. Can start with a letter or underscore but not with a number.

Python has dynamic types meaning that the type of a variable can change at runtime.

## Built-in Data Types

Using the type() function you can find out what type of data is currently referenced by the variable.

```python
x = "Hello World"; print(type(x)) # outputs str
x = 20; print(type(x)) # outputs int
x = 20.5; print(type(x)) # outputs float
x = 1j; print(type(x)) # outputs complex
x = ["apple", "banana", "cherry"]; print(type(x)) # outputs list
x = ("apple", "banana", "cherry"); print(type(x)) # outputs tuple
x = range(6); print(type(x)) # outputs range
x = {"name" : "John", "age" : 36}; print(type(x)) # outputs dict
x = {"apple", "banana", "cherry"}; print(type(x)) # outputs set
x = frozenset({"apple", "banana", "cherry"}); print(type(x)) # outputs frozenset
x = True; print(type(x)) # outputs bool
x = b"Hello"; print(type(x)) # outputs bytes
x = bytearray(5); print(type(x)) # outputs bytearray
x = memoryview(bytes(5)); print(type(x)) # outputs memoryvie
```

## Value Assignment

```python
x = 10
x, y, z = 0, 0, 0 # multi assignment
x, y = 0, "test" # multi assignment
```

# Strings

Strings can be "hello" or 'hello' ⇒ be consistent with what you use.

## Format Strings

```python
text_string = "hello world"
print(text_string.title()) # outputs "Hello World"
print(text_string.upper()) # outputs "HELLO WORLD"
print(text_string.lower()) # outputs "hello world"
```

## Creating formatted Strings

F-String ⇒ f is for format. f-strings were introduced in Python 3.6.

```python
first_name = "ada"
last_name = "lovelace"
full_name = f"{first_name} {last_name}"
#before Python 3.6
full_name = "{} {}".format(first_name, last_name)

print(full_name) # outputs "ada lovelace"
print(f"Hello, {full_name.title()}!") # outputs "Hello, Ada Lovelace!"
```

## Removing whitespaces

```python
text_string = " hello world "
print(text_string.rstrip()) # outputs " hello world", strips whitespaces on right
print(text_string.lstrip()) # outputs "hello world ", strips whitespaces on left
print(text_string.strip()) # outputs "hello world", strips whitespaces on both sides
```

## Is String empty?

Python interprets non-empty Strings as True.

```python
name = ""
if name:
		print("not empty")
else:
		print("empty")
```

# Numbers

numbers can also be written with underscores 10_000_000 = 10000000

When you devide any 2 numbers, even if both are Integers result is a float ⇒ 4 / 2 = 2.0

If you mix an integer and a float, result will always be a float ⇒ 1 + 2.0 = 3.0

## Scientific Notation

The numbers written in the form "a x 10^b" is known as scientific notation. Scientific notation is quite useful for writing very small or very large numbers. For example, float "0.000000123" can be written succinctly in Scientific notation as "1.23 x 10^-7". Python uses a special syntax to write numbers in Scientific notation. For example, "0.000000123 "can be written as "1.23E-7". The letter E is called the exponent and it doesn't matter whether you use e or E.

# Booleans

Boolean values are spelt with a capital. Not flips the boolean value.

```python
correct = True
wrong = False
print(not wrong) # True
```

# Lists

Square brackets [] indicate a list.

## Create empty list

```python
empty = []
empty = list()
```

## Output a list

```python
names = ["bob", "hans", "michael", "john"]
print(names) # outputs "["bob", "hans", "michael", "john"]"
print(names[0]) # outputs "bob"
print(names[-1]) # outputs "john", last element
print(len(names)) # outputs amount of elements in list
```

## Manipulate a list

```python
names = ["bob", "hans", "michael", "john"]
names[0] = "maurer" # changes value
names.append("vanessa") # adds value to the end
names.insert(0, "laura") # isnerts name at given index, shifts every other value

# just remove
del names[0] # removes item at index from list
names.remove("john") # removes first occurrence of item with value
# still want to use item after
removed_element = names.pop() # removes last item
removed_element = names.pop(2) # removes item at index from list
```

## Sort a list

```python
names = ["bob", "hans", "michael", "john"]
names.sort() # permenantly sorts list in alphabetical order
names.sort(reverse = True) # permenantly sorts list in reversed alphabetical order

sorted(names) # sorts alphabetically, but not permanently
sorted(names, reverse = True) # sorts reversed alphabetical, but not permanently

names.reverse() # just reverses order, not alphabetically
```

## Statistic functions on a list

```python
digits = [1, 3, 4, 5, 6, 7, 8, 9, 0, 1, 1, 2, 3]
print(min(digits)) # outputs 0, also works with strings
print(max(digits)) # outputs 9, also works with strings
print(sum(digits)) # outputs 45
digits.index(2) # returns index of first occurrence of value passed => 11
digits.count(1) # returns amount of occurrence of values passed =Y 
```

### Creating a list with list comprehension

Combines for loop and the creation of new elements into one line and automatically appends each new element.

```python
# without
squares = []
for value in range(1, 11)
		squares.append(value ** 2)
# with
squares = [ value**2 for value in range(1, 11)]
```

## Slicing lists and creating subsets

```python
players = ["ronaldo", "rooney", "messi", "rashford", "giggs"]
print(players[0:3]) # outputs new list with first index 0, 1, 2
print(players[:3]) # outputs new list with first 3, auto starts at beginning
print(players[2:]) # outputs new list from index 2 till end
print(players[-3:]) # outputs new list from with last 3
print(players[::-1]) # outputs new list in reversed order
print(players[::3]) # outputs new list with every third element
print(players[2:7:2]) # outputs new list with elements from 2 to 6 with 2 stepsize
# would output [2], [4], [6]

for player in players[-3:]
		print(player.title()) # outputs last 3
```

## Copying a list

```python
clone = source_list[:]
```

## Append/Add list to a list

```python
names1 = ["bob", "james"]
names2 = ["micheal", "john"]
names1.extend(names2) # adds/appends names2 list to the end of names2 lis
```

## List Comprehension

Simply generates a list

```python
n_dogs_list = ['dog_{}'.format(i) for i in range(9)]
```

# Tuple

Immutable list. Tuples are defined by the presence of a comma, parentheses just make them neater and easier to read.

```python
dimensions = (10, 20)
dimension = (10,) # has to have comma!
print(dimensions[0]) # outputs 10
dimensions = (20, 10) # a new tuple can be assigned, so not rely immutable
```

# For Loop

## Structure

Indentation marks code block.

```python
for [var] in [iterable]:
		<do something with var>
```

```python
magicains = ["merlin", "gandalf", "sauron"]
for magician in magicains:
    print(magician)
```

## Range function

First value is the start point. Second value is the end point, if it gets this or higher value it stops but doesn't use it.

```python
for value in range(1, 5)
		print(values) # outputs number 1 till 4
```

Use range() to create a list of numbers

```python
numbers = range(1, 5)
print(numbers) # outputs "[1, 2, 3, 4]"
```

Third value is for the step size

```python
even_numbers = range(2, 11, 2)
print(even_numbers) # outputs "[2, 4, 6, 8, 10]"
```

# If and Else

## Structure

```python
if [condition]:
		<do something>
elif [condition]:
		<do something>
…
else:
	<do something>
```

## Checking for equality

```python
car = "BMW"
if car == "BMW":
		print(car)
```

## Checking for inequality

```python
car = "BMW"
if car != "BMW":
		print("Unknown car")
```

## Checking for less/greater then

```python
number = 1
if number > 0:
		print("positiv")
```

## Checking multiple conditions

```python
number = 0
# All conditions must be true
if number >= 1 and number <= -1:
		print(number)

if number == 0 or number == None:
		print("is not aloud for division")
```

## Checking if a value is in/not in a list

```python
pets = ["dog", "cat", "hamster", "rabbit"]
my_pet = "dog"
if my_pet in pets:
		print("My pet is an approved pet")
if my_pet not in pets:
		print("My pet is not an approved pet")
```

## if-else statements

```python
age = 17
if age >= 18:
		print("You are aloud to drink")
else: 
		print("You are not aloud to drink")
```

## if-elif-else chain

```python
age = 20
if age < 16:
		price = 10
elif age < 25:
		price = 15
else:
		price = 20
print(f"Your Ticket costs {price}")

```

## Checking that a list is not empty

Python returns True if the list contains at least one item, an empty list returns False.

```python
requested_toppings = []
if requested_toppings:
		print("list is not empty")
```

# Sets

A set is a collection in which each item must be unique.

.intersect( s ) Schnittmenge mit s .union( s ) Vereinigung mit s .difference( s ) Differenz mit s | Vereinigung & Schnittmenge

- Differenz ^ Symmetrische Differenz

```python
languages = {"python", "ruby", "python", "java"}
print(languages) # outputs {"ruby", "python", "java"}
```

## Convert a list to a set

This will remove all repeats in a list.

```python
languages = ["python", "ruby", "python", "java"]
print(languages) # outputs ["python", "ruby", "python", "java"]
languages = set(languages)
print(languages) # outputs ["ruby", "python", "java"]
```

# Dictionaries

A dictionary is a collection of key-value pairs. Each key is connected to value. You use a key to access the value associated with it. A key must be unique. Every key is connected to its value by a colon.

len(d) Anzahl Elemente k in d True, wenn sich Schlüssel k in Dictionary d befindet

```python
person = {"firstname": "Bob", "lastname": "Ross", "age": 64}
print(person) # outputs "{"firstname": "Bob", "lastname": "Ross", "age": 64}"
print(person["firstname"]) # outputs "Bob"
```

## Add new key-value pair

```python
person = {"firstname": "Bob", "age": 55}
print(person) # outputs "{"firstname": "Bob", "age": 55}"
person["lastname"] = "Ross" # adds if doesn't exist, otherwise overwrites
print(person) # outputs "{"firstname": "Bob", "lastname": "Ross", "age": 55}"
```

## Change key-value pair

```python
person = {"firstname": "Bob", "lastname": "Ross", "age": 55}
print(person) # outputs "{"firstname": "Bob", "lastname": "Ross", "age": 55}"
person["age"] = 20
print(person) # outputs "{"firstname": "Bob", "lastname": "Ross", "age": 20}"
```

## Remove key-value pair

```python
person = {"firstname": "Bob", "lastname": "Ross", "age": 19}
print(person) # outputs "{"firstname": "Bob", "lastname": "Ross", "age": 20}"
del person["age"]
print(person) # outputs "{"firstname": "Bob", "lastname": "Ross"}"
```

## Create a big dictionary

```python
favorite_languages = {
		"bob": "C",
		"Jack": "Python",
		"James": "Java"
		}
```

## Using get()

First argument is the key for the value you want to get, second argument is the value you want to return if the key doesn't exist. If second argument isn't used and no key exists None is returned.

```python
alien = {"color": "green", "size": 10}
print(alien.get("size")) # outputs 10
print(alien.get("origin", "Unknown planet")) # outputs "Unknown planet"
print(alien.get("origin")) # outputs None
```

## Looping through all key-value pairs

The items() function returns a view object that displays a list of a given dictionary’s (key, value) tuple pair.

```python
dictionary = { 'A': 'Geeks', 'B': 4, 'C': 'Geeks' } 
print(dictionary.items()) 
# outputs dict_items([('C', 'Geeks'), ('B', 4), ('A', 'Geeks')])
for key, value in dictionary.items():
		print(f"Key: {key}")
		print(f"Value: {value}")
```

## Looping through all keys

The keys() function returns a list of keys. Looping through the keys is actually the default behaviour when looping through a dicitionary.

```python
dictionary = { 'A': 'Geeks', 'B': 4, 'C': 'Geeks' } 
for key in dictionary.keys():
		print(key)
# Same as
for key in dictionary:
		print(key)
```

## Looping through all values

The values() function returns a list of values without any keys and without checking for repeats

```python
dictionary = { 'A': 'Geeks', 'B': 4, 'C': 'Geeks' } 
for value in dictionary.values():
		print(key) # outputs "Geeks" twice.
```

Since values returns a list it can be converted to a set to only output the unique values

```python
dictionary = { 'A': 'Geeks', 'B': 4, 'C': 'Geeks' } 
for value in set(dictionary.values()):
		print(key) # outputs "Geeks" once.
```

## List of Dictionaries

```python
alien1 = {"color": "green", "size": 10}
alien2 = {"color": "yellow", "size": 5}

aliens = [alien1, alien2]

alien_boss = {"color": "red", "size": 50}
aliens.append(alien_boss)
```

## A List in a Dictionary

```python
pizza = { "crust": "thin", 
		"toppings": ["cheese", "ham", "bacon"]
		}
```

## A Dictionary in a Dictionary

```python
users = { 
		"ross": {
				"firstname": "bob",
				"lastname": "ross"
				},
		"jordan": {
				"firstname": "michael",
				"lastname": "jordan"
				}
		}
```

# While Loop

Do while loop doesn't exist in Python.

## Structure

```python
while [condition]:
		<do something with var>
```

```python
i = 1
while i < 6:
	  print(i)
	  i += 1
```

# Break and Continue

A break statement leaves the loop.

A continue statement skips to the next iteration of the loop.

# User Input

The input() function prompts the user to enter information in the console. The function takes one argument, the prompt text. The program will then wait until the user presses enter.

Python interprets everything the user enters as a string.

```python
message = input("Tell me something and I will repeat it: ")
print(message)
age = int(input("How old are you?")) # transforms it to an int
print(f"In 10 years you will be {age + 10}")
```

# Functions

Functions are defined using the "def" keyword. Whatever is indented is part of the function body.

**Python doesn't copy _objects_ you pass during a function call _ever_.**

Function parameters are _names_. When you call a function Python binds these parameters to whatever objects you pass.

Objects can be mutable (like lists) or immutable (like integers, strings in Python).

```python
def greet_user():
		"""Displays a simple greeting."""
		print("Hello!")
```

## Positional Arguments

Python must match up each argument with a parameter. The simplest way of doing so is based of the order of the arguments, so called "positional arguments".

```python
def describe_pet(animal_type, pet_name):
		"""Displays information about a pet."""
		print(f"My {animal_type}'s name is {pet_name}.")

describe_pet("hamster", "Harry") 
describe_pet("Harry", "hamster") # Order matters!
```

## Keyword Arguments

A keyword argument is a name-value pair that you pass to a function.

```python
def describe_pet(animal_type, pet_name):
		"""Displays information about a pet."""
		print(f"My {animal_type}'s name is {pet_name}.")

describe_pet(animal_type="hamster", pet_name="Harry")
describe_pet(pet_name="Harry", animal_type="hamster") # same output
```

## Default values for parameters

By using default values parameters can now be made optional.

Any parameter with a default value needs to be listed after all the parameters that don't have default values. This allows Python to continue using positional arguments.

```python
def describe_pet(pet_name, animal_type="dog"):
		"""Displays information about a pet."""
		print(f"My {animal_type}'s name is {pet_name}.")

describe_pet(animal_type="dog", pet_name="Jack")
describe_pet(pet_name="Jack") # same output
```

## Returning a value

```python
def get_formatted_name(first_name, last_name, middle_name=""):
		"""Returns a full name, neatly formatted."""
		if middle_name:
				full_name = f"{first_name} {middle_name} {last_name}"
		else:
				full_name = f"{first_name} {last_name}"
		return full_name.title()
```

## Prevent a function from modifying a list

Simple answer is to use a list slice, using the default values of the start and end of the list.

```python
function_name(list_name[:])
```

## Passing unknown number of arguments

The asterisk in the parameter name *toppings tells Python to make an empty tuple called toppings and pack whatever values it receives into that tuple.

Parameter that accepts an arbitrary number of arguments must be placed last in the function definition.

```python
def make_pizza(size, *toppings):
		"Summarize the pizza about to be made."
		print(f"Making a {size}-inch pizza with the following toppings:")
		for topping in toppings:
				print(f"- {topping}")

make_pizza("pepperoni")
make_pizza("salami", "kebab", "proscuitto")
```

## Passing unknown number of keyword arguments

Allows the user to pass as many name-value pairs as they want. The double asterisk causes Python to create and empty dictionary.

```python
def build_profile(first, last, **user_info):
		user_info["first_name"] = first
		user_info["last_name"] = last
		return user_info
```

# Generators

## Generator Expression

Similar to list comprehensions. The Values will only be created whilst iterating over the object.

```python
n_dogs_generator = ('dog_{}'.format(i) for i in range(9))
for element in n_dogs_generator:
    print(element)
```

## Generator Functions

```python
def fibonacci_numbers(nums):
    x, y = 0, 1
    for _ in range(nums):
        x, y = y, x+y
        yield x

def square(nums):
    for num in nums:
        yield num**2

print(sum(square(fibonacci_numbers(10))))
fibo = fibonacci_numbers(100)
print(next(fibo)) # 1
print(next(fibo)) # 1
print(next(fibo)) # 2
etc...
```

# Modules

A module is a file containing a set of functions or classes you want to include in your application.

## Import an entire module

```python
import pizza

pizza.make_pizza() # access things in the pizza module
```

or (not so good because what id module has function with same name)

```python
from pizza import *

make_pizza();
```

## Import something specific

```python
from pizza import make_pizza

from car import Car, ElectricCar
```

## Giving Aliases

Aliases can be given using the keyword as. Can we be useful if module has a function with the same name as in your current file.

```python
import pizza as p
from pizza import make_pizza as mp
```

# Classes

In object-oriented programming you write classes that represent real-world things and situations, and you create objects/instances based on these classes.

Classes are written with a capital and in camelCase.

Variables that are accessible through instances are called attributes.

## Create a class

The self parameter is required in all method definitions.

Every method call associated with an instance automatically passes self, which is a reference to the instance.

The "**init**()" Method runs automatically whenever an instance is created (Constructor).

```python
class Dog:
		"A simple class to model a dog."

		def __init__(self, name, age):
				"""Initialize name and age attributes"""
				self.name = name
				self.age = age

		def sit(self):
				"""Simualtes a dog sitting."""
				print(f"{self.name} is now sitting")
```

## Create an Instance of a class

```python
my_dog = Dog("Cloud", 5)
print(my_dog.name)
my_dog.sit()
```

## Default value for an attribute

```python
class Dog:
		"A simple class to model a dog."

		def __init__(self, name, age,):
				"""Initialize name and age attributes"""
				self.name = name
				self.age = age
				self.walkAmount = 0

		def sit(self):
				"""Simualtes a dog sitting."""
				print(f"{self.name} is now sitting")

		def go_walkies(self):
				"""Simualtes a dog sitting."""
				self.walkAmount++
```

## Inheritance

The original class is called parent class/superclass, new class is called child class/subclass. The child class can inherit any or all attributes and methods of its parent class.

```python
class Car:

    def __init__(self, make, model, year):
        """Constructor for Car"""
        self.make = make
        self.model = model
        self.year = year

    def print_car(self):
        print(f"{self.make} {self.model} from the year {self.year}")

class ElectricCar(Car):
    def __init__(self, make, model, year, battery_size):
       super().__init__(make, model, year) # call __init__ of parent
       self.battery_size = battery_size

		# Overrides print_car in parent
    def print_car(self):
        print(f"{self.make} {self.model} from the year {self.year} with a {self.battery_size} KWH battery")
```

# Dates

## Datetime

```python
from datetime import datetime
now = datetime(2018, 9, 18, 16, 0)

print(now.day) #18
print(now.month) #9
print(now.year) #2018
```

## Format and convert Datetime

```python
now.date() # To datatime.date(2018, 9, 18)
now.isoformat() # 2018-09-18T16:00:00
now.strftime('%d. %B, %Y') # '18. September, 2018' datetime to string
datetime.strptime('2018-09-18', '%Y-%m-%d') # datetime.datetime(2018, 9, 18, 0, 0) string to datetime
```

# Files

Files can be opened with the `open` function, this can be done in lots of different modes. Best practice is to use a `with` statement as this creates a Context Manager which automatically closes the file.

```python
with open('data.csv', 'r') as file:
    for line in file:
    	print(line)
```

## Modes

![[Pasted image 20211013184732.png]]

# Errors and Exception Handling

The basic terminology and syntax used to handle errors in Python are the `try` and `except` statements. The code which can cause an exception to occur is put in the `try` block and the handling of the exception is then implemented in the `except` block of code.

```python
try:
    f = open('testfile','w')
    f.write('Test write this')
except IOError:
    # This will only check for an IOError exception and then execute this print statement
    print("Error: Could not find file or read data")
# Can have multiple excepts
else:
	# If there is no exception then execute this block.
    print("Content written successfully")
    f.close()
finally:
	print("Always execute finally code blocks")
```

# Dunder Functions

Dunder/Magic Functions define behavior of built in functions, operators and syntax keywords. For example in a person Class:

```python
class Pesron:
    def __init__(self, firstname, lastname):
		self.firstname = firstname
		self.lastname = lastname
```

## str

The `str` method is useful when we want to use instances of our class in a print statement

```python
def __str__(self):
    return f"{self.firstname} {self.lastname}"
	
person = Person("Bob", "Ross")	
print(person)
```

## add

overrides how + operator is used.

```python
def __add__(self,p2):
    x = self.x + p2.x
    y = self.y + p2.y
    return point(x,y)
	
p3 = p1 + p2
```
