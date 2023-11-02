# Files, Functions, and Error Handling

## Debugging Overview 

## Debugging 
>
> One of the most important skills you need to acquire is the ability to debug your programs. Debugging might be the most under-appreciated, and under-taught, skill in introductory computer science.
>
> Debugging is a skill that you need to master over time, and some of the tips and tricks are specific to different aspects of Python programming.
>
> As programmers, we spend 99% of our time trying to get our program to work. We struggle, we stress, we spend hours deep in frustration trying to get our program to execute correctly. Then when we do get it going we celebrate, hand it in, and move on to the next homework assignment or programming task. 
>
> But here is the secret, when you are successful, you are happy, your brain releases a bit of chemical that makes you feel good. You need to organize your programming so that you have lots of little successes. It turns out your brain doesn’t care all that much if you have successfully written hello world, or a fast Fourier transform (trust me it's hard) you still get that little release that makes you happy.
>
> When you are happy you want to go on and solve the next little problem. Essentially I’m telling you to: start small, get something small working, and then add to it.


## How to Avoid Debugging
>
> Perhaps the most important lesson in debugging is that it is largely avoidable – if you work carefully.

> ## `START SMALL`
>
> This is probably the single biggest piece of advice for programmers at every level. Of course, it's tempting to sit down and crank out an entire program at once. 
>
> But, when the program – inevitably – does not work then you have a myriad of options for things that might be wrong. Where to start? Where to look first? How to figure out what went wrong?
>
> So, start with something really small. Maybe just two lines and then make sure that runs ok. Hitting the run button is quick and easy, and gives you immediate feedback about whether what you have just done is ok or not. 
>
> Another immediate benefit of having something small working is that you have something to turn in. Turning in a small, incomplete program, is almost always better than nothing.

> ## `KEEP IT WORKING`
>
> Once you have a small part of your program working the next step is to figure out something small to add to it. 
>
> If you keep adding small pieces of the program one at a time, it is much easier to figure out what went wrong, as it is most likely that the problem is going to be in the new code you have just added.

> ## `GET SOMETHING WORKING AND KEEP IT WORKING`
>
> a mantra that you can repeat throughout your career. It’s a great way to avoid the frustrations mentioned above.
>
> Every time you have a little success, your brain releases a tiny bit of chemical that makes you happy. So, you can keep yourself happy and make programming more enjoyable by creating lots of small victories for yourself.

> # `EXAMPLES:`
> 
> Ask the user for the time now (in hours 0 - 23), and ask for the number of hours to wait. Your program should output what the time will be on the clock when the alarm goes off.
>
> So, where to start? The problem requires two pieces of input from the user, so let’s start there and make sure we can get the data we need.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a4f94cfb-1897-4635-886c-ac7b030704c4)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/cbe7b74e-cf33-4af0-8e88-d16e54c9e2b4)
>
> So far so good. Now let’s take the next step. We need to figure out what the time will be after waiting wait_time number of hours.
> 
> A good first approximation to that is to simply add wait_time to current_time and print out the result. So let's try that.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/83d50d48-e3fb-4141-80b4-ce05aac46e69)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d1288bbc-4bbf-4e10-97ba-370eb46e7026)
>
> Hmm, when you run that example you see that something funny has happened.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c5f0cf73-517e-41d9-970e-41afab3790b9)
>
> This error was probably pretty simple to spot because we printed out the value of final_time and it is easy to see that the numbers were just concatenated together rather than added
> 
> So what do we do about the problem? We will need to convert both current_time and wait_time to int. At this stage of your programming development, it can be a good idea to include the type of the variable in the variable name itself 
>
> So let’s look at another iteration of the program that does that, and the conversion to integer.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/dfc98008-5d13-45bc-8904-f98c4acf1066)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1cae048d-f686-4685-bbb4-76a7fbda70a4)
>
> Now, that's a lot better, and in fact depending on the hours you chose, it may be exactly right. If you entered 8 for the current time and 5 for the wait time then 13 is correct. But if you entered 17 (5pm) for the hours and 9 for the wait time then the result of 26 is not correct.
> 
> This illustrates an important aspect of **testing**, which is that it is important to test your code on a range of inputs. It is especially important to test your code on **boundary conditions**.
>
> In this case, you would want to test your program for hours including 0, 23, and some in between. You would want to test your wait times for 0, and some really large numbers. What about negative numbers? 
>
> Negative numbers don’t make sense, but since we don’t really have the tools to deal with telling the user when something is wrong we will not worry about that just yet.
>
> So finally we need to account for those numbers that are bigger than 23. For this we will need one final step, using the modulo operator.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9cabdfb0-533b-484c-92ed-6711dfdd5390)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2e4c7cf7-12a2-45bc-b3d8-ff82bc68e77a)
>
> Of course even in this simple progression, there are other ways you could have gone astray. PyCharm gives us a toolset for walking through our code that we will go through next.

