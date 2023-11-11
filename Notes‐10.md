# Dictionaries, ASCII, Caesar Cypher

## Dictionaries

> ## Dictionaries and Structuring Data
>
> Cover the dictionary data type, which provides a flexible way to access and organize data. Then, combining dictionaries with your knowledge of lists from the previous chapter, you’ll learn how to create a data structure to model a tic-tac-toe board.

> ## `The Dictionary Data Type`
>
> Like a list, a _dictionary_ is a collection of many values. But unlike indexes for lists, indexes for dictionaries can use many different data types, not just integers. Indexes for dictionaries are called _keys_, and a key with its associated value is called a _key-value pair_.
>
> In code, a dictionary is typed with braces, {}
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/150a179b-0a99-49a5-a9ed-e1356da2c65f)
>
> This assigns a dictionary to the myCat variable. This dictionary’s keys are 'size', 'color', and 'disposition'. The values for these keys are 'fat', 'gray', and 'loud', respectively. You can access these values through their keys:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/26c6974e-e21c-4842-852d-eca1d6d09f7a)
>
> Dictionaries can still use integer values as keys, just like lists use integers for indexes, but they do not have to start at 0 and can be any number.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8d500f25-9bf4-4f20-a176-27e17f849a59)

> ## `Dictionaries vs. Lists`
>
> Unlike lists, items in dictionaries are unordered. The first item in a list named spam would be spam[0]. But there is no “first” item in a dictionary. While the order of items matters for determining whether two lists are the same, it does not matter in what order the key-value pairs are typed in a dictionary
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/bfb1427c-fffe-4e35-a11a-a9c6701b74c3)
>
> Because dictionaries are not ordered, they can’t be sliced like lists.
> 
> Trying to access a key that does not exist in a dictionary will result in a KeyErrorerror message, much like a list’s “out-of-range” IndexError error message. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/3c9327df-a575-47db-9b07-4b93c9470606)
>
> Though dictionaries are not ordered, the fact that you can have arbitrary values for the keys allows you to organize your data in powerful ways. Say you wanted your program to store data about your friends’ birthdays. You can use a dictionary with the names as keys and the birthdays as values.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1850efa9-6b85-4ebc-9ea5-a854e3dd9897)
>
>  You create an initial dictionary and store it in birthdays (1). You can see if the entered name exists as a key in the dictionary with the in keyword (2), just as you did for lists. If the name is in the dictionary, you access the associated value using square brackets (3); if not, you can add it using the same square bracket syntax combined with the assignment operator (4).
>
> When you run this program, it will look like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/555d4524-fe5a-436d-8457-0973a3c2d789)
>
> Of course, all the data you enter in this program is forgotten when the program terminates. 

> ## `The keys(), values(), and items() Methods`
>
> There are three dictionary methods that will return list-like values of the dictionary’s keys, values, or both keys and values: keys(), values(), and items()
>
> The values returned by these methods are not true lists: They cannot be modified and do not have an append() method. But these data types (dict_keys, dict_values, and dict_items, respectively) can be used in for loops.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/32690e14-06ec-4062-8836-4ac2c3e30dbb)
>
> Here, a for loop iterates over each of the values in the spam dictionary. A for loop can also iterate over the keys or both keys and values:
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/03f870dd-e8f2-4e72-8ba3-ec1e8bf423e5)
>
> Using the keys(), values(), and items() methods, a for loop can iterate over the keys, values, or key-value pairs in a dictionary, respectively. Notice that the values in the dict_items value returned by the items() method are tuples of the key and value.
> 
> If you want a true list from one of these methods, pass its list-like return value to the list() function.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1c1c1802-e6ce-4102-9dfb-2783e0de66fb)
>
> The list(spam.keys()) line takes the dict_keys value returned from keys() and passes it to list(), which then returns a list value of ['color', 'age'].
> 
> You can also use the multiple assignment trick in a for loop to assign the key and value to separate variables.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c06f511c-4a80-41cc-95e7-6caef2b933d3)

> ## `Checking Whether a Key or Value Exists in a Dictionary`
>
> Recall from the previous chapter that the in and not in operators can check whether a value exists in a list. You can also use these operators to see whether a certain key or value exists in a dictionary.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a012428e-fd36-486d-ad73-06011414039b)
>
> In the previous example, notice that 'color' in spam is essentially a shorter version of writing 'color' in spam.keys(). This is always the case: If you ever want to check whether a value is (or isn’t) a key in the dictionary, you can simply use the in (or not in) keyword with the dictionary value itself.

