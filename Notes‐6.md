# Iterative Control Structures

## **Flow Control - Loops**

> ## `while Loop Statements`
>
> You can make a block of code execute over and over again with a **while** statement. The code in a **while** clause will be executed as long as the **while** statement’s condition is True. In code, a **while** statement always consists of the following:
> * The while keyword
> * A condition (that is, an expression that evaluates to True or False)
> * A colon
> * Starting on the next line, an indented block of code (called the while clause)
>
> You can see that a **while** statement looks similar to an **if** statement. The difference is in how they behave. At the end of an **if** clause, the program execution continues after the **if** statement. But at the end of a **while** clause, the program execution jumps back to the start of the while statement. The **while** clause is often called the _while loop_ or just the _loop_.
>
> Let’s look at an **if** statement and a **while** loop that use the same condition and take the same actions based on that condition. Here is the code with an **if** statement:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c40dbe47-4848-43e0-9ae7-5d62d61ec009)
>
> Here is the code with a **while** statement:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2663d2dd-e700-40e3-a51a-afbe23dda73d)
>
> These statements are similar—both if and while check the value of spam, and if it’s less than five, they print a message. But when you run these two code snippets, something very different happens for each one. 
>
> For the if statement, the output is simply "Hello, world.". But for the while statement, it’s "Hello, world." repeated five times! Take a look at the flowcharts for these two pieces of code, Figure 2-9 and Figure 2-10, to see why this happens.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/3a0780b8-2d73-4ca9-88a3-e9dc61b2c1b5)
> Figure 2-9. The flowchart for the if statement code
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/77cc7977-35a4-4f54-afe0-1652d14efacf)
> Figure 2-10. The flowchart for the while statement code
> 
> The code with the if statement checks the condition, and it prints Hello, world. only once if that condition is true. The code with the while loop, on the other hand, will print it five times. It stops after five prints because the integer in spam is incremented by one at the end of each loop iteration, which means that the loop will execute five times before spam < 5 is False.
>
> In the while loop, the condition is always checked at the start of each iteration (that is, each time the loop is executed). If the condition is True, then the clause is executed, and afterward, the condition is checked again. The first time the condition is found to be False, the while clause is skipped.

> ## `An Annoying while Loop`
>
> Here’s a small example program that will keep asking you to type, literally, your name. Create a new file with the following code, and save the file as yourName.py:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/59b83cac-b5e0-4e90-a3cb-03046327af4c)
>
> First, the program sets the name variable **1** to an empty string. This is so that the name != 'your name' condition will evaluate to True and the program execution will enter the while loop’s clause **2**.
>
> The code inside this clause asks the user to type their name, which is assigned to the name variable **3**. Since this is the last line of the block, the execution moves back to the start of the while loop and reevaluates the condition. If the value in name is not equal to the string 'your name', then the condition is True, and the execution enters the while clause again.
>
> But once the user types **your name**, the condition of the while loop will be 'your name' != 'your name', which evaluates to False. The condition is now False, and instead of the program execution reentering the while loop’s clause, it skips past it and continues running the rest of the program **4**. Figure 2-11 shows a flowchart for the yourName.py program.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d8b518d8-b4ff-4bc8-8b7c-d619507c5d90)
> Figure 2-11. A flowchart of the yourName.py program
>
> Now, let’s see yourName.py in action. Run it, and enter something other than your name a few times before you give the program what it wants.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/bc961919-3836-4425-aa2d-8e8d6eb0faac)
>
> If you never enter your name, then the while loop’s condition will never be False, and the program will just keep asking forever. Here, the input() call lets the user enter the right string to make the program move on. In other programs, the condition might never actually change, and that can be a problem. Let’s look at how you can break out of a while loop.