## PyCharm's Debugger 
>
>**_Debugger tool in the up right corner_** 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7bbf0618-ccc6-4260-841f-6035ec8b60e4)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/93b840af-7d0b-43ed-be4e-751ca75e69bb)
>
> **_Add a Breakpoint. It finds the point and stops and goes into detail (can be more than one breakpoint)_**
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e1dd57fc-dba3-4536-b2c9-038c2db6a543)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e634154f-bb1f-4211-81e0-4c8d26492e4a)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/61268269-30e4-4f62-bd8d-4d5ebedcb24c))
>
>**_ To resume the program_**
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1ff8366e-24c8-4616-a9d9-c039dce9b98d)
>
> **`To get into Step Into, goes into the code and the parts following it`**
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f6b57383-3df7-4e6a-8587-8db5b943e6c5)
>
> **_To get into Step Over, goes over code and into the next area_**
**_>_**
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b97ae8b4-10d7-44fb-b3a5-70019d85153d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1e2f5a5d-9a11-457f-8912-01ef135c30d7)
>
**__Evaluate Expression_**
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/dc27999d-adc7-4dc1-97ea-246bc67a3ebf)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b4268f3b-c576-4bf1-8dfa-b5ef48f3368c)
>
> **_Frames_**
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/beb71767-603f-4276-a4aa-48886f9b4902)


## Error Handling
>
> **_Try Accept Blocks_** 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/38bb85ed-53bb-4b8a-86d0-e8efbf953b84)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/502b7776-1a82-404f-ab41-f3f0c2af25f3)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/78fad114-3113-4d92-a565-70a5093879c2)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8d83735a-cc71-4b22-988d-b70177427fa8)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/24542df5-5e90-4f80-bd31-63671105b0ed)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/cb325944-3089-4f35-b736-873a76b4074d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d3382bd9-8fd6-45ae-a95d-e4d490ae6b62)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7744bfc5-130f-4e41-81b8-50a4e87b44b4)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/73831279-343a-42c8-940b-0abf3c22b7d0)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/55945bb8-64b6-4451-9a59-74bbe190ef9e)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/28cf49dd-5934-434a-99d8-64ebd5b8b38c)


## Error Handling 
>
> ## `Errors and Exceptions`
>
> Until now error messages haven’t been more than mentioned, but if you have tried out the examples you have probably seen some. There are (at least) two distinguishable kinds of errors: **syntax errors and exceptions**.

