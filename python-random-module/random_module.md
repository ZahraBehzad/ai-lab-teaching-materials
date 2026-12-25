# Zahra Behzad
## Presenting the Random Module in Python
### Artificial Intelligence Lab Course
### Instructor: Professor Younesi
### Fall 2024

#### The random module in Python is an essential tool for generating and manipulating random integers in Python.
#### This module is a built-in Python library.


##### To use this module, we need to add the random module to our project by importing it with the following command.


```python
import random as rn
```

##### The random function generates a random number between 0 and 1.
##### The output of this function is never zero and never one.


```python
import random as rn

print(rn.random())
```

    0.815208428651318


##### If you want to choose the range of the number yourself, you can use the following function and enter two values: a lower bound and an upper bound.


```python
import random as rn

print(rn.uniform(1,25))
```

    22.41253803335507


##### The generated number is a decimal. If you need an integer, you can use the following function
##### and specify the range in which the number is generated.


```python
import random as rn

dice_roll = rn.randint(1, 6)
print("You rolled a", dice_roll)
```

    You rolled a 1


##### The next function works like the one above.
##### The only difference is that
##### it takes an additional value as the step for generating the number.


```python
import random as rn
print(rn.randrange(1, 25, step=4))
```

    17


##### The number 4 is in fact the step of our choices.
##### That is, 4 is added to the starting number, and it moves forward 4 at a time.
##### Our set of numbers will be: 1, 5, 9, 13, 17, 21, and 25.
##### It then picks one number from among these.
##### By giving a step of 2, we can choose a random number from among the even numbers.


```python
import random as rn

print(rn.randrange(2, 25, step=2))
```

    4


#### Working with Lists
##### Using the following method, you can randomly select one of the items in a list.


```python
import random as rn

result = rn.choice([True, False])

if result:
    print("Coin flip result: Heads")
else:
    print("Coin flip result: Tails") 
```

    Coin flip result: Tails


##### A random sample (subset) from a list


```python
import random as rn

names = ['Fariba', 'Samin', 'Mahsa', 'Nazanin']
print(rn.sample(names, 2))
```

    ['Fariba', 'Nazanin']


##### An interesting use of this function is in prize draws (lotteries).
##### We can enter the names of the participants and the number of winners, and the program will run the draw.


```python
import random as rn
number = int(input("Enter the number of participants in the draw:"))
names_list = []
for i in range(number):
    name = input("Enter a name:")
    names_list.append(name)
print("Participants: ", names_list)
winner_num = int(input("Enter the number of winners:"))
print("Winners:",rn.sample(names_list, winner_num))
```

    Enter the number of participants in the draw: 5
    Enter a name: Tina
    Enter a name: Mina
    Enter a name: Samaneh
    Enter a name: Sara
    Enter a name: Hana


    Participants:  ['Tina', 'Mina', 'Samaneh', 'Sara', 'Hana']


    Enter the number of winners: 2


    Winners: ['Tina', 'Mina']


##### Randomly shuffling a list


```python
import random as rn

cards = ['Ace', '2', '3', '4', '5', '6', '7', '8', '9', '10', 'Jack', 'Queen', 'King']
rn.shuffle(cards)
print("Shuffled deck of cards:\n",cards)
```

    Shuffled deck of cards:
     ['6', '9', 'King', '10', '4', '7', '3', '8', 'Queen', '2', 'Jack', 'Ace', '5']


#### Next, we will look at some interesting examples of using the random library.
##### Random number guessing game in Python


```python
import random as rn

number = rn.randrange(0, 20)
f = "No"
while f == "No":
    user_guess = int(input("Enter number:"))
    if number<user_guess:
        print("Decrease your number")
    elif number>user_guess:
        print("Increase your number")
    else:
        print("The number is correct!")
        f = "Yes"
print("THANK YOU!")
```

    Enter number: 10


    Increase your number


##### Generating a random password


```python
import random as rn
import string

def generate_password(length=8):
    characters = string.ascii_letters + string.digits + string.punctuation
    password = ''.join(rn.choice(characters) for _ in range(length))
    return password

print(f"Randomly generated password: {generate_password(12)}")
```

    Randomly generated password: \6>WPikS1Ssb


##### Drawing circles with random colors


```python
import turtle
from turtle import Turtle, Screen
import random as rn

tim = Turtle()
turtle.colormode(255)
tim.shape("turtle")

def random_color():
    r = rn.randint(0,255)
    g = rn.randint(0,255)
    b = rn.randint(0,255)
    produced_color = (r, g, b)
    return produced_color

directions = [0, 98, 180, 270]
tim.speed("fastest")
for i in range(73):
    tim.color(random_color())
    tim.circle(180)
    tim.left(5)
    
screen=Screen()
screen.exitonclick()
```


```python

```
