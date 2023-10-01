# Decision Structures

## Flow Control

## **Flow Control Part One**
>
> [Lesson 4 - Python Programming (Automate the Boring Stuff with Python)](https://www.youtube.com/watch?v=4XA9CKJJbr4)
>
> The basics of individual instructions and that a program is just a series of instructions. But the real strength of programming isn’t just running (or executing) one instruction after another like a weekend errand list. 
>
> Based on how the expressions are evaluated, the program can decide to skip instructions, repeat them, or choose one of several instructions to run. In fact, you almost never want your programs to start from the first line of code and simply execute every line, straight to the end. Flow control statements can decide which Python instructions to execute under which conditions.
>
> These flow control statements directly correspond to the symbols in a flowchart, so I’ll provide flowchart versions of the code discussed in this chapter. Figure 2-1 shows a flowchart for what to do if it’s raining. Follow the path made by the arrows from Start to End.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a72e687d-8fb2-446c-97b7-6bb613f9da06)
>
> In a flowchart, there is usually more than one way to go from the start to the end. The same is true for lines of code in a computer program. Flowcharts represent these branching points with diamonds, while the other steps are represented with rectangles. The starting and ending steps are represented with rounded rectangles.
>
> But before you learn about flow control statements, you first need to learn how to represent those yes and no options, and you need to understand how to write those branching points as Python code. To that end, let’s explore Boolean values, comparison operators, and Boolean operators.

> ## `Boolean Values`
>
> While the integer, floating-point, and string data types have an unlimited number of possible values, the Boolean data type has only two values: True and False. When typed as Python code, the Boolean values True and False lack the quotes you place around strings, and they always start with a capital T or F, with the rest of the word in lowercase. Enter the following into the interactive shell. (Some of these instructions are intentionally incorrect, and they’ll cause error messages to appear.)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f10c2215-7a04-4649-9204-25d52effd78d)
>
> Like any other value, Boolean values are used in expressions and can be stored in variables 1. If you don’t use the proper case 2. or you try to use True and False for variable names 3., Python will give you an error message. 


> ## `Comparison Operators`
>
> Comparison operators compare two values and evaluate them down to a single Boolean value. Table 2-1 lists the comparison operators.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8eaa1075-a254-4297-9fd4-8072b9cc900d)
>
> These operators evaluate to True or False depending on the values you give them.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/28f0a739-7f2e-42e3-ac92-12342e9f2c97)
>
>  == (equal to) evaluates to True when the values on both sides are the same, and!= (not equal to) evaluates to True when the two values are different. The == and != operators can actually work with values of any data type.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/992097e6-e502-48de-865b-3f40f957c83d)
>
> Note that an integer or floating-point value will always be unequal to a string value. The expression 42 == '42' 1 evaluates to False because Python considers the integer 42 to be different from the string '42'.
>
> The <, &gt;, and >= operators, on the other hand, work properly only with integer and floating-point values. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a40b6cd1-c1d4-4350-bd84-aedaa32d17fb)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/63bbfa9d-3a8b-428c-9dff-52fe2a5865cd)
>
> You’ll often use comparison operators to compare a variable’s value to some other value, like in the eggCount <= 42 1. and myAge >= 10 2. examples. (After all, instead of typing 'dog' != 'cat' in your code, you could have just typed True.) You’ll see more examples of this later when you learn about flow control statements.

> ## `Boolean Operators`
>
> The three Boolean operators (and, or, and not) are used to compare Boolean values. Like comparison operators, they evaluate these expressions down to a Boolean value. Let’s explore these operators in detail, starting with the and operator.


> ## `Binary Boolean Operators`
>
> The and, and, or operators always take two Boolean values (or expressions), so they’re considered binary operators. The and operator evaluates an expression to True if both Boolean values are True; otherwise, it evaluates to False. Enter some expressions using and into the interactive shell to see it in action.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/665496c0-41d0-4ad8-a4ef-bcba4196d36f)
>
> A truth table shows every possible result of a Boolean operator. Table 2-2 is the truth table for the and operator.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9353c296-bb68-416a-b634-ed15bc914baf)
>
> On the other hand, the or operator evaluates an expression to True if either of the two Boolean values is True. If both are False, it evaluates to False.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/6c0c8e92-fde5-4f7a-9246-b840a965e06d)
>
> You can see every possible outcome of the or operator in its truth table.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e7120788-0c6d-4ad2-9a77-1df6f212e0e7)


