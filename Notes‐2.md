# Introduction to Python

## **Python Introduction**

> ### `Python Intro`
>
> [Automate the Boring Stuff (Where this text comes from)](https://automatetheboringstuff.com/chapter0/)
> 
> A computer is like a Swiss Army knife that you can configure for countless tasks. Many people spend hours clicking and typing to perform repetitive tasks, unaware that the machine they’re using could do their job in seconds if they gave it the right instructions.

> ### `What is Programming?`
>
> _**Programming is simply the act of entering instructions for the computer to perform.**_ These instructions might crunch some numbers, modify text, look up information in files, or communicate with other computers over the Internet.
>
> All programs use basic instructions as building blocks. Here are a few of the most common ones, in English:
> * “Do this; then do that.”
>
> * “If this condition is true, perform this action; otherwise, do that action.”
>
> * “Do this action that number of times.”
>
> * “Keep doing that until this condition is true.”
>
> You can combine these building blocks to implement more intricate decisions, too. Here are the programming instructions, called the source code, for a simple program written in the Python programming language. Starting at the top, the Python software runs each line of code (some lines are run only if a certain condition is true or else Python runs some other line) until it reaches the bottom.
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0c5e3dc2-d92d-441a-b391-08419ce5ed89)
> * First, the file SecretPasswordFile.txt is opened, and the secret password in it is read 
>
> * Then, the user is prompted to input a password (from the keyboard)
>
> * These two passwords are compared, and if they’re the same, the program prints Access granted to the screen 
>
> * Next, the program checks to see whether the password is 12345, and hints that this choice might not be the best for a password
>
> * If the passwords are not the same, the program prints Access denied to the screen

> ### `What Is Python?`
>
> Python refers to the Python programming language (with syntax rules for writing what is considered valid Python code) and the Python interpreter software that reads source code (written in the Python language) and performs its instructions.
>
> The Python interpreter is free to download from [http://python.org/Links to an external site.](http://python.org/), and there are versions for Linux, OS X, and Windows. 
>
> The name Python comes from the surreal British comedy group Monty Python, not from the snake. Python programmers are affectionately called Pythonistas, and both Monty Python and Serpentine references usually pepper Python tutorials and documentation.

> ### `Programmers Don’t Need to Know Much Math`
>
> Actually, most programming doesn’t require math beyond basic arithmetic. In fact, being good at programming isn’t that different from being good at solving Sudoku puzzles.
>
> To solve a Sudoku puzzle, the numbers 1 through 9 must be filled in for each row, each column, and each 3×3 interior square of the full 9×9 board. You find a solution by applying deduction and logic from the starting numbers
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ec9323b0-0f08-4f2d-a6f1-aeb33b7084a3)
> Just because Sudoku involves numbers doesn’t mean you have to be good at math to figure out the solution. The same is true of programming. Like solving a Sudoku puzzle, writing programs involves breaking down a problem into individual, detailed steps.
> 
> Similarly, when debugging programs (that is, finding and fixing errors), you’ll patiently observe what the program is doing and find the cause of the bugs. And like all skills, the more you program, the better you’ll become.

> ### `Programming Is a Creative Activity`
>
> Programming is a creative task, somewhat like constructing a castle out of LEGO bricks. You start with a basic idea of what you want your castle to look like and inventory your available blocks. Then you start building. Once you’ve finished building your program, you can pretty up your code.
>
> The difference between programming and other creative activities is that when programming, you have all the raw materials you need in your computer; you don’t need to buy any additional canvas, paint, film, yarn, LEGO bricks, or electronic components. When your program is written, it can easily be shared online with the entire world.

## **Python Basics**

> ### `Python Basics`
>
> The Python programming language has a wide range of syntactical constructions, standard library functions, and interactive development environment features. >
>
> Fortunately, you can ignore most of that; you just need to learn enough to write some handy little programs. You will, however, have to learn some basic programming concepts before you can do anything. 
>
> Using the interactive shell is great for learning what basic Python instructions do, so give it a try as you follow along. You’ll remember the things you do much better than the things you only read.

> ### `Entering Expressions into the Interactive Shell`
>
> A window with the >>> prompt should appear; that’s the interactive shell. Enter 2 + 2 at the prompt to have Python do some simple math.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/3215c7dd-0004-4fb9-9b6a-ceed1710af99)
>
> The window should now show some text like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/4c438694-f1a0-4611-aba4-ace1678dd94c)
>
> You can try it right here in this interactive console:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/14eb4c31-6b1f-47ae-8496-44d46fd75c35)
>
> In Python, 2 + 2 is called an _expression_, which is the most basic kind of programming instruction in the language. Expressions consist of _values_ (such as 2) and _operators_ (such as +), and they can always _evaluate_ (that is, reduce) down to a single value. That means you can use expressions anywhere in Python code that you could also use a value.
>
> In the previous example, 2 + 2 is evaluated down to a single value, 4. A single value with no operators is also considered an expression, though it evaluates only to itself, as shown here:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5aa36501-0a39-4f8e-873b-7ac37503709d)
> 
> Errors are Okay! Programs will crash if they contain code the computer can’t understand, which will cause Python to show an error message. An error message won’t break your computer, though, so don’t be afraid to make mistakes. A crash just means the program stopped running unexpectedly. 
>
> You can also check out the resources at [http://nostarch.com/automatestuff/Links to an external site.](http://nostarch.com/automatestuff/) to see a list of common Python error messages and their meanings.
> 
> There are plenty of other operators you can use in Python expressions, too. For example, Table 1-1 lists all the math operators in Python.
>
> Table 1-1. Math Operators from Highest to Lowest Precedence
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/99f0190a-a338-4a78-9603-7bac0be862b7)
>
> The order of operations (also called _precedence_) of Python math operators is similar to that of mathematics. The ** operator is evaluated first; the *, /, //, and % operators are evaluated next, from left to right; and the + and - operators are evaluated last (also from left to right). You can use parentheses to override the usual precedence if you need to. Enter the following expressions into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ae04452f-32f9-440e-a1f7-ff821075484e)
>
> Python does the hard part of evaluating it down to a single value. Python will keep evaluating parts of the expression until it becomes a single value, as shown here.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/39447734-9dd8-46ca-bd8c-4ed9dd4e7d1a)
>
> These rules for putting operators and values together to form expressions are a fundamental part of Python as a programming language, just like the grammar rules that help us communicate. Here’s an example:
>
> * This is a grammatically correct English sentence.
>
> * This grammatically is sentence not English correct a.
>
> The second line is difficult to parse because it doesn’t follow the rules of English. Similarly, if you type in a bad Python instruction, Python won’t be able to understand it and will display a SyntaxError error message, as shown here:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/514609e5-9e38-41ad-b42d-cf3101552bfd)
>
> You can always test to see whether an instruction works by typing it into the interactive shell. Don’t worry about breaking the computer: The worst thing that could happen is that Python responds with an error message. Professional software developers get error messages while writing code all the time.






