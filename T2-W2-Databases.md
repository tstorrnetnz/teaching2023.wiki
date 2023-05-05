Your project will store data in some form or other. For example, you may include details of people, orders, things (books, cars, etc). We have already learned about using CSV/TXT files to store data. Databases are a more complex, but possibly more useful way to store and access data - depending on your need.

When designed correctly, a database can manage complex information easily. Repl (and Python) have many tools for managing databases, so it may be something you wish to use. If so, a simple relational database is what you will probably need.

## Introduction

The couple of videos below describe what a relational database is. You will need to watch these, so that you can begin to decide if they will be useful to you.

[ Flat File vs Relational Database Models ](https://www.youtube.com/watch?v=B-l3VQuxYrs) (2 mins)

[Relational Database Concepts](https://www.youtube.com/watch?v=NvrpuBAMddw) (5 mins)

## Using a database with Python and HTML

Python can be used to process data and HTML used to display the data - this will be the basis of your project. [This great tutorial](https://docs.google.com/document/d/1bM1MES_27XFF7hoHZEr7GCqr2WogTSGDEYFBxDf7z5g/edit#heading=h.7b9b5zyrfapf) shows the basics of how this works.

## Practice databases

To make even the most simple database will require you to think carefully about your data. This includes what tables and fields and how they are related. Once you have designed your database, it can be made using [SQLite Studio](https://sqlitestudio.pl/) - which will need to downloaded on to the computer you use.

The [Github wiki for SQLite Studio](https://github.com/pawelsalawa/sqlitestudio/wiki) and [various Youtube videos](https://www.youtube.com/results?search_query=sqlitestudio) will help you get started with this. Repl [also have some documentation on using SQLite in Repl.](https://docs.replit.com/hosting/databases/sqlite-on-replit)

Try designing and creating two databases:
1. A database for a music collection for friends to share music
1. A database for a library that lends out books

Don't make them too complicated!

## Repl.it Databases

Repl.it also has its own database, though it is quite simple.

There is a [useful page about this including a tutorial](https://docs.replit.com/hosting/databases/replit-database) that you should do.

## SQLAlchemy

This is really cool! SQLAlchemy is a python module that maps classes to a SQLite database meaning that you can use create and use the database directly from Python. It is sooo useful and I expect many of you will use this in your projects.

To get started in SQLAlchemy, follow this tutorial, but with the following notes/modifications to use it in repl.it

Tutorial URL [https://www.youtube.com/watch?v=AKQ3XEDI9Mw](https://www.youtube.com/watch?v=AKQ3XEDI9Mw)
**Setup to use SQLAlchemy in Repl.it**

1. Create a new repl python project.
1. In the shell for the project type `poetry add git+https://github.com/noneofyourbusiness1415252/replit-py
` and press enter - the shell should be next to the console.
1. Click on the packages icon in repl.it, search for sqlalchemy and install it

A few changes to the code - the imports should look like below

`from sqlalchemy import create_engine, ForeignKey, Column, String, Integer,CHAR`


`from sqlalchemy.orm import declarative_base  //change here`


`from sqlalchemy.orm import sessionmaker`

Watch out for indentation in the People class.

You will need to delete the database file between each run of the program.

[My completed tutorial can be found here.](https://replit.com/@trevorstorr/sqlalchemytest-2#main.py)
