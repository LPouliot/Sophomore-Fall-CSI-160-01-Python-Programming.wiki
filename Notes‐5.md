# Lists & Other Data types

## **Lists**
>
> One more topic you’ll need to understand before you can begin writing programs in earnest is the list data type and its cousin, the tuple. Lists and tuples can contain multiple values, which makes it easier to write programs that handle large amounts of data. And since lists themselves can contain other lists, you can use them to arrange data into hierarchical structures.
>
> In this chapter, I’ll discuss the basics of lists. I’ll also teach you about methods, which are functions that are tied to values of a certain data type. Then I’ll briefly cover the list-like tuple and string data types and how they compare to list values.
>

> ## `The List Data Type`
>
> **A list is a value that contains multiple values in an ordered sequence.** The term **list value** **refers to the list itself** (which is a value that can be stored in a variable or passed to a function like any other value), not the values inside the list value. A list value looks like this: ['cat', 'bat', 'rat', 'elephant'].
>
> Just as string values are typed with quote characters to mark where the string begins and ends, a list begins with an opening square bracket and ends with a closing square bracket, []. 
>
> Values inside the list are also called **items**. Items are separated with commas (that is, they are **comma-delimited**). For example, enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2233b0bd-8d94-4e15-83c8-9b145639212f)
>
> The spam variable (Line 7) is still assigned only one value: the list value. But the list value itself contains other values. The value [ ] is an empty list that contains no values, similar to ' ', the empty string.

> ## `Getting Individual Values in a List with Indexes`
>
> Say you have the list ['cat', 'bat', 'rat', 'elephant'] stored in a variable named spam. The Python code spam[0] would evaluate to 'cat', and spam[1] would evaluate to 'bat', and so on. The integer inside the square brackets that follow the list is called an **index**.
>
> The first value in the list is at index 0, the second value is at index 1, the third value is at index 2, and so on. Figure 4-1 shows a list value assigned to spam, along with what the index expressions would evaluate to.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5e439a4f-53bc-4f94-8ae0-a608af358543)
>
> For example, type the following expressions into the interactive shell. Start by assigning a list to the variable spam.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2e68328e-cfe1-4a7d-b433-8fbd71ca1ad5)
>
> Notice that the expression 'Hello ' + spam[0] (Line 12) evaluates to 'Hello ' + 'cat' becausespam[0] evaluates to the string 'cat'. This expression, in turn, evaluates to the string value 'Hello cat' (Line 13).
>
> Python will give you an IndexError error message if you use an index that exceeds the number of values in your list value.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/afd59a11-086f-4808-8c5b-06d739ac5e6e)
>
> Indexes can be only integer values, not floats. The following example will cause a TypeError error:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/a37bc889-bbc3-428c-96c1-0293e6618694)
>
> Lists can also contain other list values. The values in these lists of lists can be accessed using multiple indexes, like so:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/4bf0f965-423a-43c9-b143-d78304e1c762)
>
> The first index dictates which list value to use, and the second indicates the value within the list value. For example, spam[0][1] prints 'bat', the second value in the first list. If you only use one index, the program will print the full list value at that index.

> ## `Negative Indexes`
>
> While indexes start at 0 and go up, you can also use negative integers for the index. The integer value-1 refers to the last index in a list, the value -2 refers to the second-to-last index in a list, and so on. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e44f81f2-5c21-43f7-a7bf-d18998d5e321)

> ## `Getting Sublists with Slices`
>
> Just as an index can get a single value from a list, a slice can get several values from a list, in the form of a new list. A slice is typed between square brackets, like an index, but it has two integers separated by a colon. Notice the difference between indexes and slices.
> * spam[2] is a list with an index (one integer).
> * spam[1:4] is a list with a slice (two integers).
>
> In a slice, the first integer is the index where the slice starts. The second integer is the index where the slice ends. A slice goes up to, but will not include, the value at the second index. A slice evaluates to a new list value. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ff392f90-7160-4190-bf5b-e26c4f17ef38)
>
> As a shortcut, you can leave out one or both of the indexes on either side of the colon in the slice. Leaving out the first index is the same as using 0, or the beginning of the list. Leaving out the second index is the same as using the length of the list, which will slice to the end of the list. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b7bd18a9-0892-4ec7-9f32-7b3533aff385)

