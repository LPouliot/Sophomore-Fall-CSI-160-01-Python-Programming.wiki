# Functions & Binary / Hex Number Systems

## Functions

> ## `Introduction to Functions`
>
> Not doing anything yet but just leaving it blank for now 
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/2b431454-b35b-4120-8f5e-d5986701be1a)
>
>
> Need to have the function end like this so it runs, printing it will not do anything.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/4b878462-5d1b-4092-ade8-e181198efef3)
>
>
> Having a function makes it so only one things need to be changed instead of many things to be changed 
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/ee0ead4a-a8fb-4d03-8cd9-5dc58a7fc483)
>
>
> Returning means when the function is executed it is going to be equal to the returning value. Think of a function that is a machine that takes an input and produces a result. Focus on input and what is returned, not on every single detail because it can get confusing. 
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/22f75042-9708-4798-a280-9e8019c401bd)
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/9aea18b9-8781-4bd9-9b74-94a3d8617bd7)
>
>
> Making the function into an uppercase
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/54c5a461-4c64-4b19-8b49-ecc87890951e)
>
>
> Pass arguments through a function. And Parameters (which seems to be in the def function in between the functions )
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f82b91a3-63d6-4dbd-9928-826a1a0d7acb)
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0c4b6492-bfaa-4d54-9d96-a7bf6a720f90)


