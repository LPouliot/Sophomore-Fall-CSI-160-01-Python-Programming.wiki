## Your First Program

> ### `Your First Program`
>
> ### While the interactive shell is good for running Python instructions one at a time, to write entire Python programs, you’ll type the instructions into a file editor of the Integrated Development Environment (IDE). For this course we will be using the PyCharm IDE. 
>
> ### Create a project called "Week 1".  Then create a new python file titled "first_program.py".
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/cd0b2489-8ebc-427f-86f6-9c97f577392a)
>
> ### PyCharm is a very advanced editor and IDE... it will autosave your files for you.
>
> ### Once you’ve saved, let’s run our program. Click the green play icon next to your code. Your program should run in the interactive shell window at the bottom of the screen.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/089e6dd1-552f-4823-bc99-a9cc152c860b)
>
> ### When there are no more lines of code to execute, the Python program terminates; that is, it stops running. (You can also say that the Python program exits.)

> ### `Dissecting Your Program`
>
> ### With your new program open in the file editor, let’s take a quick tour of the Python instructions it uses by looking at what each line of code does.

> ### `Comments`
>
> ### The following line is called a comment.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/cfbaf207-d593-4adb-b94f-11fbc0327493)
>
> ### Python ignores comments, and you can use them to write notes or remind yourself what the code is trying to do. Any text for the rest of the line following a hash mark (#) is part of a comment. (''' and """ works too for bigger blocks of text you need to comment ) 

> ### `The print() Function`
>
> ### The print() function displays the string value inside the parentheses on the screen.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/917bf6af-8558-41f0-bcc6-506ee8e60824)
>
> ### You can also use this function to put a blank line on the screen; just call print() with nothing in between the parentheses.

> ### `The input() Function`
>
> ### The input() function waits for the user to type some text on the keyboard and press ENTER.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/18e01b30-4310-4699-a029-68db1ac0889e)
>
> ### This function call evaluates to a string equal to the user’s text, and the previous line of code assigns the myName variable to this string value. 
>
> ### You can think of the input() function call as an expression that evaluates to whatever string the user typed in. If the user entered 'Al', then the expression would evaluate to myName = 'Al'.

> ### `Printing the User’s Name`
>
> ### The following call to print() actually contains the expression 'It is good to meet you, ' + myName between the parentheses.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b291dc6b-09a7-4786-b33b-8c1e1df3b09c)
>
> ### Remember that expressions can always evaluate to a single value. If 'Al' is the value stored in myName on the previous line, then this expression evaluates to 'It is good to meet you, Al'. This single string value is then passed to print(), which prints it on the screen.

> ### `The len() Function`
>
> ### You can pass the len() function a string value (or a variable containing a string), and the function evaluates to the integer value of the number of characters in that string.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2064bc3a-d09a-4117-8658-a24109ed2543)
>
> ### Just like those examples, len(myName) evaluates to an integer. It is then passed to print() to be displayed on the screen. Notice that print() allows you to pass it either integer values or string values. But notice the error that shows up when you type the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8e8a582d-8ab0-472b-a515-4122931d837f)
>
> ### The print() function isn’t causing that error, but rather it’s the expression you tried to pass to print(). You get the same error message if you type the expression into the interactive shell on its own.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2c2859c6-b4e7-4835-ace9-f49845ae1d30)
>
> ### Python gives an error because you can use the + operator only to add two integers together or concatenate two strings. You can’t add an integer to a string because this is ungrammatical in Python. You can fix this by using a string version of the integer instead, as explained in the next section.