> ## `The get() Method`
>
> It’s tedious to check whether a key exists in a dictionary before accessing that key’s value. Fortunately, dictionaries have a get() method that takes two arguments: the key of the value to retrieve and a fallback value to return if that key does not exist.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1f2bc06b-3e9d-44a7-9f6c-436295692fe1)
>
> Because there is no 'eggs' key in the picnicItems dictionary, the default value 0 is returned by the get() method. Without using get(), the code would have caused an error message,
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ca990151-14d6-434f-8ead-cfcf79072f7a)

> ## `The setdefault() Method`
>
>  You’ll often have to set a value in a dictionary for a certain key only if that key does not already have a value. The code looks something like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/130ee958-2204-4541-81b1-187f777869c1)
>
>  The setdefault() method offers a way to do this in one line of code. The first argument passed to the method is the key to check for, and the second argument is the value to set at that key if the key does not exist. If the key does exist, the setdefault() method returns the key’s value.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b813b9ff-e9e3-407f-be46-e3e803e836e7)
>
> The first time setdefault() is called, the dictionary in spam changes to {'color': 'black', 'age': 5, 'name': 'Pooka'}. The method returns the value 'black'because this is now the value set for the key 'color'. When spam.setdefault('color', 'white') is called next, the value for that key is notchanged to 'white' because spam already has a key named 'color'.
>
> The setdefault() method is a nice shortcut to ensure that a key exists. Here is a short program that counts the number of occurrences of each letter in a string.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1acdd650-43f3-4c99-8635-6de1a9a42587)
>
> The program loops over each character in the message variable’s string, counting how often each character appears. The setdefault() method call ensures that the key is in the count dictionary (with a default value of 0) so the program doesn’t throw a KeyError error when count[character] = count[character] + 1 is executed. When you run this program, the output will look like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b9db4da7-d3f1-444e-9329-a907a1389cc8)
>
> From the output, you can see that the lowercase letter c appears 3 times, the space character appears 13 times, and the uppercase letter A appears 1 time. This program will work no matter what string is inside the message variable, even if the string is millions of characters long!

> ## `Pretty Printing`
>
> f you import the pprint module into your programs, you’ll have access to the pprint() and pformat() functions that will “pretty print” a dictionary’s values. This is helpful when you want a cleaner display of the items in a dictionary than what print() provides. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d61af835-a43f-4650-af5a-8829a0983790)
>
> This time, when the program is run, the output looks much cleaner, with the keys sorted.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/70d219f3-b4d4-42d1-9256-9eb7ff5dfa62)
>
> The pprint.pprint() function is especially helpful when the dictionary itself contains nested lists or dictionaries.
>  
> If you want to obtain the prettified text as a string value instead of displaying it on the screen, call pprint.pformat() instead. These two lines are equivalent to each other:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/eb74959a-21d3-4c98-ab0b-572e0969e219)

> ## `Using Data Structures to Model Real-World Things`
>
> Even before the Internet, it was possible to play a game of chess with someone on the other side of the world. Each player would set up a chessboard at their home and then take turns mailing a postcard to each other describing each move. To do this, the players needed a way to unambiguously describe the state of the board and their moves.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5ac49ffd-e551-4913-bde8-cbbd77467d58)
>
> The chess pieces are identified by letters: K for king, Q for queen, R for rook, B for bishop, and N for knight. Describing a move uses the letter of the piece and the coordinates of its destination. A pair of these moves describes what happens in a single turn (with white going first); for instance, the notation 2. Nf3 Nc6 indicates that white moved a knight to f3 and black moved a knight to c6 on the second turn of the game.
>
> There’s a bit more to algebraic notation than this, but the point is that you can use it to unambiguously describe a game of chess without needing to be in front of a chessboard. Your opponent can even be on the other side of the world! In fact, you don’t even need a physical chess set if you have a good memory: You can just read the mailed chess moves and update boards you have in your imagination.
>
> Computers have good memories. A program on a modern computer can easily store billions of strings like '2. Nf3 Nc6'. This is how computers can play chess without having a physical chessboard. They model data to represent a chessboard, and you can write code to work with this model.
>
> This is where lists and dictionaries can come in. You can use them to model real-world things, like chessboards. For the first example, you’ll use a game that’s a little simpler than chess: tic-tac-toe.