> ## `Getting a List’s Length with len()`
>
> The len() function will return the number of values that are in a list value passed to it, just like it can count the number of characters in a string value. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8c7d8602-569f-4bbf-ba5e-b199ebae9320)

> ## `Changing Values in a List with Indexes`
>
> Normally a variable name goes on the left side of an assignment statement, like spam = 42. However, you can also use an index of a list to change the value at that index. For example, spam[1] = 'aardvark' means “Assign the value at index 1 in the list spam to the string 'aardvark'.” Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f9d52062-870b-40af-947e-b2d8e7308ac4)

> ## `List Concatenation and List Replication`
>
> The + operator can combine two lists to create a new list value in the same way it combines two strings into a new string value. The * operator can also be used with a list and an integer value to replicate the list. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/bcb33290-9256-4732-9906-c41dc0ef93b5)

> ## `Removing Values from Lists with del Statements`
>
> The del statement will delete values at an index in a list. All of the values in the list after the deleted value will be moved up one index. For example, enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1408bcb2-dc00-44f7-8b4a-753c490547d8)
>
> The del statement can also be used on a simple variable to delete it, as if it were an “unassignment” statement. If you try to use the variable after deleting it, you will get a NameError error because the variable no longer exists.
>
> In practice, you almost never need to delete simple variables. The del statement is mostly used to delete values from lists.


## **Methods**
> 
> A method is the same thing as a function, except it is “called on” a value. For example, if a list value were stored in spam, you would call the index() list method (which I’ll explain next) on that list like so: spam.index('hello'). The method part comes after the value, separated by a period.
>
Each data type has its own set of methods. The list data type, for example, has several useful methods for finding, adding, removing, and otherwise manipulating values in a list.

> ## `Finding a Value in a List with the index() Method'
>
> List values have an index() method that can be passed a value, and if that value exists in the list, the index of the value is returned. If the value isn’t in the list, then Python produces a ValueError error. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f290ba46-7dfd-4bb8-855b-e1f67765ca57)
>
> When there are duplicates of the value in the list, the index of its first appearance is returned. Enter the following into the interactive shell, and notice that index() returns 1, not 3:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f234b8c0-9417-47ec-a714-e221f0acbb07)

> ## `Adding Values to Lists with the append() and insert() Methods`
>
> To add new values to a list, use the append() and insert() methods. Enter the following into the interactive shell to call the append() method on a list value stored in the variable spam:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/3401a23b-6459-41d2-9c12-408ac68e3ade)
>
> The previous append() method call adds the argument to the end of the list. The insert() method can insert a value at any index in the list. The first argument to insert() is the index for the new value, and the second argument is the new value to be inserted. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/741cb61a-daa1-440d-b122-317e1bce44bf)
>
> Notice that the code is spam.append('moose') and spam.insert(1, 'chicken'), not spam = spam.append('moose') and spam = spam.insert(1, 'chicken'). Neither append() nor insert() gives the new value of spam as its return value. (In fact, the return value of append() and insert() is None, so you definitely wouldn’t want to store this as the new variable value.) Rather, the list is modified >in place. Modifying a list in place is covered in more detail later in [Mutable and Immutable Data TypesLinks to an external site.](https://automatetheboringstuff.com/chapter4/#calibre_link-125).
>
> Methods belong to a single data type. The append() and insert() methods are list methods and can be called only on list values, not on other values such as strings or integers. Enter the following into the interactive shell, and note the AttributeError error messages that show up:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8d828e39-77e6-4ac7-824f-2c6d819e12e7)

> ## `Removing Values from Lists with remove()`
>
> The remove() method is passed the value to be removed from the list it is called on. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/60c81849-2860-42e0-a31f-f8a2cdd94a9a)
>
> Attempting to delete a value that does not exist in the list will result in a ValueError error. For example, enter the following into the interactive shell and notice the error that is displayed:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/288c5edb-e672-4708-bc7f-b3da23df2db8)
>
> If the value appears multiple times in the list, only the first instance of the value will be removed. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2b7d6a1a-79a2-4a7f-89a3-f3c8117abdca)
>
> The del statement is good to use when you know the index of the value you want to remove from the list. The remove() method is good when you know the value you want to remove from the list.