> ### `The str(), int(), and float() Functions`
>
> ### If you want to concatenate an integer such as 29 with a string to pass to print(), you’ll need to get the value '29', which is the string form of 29. The str() function can be passed an integer value and will evaluate to a string value version of it, as follows:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d547d96e-584b-428b-933f-edeca4c46ee2)
>
> ### Because str(29) evaluates to '29', the expression 'I am ' + str(29) + ' years old.' evaluates to 'I am ' + '29' + ' years old.', which in turn evaluates to 'I am 29 years old.'. This is the value that is passed to the print() function.
>
> ### The str(), int(), and float() functions will evaluate to the string, integer, and floating-point forms of the value you pass, respectively. Try converting some values in the interactive shell with these functions, and watch what happens.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7f110671-38f2-4f07-bbfc-b000ed12884c)
>
> ### The previous examples call the str(), int(), and float() functions and pass them values of the other data types to obtain a string, integer, or floating-point form of those values.
>
> ### The str() function is handy when you have an integer or float that you want to concatenate to a string. The int() function is also helpful if you have a number as a string value that you want to use in some mathematics. 
>
> ### For example, the input() function always returns a string, even if the user enters a number. Enter spam = input() into the interactive shell and enter 101 when it waits for your text.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9331db8c-bdcb-4544-936e-e49cd6a17ed0)
>
> ### The value stored inside spam isn’t the integer 101 but the string '101'. If you want to do math using the value in spam, use the int() function to get the integer form of spam and then store this as the new value in spam.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/382691b1-9034-47b1-ab3c-df7e448e9aef)
>
> ### Now you should be able to treat the spam variable as an integer instead of a string.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a36331ae-dcb6-4995-88ea-510a9f6f7925)
>
> ### Note that if you pass a value to int() that it cannot evaluate as an integer, Python will display an error message.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d2cb1224-d0c1-4db0-8812-e43ee259efb3)
>
> ### The int() function is also useful if you need to round a floating-point number down. If you want to round a floating-point number up, just add 1 to it afterward.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/aebae53f-f19a-4a98-8b91-e6d232310f3f)
>
> ### In your program, you used the int() and str() functions in the last three lines to get a value of the appropriate data type for the code.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/049994e7-43fe-4e64-9d5b-4b578d6d0b59)
>
> ### The myAge variable contains the value returned from input(). Because the input() function always returns a string (even if the user typed in a number), you can use the int(myAge) code to return an integer value of the string in myAge. This integer value is then added to 1 in the expression int(myAge) + 1.
>
> ### The result of this addition is passed to the str() function: str(int(myAge) + 1). The string value returned is then concatenated with the strings 'You will be ' and ' in a year.' to evaluate to one large string value. This large string is finally passed to print() to be displayed on the screen.
>
> ### Let’s say the user enters the string '4' for myAge. The string '4' is converted to an integer, so you can add one to it. The result is 5. The str() function converts the result back to a string, so you can concatenate it with the second string, 'in a year.', to create the final message. These evaluation steps would look something like Figure 1-4.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/4b1aeeca-f4c6-493f-a981-0477650a6181)

> ### `Text and Number Equivalence`
>
> ### Although the string value of a number is considered a completely different value from the integer or floating-point version, an integer can be equal to a floating point.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/73cd9bee-a4cf-4a3a-bd2e-c330e148dead)
> 
> ### You can compute expressions with a calculator or type string concatenations with a word processor. You can even do string replication easily by copying and pasting text. But expressions, and their component values—operators, variables, and function calls—are the basic building blocks that make programs. Once you know how to handle these elements, you will be able to instruct Python to operate on large amounts of data for you.
>
> ### It is good to remember the different types of operators (+, -, *, /, //, %, and ** for math operations, and + and * for string operations) and the three data types (integers, floating-point numbers, and strings) introduced in this chapter.
>
> ### A few different functions were introduced as well. The print() and input() functions handle simple text output (to the screen) and input (from the keyboard). The len() function takes a string and evaluates to an int of the number of characters in the string. The str(), int(), and float() functions will evaluate to the string, integer, or floating-point number form of the value they are passed.

> ### `Hint!`
>
> ### Did you know you can press the 'up arrow' when you are in the interactive Python shell to bring up the last expression you used. You can press it multiple times to cycle back in the history of expressions you have tried.








