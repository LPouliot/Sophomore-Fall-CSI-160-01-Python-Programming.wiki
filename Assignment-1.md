# Week 2: Lab - Conversation with a Computer

If you complete the project on Repl.it, submit the URL of your project for the assignment submission.  If you complete the assignment locally on your computer, submit the .py file.

Write a program that has a conversation with the user. The program must ask for strings, integers and floats as input. The program must ask for at least 4 different inputs from the user. The program must reuse atleast 4 of these inputs in what it displays on the screen. The program must perform at least 2 arithmetic operations on the numbers the user inputs.  Please turn in your .py file.

Please include comments in your code to explain how it works

An example program run might look like (have fun with this and be creative):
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
 

Include the following header at the top of your file

![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/3bef1797-d433-46a4-9f37-5823257fb6be)

***
# Code Goes Under Here
***

print("Hello and Welcome to my Survey!")

name = input("Please enter your name here:")
print("Hello", name ,"I have some questions for you today.")
# This was used to get their name, the variable is called name

length = len(name)
print("But just so you know, the number of characters in your name is,",length)
# This was used to the length of the name using the input from the last variable

color = input("What is your favorite color:")
print(color,"?","Hmm very interesting", name ,"...")
color2 = input("Does your family like the color " + color + ":")
print(color2,"?","Okay, let's move on.")
# The two variables above ask about the person's favorite color and if their family likes the same color

animal = input("Please list your favorite mythical animal:")
print("Okay let's see what you put down-", animal ,"-Very cool!")
print("Surprisingly, a favorite mythical animal can say a lot about a person.")
# This is asking about the favorite mythical animal and saying that they made a good choice

sib = int(input("How many siblings do you have:"))
one = 1
sum = sib + one
print("Very nice, you are one of the", sum ,"kids in your family.")
# This helps converts the number of kids with the one person taking the survey
# int converts it into an integer so the number works

print("Almost there! You have one question left.")
print(name,"You are one of our 5 precipitants today!")
people = 5
p1 = 7.75
p2 = 8.01
p3 = 6.58
p4 = 5.23
p5 = float(input("Out of 1.00 to 10.00, how did you think you did:"))
gsum = (p1 + p2 + p3 + p4 + p5)
avg = gsum / people
print("Compared to our other results, you scored:", avg, "!")
avg1 = gsum // people
print("That is", avg1 ,"Rounded to the nearest whole number.")
print("Congrats and thank you for taking the survey!")
# I created a system that compares the user's grade to the others
# The float was used for the decimal points since the integer cannot
# I used // to round the divided number 