> ## `Break Statements`
>
> There is a shortcut to getting the program execution to break out of a while loop’s clause early. If the execution reaches a break statement, it immediately exits the while loop’s clause. In code, a break statement simply contains the break keyword.
>
> Pretty simple, right? Here’s a program that does the same thing as the previous program, but it uses a break statement to escape the loop.
>
> Breaks are considered "bad style" by many programmers. They can make your programs harder to read and understand. There is almost always a way to construct your loop so a break statement is not needed. I recommend not using them if possible.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e125a62b-6f7d-45e7-ade3-60bc5900225e)
>
> The first line **1** creates an infinite loop; it is a while loop whose condition is always True. (The expression True, after all, always evaluates down to the value True.) The program execution will always enter the loop and will exit it only when a break statement is executed. (An infinite loop that _never exits_ is a common programming bug.)
>
> Just like before, this program asks the user to type your name **2**. Now, however, while the execution is still inside the while loop, an if statement gets executed **3** to check whether name is equal toyour name. If this condition is True, the break statement is run **4**, and the execution moves out of the loop to print('Thank you!') **5**.
>
> Otherwise, the if statement’s clause with the breakstatement is skipped, which puts the execution at the end of the while loop. At this point, the program execution jumps back to the start of the while statement **1** to recheck the condition. Since this condition is merely the True Boolean value, the execution enters the loop to ask the user to type your name again. See Figure 2-12 for the flowchart of this program.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5e8acc01-1325-4346-8e71-89125b318df5)
> Figure 2-12. The flowchart for the yourName2.py program with an infinite loop. Note that the X path will logically never happen because the loop condition is always True.

> ## `for Loops and the range() Function`
>
> The while loop keeps looping while its condition is True (which is the reason for its name), but what if you want to execute a block of code only a certain number of times? You can do this with a for loop statement and the range() function.
>
> In code, a for statement looks something like for i in range(5): and always includes the following:
> * The for keyword
> * A variable name
> * The in keyword
> * A call to the range() method with up to three integers passed to it
> * A colon
> * Starting on the next line, an indented block of code (called the for clause)
>
> Let’s create a new program called fiveTimes.py to help you see a for loop in action.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/116df26f-9f94-47ac-bbd2-dd028f2674b6)
>
> The code in the for loop’s clause is run five times. The first time it is run, the variable i is set to 0. The print() call in the clause will print Jimmy Five Times (0). After Python finishes an iteration through all the code inside the for loop’s clause, the execution goes back to the top of the loop, and the for statement increments i by one.
>
> This is why range(5) results in five iterations through the clause, with i being set to 0, then 1, then 2, then 3, and then 4. The variable i will go up to, but will not include, the integer passed to range().Figure 2-14 shows a flowchart for the fiveTimes.py program.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b2c31ff0-3d66-413c-8908-4c9ba3ae6904)
> Figure 2-14. The flowchart for fiveTimes.py
> 
> When you run this program, it should print Jimmy Five Times followed by the value of i five times before leaving the for loop.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8579628b-037f-4d5c-a2b5-52ada3e30bb2)
>
> NOTE: You can use break and continue statements inside for loops as well. The continue statement will continue to the next value of the for loop’s counter as if the program execution had reached the end of the loop and returned to the start. In fact, you can use continue and break statements only inside while and for loops. If you try to use these statements elsewhere, Python will give you an error.
>
> As another for loop example, consider this story about the mathematician Karl Friedrich Gauss. When Gauss was a boy, a teacher wanted to give the class some busywork. The teacher told them to add up all the numbers from 0 to 100. Young Gauss came up with a clever trick to figure out the answer in a few seconds, but you can write a Python program with a for loop to do this calculation for you.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f79f0478-9cc1-4331-9116-20b14fc46993)
>
> The result should be 5,050. When the program first starts, the total variable is set to 0 **1**. The for loop **2** then executes total = total + num **3** 100 times. By the time the loop has finished all of its 100 iterations, every integer from 0 to 100 will have been added to total. At this point, total is printed to the screen **4**. Even on the slowest computers, this program takes less than a second to complete.
>
> (Young Gauss figured out that there were 50 pairs of numbers that added up to 101: 1 + 100, 2 + 99, 3 + 98, 4 + 97, and so on, until 50 + 51. Since 50 × 101 is 5,050, the sum of all the numbers from 0 to 100 is 5,050.)