> ## `The not Operator`
> 
> Unlike and, and or, the not operator operates on only one Boolean value (or expression). The not operator simply evaluates to the opposite Boolean value.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ba8e8387-749d-4635-b705-5dfecb4b521f)
>
> Much like using double negatives in speech and writing, you can nest not operators ➊, though there’s never not no reason to do this in real programs. Table 2-4 shows the truth table for not.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/349e0dd1-258e-45b7-9655-900898d68ad9)


> ## `Mixing Boolean and Comparison Operators`
>
> Since the comparison operators evaluate to Boolean values, you can use them in expressions with the Boolean operators.
>
> Recall that the and, or, and not operators are called Boolean operators because they always operate on the Boolean values True and False. While expressions like 4 < 5 aren’t Boolean values, they are expressions that evaluate down to Boolean values. Try entering some Boolean expressions that use comparison operators into the interactive shell.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e781a884-2280-4fd1-832d-e5e8c6e19593)
>
> The computer will evaluate the left expression first, and then it will evaluate the right expression. When it knows the Boolean value for each, it will then evaluate the whole expression down to one Boolean value. You can think of the computer’s evaluation process for (4 < 5) and (5 < 6). You can also use multiple Boolean operators in an expression, along with the comparison operators.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ca39e87e-b565-4197-b938-7eba4882e05c)
>
> The Boolean operators have an order of operations just like the math operators do. After any math and comparison operators evaluate, Python evaluates the not operators first, then the and operators, and then the or operators.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0afcd998-7a72-427c-8f64-88f2c9257d0d)


## **Flow Control Part Two**
>
> **Elements of Flow Control**
>
> Flow control statements often start with a part called the condition, and all are followed by a block of code called the clause. Before you learn about Python’s specific flow control statements, I’ll cover what a condition and a block are. 
>
> **Conditions**
>
> The Boolean expressions you’ve seen so far could all be considered conditions, which are the same thing as expressions; condition is just a more specific name in the context of flow control statements. Conditions always evaluate down to a Boolean value, True or False. A flow control statement decides what to do based on whether its condition is True or False, and almost every flow control statement uses a condition. 
>
> **Blocks of Code**
>
> Lines of Python code can be grouped together in blocks. You can tell when a block begins and ends from the indentation of the lines of code. There are three rules for blocks.
> * Blocks begin when the indentation increases.
> * Blocks can contain other blocks.
> * Blocks end when the indentation decreases to zero or to a containing block’s indentation.
>
> Blocks are easier to understand by looking at some indented code, so let’s find the blocks in part of a small game program, shown here:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/613b2789-1da1-447e-bd8d-afe2aabeb616)
>
> The first block of code 1 starts at the line print('Hello Mary') and contains all the lines after it. Inside this block is another block 2, which has only a single line in it: print('Access Granted.'). The third block 3 is also one line long: print('Wrong password.').


> ## `Program Execution`
> 
> In the previous chapter’s hello.py program, Python started executing instructions at the top of the program going down, one after another. The program execution (or simply, execution) is a term for the current instruction being executed. If you print the source code on paper and put your finger on each line as it is executed, you can think of your finger as the program execution.
>
> Not all programs execute by simply going straight down, however. If you use your finger to trace through a program with flow control statements, you’ll likely find yourself jumping around the source code based on conditions, and you’ll probably skip entire clauses.


> ## `Flow Control Statements`
>
> [Lesson 5 - Python Programming (Automate the Boring Stuff with Python)](https://www.youtube.com/watch?v=lWeCgEbk-Ro)
>
> Now, let’s explore the most important piece of flow control: the statements themselves. The statements represent the diamonds you saw in the flowchart in Figure 2-1, and they are the actual decisions your programs will make.


> ## `if Statements`
>
> The most common type of flow control statement is the if statement. An if statement’s clause (that is, the block following the if statement) will execute if the statement’s condition is True. The clause is skipped if the condition is False.
>
> In plain English, an if statement could be read as, “If this condition is true, execute the code in the clause.” In Python, an if statement consists of the following:
> * The if keyword
> * A condition (that is, an expression that evaluates to True or False)
> * A colon
> * Starting on the next line, an indented block of code (called the if clause)
>
> For example, let’s say you have some code that checks to see whether someone’s name is Alice. (Pretend name was assigned some value earlier.)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c2327747-f348-48d1-877f-226e3ac3b145)
>
> All flow control statements end with a colon and are followed by a new block of code (the clause). This if statement’s clause is the block with print('Hi, Alice.'). Figure 2-3 shows what a flowchart of this code would look like.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/284e28f7-6dd9-4416-926e-16def2b244b6)