> ## `A Tic-Tac-Toe Board`
>
> A tic-tac-toe board looks like a large hash symbol (#) with nine slots that can each contain an X, an O, or a blank. To represent the board with a dictionary, you can assign each slot a string-value key, as shown in figure 5-2
>
> You can use string values to represent what’s in each slot on the board: 'X', 'O', or ' ' (a space character). Thus, you’ll need to store nine strings. You can use a dictionary of values for this. The string value with the key 'top-R' can represent the top-right corner, the string value with the key 'low-L' can represent the bottom-left corner, the string value with the key 'mid-M' can represent the middle, and so on.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/fdab6c10-0e48-4a16-a902-e3ab38a2876a)
>
> This dictionary is a data structure that represents a tic-tac-toe board. Store this board-as-a-dictionary in a variable named theBoard. 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a0d30bd3-8e98-4258-90c8-dfb7f5441ec2)
>
> The data structure stored in the theBoard variable represents the tic-tactoe board
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/918017c4-46db-40e4-ab70-d10815dd73dd)
>
> Since the value for every key in theBoard is a single-space string, this dictionary represents a completely clear board. If player X went first and chose the middle space, you could represent that board with this dictionary:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/37fc217b-c1ea-40e9-acfd-9042d5984d6f)
>
> The data structure in theBoard now represents the tic-tac-toe board i
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2f151950-4d96-4b29-91f5-827b1cbf82fb)
>
> A board where player O has won by placing Os across the top might look like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/402dede4-151a-47e0-bc25-7e13498b93e3)
>
> The data structure in theBoard now represents the tic-tac-toe board in 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/639cbc85-3508-4b18-8782-7f577d0aa3d2)
>
> Of course, the player sees only what is printed to the screen, not the contents of variables. Let’s create a function to print the board dictionary onto the screen. 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1c996c3c-6f2f-4471-9de2-201864f160e4)
>
> When you run this program, printBoard() will print out a blank tic-tactoe board.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0b460ce6-5e30-4680-a0a3-465cb1cd2c97)
>
> The printBoard() function can handle any tic-tac-toe data structure you pass it. Try changing the code to the following:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9a94f61f-d0c0-4825-b746-6b0d03d3bec6)
>
>  Now when you run this program, the new board will be printed to the screen.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/51fc3268-b6c7-4969-b672-8c23aeafe4a7)
>
> Because you created a data structure to represent a tic-tac-toe board and wrote code in printBoard() to interpret that data structure, you now have a program that “models” the tic-tac-toe board. You could have organized your data structure differently (for example, using keys like 'TOP-LEFT' instead of 'top-L'), but as long as the code works with your data structures, you will have a correctly working program.
>
> For example, the printBoard() function expects the tic-tac-toe data structure to be a dictionary with keys for all nine slots. If the dictionary you passed was missing, say, the 'mid-L' key, your program would no longer work.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/61d18951-f099-4399-a72f-d9922a76ba0c)
>
> Now let’s add code that allows the players to enter their moves.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1832eba4-1435-4d34-88f3-c3301a75f9d3)
>
> The new code prints out the board at the start of each new turn (1), gets the active player’s move (2), updates the game board accordingly (3), and then swaps the active player (4) before moving on to the next turn.
> 
> When you run this program, it will look something like this:
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5b3188ff-565e-4721-97ac-98e666363f48)
>
> This isn’t a complete tic-tac-toe game—for instance, it doesn’t ever check whether a player has won—but it’s enough to see how data structures can be used in programs.

