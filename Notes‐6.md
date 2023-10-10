# Flow Control - Loops

## **while Loop Statements**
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

## 