> ## `Sorting the Values in a List with the sort() Method`
>
> Lists of number values or lists of strings can be sorted with the sort() method. For example, enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/801865d9-99fc-4b52-beaf-5c615451926e)
>
> You can also pass True for the reverse keyword argument to have sort() sort the values in reverse order. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/41987605-d9db-401a-aea6-9608615a638c)
>
> There are three things you should note about the sort() method. First, the sort() method sorts the list in place; don’t try to capture the return value by writing code like spam = spam.sort().
>
> Second, you cannot sort lists that have both number values and string values in them, since Python doesn’t know how to compare these values. Type the following into the interactive shell and notice the TypeError error:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ebcf9c58-efbb-4391-8a52-e2665b966c7d)
>
> Third, sort() uses “ASCIIbetical order” rather than actual alphabetical order for sorting strings. This means uppercase letters come before lowercase letters. Therefore, the lowercase a is sorted so that it comes after the uppercase Z. For an example, enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7706a1fb-fa02-424e-a3e0-f6478d793e9f)
>
> If you need to sort the values in regular alphabetical order, pass str. lower for the key keyword argument in the sort() method call.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/82ebe99c-3cd6-433d-9a0c-dbb6d5b45968)
>
> This causes the sort() function to treat all the items in the list as if they were lowercase without actually changing the values in the list.


## **Example Program - Magic 8 Ball**
>
> Using lists, you can write a much more elegant version of the previous chapter’s Magic 8 Ball program. Instead of several lines of nearly identical elif statements, you can create a single list that the code works with. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ba0316b4-45a4-4ac3-9ffc-599af7549684)
>
> EXCEPTIONS TO INDENTATION RULES IN PYTHON
> * In most cases, the amount of indentation for a line of code tells Python what block it is in. There are some exceptions to this rule, however. For example, lists can actually span several lines in the source code file. The indentation of these lines do not matter; Python knows that until it sees the ending square bracket, the list is not finished. For example, you can have code that looks like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f856be34-687b-4a53-844b-2ef2cb93c1ef)
>
> Of course, practically speaking, most people use Python’s behavior to make their lists look pretty and readable, like the messages list in the Magic 8 Ball program.
>
> You can also split up a single instruction across multiple lines using the \ line continuation character at the end. Think of\ as saying, “This instruction continues on the next line.” The indentation on the line after a \ line continuation is not significant. For example, the following is valid Python code:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/49077776-11cf-4b7e-982d-5c0460bb7af3)
>
> These tricks are useful when you want to rearrange long lines of Python code to be a bit more readable.
>
> Notice the expression you use as the index into messages: random.randint(0, len(messages) - 1). This produces a random number to use for the index, regardless of the size of messages. That is, you’ll get a random number between 0 and the value of len(messages) - 1. 
>
> The benefit of this approach is that you can easily add and remove strings to the messages list without changing other lines of code. If you later update your code, there will be fewer lines you have to change and fewer chances for you to introduce bugs.


## **List-like Types: Strings and Tuples**
>
> Lists aren’t the only data types that represent ordered sequences of values. For example, strings and lists are actually similar, if you consider a string to be a “list” of single text characters. Many of the things you can do with lists can also be done with strings: indexing; slicing; and using them with forloops, with len(), and with the in and not in operators. To see this, enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1f2083a6-8492-4792-bd2e-b259c6f3ab6e)