> ## `Commenting Functions`
>
> **In this course I expect all functions to be commented according to the following style guide.**  **This style guide was not made up, and is not a "hoop" to jump through.**  This is based (with some modifications) on Google's Python Style Guide that they require that all of their developers follow. 
>
> Python dynamically generates help documentation based on the docstrings that you create.  
>
> Each function must start with a docstring that includes:
> * A one-sentence description
> * Optional: A paragraph expanding on the one-sentence description (not needed for simple functions)
> * List of arguments with their usage and type
> * Return value, it's usage, and type
> * Assumptions and conditions
> * Optional: Errors that can be thrown (We haven't covered error handling yet, so feel free to ignore this for now)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e932a1f8-83bc-4549-8b7f-d461033572b5)
>
> [Google's Style Guide on commenting functions:](https://google.github.io/styleguide/pyguide.html#383-functions-and-methods)

> ## `How to import and use the math Module`
>
> You can import a collection of someone else's code, called a module, into your Python project. This allows you to use functions that are defined by that module. We will be using the math module.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/de26821e-0e43-4f00-9b44-f6085120312b)
>
> The [full documentation for the math module is on the python.org website](https://docs.python.org/3/library/math.html) For reference only 

> ## [Built-In Functions](https://docs.python.org/3/library/functions.html)

## Binary and Hexadecimal Numbers

> ## `Binary Numbers`
>
> Everyone has heard that a computer is made up of "ones" and "zeros"... But what does this really mean? At its heart, a digital circuit is designed to accept only voltages of specific given values. 
>
> A circuit that uses only two states is known as a binary circuit. A microprocessor is built out of millions of these binary circuits connected together. From a basic foundation of only two states, we can build complexity.
>
> [Introduction to number systems and binary | Pre-Algebra | Khan Academy](https://www.youtube.com/watch?v=ku4KOFQ-bB4)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/97aa2624-2d61-4879-acb4-73acec63b289)
>
> Now that we have seen how to convert between binary and base10, let's look at how to add binary numbers. Adding numbers in binary is a lot like how you learned to add numbers in base10 back in school... you just need to remember to carry to the next column.
>
> [Adding in binary | Applying mathematical reasoning | Pre-Algebra | Khan Academy](https://www.youtube.com/watch?v=RgklPQ8rbkg)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/01eeb473-a4a5-4b8e-a205-24947635d83a)
>
> You can use python to help you convert from binary as well. You can try to add to the program below, click 'Run" to re-run the program.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/5db482c5-5c9d-4fd7-b8f8-80c3667c7028)


> ## `Hexadecimal Numbers`
>
> Hexadecimal or base16 is the most popular number system used within computers after base10 and binary. Binary numbers aren't very compact when we need to see them displayed on a screen and hexadecimal numbers or base16 proved incredibly useful.
>
> [Hexadecimal number system | Applying mathematical reasoning | Pre-Algebra | Khan Academy](https://www.youtube.com/watch?v=4EJay-6Bioo)
>
> When building a microprocessor, engineers add "registers" to store values. These registers have to be a fixed number of bits. Early microprocessors used 8-bit registers. 8 bits make a byte. So one byte can store a number from 0-255 since 11111111 = 255, so 8 bits can represent 256 things.
>
> Hexadecimal became extremely popular because each hexadecimal number represents 4 bits, so in only two characters we can represent a byte. Often tools that show the data stored in a computer use hexadecimal to show the "raw" binary on the computer
>
> The other popular use of hexadecimal is in defining colors. The RGB color scheme (red, green, blue) works by setting the intensity of red, green, and blue. On the web, RGB allows for 255 levels of intensity for each of the three base colors. So if we set red to 255, green to 0, and blue to 255 we would get a bright purple.
>
> A hexadecimal color is written like #ff0050
>
> The first two characters, 'ff', represent the red. Since 'ff' is 255 this color mixes in the maximum amount of red. The next two characters, '00' represent the green, since this is 0, we have no green mixed into this color. The last two characters, 'a0' represent the blue, since this is only 160 out of 255 possible, it will be less intense of an addition than the red. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/f6860307-152f-4991-97c7-4a2a65e553dd)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/bdc5c1b3-6dec-4eed-962a-3107ba13ecbf)
>
> The relationship between binary numbers and hexadecimal numbers is what makes hexadecimal so useful. Learning to convert back and forth between them is a handy skill.
>
> [Converting directly from binary to hexadecimal | Pre-Algebra | Khan Academy](https://www.youtube.com/watch?v=8T4F7WboWPQ)
>
> You can use python to help you convert from hexadecimal as well as binary.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/1e174741-5559-412f-9eb8-af96e69657be)


> ## `Negative Numbers`
>
> Let’s start with negative numbers. One fairly obvious approach is to reserve one bit to indicate whether the number is positive or negative; for example, in a 32-bit computer, we might use the leftmost bit for this purpose: Setting that bit to 0 could mean that the number represented by the remaining 31 bits is positive. 
>
> If that leftmost bit is a 1 then the remaining number would be considered to be negative. This is called a sign-magnitude representation. The price we pay is that we lose half of our range (since we now have only 31 bits, in our example, to represent the magnitude of the number). While we don’t mean to be too negative here, a bigger problem is that it’s tricky to build computer circuits to manipulate sign-magnitude numbers. Instead, we use a system called two’s complement.
>
> The idea behind two’s complement is this: It would be very convenient if the representation of a number plus the representation of its negation added up to 0. For example, since 3 added to -3 is 0, it would be nice if the binary representation of 3 plus the binary representation of -3 added up to 0.
>
> We already know what the binary representation of 3 is 11. Let’s imagine that we have an 8-bit computer (rather than 32- or 64-bit), just to make this example easier. Then, including the leading 0’s, 3 would be represented as 00000011. Now, how could we represent -3 so that its representation added to 00000011 would be 0, that is 00000000?
>
> Notice that if we “flip” all of the bits in the representation of 3, we get 11111100. Moreover, 00000011 + 11111100 = 11111111. If we add one more to this we get 11111111 + 00000001 and when we do the addition with carries we get 100000000; a 1 followed by eight 0’s. If the computer is only using eight bits to represent each number then that leftmost ninth bit will not be recorded! 
>
> So, what will be saved is just the lower eight bits, 00000000, which is 0. So, to represent -3, we can simply take the representation of 3, flip the bits, and then add 1 to that. (Try it out to make sure that you see how this works.) In general, the representation of a negative number in the two’s complement system involves flipping the bits of the positive number and then adding 1.
>
> [Binary: Plusses & Minuses (Why We Use Two's Complement) - Computerphile](https://www.youtube.com/watch?v=lKTsv6iVxV4)


> ## `Floating Point Precision`
>
> Floating point numbers are implemented in Python like scientific notation, utilizing base2. This can lead to some interesting and unexpected effects. The video below will explain the implementation of floating point numbers, but I also recommend [the official Python documentation on floating point links to an external site.](https://docs.python.org/3/tutorial/floatingpoint.html) as an optional reference (it is surprisingly readable).
>
> [Floating Point Numbers - Computerphile](https://www.youtube.com/watch?v=PZRI1IfStY0)


















