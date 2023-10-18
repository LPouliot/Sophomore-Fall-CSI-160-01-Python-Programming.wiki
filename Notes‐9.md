# F-Strings, Imports, Functions In Depth

### Formatting Strings
>
> F-Strings is a string formatting technique introduced in Python 3.6.  They are a much cleaner way of formatting your strings to print them to the screen.  Unless you need backward compatibility with a previous version of Python, you should utilize F-Strings.  They are the preferred way of formatting strings in this class.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e75b6259-9aac-45a0-908f-322a029d0574)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/30df5d11-56d4-4c39-b9a1-313ce34b0fa8)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/bd870f8f-bea6-4eb8-9ec2-e9e1e5cc37da)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5db30720-6faa-476c-9346-946485d82ee0)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b58bff90-465e-4e37-80d9-b633c5f3d4c1)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/833efe77-a2aa-4362-b7f9-2bdef66ce130)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/144b292b-706c-48bb-993e-f45957131fc5)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f5fbddae-2032-4e22-97e5-a1221776a68c)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a648dff6-2ed1-48a9-beec-fb5195d58cd3)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/94f5ebf3-3ea2-4ea5-a515-e08b6e2531c2)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/4742211f-b827-4ac5-98ca-ebcc522e22bc)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8de29e4e-f795-4ee9-9fc6-f8fa74d43b32)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/31b3e423-d984-4228-bc44-97bf28f5b48a)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/91e2ce67-08e3-4651-88fb-fcb7264c2880)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/33e8cb6f-b7d3-483b-b8e5-e6cdae8b3a5d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ad5093ca-8644-43ef-acd1-ebeb4d164c43)


### Importing
>
> A section of the video discusses how you can modify your python path environment variable. This is not a technique that I recommend for most purposes, but it is helpful for understanding how imports really work. In practice, there are some more elegant ways to accomplish this.
>
> Wanting to import this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d0f5ae45-4306-490d-b8fb-c031b02be7cb)
>
> Want to use the script above for this new file
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/981a5b01-9458-4928-9de1-ef68d04b920d)
>
> Using the import (The file named is called my_module) 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9bc88c07-28c7-422f-8cd4-5289f697af09)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7480538d-8b64-4a51-9e0e-819eab1ae422)
>
> Shortening the module name to make it easier 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/901f1209-60ca-46e9-9a84-f1a45bc818f4)
>
> A way to import the module itself. Only gives access to the index and not the whole module. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2d788440-c493-4fd0-938f-482fb3941f0d)
>
> If you want to include everything
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9c42dbbf-c60f-4dfb-9537-47451403a9a7)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/27fc4eb0-84ab-460f-b4a5-d21e36ee4100)
>
> How to import everything (pretty frowned upon tho, Since it is hard to tell what came from the imported module)
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7b07b99f-22d9-4194-b0dd-b5791d52933e)
>
> Importing sys.path, (the list of directories where the model was pulled from. It may be different for other computer files in the file folder)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f9f65311-b9f9-4811-a656-3392b29aa919)
>
> Importing and appending directories into the script 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5261f13e-7ecb-4021-830f-6b1f04bda392)
>
> Changing the environment variables:
>
> Start > computer > properties > advanced system settings > environment variables > new > PYTHON.PATH  Location: (depends on the desktop)
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e4e0d993-8a52-4241-b7ac-594d173748d0)
>
> Start > cmd > import my_module 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/4a7aee87-89cc-49e4-83de-2e6b67bb5d35)
>
> Using the Standard Library is used by other programmers and usually way better than what I can do lol 
> 
> Using random value
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/cbfa6a45-b1e6-47bf-bfb8-5258b7061ea5)
>
> Using math
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/3b848697-215e-4e39-9a04-84a04e492b5d)


### Functions

> ### `From the Video`
>
> Function = Mini-Program within a Program.  Can create your own functions
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2ca4ae8d-d627-4e43-8ed9-472a3f1be695)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/43016738-4a19-42c2-b528-4e46a51520d2)
>
> Refresher: 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b13f1e84-1012-4733-b544-4d3f8a7e4647)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8cf1cf61-511e-4216-a64e-0fa1941feba7)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f05c7bc6-0a67-4c9d-88c9-9ea30e7b88d6)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/770ece50-9c3f-4325-ba11-b75fe960f6ee)
>
> The none Value: value that represents a lack of a value, doesn't print anything out when it is used 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/90f7d415-ef3f-4eb3-948c-fa2e95ef2139)
>
> Keyword Arguments 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/140ad467-f6c3-46e4-ae4a-aabb7778ebaf)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d2888cab-2092-4b4a-928a-e38f8969bd61)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2f30cc39-d106-47bb-b00d-502ad9dee2f9)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e8a41129-0a02-4a52-aeee-12eb1ff4b35c)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/53c919a2-cdef-4f73-a233-0706e6876203)