> ## `Note
>
> If you are curious, the source code for a complete tic-tac-toe program is described in the resources available from [http://nostarch.com/automatestuff/Links to an external site.](http://nostarch.com/automatestuff/).`

> ## `Nested Dictionaries and Lists`
>
> Modeling a tic-tac-toe board was fairly simple: The board needed only a single dictionary value with nine key-value pairs. As you model more complicated things, you may find you need dictionaries and lists that contain other dictionaries and lists. 
>
> Lists are useful to contain an ordered series of values, and dictionaries are useful for associating keys with values. For example, here’s a program that uses a dictionary that contains other dictionaries in order to see who is bringing what to a picnic. The totalBrought() function can read this data structure and calculate the total number of an item being brought by all the guests.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/77aad328-5307-407c-b8c6-6008f6b91a3b)
>
>  Inside the totalBrought() function, the for loop iterates over the key-value pairs in guests (1). Inside the loop, the string of the guest’s name is assigned to k, and the dictionary of picnic items they’re bringing is assigned to v. If the item parameter exists as a key in this dictionary, it’s value (the quantity) is added to numBrought (2). If it does not exist as a key, the get() method returns 0 to be added to numBrought.
> 
> The output of this program looks like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f7d45651-8123-43f6-af43-bb33a8d68f56)
>
> This may seem like such a simple thing to model that you wouldn’t need to bother with writing a program to do it. But realize that this same totalBrought() function could easily handle a dictionary that contains thousands of guests, each bringing thousands of different picnic items. Then having this information in a data structure along with the totalBrought() function would save you a lot of time!
> 
> You can model things with data structures in whatever way you like, as long as the rest of the code in your program can work with the data model correctly. When you first begin programming, don’t worry so much about the “right” way to model data. As you gain more experience, you may come up with more efficient models, but the important thing is that the data model works for your program’s needs.

> ## `Summary`
>
> You learned all about dictionaries in this chapter. Lists and dictionaries are values that can contain multiple values, including other lists and dictionaries. Dictionaries are useful because you can map one item (the key) to another (the value), as opposed to lists, which simply contain a series of values in order. Values inside a dictionary are accessed using square brackets just as with lists. Instead of an integer index, dictionaries can have keys of a variety of data types: integers, floats, strings, or tuples. By organizing a program’s values into data structures, you can create representations of real-world objects. You saw an example of this with a tic-tac-toe board.


## `A deeper understanding of scope` 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b06dfd41-aaf7-4198-88fa-edd102ceea70)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8b5045e5-65cc-409f-aefb-12105bf8712a)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/37d47abf-ab18-485f-aa9b-88e712b36798)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a6806a75-a777-4674-8fe7-a2bae233fca6)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f7c06f0c-12a2-4122-abe9-c07c327ed997)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/3511364c-8e93-4acd-b6e2-4a2f9d5c84c0)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7ff5e43f-7667-44ae-9c09-c95b4b3f417e)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/85f91e0b-271d-44e8-87fa-67242f11ff54)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1146f3b1-077c-4936-8b2e-31f76539ba67)


## Strings
>
> ## `Double Quotes`
>
> Strings can begin and end with double quotes, just as they do with single quotes. One benefit of using double quotes is that the string can have a single quote character in it.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e4598ea2-c441-4092-9b8a-d9df8d020a3d)
>
> Since the string begins with a double quote, Python knows that the single quote is part of the string and not marking the end of the string. However, if you need to use both single quotes and double quotes in the string, you’ll need to use escape characters.


> ## `Escape Characters`
>
> An escape character lets you use characters that are otherwise impossible to put into a string. An escape character consists of a backslash (\) followed by the character you want to add to the string. (Despite consisting of two characters, it is commonly referred to as a singular escape character.) 
>
> For example, the escape character for a single quote is \'. You can use this inside a string that begins and ends with single quotes.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9d03d969-fb5c-4cc2-b5fb-9529da7f07a9)
>
> Python knows that since the single quote in Bob\'s has a backslash, it is not a single quote meant to end the string value. The escape characters \' and \" let you put single quotes and double quotes inside your strings, respectively.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/6b5bc3c0-760b-4b85-8f0c-706a353b72a6)

> ## `Raw Strings`
>
> You can place an r before the beginning quotation mark of a string to make it a raw string. A raw string completely ignores all escape characters and prints any backslash that appears in the string.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/dfeda30d-cac2-48b7-b69f-abe5b9853677)

> ## `Multiline Strings with Triple Quotes`
>
> While you can use the \n escape character to put a newline into a string, it is often easier to use multiline strings. A multiline string in Python begins and ends with either three single quotes or three double quotes. Any quotes, tabs, or newlines in between the “triple quotes” are considered part of the string. Python’s indentation rules for blocks do not apply to lines inside a multiline string.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/98cf3053-a572-4de6-825f-9bab884298e9)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0f2b1f0d-7370-4725-b294-402d9426b052)