> ## `Mutable and Immutable Data Types`
>
> But lists and strings are different in an important way. A **list value is a mutable** data type: It can have values added, removed, or changed. 
>
> However, a **string is immutable:** It cannot be changed. Trying to reassign a single character in a string results in a TypeError error, as you can see by entering the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/46d1ac87-276c-44d0-8e5f-4be9c51a079e)
>
> The proper way to “mutate” a string is to use slicing and concatenation to build a new string by copying from parts of the old string. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/b6575fba-03b1-479f-8143-2b7e014630b6)
>
> We used [0:7] and [8:12] to refer to the characters that we don’t wish to replace. Notice that the original 'Zophie a cat' string is not modified because strings are immutable.
>
> Although a list value is mutable, the second line in the following code does not modify the list eggs:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7a51dc27-7734-475a-8a04-cce76d466b92)
>
> The list value in eggs isn’t being changed here; rather, an entirely new and different list value ([4, 5, 6]) is overwriting the old list value ([1, 2, 3]). This is depicted in [Figure 4-2](https://automatetheboringstuff.com/chapter4/#calibre_link-126)
>
> If you wanted to actually modify the original list in eggs to contain [4, 5, 6], you would have to do something like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/7fe9418a-2d01-4708-9eec-25160da02372)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/fe3810a8-100f-4440-bb63-f53974a2d1c8)
>
> In the first example, the list value that eggs ends up with is the same list value it started with. It’s just that this list has been changed, rather than overwritten. [Figure 4-3Links to an external site.](https://automatetheboringstuff.com/chapter4/#calibre_link-127) depicts the seven changes made by the first seven lines in the previous interactive shell example.
>
> Figure 4-3. The del statement and the append() method modify the same list value in place.
>
> Changing a value of a mutable data type (like what the del statement and append() method do in the previous example) changes the value in place, since the variable’s value is not replaced with a new list value.
>
> Mutable versus immutable types may seem like a meaningless distinction, but [Passing ReferencesLinks to an external site.](https://automatetheboringstuff.com/chapter4/#calibre_link-128) will explain the different behavior when calling functions with mutable arguments versus immutable arguments. But first, let’s find out about the tuple data type, which is an immutable form of the list data type.

> ## `The Tuple Data Type`
>
> The tuple data type is almost identical to the list data type, except in two ways. First, tuples are typed with parentheses, ( and ), instead of square brackets, [ and ].
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/886133b3-8a5e-4cef-83fc-727649f93807)
>
> But the main way that tuples are different from lists is that tuples, like strings, are immutable. Tuples cannot have their values modified, appended, or removed. Enter the following into the interactive shell, and look at the TypeError error message:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/291114e8-1cf9-4d21-b813-f41d8f5954f7)
>
> If you have only one value in your tuple, you can indicate this by placing a trailing comma after the value inside the parentheses. Otherwise, Python will think you’ve just typed a value inside regular parentheses.
>
> The comma is what lets Python know this is a tuple value. (Unlike some other programming languages, in Python it’s fine to have a trailing comma after the last item in a list or tuple.) Enter the following type() function calls into the interactive shell to see the distinction:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8dc8fce4-0430-44d9-b8a6-d2b6669d39db)
>
> You can use tuples to convey to anyone reading your code that you don’t intend for that sequence of values to change. If you need an ordered sequence of values that never changes, use a tuple. 
>
> A second benefit of using tuples instead of lists is that, because they are immutable and their contents don’t change, Python can implement some optimizations that make code using tuples slightly faster than code using lists.

> ## `Converting Types with the list() and tuple() Functions`
>
> Just like how str(42) will return '42', the string representation of the integer 42, the functionslist() and tuple() will return list and tuple versions of the values passed to them. Enter the following into the interactive shell, and notice that the return value is of a different data type than the value passed:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/fcd128c1-abda-4652-af60-ffd433d92f97)
>
> Converting a tuple to a list is handy if you need a mutable version of a tuple value.