> ### `Below the Vid`
>
> You’re already familiar with the print(), input(), and len() functions from the previous chapters. Python provides several built in functions like these, but you can also write your own functions. A function is like a mini-program within a program.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/04658a71-7268-4460-b3a2-2ea587fc828e)
>
> The first line is a def statement 1, which defines a function named hello(). The code in the block that follows the def statement 2 is the body of the function. This code is executed when the function is called, not when the function is first defined.
>
> The hello() lines after the function 3 are function calls. In code, a function call is just the function’s name followed by parentheses, possibly with some number of arguments in between the parentheses. When the program execution reaches these calls, it will jump to the top line in the function and begin executing the code there. When it reaches the end of the function, the execution returns to the line that called the function and continues moving through the code as before.
>
> Since this program calls hello() three times, the code in the hello() function is executed three times. When you run this program, the output looks like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9d623254-c4df-4e29-9cff-93ea63c77191)
>
> A major purpose of functions is to group code that gets executed multiple times. Without a function defined, you would have to copy and paste this code each time, and the program would look like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/4ab9c753-10bc-4238-8a22-d8f62f0dbee7)
>
> In general, you always want to avoid duplicating code, because if you ever decide to update the code—if, for example, you find a bug you need to fix—you’ll have to remember to change the code everywhere you copied it.
>
> As you get more programming experience, you’ll often find yourself deduplicating code, which means getting rid of duplicated or copy-and-pasted code. Deduplication makes your programs shorter, easier to read, and easier to update.


> ### `Def Statements with Parameters`
>
> print() or len() function, you pass in values, called **arguments** in this context, by typing them between the parentheses. You can also define your own functions that accept arguments. Type this example into the file editor and save it as helloFunc2.py:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/02a62d96-1f09-4272-94f6-46206346cfb6)
>
> When you run this program, the output looks like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f43050fb-cef8-412d-8ea7-7d78b06822d1)
>
> The definition of the hello() function in this program has a parameter called name 1. A **parameter** is a variable that an argument is stored in when a function is called. The first time the hello()function is called, it’s with the argument 'Alice' 3. The program execution enters the function, and the variable name is automatically set to 'Alice', which is what gets printed by the print()statement 2.
>
> One special thing to note about parameters is that the value stored in a parameter is forgotten when the function returns. For example, if you added print(name) after hello('Bob') in the previous program, the program would give you a NameError because there is no variable named name. This variable was destroyed after the function call hello('Bob') had returned, so print(name)would refer to a name variable that does not exist.
>
> This is similar to how a program’s variables are forgotten when the program terminates. I’ll talk more about why that happens later in the chapter, when I discuss what a function’s local scope is.


### Return Values and return Statements
>
> When you call the len() function and pass it an argument such as 'Hello', the function call evaluates to the integer value 5, which is the length of the string you passed it. In general, the value that a function call evaluates to is called the return value of the function.
>
> When creating a function using the def statement, you can specify what the return value should be with a return statement. A return statement consists of the following:
> * The return keyword
> * The value or expression that the function should return
>
> When an expression is used with a return statement, the return value is what this expression evaluates to. For example, the following program defines a function that returns a different string depending on what number it is passed as an argument.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f4016621-4bd3-477c-9518-11b71553217f)
>
> When this program starts, Python first imports the random module **1**. Then the getAnswer()function is defined **2**. Because the function is being defined (and not called), the execution skips over the code in it. Next, the random.randint() function is called with two arguments, 1 and 9, **4**. It evaluates to a random integer between 1 and 9 (including 1 and 9 themselves), and this value is stored in a variable named r.
>
> The getAnswer() function is called with r as the argument **5**. The program execution moves to the top of the getAnswer() function** 3**, and the value r is stored in a parameter namedanswerNumber. Then, depending on this value in answerNumber, the function returns one of many possible string values. The program execution returns to the line at the bottom of the program that originally called getAnswer() **5**. The returned string is assigned to a variable namedfortune, which then gets passed to a print() call **6** and is printed to the screen.
>
> Note that since you can pass return values as an argument to another function call, you could shorten these three lines:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/cc3d7069-5f09-42ba-adb5-f6b65a5d7af1)
>
> to this single equivalent line:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/89880904-e423-4e25-925e-6af84cdaeb1d)
>
> Remember, expressions are composed of values and operators. A function call can be used in an expression because it evaluates to its return value.