> ## `Multiline Comments` 
>
> While the hash character (#) marks the beginning of a comment for the rest of the line, a multiline string is often used for comments that span multiple lines. The following is perfectly valid Python code:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0b59d05f-92bb-4922-b6a2-f3e56ca782ab)

> ## `Indexing and Slicing Strings`
>
> Strings use indexes and slices the same way lists do. You can think of the string 'Hello world!'as a list and each character in the string as an item with a corresponding index.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0d12dd46-32ef-4eee-9c0b-1bba38e8f024)
>
> The space and exclamation point are included in the character count, so 'Hello world!' is 12 characters long, from H at index 0 to ! at index 11.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/14d77779-403a-4ae3-b079-337da8282495)
>
> If you specify an index, you’ll get the character at that position in the string. If you specify a range from one index to another, the starting index is included and the ending index is not. That’s why, if spam is 'Hello world!', spam[0:5] is 'Hello'. The substring you get from spam[0:5]will include everything from spam[0] to spam[4], leaving out the space at index 5.
>
> Note that slicing a string does not modify the original string. You can capture a slice from one variable in a separate variable.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9ab9007e-0fdf-40e5-bdcb-96f4cfd12b2b)

> ## `Useful String Methods`
>
> **The upper(), lower(), isupper(), and islower() String Methods**
>
>  The upper() and lower() string methods return a new string where all the letters in the original string have been converted to uppercase or lower-case, respectively. Nonletter characters in the string remain unchanged.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f627c8cf-1ac5-46b6-bfee-c788f09b4d49)
>
> Note that these methods do not change the string itself but return new string values. If you want to change the original string, you have to call upper() or lower() on the string and then assign the new string to the variable where the original was stored. This is why you must use spam = spam.upper() to change the string in spam instead of simply spam.upper(). (This is just like if a variable eggs contains the value 10. Writing eggs + 3 does not change the value of eggs, buteggs = eggs + 3 does.)
>
> The upper() and lower() methods are helpful if you need to make a case-insensitive comparison. The strings 'great' and 'GREat' are not equal to each other. But in the following small program, it does not matter whether the user types Great, GREAT, or grEAT, because the string is first converted to lowercase.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e30615f7-b6e6-458c-a731-65682e7b890d)
>
> The isupper() and islower() methods will return a Boolean True value if the string has at least one letter and all the letters are uppercase or lowercase, respectively. Otherwise, the method returnsFalse. Enter the following into the interactive shell, and notice what each method call returns:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/08d26e8c-b6f6-471e-9739-75278da57679)
>
> Since the upper() and lower() string methods themselves return strings, you can call string methods on those returned string values as well. Expressions that do this will look like a chain of method calls.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0938e55d-3626-4863-9647-cb93e21b4c4f)

> ## `The is X String Methods`
>
> Along with islower() and isupper(), there are several string methods that have names beginning with the word is. These methods return a Boolean value that describes the nature of the string. Here are some common isX string methods:
>
> * isalpha() returns True if the string consists only of letters and is not blank.
> * isalnum() returns True if the string consists only of letters and numbers and is not blank.
> * isdecimal() returns True if the string consists only of numeric characters and is not blank.
> * isspace() returns True if the string consists only of spaces, tabs, and new-lines and is not blank.
> * istitle() returns True if the string consists only of words that begin with an uppercase letter followed by only lowercase letters.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/fd9d4d42-e1e0-40da-b049-befdc2c65900)
>
> The is X string methods are helpful when you need to validate user input. For example, the following program repeatedly asks users for their age and a password until they provide valid input
> 
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/20244ea3-fa2d-4242-8a06-43da968f9b56)
>
> In the first while loop, we ask the user for their age and store their input in age. If age is a valid (decimal) value, we break out of this first while loop and move on to the second, which asks for a password. Otherwise, we inform the user that they need to enter a number and again ask them to enter their age. In the second while loop, we ask for a password, store the user’s input in password, and break out of the loop if the input was alphanumeric. If it wasn’t, we’re not satisfied so we tell the user the password needs to be alphanumeric and again ask them to enter a password.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/62b616de-565b-431a-8aa1-061796747b63)

> ## `The startswith() and endswith() String Methods`
>
> The startswith() and endswith() methods return True if the string value they are called on begins or ends (respectively) with the string passed to the method; otherwise, they return False. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/da26a7d0-f959-4c15-9dd9-e27d30f7afb0)
>
> These methods are useful alternatives to the == equals operator if you need to check only whether the first or last part of the string, rather than the whole thing, is equal to another string.