> ## `An Equivalent while Loop`
>
> You can actually use a while loop to do the same thing as a for loop; for loops are just more concise.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e7ac6a61-4167-422a-a9e5-31c19fc30d67)
>
> If you run this program, the output should look the same as the fiveTimes.py program, which uses afor loop.

> ## `The Starting, Stopping, and Stepping Arguments to range()`
>
> Some functions can be called with multiple arguments separated by a comma, and range() is one of them. This lets you change the integer passed to range() to follow any sequence of integers, including starting at a number other than zero.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/dd7fac83-7e80-42cf-8ae1-0595b109b777)
>
> The first argument will be where the for loop’s variable starts, and the second argument will be up to, but not including, the number to stop at.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b1ef3250-595c-49d2-852f-1de1c9aa1be2)
>
> The range() function can also be called with three arguments. The first two arguments will be the start and stop values, and the third will be the step argument. The step is the amount that the variable is increased by after each iteration.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e5452273-b94c-4731-bee8-77215ae24847)
>
> So calling range(0, 10, 2) will count from zero to eight by intervals of two.
>
> The range() function is flexible in the sequence of numbers it produces for **for** loops. For example (I never apologize for my puns), you can even use a negative number for the step argument to make the **for** loop count down instead of up.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/941cf749-02fb-4769-9766-052592001df8)
>
> Running a for loop to print i with range(5, -1, -1) should print from five down to zero.


## Working with Lists

> When you first begin writing programs, it’s tempting to create many individual variables to store a group of similar values. For example, if I wanted to store the names of my cats, I might be tempted to write code like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f8a49964-e761-4061-a3cd-64a9861d357f)
>
> It turns out that this is a bad way to write code. For one thing, if the number of cats changes, your program will never be able to store more cats than you have variables. These types of programs also have a lot of duplicate or nearly identical code in them. Consider how much duplicate code is in the following program
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9a979d9e-82c9-4f3c-aba6-4350a23bb5d9)
>
> Instead of using multiple, repetitive variables, you can use a single variable that contains a list value. For example, here’s a new and improved version of the allMyCats1.py program. This new version uses a single list and can store any number of cats that the user types in. In a new file editor window, type the following source code and save it as allMyCats2.py:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/fc0a5b2e-a67e-4325-9c03-10b06088aff8)
>
> When you run this program, the output will look something like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ce8cf26d-94d8-468b-8b10-1c85ca529285)
>
> The benefit of using a list is that your data is now in a structure, so your program is much more flexible in processing the data than it would be with several repetitive variables.
>
> You can visualize what this works like under the hood:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/50d36783-049e-4eb6-82f2-fae806e89a4a)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a9ed335f-abfb-478d-bf02-3fd7f7f35e89)

> ## `Using for Loops with Lists`
>
> In week 4, you learned about using for loops to execute a block of code a certain number of times. Technically, a for loop repeats the code block once for each value in a list or list-like value. For example, if you ran this code:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a1f2c2cb-e743-4a36-8a47-43eae290c13e)
>
> the output of this program would be as follows:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8163726b-2062-4ac3-ba74-5b3b67c8b264)
>
> This is because the return value from range(4) is a list-like value that Python considers similar to [0, 1, 2, 3]. The following program has the same output as the previous one:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/53c30dd4-09f4-4526-80d3-814b8705124c)
>
> What the previous for loop actually does is loop through its clause with the variable i set to a successive value in the [0, 1, 2, 3] list in each iteration.
>
> NOTE: In this course, we use the term list-like to refer to data types that are technically named sequences. You don’t need to know the technical definitions of this term, though.
>
> A common Python technique is to use range(len(_someList_)) with a for loop to iterate over the indexes of a list. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/cf567f9e-aee4-49e6-b661-085fecbac44a)
>
> Using range(len(supplies)) in the previously shown for loop is handy because the code in the loop can access the index (as the variable i) and the value at that index (as supplies[i]). Best of all, range(len(supplies)) will iterate through all the indexes of supplies, no matter how many items it contains.