> #### `The None Value`
>
> In Python there is a value called None, which represents the absence of a value. None is the only value of the NoneType data type. (Other programming languages might call this value null, nil, or undefined.) Just like the Boolean True and False values, None must be typed with a capital N.
>
> This value-without-a-value can be helpful when you need to store something that won’t be confused for a real value in a variable. One place where None is used is as the return value of print(). Theprint() function displays text on the screen, but it doesn’t need to return anything in the same waylen() or input() does. But since all function calls need to evaluate to a return value, print()returns None.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c4f2dd9b-1bcd-428e-b9f8-73b663527a78)
>
> Behind the scenes, Python adds return None to the end of any function definition with no returnstatement. This is similar to how a while or for loop implicitly ends with a continue statement. Also, if you use a return statement without a value (that is, just the return keyword by itself), thenNone is returned.


### `Keyword Arguments and print()`
>
> Most arguments are identified by their position in the function call. For example,random.randint(1, 10) is different from random.randint(10, 1). The function callrandom.randint(1, 10) will return a random integer between 1 and 10, because the first argument is the low end of the range and the second argument is the high end (whilerandom.randint(10, 1) causes an error).
>
> However, **keyword arguments** are identified by the keyword put before them in the function call. Keyword arguments are often used for optional parameters. For example, the print() function has the optional parameters end and sep to specify what should be printed at the end of its arguments and between its arguments (separating them), respectively.
>
> If you ran the following program:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5cf0da00-629f-4040-90b3-9bcccb0a4c94)
>
> the output would look like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/6d17eda1-90f3-46e8-8405-480d8e272973)
>
> The two strings appear on separate lines because the print() function automatically adds a newline character to the end of the string it is passed. However, you can set the end keyword argument to change this to a different string.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c7dd0ca8-e475-440e-91da-f05660cf5e88)
>
> the output would look like this: 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0d4393a9-b45e-49aa-ad0f-be81b89db25b)
>
> The output is printed on a single line because there is no longer a new-line printed after 'Hello'. Instead, the blank string is printed. This is useful if you need to disable the newline that gets added to the end of every print() function call.
>
> Similarly, when you pass multiple string values to print(), the function will automatically separate them with a single space. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b1d38675-3e97-46ff-9495-19104b6a4eff)
>
> But you could replace the default separating string by passing the sep keyword argument. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/fa7a75b6-5ab1-4d40-9e7d-b5d38d4c6898)
>
> You can add keyword arguments to the functions you write as well, but first you’ll have to learn about the list and dictionary data types in the next two chapters. For now, just know that some functions have optional keyword arguments that can be specified when the function is called.


> ### `Local and Global Scope`
>
> Parameters and variables that are assigned in a called function are said to exist in that function’s **local scope**. Variables that are assigned outside all functions are said to exist in the **global scope**. A variable that exists in a local scope is called a **local variable**, while a variable that exists in the global scope is called a **global variable**. A variable must be one or the other; it cannot be both local and global.
>
> Think of a **scope** as a container for variables. When a scope is destroyed, all the values stored in the scope’s variables are forgotten. There is only one global scope, and it is created when your program begins. When your program terminates, the global scope is destroyed, and all its variables are forgotten. Otherwise, the next time you ran your program, the variables would remember their values from the last time you ran it.
>
> A local scope is created whenever a function is called. Any variables assigned in this function exist within the local scope. When the function returns, the local scope is destroyed, and these variables are forgotten. The next time you call this function, the local variables will not remember the values stored in them from the last time the function was called.
>
> Scopes matter for several reasons:
> * Code in the global scope cannot use any local variables.
> * However, a local scope can access global variables.
> * Code in a function’s local scope cannot use variables in any other local scope.
> * You can use the same name for different variables if they are in different scopes. That is, there can be a local variable named spam and a global variable also named spam.
>
> The reason Python has different scopes instead of just making everything a global variable is so that when variables are modified by the code in a particular call to a function, the function interacts with the rest of the program only through its parameters, and the return value.
>
> This narrows down the list code lines that may be causing a bug. If your program contained nothing but global variables and had a bug because of a variable being set to a bad value, then it would be hard to track down where this bad value was set. It could have been set from anywhere in the program—and your program could be hundreds or thousands of lines long! But if the bug is because of a local variable with a bad value, you know that only the code in that one function could have set it incorrectly.
>
> While using global variables in small programs is fine, it is a bad habit to rely on global variables as your programs get larger and larger.


> ### `Local Variables Cannot Be Used in the Global Scope`
>
> Consider this program, which will cause an error when you run it:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e3b3dd14-d5b0-4c96-96c5-10dd1fcd86be)
>
> The error happens because the eggs variable exists only in the local scope created when spam() is called. Once the program execution returns from spam, that local scope is destroyed, and there is no longer a variable named eggs. So when your program tries to run print(eggs), Python gives you an error saying that eggs is not defined. This makes sense if you think about it; when the program execution is in the global scope, no local scopes exist, so there can’t be any local variables. This is why only global variables can be used in the global scope.