> ## `The join() and split() String Methods`
>
> The join() method is useful when you have a list of strings that need to be joined together into a single string value. The join() method is called on a string, gets passed a list of strings, and returns a string. The returned string is the concatenation of each string in the passed-in list. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/47d07a05-e2ee-4124-b462-f4060b4c38d8)
>
> Notice that the string join() calls on is inserted between each string of the list argument. For example, when join(['cats', 'rats', 'bats']) is called on the ', ' string, the returned string is ‘cats, rats, bats’.
>
> Remember that join() is called on a string value and is passed a list value. (It’s easy to accidentally call it the other way around.) The split() method does the opposite: It’s called on a string value and returns a list of strings.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/6be751e3-9bf9-4840-adab-3e2156379133)
>
> By default, the string 'My name is Simon' is split wherever whitespace characters such as the space, tab, or newline characters are found. These whitespace characters are not included in the strings in the returned list. You can pass a delimiter string to the split() method to specify a different string to split upon. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/d23f95a3-b45b-4c17-9554-a491836fbd4f)
>
> A common use of split() is to split a multiline string along the newline characters
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b93d0889-6ce9-4e95-bf64-88f391916b41)
> 
> Passing split() the argument '\n' lets us split the multiline string stored in spam along the newlines and return a list in which each item corresponds to one line of the string.

> ## `Justifying Text with rjust(), ljust(), and center()`
>
> The rjust() and ljust() string methods return a padded version of the string they are called on, with spaces inserted to justify the text. The first argument to both methods is an integer length for the justified string.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2481b373-0a22-43f9-bfb1-03ebcd8321cf)
>
> 'Hello'.rjust(10) says that we want to right-justify 'Hello' in a string of total length 10.'Hello' is five characters, so five spaces will be added to its left, giving us a string of 10 characters with 'Hello' justified right.
>
> An optional second argument to rjust() and ljust() will specify a fill character other than a space character.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b69111b4-f499-43eb-b116-eb531302d62a)
>
> The center() string method works like ljust() and rjust() but centers the text rather than justifying it to the left or right.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/62f278bd-f908-43b6-92d0-f410b4040b8a)
>
> These methods are especially useful when you need to print tabular data that has the correct spacing.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b61ab9db-bf70-4394-86d3-55571da7f662)
>
> In this program, we define a printPicnic() method that will take in a dictionary of information and use center(), ljust(), and rjust() to display that information in a neatly aligned table-like format.
>
> The dictionary that we’ll pass to printPicnic() is picnicItems. In picnicItems, we have 4 sandwiches, 12 apples, 4 cups, and 8000 cookies. We want to organize this information into two columns, with the name of the item on the left and the quantity on the right.
> 
> To do this, we decide how wide we want the left and right columns to be. Along with our dictionary, we’ll pass these values to printPicnic().
> 
> printPicnic() takes in a dictionary, a leftWidth for the left column of a table, and arightWidth for the right column. It prints a title, PICNIC ITEMS, centered above the table. Then, it loops through the dictionary, printing each key-value pair on a line with the key justified left and padded by periods, and the value justified right and padded by spaces.
> 
> After defining printPicnic(), we define the dictionary picnicItems and callprintPicnic() twice, passing it different widths for the left and right table columns.
> 
> When you run this program, the picnic items are displayed twice. The first time the left column is 12 characters wide, and the right column is 5 characters wide. The second time they are 20 and 6 characters wide, respectively.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/122a5d84-4535-494e-a3fe-ae2bbcaa17a9)
>
> Using rjust(), ljust(), and center() lets you ensure that strings are neatly aligned, even if you aren’t sure how many characters long your strings are.

> ## `Removing Whitespace with strip(), rstrip(), and lstrip()`
>
> Sometimes you may want to strip off whitespace characters (space, tab, and newline) from the left side, right side, or both sides of a string. The strip() string method will return a new string without any whitespace characters at the beginning or end. The lstrip() and rstrip() methods will remove whitespace characters from the left and right ends, respectively. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/603952f5-7315-42b6-bb52-b23bd811d83c)
>
> Optionally, a string argument will specify which characters on the ends should be stripped.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/30517e33-7e2e-4d5d-ada4-371c21e698d7)
>
> Passing strip() the argument 'ampS' will tell it to strip occurences of a, m, p, and capital S from the ends of the string stored in spam. The order of the characters in the string passed to strip()does not matter: strip('ampS') will do the same thing as strip('mapS') orstrip('Spam').

