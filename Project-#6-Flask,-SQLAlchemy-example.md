# People and Things

[People and Things on Replit](https://replit.com/@trevorstorr/PeopleThingsv2-edit#main.py)

The replit code has comments to help you understand what has been done, and how the code works. Some methods that you will find useful are:
* edit_person - shows an example of redirecting to another page based on an if statement
* update - shows how to update a record using SQLAlchemy, and also delete a record.

This is an example of using Flask and SQLAlchemy of some of the skills that you will need for your project.
**It is not an example project!**

It demonstrates some very useful techniques:
* Checking if the database exists
* Creating people objects (from the people class) and adding them to the database using SQLAlchemy
* The ability to edit a person once they have been created - by using a custom url for the person being created
* The ability to delete a person

What has not been done (but should be OK to do):
* Same for thing objects as people
* Change the relationships between people and things
* Validation of any data that is entered
* Use of any images in the database

![Screenshot from 2023-06-21 11-23-54](https://github.com/tstorrnetnz/teaching2023/assets/17152303/467a99d7-ff68-4126-b192-a6932e2d6e3f)

Selecting which person to edit.

![Screenshot from 2023-06-21 11-24-29](https://github.com/tstorrnetnz/teaching2023/assets/17152303/fc8855ad-0d4d-4140-a35e-9339281601bf)

The correct person is selected and details retrieved from the database. Any edited values will be saved (or the person deleted).

![Screenshot from 2023-06-21 11-25-04](https://github.com/tstorrnetnz/teaching2023/assets/17152303/cc02a030-49b3-4967-b5c0-93c6cf4f00ba)

Displays a list of the people, to confirm the details have been changed.

## Adding images in Flask

There are at least 2 ways of adding images to your Python-Flask project:
1. Storing the image itself as a binary blob in a class in your database
1. Uploading an image to a folder and storing the link/URL to the image in the database

## Storing images in the database

The advantages of this method are that you do not have to worry about image URLs or the image being mistakenly deleted. One concern though is database performance - which should not be a problem for our small databases.

There is a reasonably well commented example of this technique in this repl [SQLAlchemy Images](https://replit.com/@trevorstorr/sqlalchemy-images#main.py)

Some additional imports are necessary:

`from io import BytesIO`

`from flask import Flask, render_template, request, send_file, Response`

`from sqlalchemy import create_engine, ForeignKey, Column, String, Integer,CHAR, Text, LargeBinary, update`

`from werkzeug.utils import secure_filename`

The uploaded image is stored in the database as an instance of the Upload class. You may wish to rename this Image class. You could create a one-to-one or one-to-many relationship for associating images with other items in your database. You could also include image captions/alt text as fields for the image. You could even have as image as a direct field in for example a person class. In this example the image is accessed by pointing your browser at the repls URL and adding /download/1  or /download/2 to the URL. The image could easily be passed using the template render technique we have used previously.


![Screenshot from 2023-07-28 14-25-33](https://github.com/tstorrnetnz/teaching2023/assets/17152303/5d5fb557-74ae-4d9c-8d6d-e55fb55121c2)
![Screenshot from 2023-07-28 14-26-12](https://github.com/tstorrnetnz/teaching2023/assets/17152303/cf8b8f6b-540f-43ae-afdb-86d42283f5c2)
![Screenshot from 2023-07-28 14-26-59](https://github.com/tstorrnetnz/teaching2023/assets/17152303/d0cf567a-a2a2-4690-b2c6-ee3e38469919)

## Storing images in an uploads folder

In this method, images are stored in a dedicated folder and the url (location) of the image stored as a separate field in the database, as part of the person class.

There is a reasonably well commented example of this technique in this repl [SQLAlchemy Images in a folder](https://replit.com/@trevorstorr/PeopleThingsv2-images-in-folder#main.py).

1. The person class needs a column adding for the url `url = Column("imageURL", String(255))#url of image`
1. The constructor has url added - but we give it a default value of "None" so that we can create people without an image. None is a special type that is 'nothing' - different from "" which is an empty String `def __init__(self, ssn, first, last, gender, age, url=None):`
1. We also add a get_url method 

   ```
   def get_url(self):
   return self.url
   ```
1. In the add a person route we need to add code to process an image and create a person including the url
    ```
    image = request.files['image']
    image_url = secure_filename(image.filename)
    image.save(os.path.join('static/uploads', image_url))
    ```
1. When we add the newly created person, make sure we include the url parameter
`p = Person(ssn, first_name, last_name, gender, age, image_url)#add image url`
1. Create two folders static and uploads (uploads inside static) Case sensitive!
1. In the people.html file, we add extra code to loop through any images when we visit the people page.
    ```
    Example using a loop below:
    {# Jinja loop, almost like Python #}
    {# set - used to create a variable #}
    {# if is string - is used as not all the url variables have a value #}
    {# {{url}}  is used to access the the url} #}
    {% for result in query_results %}
        <li>{{ result}}</li>
    {% if result.get_url() is string%}
    {% set url =  "/static/uploads/" + result.get_url() %}
    <img src= {{url}} alt="my image" width="120" height="180" />
    {% endif %}
    {% endfor %}
    ```
1. The add person page has the image upload html added
`<input type="file" name="image">`

![Screenshot from 2023-08-11 15-08-43](https://github.com/tstorrnetnz/teaching2023/assets/17152303/cb25cd9e-adba-44c4-aaef-f38f30d546ad)

Image of folder structure



![Screenshot from 2023-08-11 10-51-17](https://github.com/tstorrnetnz/teaching2023/assets/17152303/506dc8c2-3bc6-45c9-91ea-7ffab72ae7b0)


Image button on add_person.


![Screenshot from 2023-08-11 10-51-42](https://github.com/tstorrnetnz/teaching2023/assets/17152303/d3330d42-b074-4376-a9df-fbb7e6658180)


Person displayed on the people page
 
## One-to-Many Relationships

[Link to one-to-many Repl](https://replit.com/@trevorstorr/PeopleThingsv3-one-to-many#main.py)

### Resources
This was pieced together from a wide-range of resources including:
* [SQLALchemy: One to many-relationships](https://wahlstrand.dev/posts/2022-03-07-one-to-many/)
* [Inserting new records with one-to-many relationship in sqlalchemy](https://stackoverflow.com/questions/16433338/inserting-new-records-with-one-to-many-relationship-in-sqlalchemy)
* [How to query a one to many/many to many relationship in Flask SQL Alchemy?](https://stackoverflow.com/questions/39206298/how-to-query-a-one-to-many-many-to-many-relationship-in-flask-sql-alchemy)
* [SQLAlchemy+Flask Many to one relationship](https://stackoverflow.com/questions/35753102/sqlalchemyflask-many-to-one-relationship)
* [Create One To Many Database Relationship - Flask Fridays #28](https://www.youtube.com/watch?v=mwjrtntk0PE)
* [Creating One-To-Many Relationships in Flask-SQLAlchemy](https://www.youtube.com/watch?v=VVX7JIWx-ss)

Some things to look out for when you research your own - many tutorials use a db model class structure that looks like this:

`message = db.Column('message', db.String)`

But we have used a session based structure:

`message = Column('message', String)`


So far our database has had one-to-one relationships (e.g. one thing has just one owner). Sometimes though we need to make use of one-to-many relationships. For example think of someone using (or borrowing) the things in our database, where someone can use more than one thing at a time. In this case we have a one (person)-to-one (thing) relationship for owning and a one (person)-to-many (things) relationship for using. We can make our database do this using SQLAlchemy.

In this example we are going to create a Column in the People class that holds a list of Things that the person is using. This uses something called relationships.

1. Ensure you have relationship as an import
`from sqlalchemy.orm import declarative_base, relationship`
1. Move the whole of the Thing class so that it is before the Person class. This is because we reference the Thing class from the Person class - and cannot do this if we have it after the Person class!
1. In the Person class add an extra table called things_used as follows: 
`things_used = relationship('Thing', foreign_keys=[Thing.user_id],backref='user', lazy='dynamic')` Relationship indicates that what follows is a relationship! Thing means it is a relationship with the Thing class, foreign_keys=[Thing.user_id] indicates that the key is in the user_id column of the Thing (this is needed in our particular case as we also have a foreign key for owner), backref-'user' creates a two-way relationship with the Thing class and lazy=dynamic reloads the database after every query (good for small databases where data might change).
1. In the Thing class add an extra table as follows:
`user_id = Column(Integer, ForeignKey('people.ssn'))`

Your Thing tables should now look like this:

![Screenshot from 2023-08-01 14-43-03](https://github.com/tstorrnetnz/teaching2023/assets/17152303/a12cb932-9755-4d40-832e-b8a2a3a99bc2)

And your Person tables like this:

![Screenshot from 2023-08-01 14-44-27](https://github.com/tstorrnetnz/teaching2023/assets/17152303/a53a33bd-5b26-40f1-a7ea-d56a44eadad5)

You will also need to create a route and page for "Who uses what" as well as menu options for this. The query to get the information is simply `results=session.query(Person).all()` because we want to get all the people. In the 'test' code we use a couple of for loops to go through the people and then the list of things they used (lines are commented to show this).

The HTML page also has a similar loop within a loop to display the things used for each person.

Finally, I added multiple things used to the first two people on lines 136-7 using

`p1.things_used = [t1,t3,t5]`

`p2.things_used = [t2,t4,t6]`

This is the output:


![Screenshot from 2023-08-01 15-01-21](https://github.com/tstorrnetnz/teaching2023/assets/17152303/a7ffb72b-5bbb-4509-b1d5-db272e9a8916)
