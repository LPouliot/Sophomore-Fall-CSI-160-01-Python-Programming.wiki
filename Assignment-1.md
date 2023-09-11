# Week 2: Lab - Conversation with a Computer

### If you complete the project on Repl.it, submit the URL of your project for the assignment submission.  If you complete the assignment locally on your computer, submit the .py file.

### Write a program that has a conversation with the user. The program must ask for strings, integers and floats as input. The program must ask for at least 4 different inputs from the user. The program must reuse atleast 4 of these inputs in what it displays on the screen. The program must perform at least 2 arithmetic operations on the numbers the user inputs.  Please turn in your .py file.

### Please include comments in your code to explain how it works

### An example program run might look like (have fun with this and be creative):
>
> ‘What is your name?’
>
> * “Josh”
>
> ‘Thanks, Josh.  What is your favorite color?’
>
> * “green”
>
> ‘Mine too.  Do you also like Ice Cream?’
>
> * “No”
>
> ‘Josh, how old are you?’
>
> * “40”
>
> ‘... and how many siblings do you have?’’
>
> * “3”
>
> ‘That means you are one of 4 kid(s). Is green the favorite color of anyone else in your house?’
>
> * "No"
>
> 'How old is on of your parents?'
>
> * "75"
>
> 'That means they were likely 35 when they had you'
 

### Include the following header at the top of your file

![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/3bef1797-d433-46a4-9f37-5823257fb6be)

***
# Code Goes Under Here
***

"""DESCRIPTION OF THE MODULE GOES HERE

Author: Lily Pouliot
Class: CSI-160-01: Python Programming
Assignment: Week 2: Lab - Conversation with a Computer
Due Date: 9/15/23

Certification of Authenticity:
I certify that this is entirely my own work, except where I have given
fully-documented references to the work of others. I understand the definition
and consequences of plagiarism and acknowledge that the assessor of this
assignment may, for the purpose of assessing this assignment:
- Reproduce this assignment and provide a copy to another member of academic
- staff; and/or Communicate a copy of this assignment to a plagiarism checking
- service (which may then retain a copy of this assignment on its database for
- the purpose of future plagiarism checking)
"""

print("Hello and Welcome to my Survey!")

name = input("Please enter your name here:")
print("Hello",name,",I have some questions for you today")
# This was used to get their name, the variable is called name

length = len(name)
print("But first, the number of characters in your name is,",length)
# This was used to the length of the name using the input from the last variable

color = input("What is your favorite color:")
print(color,"?","Hmm very interesting" , name , )

color2 = input("Does your family like the color " + color + ":")
print(color2,",","Okay, let's move on")
# The two variables above ask about the person's favorite color and if their family likes the same color

animal = input("Please list your favorite mythical animal:")
print("Okay let's see what you put down-", animal,"-Very cool!")
print("Surprisingly, a favorite mythical animal can say a lot about a person")
# This is asking about the favorite mythical animal and saying that they made a good choice

sib = input("How many siblings do you have:")
sum = sib + 1
print("Very nice, you are one of the", sum ,"kids")