## Intro to ASCII
>
> Computers don’t only manipulate numbers; they also work with symbols, words, and documents. Now that we have ways to represent numbers as bits, we can use those numbers to represent other symbols.
>
> It’s fairly easy to represent the alphabet numerically; we just need to come to an agreement, or “convention,” on the encoding. For example, we might decide that 1 should mean “A”, 2 should mean “B”, and so forth. Or we could represent “A” with 42 and “B” with 97; as long as we are working entirely within our own computer system it doesn’t really matter.
>
> we want to send a document to a friend, it helps to have an agreement with more than just ourselves. Long ago, the American National Standards Institute (ANSI) published such an agreement, called ASCII (pronounced “as key” and standing for the American Standard Code for Information Interchange). It defined encodings for the upper- and lower-case letters, the numbers, and a selected set of special characters - which, not coincidentally, happen to be precisely the symbols printed on the keys of a standard U.S. keyboard.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/662dc0de-0bdb-4e16-8aa5-ce003c0599c6)
>
> Alternatively, you can use the Python function ord to find the numerical representation of any symbol. For example:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/cf4a4af7-18e6-42e0-911a-fa98df1ff39e)
>
> Why is the ordinal value of ‘9’ reported as 57? Keep in mind that the 9, in quotes, is just a character like the asterisk, a letter, or a punctuation symbol. It appears as character 57 in the ASCII convention. Incidentally, the inverse of ord is chr. Typing chr(42) will return an asterisk symbol and chr(57) will return the symbol ‘9’.
>
> Each character in ASCII can be represented by 7 bits.  Since a common byte in computers is 8 bits, "extended ASCII" was created that uses all 8 bits.  [You can find a table for ASCII hereLinks to an external site.](http://www.asciitable.com/).  Unfortunately, with only 7 bits, ASCII can only represent 128 different symbols.  ASCII was inherently built for English.  It cannot handle the character needs of other languages well.  It turns out that even 256 bits is not even nearly enough to hold all of the characters that modern computers need to handle.


> ## `UNICODE`
>
> It may seem that 256 symbols is a lot, but it doesn’t provide for accented characters used in languages like French (Français), let alone the Cyrillic or Sanskrit alphabets or the many thousands of symbols used in Chinese and Japanese.
>
> To address that oversight, the International Standards Organization (ISO) eventually devised a system called Unicode, which can represent every character in every known language, with room for future growth. Because Unicode is somewhat wasteful of space for English documents, ISO also defined several “Unicode Transformation Formats” (UTF), the most popular of which is UTF-8.


## Caesar Cypher
>
> Now we are going to bring together some very disparate topics; Character Sets and Python Loops. We will also be working with a larger python program. 
>
> The program will convert normal English into a secret code. Only someone who is knowledgeable about secret codes will be able to understand our secret messages.
>
> Because this program manipulates text to convert it into secret messages, you will learn several new functions and methods for manipulating strings. You will also learn how programs can do math with text strings just as it can with numbers.

> ## `Cryptography`
>
> The science of writing secret codes is called **cryptography**. For thousands of years, cryptography has made secret messages that only the sender and recipient could read, even if someone captured the messenger and read the coded message. A secret code system is called a **cipher**. The cipher used by the program is called the Caesar cipher.
>
> In cryptography, we call the message that we want to be secret the plaintext. The plaintext could look like this:
> * Hello there! The keys to the house are hidden under the flower pot.
>
> Converting the plaintext into the encoded message is called **encrypting** the plaintext. The plaintext is encrypted into the **ciphertext**. The ciphertext looks like random letters, and we cannot understand what the original plaintext was just by looking at the ciphertext. Here is the previous example encrypted into ciphertext:
> * Yvccf kyviv! Kyv bvpj kf kyv yfljv riv yzuuve leuvi kyv wcfnvi gfk.
>
> But if you know about the cipher used to encrypt the message, you can decrypt the ciphertext back to the plaintext. (Decryption is the opposite of encryption.)
>
> Many ciphers also use keys. **Keys** are secret values that let you decrypt ciphertext that was encrypted using a specific cipher. Think of the cipher as being like a door lock. You can only unlock it with a particular key.
>
> If you are interested in writing cryptography programs, you may want to check out, “Hacking Secret Ciphers with Python”. It is free to download from http://inventwithpython.com/hacking.

> ## `The Caesar Cipher`
>
> The key for the Caesar Cipher will be a number from 1 to 26. Unless you know the key (that is, know the number used to encrypt the message), you won’t be able to decrypt the secret code.
>
> The **Caesar Cipher** was one of the earliest ciphers ever invented. In this cipher, you encrypt a message by taking each letter in the message (in cryptography, these letters are called **symbols** because they can be letters, numbers, or any other sign) and replacing it with a “shifted” letter. If you shift the letter A by one space, you get the letter B. If you shift the letter A by two spaces, you get the letter C. Figure 14-1 is a picture of some letters shifted over by three spaces.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/84479093-cf0f-48f5-bd76-03fa32ef511b)
>
> To get each shifted letter, draw out a row of boxes with each letter of the alphabet. Then draw a second row of boxes under it, but start a certain number (this number is the key) of spaces over. After the letters at the end, wrap around back to the start of the boxes. Here is an example with the letters shifted by three spaces:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9c1310c4-35cf-4ddc-86ce-1e221aae19ad)
>
> The number of spaces you shift is the key in the Caesar Cipher. The example above shows the letter translations for the key 3.
> * If you encrypt the plaintext “Howdy” with a key of 3, then:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/09cd99f4-2169-4106-9ca5-5febdbabbe39)
>
> The ciphertext of “Hello” with key 3 becomes “Krzgb”.
> 
> We will keep any non-letter characters the same. To decrypt “Krzgb” with the key 3, we go from the bottom boxes back to the top:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/44c9d5e4-3c8b-4c10-a351-364f674cfe13)

