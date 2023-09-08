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

## The Integer, Floating-Point, and String Data Types

> ### `The Integer, Floating-Point, and String Data Types`
> 
> ### Remember, expressions are just values combined with operators, and they always evaluate down to a single value.
> 
> ### _A data type_ is a category for values, and every value belongs to exactly one data type. The most common data types in Python are listed in Table 1-2. The values -2 and 30, for example, are said to be _integer_ values. The integer (or int) data type indicates values that are whole numbers. Numbers with a decimal point, such as 3.14, are called _floating-point numbers_ (or floats). Note that even though the value 42 is an integer, the value 42.0 would be a floating-point number.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c026e6fb-37db-4993-91c2-8986bae3b442)
>
> ### Python programs can also have text values called _strings_, or strs (pronounced “stirs”). Always surround your string in single quote (') characters (as in 'Hello' or 'Goodbye cruel world!') so Python knows where the string begins and ends. You can even have a string with no characters in it, '', called a _blank string_. We will cover strings in more detail in later weeks.
>
> ### If you ever see the error message ( SyntaxError: EOL while scanning string literal ), you probably forgot the final single quote character at the end of the string, such as in this example:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ba80c116-0994-4fa9-bfbf-daf968df7318)


> ### `String Concatenation and Replication`
>
> ### The meaning of an operator may change based on the data types of the values next to it. For example, + is the addition operator when it operates on two integers or floating-point values. However, when + is used on two string values, it joins the strings as the string concatenation operator. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9370cd1c-fde3-4e49-919a-c6beffcbaec6)
>
> ### The expression evaluates down to a single, new string value that combines the text of the two strings. However, if you try to use the + operator on a string and an integer value, Python will not know how to handle this, and it will display an error message.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/10565d8e-fe94-4ea5-8314-edfe22ce49e2)
>
> ### The error message Can't convert 'int' object to str implicitly means that Python thought you were trying to concatenate an integer to the string 'Alice'. Your code will have to explicitly convert the integer to a string because Python cannot do this automatically. (We'll cover how to do this later on)
>
> ### The * operator is used for multiplication when it operates on two integer or floating-point values. But when the * operator is used on one string value and one integer value, it becomes the string replication operator. Enter a string multiplied by a number into the interactive shell to see this in action.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/97d67c4b-d4b5-408f-865b-ca4a63ee2ca4)
>
> ### The expression evaluates down to a single string value that repeats the original a number of times equal to the integer value. String replication is a useful trick, but it’s not used as often as string concatenation.
>
> ### The * operator can be used with only two numeric values (for multiplication) or one string value and one integer value (for string replication). Otherwise, Python will just display an error message.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/36cd299f-0f9e-46bf-9699-903e2aaf925d)
>
> ### It makes sense that Python wouldn’t understand these expressions: You can’t multiply two words, and it’s hard to replicate an arbitrary string a fractional number of times.

> ### `Storing Values in Variables`
> 
> ### A _variable_ is like a box in the computer’s memory where you can store a single value. If you want to use the result of an evaluated expression later in your program, you can save it inside a variable.
>
> ### `Assignment Statements`
> 
> ### You’ll store values in variables with an _assignment statement._ An assignment statement consists of a variable name, an equal sign (called the _assignment operator_), and the value to be stored. If you enter the assignment statement spam = 42, then a variable named spam will have the integer value 42 stored in it.
>
> ### Figure 1-2. spam = 42 is like telling the program, “The variable spam now has the integer value 42 in it.”
>
> ### For example, enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9a539502-9493-45f8-9b14-3d2ecbbd9be4)
>
> ### A variable is _initialized_ (or created) the first time a value is stored in it ➊. After that, you can use it in expressions with other variables and values ➋. When a variable is assigned a new value ➌, the old value is forgotten, which is why spam evaluated to 42 instead of 40 at the end of the example. This is called _overwriting_ the variable. Enter the following code into the interactive shell to try overwriting a string:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b22ed633-9cbe-4675-ad57-02dbf12b43e0)


> ### `Variable Names`
>
> ### Table 1-3 has examples of legal variable names. You can name a variable anything as long as it obeys the following three rules:
>
> * ### It can be only one word.
>
> * ### It can use only letters, numbers, and the underscore (_) character.
>
> * ### It can’t begin with a number.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/708c1716-950d-45e4-bb7c-cd75a43e70f9)
>
> ### Variable names are case-sensitive, meaning that spam, SPAM, Spam, and sPaM are four different variables. It is a Python convention to start your variables with a lowercase letter. This book uses camelcase for variable names instead of underscores; that is, variables lookLikeThis instead of looking_like_this.
>
> ### A good variable name describes the data it contains. Imagine that you moved to a new house and labeled all of your moving boxes as Stuff. You’d never find anything! The variable names, spam, eggs, and bacon are used as generic names for the examples in this course and in much of Python’s documentation (inspired by the Monty Python “Spam” sketch), but in your programs, a descriptive name will help make your code more readable.

### `Integers and Floats Video`
>
> ### [Video Link](https://www.youtube.com/watch?v=khKv-8q7YmY)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0e8afd9d-4546-4bc5-aece-4aa0fda06d81)
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/76ecd687-a042-4c78-969d-e8820ef5a00e)

> ### 'Understanding Variable Types'
>
> [Link to Video](https://www.youtube.com/watch?v=KrToaEvDzdk)


> ### `Week 2: Supplemental Materials`
>
> ### Each semester students ask for additional resources.  Sometimes it helps to read a concept explained a different way.  Below you will find a few supplemental readings and resources... they are NOT needed to complete the assignments and reading them is not assigned.  They are a curated list of high quality resources if you are looking for alternative explanations of the week's topics.

> ### `Other options:`
>
> ### [Think Python Chapters 1 & 2Links to an external site.](http://proquest.safaribooksonline.com.cobalt.champlain.edu/book/programming/python/9781491939406/1dot-the-way-of-the-program/a0000000591_html) - A different approach from a programming book.
>
> ### [CodeAcademy's Python lessonLinks to an external site.](https://www.codecademy.com/learn/python) - CodeAcademy provides a pretty, hands-on interactive lesson.  It is a similar experience to the self-paced exercises in PyCharm.  Unit 1 & 2 are the best fit for this week's materials.





 





