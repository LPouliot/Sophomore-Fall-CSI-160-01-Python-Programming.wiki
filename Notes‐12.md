# JSON Data

## JSON and APIs

## `JSON and APIs`
>
> JavaScript Object Notation is a popular way to format data as a single human-readable string. JSON is the native way that JavaScript programs write their data structures and usually resembles what Python’s pprint()  function would produce. You don’t need to know JavaScript in order to work with JSON-formatted data.
>
> Here’s an example of data formatted as JSON:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/e6d49560-7979-4973-b9cc-873cb5a604ef)
>
> JSON is useful to know, because many websites offer JSON content as a way for programs to interact with the website. This is known as providing **an  application programming interface (API)**. Accessing an API is the same  as accessing any other web page via a URL. The difference is that the data returned by an API is formatted (with JSON, for example) for machines; APIs aren’t easy for people to read.
>
> Many websites make their data available in JSON format. Facebook, Twitter, Yahoo, Google, Tumblr, Wikipedia, Flickr, Data.gov, Reddit, IMDb, Rotten Tomatoes, LinkedIn, and many other popular sites offer APIs for programs to use. Some of these sites require registration, which is almost always free. 
>
> You’ll have to find documentation for what URLs your program needs to request in order to get the data you want, as well as the general format of the JSON data structures that are returned. This documentation should be provided by whatever site is offering the API; if they have a “Developers” page, look for the documentation there.
>
> Using APIs, you could write programs that do the following:
>
> * Scrape raw data from websites. (Accessing APIs is often more convenient than downloading web pages and parsing HTML with Beautiful Soup.)
> * Automatically download new posts from one of your social network accounts and post them to another account. For example, you could take your Tumblr posts and post them to Facebook.
> * Create a “movie encyclopedia” for your personal movie collection by pulling data from IMDb, Rotten Tomatoes, and Wikipedia and putting it into a single text file on your computer.
>
> You can see some examples of JSON APIs in the resources at, [Links to an external site.](http://nostarch.com/automatestuff/)

## `The JSON Module`
> 
> Python’s json  module handles all the details of translating between a string with JSON data and Python values for the json.loads()  and json.dumps()  functions. JSON can’t store  every  kind of Python value. It can contain values of only the following data types: strings, integers, floats, Booleans, lists, dictionaries, and NoneType. 
>
> JSON cannot represent Python-specific objects, such as File  objects, CSV Reader  or Writer  objects, Regex  objects, or Selenium WebElement  objects.

## `Reading JSON with the loads() Function`
>
> To translate a string containing JSON data into a Python value, pass it to the json.loads()  function. (The name means “load string,” not “loads.”)
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/488095a7-ed23-40ce-ac21-5dc6ef369a27)
>
> After you import the json  module, you can call loads()  and pass it a string of JSON data. Note that JSON strings always use double quotes. It will return that data as a Python dictionary. Python dictionaries are not ordered, so the key-value pairs may appear in a different order when you print jsonDataAsPythonValue.

## Writing JSON with the dumps() Function
>
> The json.dumps()  function (which means “dump string,” not “dumps”) will translate a Python value into a string of JSON-formatted data
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/8437875e-47b1-49a4-831c-4ff0abf530d9)
>
> The value can only be one of the following basic Python data types: dictionary, list, integer, float, string, Boolean, or None.

## `Project: Fetching Current Weather Data`
>
> Checking the weather seems fairly trivial: Open your web browser, click the address bar, type the URL to a weather website (or search for one and then click the link), wait for the page to load, look past all the ads, and so on.
>
> Actually, there are a lot of boring steps you could skip if you had a program that downloaded the weather forecast for the next few days and printed it as plaintext. This program uses the requests  module from Chapter 11 to download data from the Web.
>
> Overall, the program does the following:
>
> * Reads the requested location from the command line.
> * Downloads JSON weather data from OpenWeatherMap.org.
> * Converts the string of JSON data to a Python data structure.
> * Prints the weather for today and the next two days.
> * So the code will need to do the following:
> * Join strings in sys.argv  to get the location.
> * Call requests.get()  to download the weather data.
> * Call json.loads()  to convert the JSON data to a Python data structure.
> * Print the weather forecast.

