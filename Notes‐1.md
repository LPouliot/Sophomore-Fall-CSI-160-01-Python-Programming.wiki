#  Problem Solving and Algorithmic Thinking

## **Introductory Readings:**
* [Why learn programming? And why python?](https://www.youtube.com/watch?v=SdH8fI1aNZA&t=13s)
* [Why everyone should learn to code](https://blog.teamtreehouse.com/havent-started-programming-yet)


## **Programming and Problem Solving**

> ### `Algorithms`
>
> An algorithm is a finite set of instructions that specify a sequence of operations to be carried out in order to solve a specific problem or class of problems.
>
> An algorithm consists of the logic behind a solution to a problem. In general, we judge an algorithm based on two criteria:
> * _Correctness_
> * _Efficiency_
>
> Please note that our definition did not mention anything to do with computers or with a particular programming language. In fact, an algorithm is not a program. **A program is the concrete expression of an algorithm in a particular programming language.**
>
> [What is an algorithm and why should you care?](https://www.youtube.com/watch?v=CvSOaYi89B4&t=1s)
>
>**Linear Search:** It will find the correct answer, but it is slow.  In the worst case, it would have taken 16 guesses to come up with the right answer.
>
>**Binary Search:** By cutting the search space in half each time it would take 5 guesses in the worst possible case. This is the most efficient algorithm for this problem.

> ### `Algorithm for a Maze`
> ### `Let's explore how we would design an algorithm for navigating a maze`

>### `Maze Solution #1 - The Random Approach`
>
> It may seem like a crazy approach, but a viable algorithm can often include randomness. Consider this algorithm for solving a maze:
>
> * _Move forward until there is either a left or right turn or a dead end._
> * _If there is a left or right turn, choose a random direction._
> * _If you are at a dead end turn around_
>
> The advantage of this approach is:
>
> * _It is simple to specify and implement_
> * _There is no “state” to remember. We don’t need to draw or look at drawn lines in the maze_
> 
> The disadvantage of this approach is that it may take **a very long time!**

> ### `Maze solution #2 - Follow the right wall`
>
> Another well-known algorithm for solving a maze is to follow the right wall (or alternatively, follow the left wall).
>
> Consider these instructions for the right wall follower algorithm:
>
> * _Go in a straight line until you encounter a junction or a dead-end._
> * _At a junction, always go to the rightmost option from where you are currently facing._
> * _At a dead-end, turn around 180 degrees._
> 
> The advantage of this algorithm is that it is probably faster than the random algorithm (efficiency) and there is nothing to remember.
>
> The disadvantage is that it doesn't work on every maze (correctness) and it can get stuck on "islands".

> ### `Maze Solution #3 - Tremaux's Algorithm`
>
> Charles Pierre Trémaux invented an algorithm for solving mazes. The algorithm is as follows: 
>
> * _As you walk down the maze, draw a line on the path._
> * _At a dead end, turn around and walk back the way you came._
> * _At a junction you've not seen before, take any new path._
> * At junction you have been to before: 
> * _If you are on a new path, turn back the way you came._
> * _If you are on a path you've marked before, take a new path if you can._
> * _Never go down a path already marked with two lines._
> * _When your path reaches a junction, you choose an exit._
>
> Tremaux completely explores all those squares that can be reached down that exit without crossing your path, then returns to the junction through that exit. On returning to the junction Tremaux chooses another new exit to explore if there is one. When Tremaux has finished exploring all the exits from a junction it leaves the junction through the exit from which it arrived. Since Tremaux does this at the very start node, it will solve any maze
>
> Tremaux's algorithm satisfies correctness because it works on every maze. It is also reasonably fast (especially compared to the random algorithm). The one limitation is that it does require you to record a mark at every branch. Tremaux's algorithm was generalized later on to an algorithm called "depth first search" that has been used to solve a wide range of problems.
>
> Jamis Buck has written a really entertaining explanation of Tremaux's Algorithm.  It is highly entertaining and will help you master algorithms!
>
> [Jamis Buck's Tremaux's Algorithm explanation.Links to an external site.](https://blog.jamisbuck.org/2014/05/12/tremauxs-algorithm.html) 
> [The beginning of the fictional story of how Basil the Wizard and Fabian enter a hedge maze and need to use algorithms to escape](https://blog.jamisbuck.org/2014/04/22/a-new-adventure.html#start)


## **Setting up PyCharm EDU**

> ### `PyCharm Setup and Installation`
>
> The next few pages will link to the downloads for Python and PyCharm. These are two separate programs, you need both!
>
> Python is the programming language.  Python is an interpreted language and any code in Python needs to run on top of the Python interpreter.  
>
> PyCharm is an IDE (Integrated Development Environment).  It is installed separately from Python.  You do not need PyCharm to run or write Python code.  Programmers have a choice of various development environments, but PyCharm is one of (if not) the most popular environment to develop in Python.  PyCharm is free for educational use. 
>
> If you are experienced with Python and strongly feel like you would prefer a different development environment, PyCharm is not required, but it is recommended for most students.  I will be using PyCharm in class and it is installed on all of the lab machines.

> ### `When you install Python:`
>
> Download and install version 3.9.X of Python.  The default settings will likely meet your needs.

> ### `When you install PyCharm:`
>
> I recommend installing the professional version of PyCharm and not the EDU version (though either will technically work).  When creating projects in PyCharm, select to use Python 3.X and not Python 2.7 (use the version of Python that you installed earlier).


> ### `If you run into problems:`
>
> Please first try to self-diagnose.  A simple google search can help immensely.  There is also [a discussion group to post a question for the class](https://champlain.instructure.com/courses/2087520/discussion_topics/12862066).

> ### `Installing PyCharm`
>
> (Make sure you have already installed Python before installing PyCharm)
>
> You have two choices when installing PyCharm:
>
> The Professional Version or the Community Edition.  As a student, you can get a free license to the professional version, and this is what I recommend (I recommend you avoid the EDU version):
>
> [https://www.jetbrains.com/pycharm/downloadLinks to an external site.](https://www.jetbrains.com/pycharm/download)
>
> You will need to apply for a license if you install the professional version (the license is free):
>
> [https://www.jetbrains.com/community/educationLinks to an external site.](https://www.jetbrains.com/community/education)
>
> Please note: You can use the professional version with a 1 month trial while you wait for your free license (which should only take a day or two).


## **Assignments: Maze Solving**
https://blockly.games/maze
> For this assignment, we will be finding solutions for navigating mazes. Because we need to test our solutions, we will need to express our algorithm in a language a computer can follow.... this means we need to write a program.
>
> Remember, algorithms describe processes in the abstract. Programs look a lot like algorithms but their language is formalized to a specific programming language. There is either a "compiler" or "interpreter" that converts these programs into a machine language that the computer understands. While most of the programming we will do in this course will be in Python, we will be further exploring the Maze concept that we previously discussed in a more visual language, called "blockly".
>
> You can control the blocks simply by picking them up and repositioning them. Unlike the maze solutions we explored earlier, you cannot draw marks in the maze or act randomly. The programs you make need only solve the specific maze you are looking at.
>
> There are 10 Mazes. When you have a solution for each maze, click the image of the chain link. Copy and paste the URL for your solution into the corresponding Quiz question. I strongly recommend that you copy and paste the URLs in a local document on your computer first... then, when you finish solving the mazes, you fill out the quiz. This will help you avoid losing work due to the quiz timing out or a some other type of hiccup.