> ## `ASCII, and Using Numbers for Letters`
>
> How do we implement this shifting of the letters as code? We can do this by representing each letter as a number called an **ordinal**, and then adding or subtracting from this number to form a new ordinal (and a new letter). ASCII (pronounced “ask-ee” and stands for American Standard Code for Information Interchange) is a code that connects each character to a number between 32 and 126.
>
> The capital letters “A” through “Z” have the ASCII numbers 65 through 90. The lowercase letters “a” through “z” have the ASCII numbers 97 through 122. The numeric digits “0” through “9” have the ASCII numbers 48 through 57. Table 14-1 shows all the ASCII characters and ordinals.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/60d7ef34-8479-4fb2-a2f7-e21f6794a17b)
>
> So if you wanted to shift “A” by three spaces, you would do the following:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/485e669f-cd5f-4ff7-8483-d6a0006cd8f9)
>
> The chr() and ord() functions can convert between characters and ordinals.

# `The chr() and ord() Functions`
>
> The chr() function (pronounced “char”, short for “character”) takes an integer ordinal and returns a single-character string. The ord() function (short for “ordinal”) takes a single-character string, and returns the integer ordinal value. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/11681b16-67a0-4200-a166-bc9e7ee17056)
>
> On line 5, chr(65+8) evaluates to chr(73). If you look at the ASCII table, you can see that 73 is the ordinal for the capital letter “I”.
>
> On line 9, chr(ord('F')) evaluates to chr(70) which evaluates to 'F'. The ord() and chr() functions are the opposite of each other.

> ## `Sample Run of Caesar Cipher`
>
> Here is a sample run of the Caesar Cipher program:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/85ebd816-f19f-45a6-9425-3c460cd212a1)

> ## `Source Code of Caesar Cipher`
>
> We will be developing the source code for the Caesar Cypher
>
### The isalpha() String Method
>
> The isalpha() string method will return True if the string is an uppercase or lowercase letter from A to Z. If the string contains any non-letter characters, then isalpha() will return False. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9ab35fff-94f3-4448-9136-3406e658bc78)
>
> As you can see, 'Forty two'.isalpha() will return False because 'Forty two' has a space in it, which is a non-letter character. 'Fortytwo'.isalpha() returns True because it doesn’t have this space.
>
> '42'.isalpha() returns False because both '4' and '2' are non-letter characters. isalpha() only returns True if the string has only letter characters and isn’t blank.
>
### The isupper() and islower() String Methods
>
> The isupper() and islower() string methods (which are on line 24 and 29) work in a way that is similar to the isdigit() and isalpha() methods.
>
> isupper() will return True if the string it is called on contains at least one uppercase letter and no lowercase letters. islower() returns True if the string it is called on contains at least one lowercase letter and no uppercase letters. Otherwise these methods return False.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/c4946cb8-a475-443a-ac1a-76deadd13006)

