> ### `Local Scopes Cannot Use Variables in Other Local Scopes`
>
>  A new local scope is created whenever a function is called, including when a function is called from another function. Consider this program:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8d10e212-b6ac-46a7-a3f0-d437d6dfcae8)
>
> When the program starts, the spam() function is called **1**, and a local scope is created. The local variable eggs ,**1**, is set to 99. Then the bacon() function is called **2**, and a second local scope is created. Multiple local scopes can exist at the same time. In this new local scope, the local variableham is set to 101, and a local variable eggs—which is different from the one in spam()’s local scope—is also created **4** and set to 0.
>
> When bacon() returns, the local scope for that call is destroyed. The program execution continues in the spam() function to print the value of eggs **3**, and since the local scope for the call to spam()still exists here, the eggs variable is set to 99. This is what the program prints.
>
> The upshot is that local variables in one function are completely separate from the local variables in another function.


> ## `Global Variables Can Be Read from a Local Scope`
>
> Consider the following program:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/83472156-0b99-4aca-a415-ef77d1e37aaf)
>
> Since there is no parameter named eggs or any code that assigns eggs a value in the spam()function, when eggs is used in spam(), Python considers it a reference to the global variable eggs. This is why 42 is printed when the previous program is run.


> ### `Local and Global Variables with the Same Name`
>
> To simplify your life, avoid using local variables that have the same name as a global variable or another local variable. But technically, it’s perfectly legal to do so in Python.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8d94cf4b-13c0-4b37-8a0b-ac2c499d110a)
>
> When you run this program, it outputs the following:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9c3a2a84-aa64-4ef5-969f-e25844bfafef)
>
> There are actually three different variables in this program, but confusingly they are all named eggs. The variables are as follows:
> * 1. A variable named eggs that exists in a local scope when spam() is called.
> * 2. A variable named eggs that exists in a local scope when bacon() is called.
> * 3. A variable named eggs that exists in the global scope.
> Since these three separate variables all have the same name, it can be confusing to keep track of which one is being used at any given time. This is why you should avoid using the same variable name in different scopes.


> ### `The global Statement`
>
> If you need to modify a global variable from within a function, use the global statement. If you have a line such as global eggs at the top of a function, it tells Python, “In this function, eggs refer to the global variable, so don’t create a local variable with this name.” 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/467cd860-6868-443a-bee6-eb3e25227264)
>
> When you run this program, the final print() call will output this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c36dab17-aa87-41b6-9ede-2aaeac2c1153)
>
> Because eggs is declared global at the top of spam() **1**, when eggs is set to 'spam' **2**, this assignment is done to the globally scoped eggs. No local eggs variable is created.
>
> There are four rules to tell whether a variable is in a local scope or global scope:
> * If a variable is being used in the global scope (that is, outside of all functions), then it is always a global variable.
> * If there is a global statement for that variable in a function, it is a global variable.
> * Otherwise, if the variable is used in an assignment statement in the function, it is a local variable.
> * But if the variable is not used in an assignment statement, it is a global variable.
>
> To get a better feel for these rules, here’s an example program.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ae4dc853-4076-4cd5-bfe7-50ff4f8976c9)
>
> In the spam() function, eggs is the global eggs variable, because there’s a global statement foreggs at the beginning of the function **1.** In bacon(), eggs is a local variable, because there’s an assignment statement for it in that function **2**. In ham() **3**, eggs is the global variable, because there is no assignment statement or global statement for it in that function. The output will look like this:
>
> In a function, a variable will either always be global or always be local. There’s no way that the code in a function can use a local variable named eggs and then later in that same function use the globaleggs variable.
> 
> **NOTE:** If you ever want to modify the value stored in a global variable from in a function, you must use a global statement on that variable.
>
> If you try to use a local variable in a function before you assign a value to it, as in the following program, Python will give you an error.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9ea26ce1-385c-4e35-be94-a8320c0bf946)
>
> If you run the previous program, it produces an error message.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7812c83c-7479-427e-9c84-425d53a1dc5d)
>
> This error happens because Python sees that there is an assignment statement for eggs in the spam()function **1** and therefore considers eggs to be local. But because print(eggs) is executed before eggs is assigned anything, the local variable eggs doesn’t exist. Python will not fall back to using the global eggs variable **2**.


> ### `FUNCTIONS AS “BLACK BOXES”`
>
> Often, all you need to know about a function are its inputs (the parameters) and output value; you don’t always have to burden yourself with how the function’s code actually works. When you think about functions in this high-level way, it’s common to say that you’re treating the function as a “black box.”
>
> This idea is fundamental to modern programming. Later chapters in this book will show you several modules with functions that were written by other people. While you can take a peek at the source code if you’re curious, you don’t need to know how these functions work in order to use them. And because writing functions without global variables is encouraged, you usually don’t have to worry about the function’s code interacting with the rest of your program.