> ## `Syntax Errors`
>
> Syntax errors, also known as parsing errors, are perhaps the most common kind of complaint you get while you are still learning Python:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/4ab8ebb3-258a-4e9b-a7f6-7fca747c0ad4)
>
> The parser repeats the offending line and displays a little ‘arrow’ pointing at the earliest point in the line where the error was detected. 
>
> The error is caused by (or at least detected at) the token preceding the arrow: in the example, the error is detected at the function [print()](https://docs.python.org/3/library/functions.html#print), since a colon (':') is missing before it. File name and line number are printed so you know where to look in case the input came from a script.

> ## `Exceptions`
>
> Even if a statement or expression is syntactically correct, it may cause an error when an attempt is made to execute it.
>
> Errors detected during execution are called exceptions and are not unconditionally fatal: you will soon learn how to handle them in Python programs.
>
> Most exceptions are not handled by programs, however, and result in error messages as shown here:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b5c11efc-c7d8-4ada-8fb6-573519589ea5)
>
> The last line of the error message indicates what happened. Exceptions come in different types, and the type is printed as part of the message: the types in the example are [ZeroDivisionError](https://docs.python.org/3/library/exceptions.html#ZeroDivisionError), [NameError](https://docs.python.org/3/library/exceptions.html#NameError) and [TypeError](https://docs.python.org/3/library/exceptions.html#TypeError).
>
> The string printed as the exception type is the name of the built-in exception that occurred. This is true for all built-in exceptions, but need not be true for user-defined exceptions (although it is a useful convention). Standard exception names are built-in identifiers (not reserved keywords).
>
>  The rest of the line provides detail based on the type of exception and what caused it.
>
> The preceding part of the error message shows the context where the exception occurred, in the form of a stack traceback. In general it contains a stack traceback listing source lines; however, it will not display lines read from standard input.
>
> [Built-in Exceptions](https://docs.python.org/3/library/exceptions.html#bltin-exceptions) lists the built-in exceptions and their meanings.

> ## `Handling Exceptions`
>
> It is possible to write programs that handle selected exceptions. Look at the following example, which asks the user for input until a valid integer has been entered, but allows the user to interrupt the program (using Control-C or whatever the operating system supports)
>
> note that a user-generated interruption is signalled by raising the [KeyboardInterrupt](https://docs.python.org/3/library/exceptions.html#KeyboardInterrupt) exception.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/dcfd2c5a-b4dc-4f5b-b21e-845d657fdc4a)
>
> The [try](https://docs.python.org/3/reference/compound_stmts.html#try) statement works as follows.
>
> * First, the try clause (the statement(s) between the [try](https://docs.python.org/3/reference/compound_stmts.html#try) and [except](https://docs.python.org/3/reference/compound_stmts.html#except) keywords) is executed.
> * If no exception occurs, the except clause is skipped and execution of the [try](https://docs.python.org/3/reference/compound_stmts.html#try) statement is finished.
> * If an exception occurs during execution of the [try](https://docs.python.org/3/reference/compound_stmts.html#try) clause, the rest of the clause is skipped. Then, if its type matches the [except](https://docs.python.org/3/reference/compound_stmts.html#except)ion named after the except keyword, the except clause is executed, and then execution continues after the try/except block.
> * If an exception occurs which does not match the exception named in the except clause, it is passed on to outer [try](https://docs.python.org/3/reference/compound_stmts.html#try) statements; if no handler is found, it is an unhandled exception and execution stops with a message as shown above.
>
> A [try](https://docs.python.org/3/reference/compound_stmts.html#try) statement may have more than one except clause, to specify handlers for different exceptions. At most one handler will be executed.
>
> Handlers only handle exceptions that occur in the corresponding try clause, not in other handlers of the same try statement. An except clause may name multiple exceptions as a parenthesized tuple, for example:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8c9bdb68-f264-4af3-854b-a92a882812fc)
>
> A class in an [except](https://docs.python.org/3/reference/compound_stmts.html#except) clause is compatible with an exception if it is the same class or a base class thereof (but not the other way around — an except clause listing a derived class is not compatible with a base class). For example, the following code will print B, C, D in that order:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/24936885-55b3-4972-aff7-bc8e6953a0e2)
>
> Note that if the except clauses were reversed (with except B first), it would have printed B, B, B — the first matching except clause is triggered.
>
> When an exception occurs, it may have associated values, also known as the exception’s arguments. The presence and types of the arguments depend on the exception type.
>
> The except clause may specify a variable after the exception name. The variable is bound to the exception instance which typically has an args attribute that stores the arguments.
>
> For convenience, builtin exception types define [__str__()](https://docs.python.org/3/reference/datamodel.html#object.__str__) to print all the arguments without explicitly accessing .args.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/bb6b3406-336c-4422-a5aa-610df4e506c7)
>
> The exception’s [__str__()](https://docs.python.org/3/reference/datamodel.html#object.__str__) output is printed as the last part (‘detail’) of the message for unhandled exceptions.
>
> [BaseException](https://docs.python.org/3/library/exceptions.html#BaseException) is the common base class of all exceptions. One of its subclasses, [Exception](https://docs.python.org/3/library/exceptions.html#Exception), is the base class of all the non-fatal exceptions.
>
> Exceptions which are not subclasses of [Exception](https://docs.python.org/3/library/exceptions.html#Exception) are not typically handled, because they are used to indicate that the program should terminate. They include [SystemExit](https://docs.python.org/3/library/exceptions.html#SystemExit) which is raised by [sys.exit()](https://docs.python.org/3/library/sys.html#sys.exit) and [KeyboardInterrupt](https://docs.python.org/3/library/exceptions.html#KeyboardInterrupt) which is raised when a user wishes to interrupt the program.
>
> [Exception](https://docs.python.org/3/library/exceptions.html#Exception) can be used as a wildcard that catches (almost) everything. However, it is good practice to be as specific as possible with the types of exceptions that we intend to handle, and to allow any unexpected exceptions to propagate on.
>
> The most common pattern for handling [Exception](https://docs.python.org/3/library/exceptions.html#Exception) is to print or log the exception and then re-raise it (allowing a caller to handle the exception as well):
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/02c198bc-3bbf-48cd-8074-0c89d56a84ff)
>
> The [try](https://docs.python.org/3/reference/compound_stmts.html#try) … [except](https://docs.python.org/3/reference/compound_stmts.html#except) statement has an optional else clause, which, when present, must follow all except clauses. It is useful for code that must be executed if the try clause does not raise an exception. For example: 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9db4b062-2956-4d02-be87-2f5c884303ba)
>
> The use of the else clause is better than adding additional code to the [try](https://docs.python.org/3/reference/compound_stmts.html#try) clause because it avoids accidentally catching an exception that wasn’t raised by the code being protected by the try … except statement.
>
> Exception handlers do not handle only exceptions that occur immediately in the try clause, but also those that occur inside functions that are called (even indirectly) in the try clause. For example:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5416ad76-576f-4792-b54f-c0150e166139)

> ## `Raising Exceptions`
>
> The [raise](https://docs.python.org/3/reference/simple_stmts.html#raise) statement allows the programmer to force a specified exception to occur. For example:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5b9b10e0-592c-412a-8fa2-f7f0fd6a4c82)
>
> The sole argument to [raise](https://docs.python.org/3/reference/simple_stmts.html#raise) indicates the exception to be raised. This must be either an exception instance or an exception class (a class that derives from [BaseException](https://docs.python.org/3/library/exceptions.html#BaseException), such as [Exception](https://docs.python.org/3/library/exceptions.html#Exception) or one of its subclasses). If an exception class is passed, it will be implicitly instantiated by calling its constructor with no arguments:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9109d059-2986-4d6b-b70c-3eae1ba48563)
>
> If you need to determine whether an exception was raised but don’t intend to handle it, a simpler form of the [raise](https://docs.python.org/3/reference/simple_stmts.html#raise) statement allows you to re-raise the exception:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/735b2e50-0cca-4f10-8257-ab4e6b16b2ca)

> ## `Exception Chaining`
>
> If an unhandled exception occurs inside an [except](https://docs.python.org/3/reference/compound_stmts.html#except) section, it will have the exception being handled attached to it and included in the error message:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/faea1965-5aaa-4e22-b840-b4b906470b5c)
>
> To indicate that an exception is a direct consequence of another, the [raise](https://docs.python.org/3/reference/simple_stmts.html#raise) statement allows an optional [from](https://docs.python.org/3/reference/simple_stmts.html#raise) clause:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/37a6c9c5-0278-4b2c-a009-858f508e7ddf)
>
> This can be useful when you are transforming exceptions. For example:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/bbbe1f3a-9324-424b-93cb-af5f26bed795)
>
> It also allows disabling automatic exception chaining using the from None idiom:
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ac51ddd1-8f8a-48ca-a323-8dddf6de7913)
>
> For more information about chaining mechanics, see [Built-in Exceptions](https://docs.python.org/3/library/exceptions.html#bltin-exceptions)

> ## `User-defined Exceptions`
>
> Programs may name their own exceptions by creating a new exception class (see [Classes](https://docs.python.org/3/tutorial/classes.html#tut-classes) for more about Python classes). [Exception](https://docs.python.org/3/library/exceptions.html#Exception)s should typically be derived from the Exception class, either directly or indirectly.
>
> Exception classes can be defined which do anything any other class can do, but are usually kept simple, often only offering a number of attributes that allow information about the error to be extracted by handlers for the exception.
> 
> Most exceptions are defined with names that end in “Error”, similar to the naming of the standard exceptions.
> 
> Many standard modules define their own exceptions to report errors that may occur in functions they define.

> ## `Defining Clean-up Actions`
>
> The [try](https://docs.python.org/3/reference/compound_stmts.html#try) statement has another optional clause which is intended to define clean-up actions that must be executed under all circumstances. For example:
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1280b8b1-b26a-4cd1-8eb8-67cc80bbb49a)
>
> If a [finally](https://docs.python.org/3/reference/compound_stmts.html#finally) clause is present, the finally clause will execute as the last task before the [try](https://docs.python.org/3/reference/compound_stmts.html#try) statement completes. The finally clause runs whether or not the try statement produces an exception. The following points discuss more complex cases when an exception occurs:
>
> **If an exception occurs during execution of the try clause, the [except](https://docs.python.org/3/reference/compound_stmts.html#except)ion may be handled by an except clause. If the exception is not handled by an except clause, the exception is re-raised after the finally clause has been executed.**
> **An exception could occur during execution of an except or else clause. Again, the exception is re-raised after the finally clause has been executed.**
> **If the finally clause executes a [break](https://docs.python.org/3/reference/simple_stmts.html#break), [continue](https://docs.python.org/3/reference/simple_stmts.html#continue) or [return](https://docs.python.org/3/reference/simple_stmts.html#return) statement, exceptions are not re-raised.**
> **If the try statement reaches a [break](https://docs.python.org/3/reference/simple_stmts.html#break), [continue](https://docs.python.org/3/reference/simple_stmts.html#continue) or [return](https://docs.python.org/3/reference/simple_stmts.html#return) statement, the finally clause will execute just prior to the break, continue or return statement’s execution.**
> **If a finally clause includes a return statement, the returned value will be the one from the finally clause’s return statement, not the value from the try clause’s return statement.**
>
> For example:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d3c1fdcb-78eb-444f-bc30-c7c4313c119d)
>
> A more complicated example:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/46623766-71ed-4cd6-9f03-4331a2a5e96f)
>
> As you can see, the [finally](https://docs.python.org/3/reference/compound_stmts.html#finally) clause is executed in any event. The [TypeError](https://docs.python.org/3/library/exceptions.html#TypeError) raised by dividing two strings is not handled by the [except](https://docs.python.org/3/reference/compound_stmts.html#except) clause and therefore re-raised after the finally clause has been executed.
> 
> In real world applications, the [finally](https://docs.python.org/3/reference/compound_stmts.html#finally) clause is useful for releasing external resources (such as files or network connections), regardless of whether the use of the resource was successful.

> ## `Predefined Clean-up Actions`
>
> Some objects define standard clean-up actions to be undertaken when the object is no longer needed, regardless of whether or not the operation using the object succeeded or failed. Look at the following example, which tries to open a file and print its contents to the screen.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/76cf7a88-68b3-49f7-9475-15e1c4ccc29e)
>
> The problem with this code is that it leaves the file open for an indeterminate amount of time after this part of the code has finished executing. This is not an issue in simple scripts, but can be a problem for larger applications. The [with](https://docs.python.org/3/reference/compound_stmts.html#with) statement allows objects like files to be used in a way that ensures they are always cleaned up promptly and correctly.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/89f0862b-b582-4240-bc99-fa09cef36751)
>
> After the statement is executed, the file f is always closed, even if a problem was encountered while processing the lines. Objects which, like files, provide predefined clean-up actions will indicate this in their documentation.

> ## `Raising and Handling Multiple Unrelated Exceptions`
>
> There are situations where it is necessary to report several exceptions that have occurred. This is often the case in concurrency frameworks, when several tasks may have failed in parallel, but there are also other use cases where it is desirable to continue execution and collect multiple errors rather than raise the first exception.
>
> The builtin [ExceptionGroup](https://docs.python.org/3/library/exceptions.html#ExceptionGroup) wraps a list of exception instances so that they can be raised together. It is an exception itself, so it can be caught like any other exception.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8c5ea410-d8ef-476d-a8fa-4551a92e4a7e)
>
> By using except* instead of except, we can selectively handle only the exceptions in the group that match a certain type. In the following example, which shows a nested exception group, each except* clause extracts from the group exceptions of a certain type while letting all other exceptions propagate to other clauses and eventually to be reraised.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/aff0a028-3d1e-416d-bf5b-dab5dbcee9bf)
>
> Note that the exceptions nested in an exception group must be instances, not types. This is because in practice the exceptions would typically be ones that have already been raised and caught by the program, along the following pattern:
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/fae69a3c-56fc-41f1-90bd-e99fe210157b)

> ## `Enriching Exceptions with Notes`
>
> When an exception is created in order to be raised, it is usually initialized with information that describes the error that has occurred. There are cases where it is useful to add information after the exception was caught. For this purpose, exceptions have a method add_note(note) that accepts a string and adds it to the exception’s notes list. The standard traceback rendering includes all notes, in the order they were added, after the exception.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c8e2ebaf-5027-4679-b39f-d6423e55d5a9)
>
> For example, when collecting exceptions into an exception group, we may want to add context information for the individual errors. In the following each exception in the group has a note indicating when this error has occurred.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/53256f04-e390-4423-9a34-b9861f69b968)


## Functions (Advanced)
>
> *Sorry*
>
> [Link to the video](https://www.youtube.com/watch?v=9Os0o3wzS_I&t=1247s) 


## File I/O (Input/Output)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5cc8e25b-4812-4b53-bacf-2e3a47ded2f1)
> 
> Regular open, for reading, not specified 
>
![image](https://githdub.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/6e298173-802d-4586-ae71-f14b0b369502)
>
> Reading, specified 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7727bbd9-215d-4ece-8a36-dc12f24cfe16)
>
> Write, Specified 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2de70290-5e7f-480d-bf0f-c501ea3a1b3d)
>
> Append, specified 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b8f88004-62c1-4c8e-9cb2-4854d74e7493)
>
> Read and write
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b63ed00f-0a9f-4add-a63f-0083f796c00b)
>
> Start and close file 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a8b025c9-1ca2-4e7d-bf13-5bd128fe4441)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ee926b82-fd7d-4701-956d-3426939e14a4)
>
> Check mode
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/43d81a76-68f2-400a-8914-276946d5d207)
>
> Context Manager 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/6e9ed986-fd5c-4024-b8a2-67d18e5ccfef)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/6f46d91e-c4f3-42d4-95b3-b0613398c7f6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/57819341-34ab-4409-9100-ef7bd04d0a6b)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/81bfbe99-2e9c-41da-b448-bfe632d415c2)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5ecb17ea-3e43-4275-b0d6-3af80526fed4)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f1e24e9c-cc24-4983-a3fd-d99037dd049f)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1aee67da-2329-42c6-9f2d-d3d999dff603)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d3ba9f66-0c3d-4006-9cfd-e9a9d433e16d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/6cbfbfdb-4890-46d5-a819-2a066ecc79c6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f8abce0a-0155-4858-be47-3b4459c83528)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/67c624c4-b4ee-46d2-8fa1-4a7785434ef7)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2ff69c7a-ad3a-48ec-ae6d-559e982ea6c2)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/78440280-7a52-4b45-b975-f4c6d8a9393c)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5c13071d-34e5-4446-ae29-508e756ae150)
>
> Using Write, not read
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/4e939737-6e61-4cee-b06a-6384a7817c84)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f41ef40c-3bfe-4254-a3b9-5769ab2f94bc)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/16476217-508d-4b75-ae47-eccf21ad3637)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0df3672c-b81b-424c-9fa9-65270bc9501c)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b08011bc-912a-4ce6-b05c-87c452ab1bda)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/6579616a-ab2d-4c66-9eb0-955d7069ef12)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2dc72a38-901d-4392-8af2-798d03074768)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/39e3e18d-8307-45dd-9f64-6036c2578e45)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c4eaf5cf-175a-4bf0-abc3-a7680860e45f)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/553bf6d7-8353-4947-9d6c-b863b92b7a97)
>
> Pull it all together: use read and write together on many files
>
> Deleted the new file 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/dd07f6ac-71b3-4f28-9555-ff4a8854d452)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8ee6a1fd-4b25-4f8f-a38a-59ccd08f959c)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/32aa8d2a-b23e-4769-b5f7-c246f086987b)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/3730fd0d-dca9-41af-979a-6c925c37c230)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a173401c-21ad-428e-b03f-08a68ac12133)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/3730fd0d-dca9-41af-979a-6c925c37c230)