> ## `The in and not in Operators`
>
> You can determine whether a value is or isn’t in a list with the in and not in operators. Like other operators, in and not in are used in expressions and connect two values: a value to look for in a list and the list where it may be found. These expressions will evaluate to a Boolean value.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5b813254-818f-4732-a629-07b3dda99a38)
>
> For example, the following program lets the user type in a pet name and then checks to see whether the name is in a list of pets.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/71dd9e95-c035-4e20-bfb3-d390d75acf4b)

> ## `The Multiple Assignment Trick`
>
> The **multiple assignment trick** is a shortcut that lets you assign multiple variables with the values in a list in one line of code. So instead of doing this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/6e135a68-c1b7-454f-af09-4760cd782a46)
>
> you could type this line of code:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2f951133-e9df-464e-ba5c-9fdcf592d600)
>
> The number of variables and the length of the list must be exactly equal, or Python will give you a ValueError:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c32a3a26-e9a2-492b-b582-86c76cab37f4)
>
> The multiple assignment trick can also be used to swap the values in two variables:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2564d2d3-09a1-4499-81a4-4b4a4af3a53a)

> ## `Augmented Assignment Operators`
>
> When assigning a value to a variable, you will frequently use the variable itself. For example, after assigning 42 to the variable spam, you would increase the value in spam by 1 with the following code:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c2f13834-3a31-48e6-8811-0e7b091548ac)
>
> As a shortcut, you can use the augmented assignment operator += to do the same thing
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5f3fed53-0595-4c93-982d-a08ddba00832)
>
> There are augmented assignment operators for the +, -, *, /, and % operators, described in Table 4-1.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/20020773-f4e6-4c9a-90ea-6caf9c9c3f9d)
>
> The += operator can also do string and list concatenation, and the *= operator can do string and list replication. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f56a6070-f41c-412d-a319-38eeec0c6e00)



## Importing Modules

> All Python programs can call a basic set of functions called built-in functions, including the print(), input(), and len() functions you’ve seen before. Python also comes with a set of modules called the standard library. Each module is a Python program that contains a related group of functions that can be embedded in your programs. For example, the math module has mathematics-related functions, the random module has random number–related functions, and so on.
>
> Before you can use the functions in a module, you must import the module with an import statement. In code, an import statement consists of the following:
> * The import keyword
> * The name of the module
> * Optionally, more module names, as long as they are separated by commas
>
> Once you import a module, you can use all the cool functions of that module. Let’s give it a try with the random module, which will give us access to the random.randint() function.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2f6dfb75-e72b-4c60-9bbc-284ed2d45663)
>
> The random.randint() function call evaluates to a random integer value between the two integers that you pass it. Since randint() is in the random module, you must first type random. in front of the function name to tell Python to look for this function inside the random module.
>
> Here’s an example of an import statement that imports four different modules:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/259d002d-62a7-4b62-9dad-f6a1ece044ef)
>
> Now we can use any of the functions in these four modules. We’ll learn more about them later in the course.



## Summary

> By using expressions that evaluate to True or False (also called conditions), you can write programs that make decisions on what code to execute and what code to skip. You can also execute code over and over again in a loop while a certain condition evaluates to True. The break and continue statements are useful if you need to exit a loop or jump back to the start.
>
> These flow control statements will let you write much more intelligent programs. There’s another type of flow control that you can achieve by writing your own functions, which is the topic of week 6.