## `Step 1: Get Location from the Command Line Argument`
>
> The input for this program will come from the command line. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/bea9fda8-f52c-4fd0-acaa-9826fbc7884c)
>
> In Python, command line arguments are stored in the sys.argv  list. After the #!shebang line and import  statements, the program will check that there is more than one command line argument. (Recall that sys.argv  will always have at least one element, sys.argv[0], which contains the Python script’s filename.) If there is only one element in the list, then the user didn’t provide a location on the command line, and a “usage” message will be provided to the user before the program ends.
>
> Command line arguments are split on spaces. The command line argument San Francisco, CA  would make sys.argv  hold ['quickWeather.py', 'San', 'Francisco,', 'CA']. Therefore, call the join()  method to join all the strings except for the first in sys.argv. Store this joined string in a variable named location.

## `Step 2: Download the JSON Data`
>
> OpenWeatherMap.org provides real-time weather information in JSON format. Your program simply has to download the page at  [http://api.openweathermap.org/data/2.5/forecast/daily?q=<Location>&cnt=3Links to an external site.](http://api.openweathermap.org/data/2.5/forecast/daily?q=%3CLocation%3E&cnt=3) , where  <Location>  is the name of the city whose weather you want.
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/57e24322-9993-4f56-997b-f8dd11281ef5)
>
> We have location  from our command line arguments. To make the URL we want to access, we use the %s  placeholder and insert whatever string is stored in location  into that spot in the URL string. We store the result in url  and pass urlto requests.get(). The requests.get()  call returns a Response  object, which you can check for errors by calling raise_for_status(). If no exception is raised, the downloaded text will be in response.text.

## `Step 3: Load JSON Data and Print Weather`
>
> The response.text  member variable holds a large string of JSON-formatted data. To convert this to a Python value, call the json.loads()  function. The JSON data will look something like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/0b0cbe9f-c5c8-4336-b0f9-5a009b71c5b8)
>
> You can see this data by passing weatherData  to pprint.pprint(). You may want to check  [http://openweathermap.org/Links to an external site.](http://openweathermap.org/)  for more documentation on what these fields mean. For example, the online documentation will tell you that the 302.29  after 'day'  is the daytime temperature in Kelvin, not Celsius or Fahrenheit.
>
> The weather descriptions you want are after 'main'  and 'description'. To neatly print them out, add the following:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/61cb46ba-6f6c-4391-8fd4-e776966d5569)
>
> Notice how the code stores weatherData['list']  in the variable w  to save you some typing (1). You use w[0], w[1], and w[2]  to retrieve the dictionaries for today, tomorrow, and the day after tomorrow’s weather, respectively. Each of these dictionaries has a 'weather'  key, which contains a list value. You’re interested in the first list item, a nested dictionary with several more keys, at index 0. Here, we print the values stored in the 'main'  and 'description'  keys, separated by a hyphen.
>
> When this program is run with the command line argument quickWeather.py San Francisco, CA, the output looks something like this:
>
![image](https://github.com/LPouliot/Sophomore-Fall-CSI-160-01-Python-Programming/assets/113251856/fd8cfec2-6846-4705-a338-7428da6cd44e)


## JSON Video Part One:
> 
> [Here](https://drive.google.com/drive/u/0/folders/17JUFQVmkjeD8JTuy5EEwU1Ouel0XcPOa)

## JSON Video Part Two:
> 
[Here](https://drive.google.com/drive/u/0/folders/17JUFQVmkjeD8JTuy5EEwU1Ouel0XcPOa)

## `Advanced tricks and elegant techniques`
>
> These are seven techniques widely used by experienced Python programmers.  Their use is optional, but understanding how they work will aid your understanding of how Python works, and they can simplify your code.
>
> A few notes: 
> * Identifying some of the code as the "Bad Way" is rather opinionated.  You should write code that you understand.  The techniques shown can simplify your code if you become comfortable with them, but they are not strictly necessary.
> * Some python programmers would argue that you should not use else statements with for loops, because these are so uncommon they will confuse some other programmers who read your code.









