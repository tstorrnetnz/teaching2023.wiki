Classes and Objects continued

Following on from the previous week, we will look a little further at how to use classes and objects. We will learn how to code classes in a separate file, make a list of obects (instances of a class), read a text file into a class and search through the list.

This will mean that you can use a text or comma separated value (CSV) file as your source of data, and load the information into your program in a way that is efficient, safe and easy to access.

Last week we used cars as an example, which we will build on this week. The [list of classes Repl](https://replit.com/@trevorstorr/list-of-classes#main.py) has a separate module (file) for cars, and a list for the cars (listOfCars). Two cars are created and appended to the list. Finally a for loop is used to get the Make values from the car objects in the list, match them to a search criteria, retrieve the car object and print it out.

The [cars class from csv Repl](https://replit.com/@trevorstorr/Car-Class-from-csv#main.py) is really neat! It uses a csv reader to read the csv file and then create a car object from each line and load it into the listOfCars list.

Two references will be useful [Geeks for Geeks - reading csv files in python](https://www.geeksforgeeks.org/reading-csv-files-in-python/) and this [stackoverflow post](https://stackoverflow.com/questions/47445586/how-to-read-the-contents-of-a-csv-file-into-a-class-with-each-csv-row-as-a-class), of course there are many other useful resources for you to find on the internet.

## For you to do:
1. Using the two examples above as a guide, create a csv file of your favourite music - have at least 10 different items and at least 5 different fields e.g. Artist name, year, title etc. Create a program with a separate class for your music and load your csv file into a list of your music, using your music class to hold data about the music. Ensure you have setter and getter fields.
1. This next problem is a challenge. Using your program in 1 above, write some code to change the value of one of your music objects in your music list. You will need to use the getter and setter methods that you coded. Write back your data to the CSV file - how will you do this?

