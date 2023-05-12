## Introduction

We are very close to being able to make a working project. So far we have:
1. Revised L2 Python
1. Learned about L3 Python including classes and reading/writing to files
1. Followed a tutorial that used Flask and a SQLite database to read data from the database and display it on web pages in Repl. [Python Flask tutorial](https://docs.google.com/document/d/1bM1MES_27XFF7hoHZEr7GCqr2WogTSGDEYFBxDf7z5g/edit#heading=h.7b9b5zyrfapf)
1. Followed a tutorial on SQLAlchemy that allows you to create and manage a SQL database using only Python code, as well as create objects (of classes from entries in the database). [Link to SQL notes here.](https://github.com/tstorrnetnz/teaching2023/wiki/T2-W2-Databases#sqlalchemy)
1. Learned a little bit about managing code using Github.

To be ready for your assessment we also need to be able to:
1. Take input from a web page so that it changes/edits data in the database.
1. Use more complex web page design
1. Improve our project management skills

## Combining Flask and SQLAlchemy

The Flask tutorial was useful - but used an externally created database. The SQlAlchemy tutorial created a database, but was not connected to website (Graphical User Interface, or GUI). We are going to combine these two together into a mini-project - later we will add the ability to edit the data.

## For you to do

To do this you **must have first completed** both the Python Flask tutorial and the SQLAlchemy tutorial.

Rather than giving individual steps, your task is to create a new repl that combines the best of the Flask tutorial and the SQLAlchemy tutorial. The data will be about 5 people and the things they own. [The data can be found in this file.](https://github.com/tstorrnetnz/teaching2023/blob/main/resources/Data%20for%20flask-sqlalcemy%20exercise.txt)

Your Repl needs:

1. A database created using SQLAlchemy, the tables need to be people and things.
1. The program needs to check if the database already exists - [this Repl](https://replit.com/@trevorstorr/sqlalchemytestmodified) is an example of how to do that. The comments at the top explain it.
1. You need to display 4 pages - A title page, a page called people that lists the data about the people (separately), a page called things that lists the things (separately) and a page called 'who owns what' that lists the objects that each person owns
1. All the data needs to come from database queries, not hard coded!
1. It would be nice - but not essential - to have the people and object classes as separate files.

This is how I would do this, but you may think otherwise.
* Make the basic pages in Flask but with no database entries
* Create the people and object class
* In the main.py use SQLAlchemy to create the database and an if/else to not throw an error when rerunning the program
* Add the code to display the data from the database into the correct pages you created earlier

Good luck!