## **Understanding Strings**
>
> [Python Tutorial for Beginners 2: Strings - Working with Textual Data](https://www.youtube.com/watch?v=k9TUPpGqYTo)


## **References and Summary**
>
> As you’ve seen, variables store strings and integer values. Enter the following into the interactive shell:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8e80a763-f478-4a4a-8556-d399de1fa677)
>
> You assign 42 to the spam variable, and then you copy the value in spam and assign it to the variablecheese. When you later change the value in spam to 100, this doesn’t affect the value in cheese. This is because spam and cheese are different variables that store different values.
>
> But lists don’t work this way. When you assign a list to a variable, you are actually assigning a list **reference** to the variable. **A reference is a value that points to some bit of data, and a list reference is a value that points to a list.** Here is some code that will make this distinction easier to understand.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/28f8931a-bd5a-4a0c-b73b-eb3b71f609d5)
>
> This might look odd to you. The code changed only the cheese list, but it seems that both thecheese and spam lists have changed.
>
> When you create the list 1, you assign a reference to it in the spam variable. But the next line 2 copies only the list reference in spam to cheese, not the list value itself. This means the values stored in spam and cheese now both refer to the same list. There is only one underlying list because the list itself was never actually copied. So when you modify the first element of cheese 3, you are modifying the same list that spam refers to.
>
> Remember that variables are like boxes that contain values. The previous figures in this chapter show that lists in boxes aren’t exactly accurate because list variables don’t actually contain lists—they contain references to lists. (These references will have ID numbers that Python uses internally, but you can ignore them.) Using boxes as a metaphor for variables, Figure 4-4 shows what happens when a list is assigned to the spam variable.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/26e7621f-ccac-4937-b2ed-54f557159177)
>
> Then, in Figure 4-5, the reference in spam is copied to cheese. Only a new reference was created and stored in cheese, not a new list. Note how both references refer to the same list.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/363f7c66-8e91-45ae-92d3-0793e55d2cd8)
>
> When you alter the list that cheese refers to, the list that spam refers to is also changed, because bothcheese and spam refer to the same list. You can see this in Figure 4-6.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9a11c6b6-4b1c-47a7-8430-bbe39f84c53c)
>
> Variables will contain references to list values rather than list values themselves. But for strings and integer values, variables simply contain the string or integer value. Python uses references whenever variables must store values of mutable data types, such as lists or dictionaries. For values of immutable data types such as strings, integers, or tuples, Python variables will store the value itself.
>
> Although Python variables technically contain references to list or dictionary values, people often casually say that the variable contains the list or dictionary. 

> ## `Passing References`
>
> References are particularly important for understanding how arguments get passed to functions. When a function is called, the values of the arguments are copied to the parameter variables. For lists (and dictionaries, which I’ll describe in the next chapter), this means a copy of the reference is used for the parameter. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ec7aef36-91dd-4026-88c0-fa80a62b3b29)
>
> Notice that when eggs() is called, a return value is not used to assign a new value to spam. Instead, it modifies the list in place, directly. When run, this program produces the following output:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/fa8af695-fdd0-4713-9616-56ac125e9acf)
>
> Even though spam and someParameter contain separate references, they both refer to the same list. This is why the append('Hello') method call inside the function affects the list even after the function call has returned.
>
> Keep this behavior in mind: Forgetting that Python handles list and dictionary variables this way can lead to confusing bugs.

> ## `The copy Module’s copy() and deepcopy() Functions`
>
> Although passing around references is often the handiest way to deal with lists and dictionaries, if the function modifies the list or dictionary that is passed, you may not want these changes in the original list or dictionary value. 
>
> For this, Python provides a module named copy that provides both the copy() and deepcopy() functions. The first of these, copy.copy(), can be used to make a duplicate copy of a mutable value like a list or dictionary, not just a copy of a reference.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/68a9ac43-82ef-4f1b-90a5-451e3f5a2f35)
>
> Now the spam and cheese variables refer to separate lists, which is why only the list in cheese is modified when you assign 42 at index 1. As you can see in Figure 4-7, the reference ID numbers are no longer the same for both variables because the variables refer to independent lists.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/60444380-9e15-4f67-93c9-f3d6a8d87ae2)
>
> If the list you need to copy contains lists, then use the copy.deepcopy() function instead of copy.copy(). The deepcopy() function will copy these inner lists as well.

> ## `Summary`
>
> Lists are useful data types since they allow you to write code that works on a modifiable number of values in a single variable. Later in this book, you will see programs using lists to do things that would be difficult or impossible to do without them.
>
> Lists are mutable, meaning that their contents can change. Tuples and strings, although list-like in some respects, are immutable and cannot be changed. A variable that contains a tuple or string value can be overwritten with a new tuple or string value, but this is not the same thing as modifying the existing value in place—like, say, the append() or remove() methods do on lists.
>
>Variables do not store list values directly; they store references to lists. This is an important distinction when copying variables or passing lists as arguments in function calls. Because the value that is being copied is the list reference, be aware that any changes you make to the list might impact another variable in your program. You can use copy() or deepcopy() if you want to make changes to a list in one variable without modifying the original list.











