Classes and Objects continued

Following on from the previous week, we will look a little further at how to use classes and objects. We will learn how to code classes in a separate file, make a list of obects (instances of a class), read a text file into a class and search through the list.

This will mean that you can use a text or comma separated value (CSV) file as your source of data, and load the information into your program in a way that is efficient, safe and easy to access.

Last week we used cars as an example, which we will build on this week. The [list of classes Repl](https://replit.com/@trevorstorr/list-of-classes#main.py) has a separate module (file) for cars, and a list for the cars (listOfCars). Two cars are created and appended to the list. Finally a for loop is used to get the Make values from the car objects in the list, match them to a search criteria, retrieve the car object and print it out.

The [cars class from csv Repl](https://replit.com/@trevorstorr/Car-Class-from-csv#main.py) is really neat! It uses a csv reader to read the csv file and then create a car object from each line and load it into the listOfCars list.