> ## `else Statements`
>
> An if clause can optionally be followed by an else statement. The else clause is executed only when the if statement’s condition is False. 
>
> In plain English, an else statement could be read as, “If this condition is true, execute this code. Or else, execute that code.” An else statement doesn’t have a condition, and in code, an else statement always consists of the following:
> * The else keyword
> * A colon
> * Starting on the next line, an indented block of code (called the else clause)
>
> Returning to the Alice example, let’s look at some code that uses an else statement to offer a different greeting if the person’s name isn’t Alice.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/939bb408-b131-4993-9fa2-3794dc919044)
>
> This shows what a flowchart of this code would look like.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9e3a4a11-dc89-44c3-954f-e7f63c34ed32)


> ## `elif Statements`
>
> While only one of the if or else clauses will execute, you may have a case where you want one of many possible clauses to execute. The elif statement is an “else if” statement that always follows an if or another elif statement. It provides another condition that is checked only if any of the previous conditions were False. 
>
> In code, an elif statement always consists of the following:
> * The elif keyword
> * A condition (that is, an expression that evaluates to True or False)
> * A colon
> * Starting on the next line, an indented block of code (called the elif clause)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5b11c49c-0b4b-446a-afd3-5d42981d68bb)
>
> This time, you check the person’s age and the program will tell them something different if they’re younger than 12.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7f2d7c30-7b62-40fb-b37b-1b01e0c24937)
>
> The elif clause executes if age < 12 is True and name == 'Alice' is False. However, if both of the conditions are False, then both of the clauses are skipped. It is not guaranteed that at least one of the clauses will be executed. When there is a chain of elif statements, only one or none of the clauses will be executed. Once one of the statements’ conditions is found to be True, the rest of the elif clauses are automatically skipped. For example, open a new file editor window and enter the following code, saving it as vampire.py:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8e76d1ff-543c-42e5-a756-fb95f8d536fa)
>
> Here I’ve added two more elif statements to make the name checker greet a person with different answers based on age. Figure 2-6 shows the flowchart for this.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/dfca870b-83ea-4ab3-a14d-137c54653abd)
>
> The order of the elif statements does matter, however. Let’s rearrange them to introduce a bug. Remember that the rest of the elif clauses are automatically skipped once a True condition has been found, so if you swap around some of the clauses in vampire.py, you run into a problem. Change the code to look like the following, and save it as vampire2.py:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/687aac65-d981-4d8c-ab79-74d636e86b24)
>
> Say the age variable contains the value 3000 before this code is executed. You might expect the code to print the string 'Unlike you, Alice is not an undead, immortal vampire.'. However, because the age > 100 condition is True (after all, 3000 is greater than 100) 1., the string 'You are not Alice, grannie.' is printed, and the rest of the elif statements are automatically skipped. Remember, at most only one of the clauses will be executed, and for elif statements, the order matters!
> 
> The photo above shows the flowchart for the previous code. Notice how the diamonds for age > 100 andage > 2000 are swapped.
>
> Optionally, you can have an else statement after the last elif statement. In that case, it is guaranteed that at least one (and only one) of the clauses will be executed. If the conditions in every if and elif statement are False, then the else clause is executed. For example, let’s re-create the Alice program to use if, elif, and else clauses.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ad70184a-ac4c-48e5-a1c9-888adec93417)
>
> In plain English, this type of flow control structure would be, “If the first condition is true, do this. Else, if the second condition is true, do that. Otherwise, do something else.” When you use all three of these statements together, remember these rules about how to order them to avoid bugs like the one in Figure 2-7. First, there is always exactly one if statement. Any elif statements you need should follow the if statement. Second, if you want to be sure that at least one clause is executed, close the structure with an else statement.
>
> _The flowchart for the vampire2.py program. The crossed-out path will logically never happen, because if agewere greater than 2000, it would have already been greater than 100._
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/448d46d2-9065-4f65-8234-3adfaa78c9a6)
>
> _Flowchart for the previous littleKid.py program_
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2a715403-d241-4bb9-958e-755c36819df9)


> ## **Additional Resources**
>
> For the following video covers the same material you read earlier from a different angle.  If you feel like you are still wrestling with conditional statements, it is worth watching. You should only watch until 9:26, we will cover the remaining content in later weeks
>
> [Python Tutorial for Beginners 6: Conditionals and Booleans - If, Else, and Elif Statements](https://www.youtube.com/watch?v=DZwmZ8Usvnk)




