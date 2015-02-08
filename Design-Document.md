#Design Document

##Purpose of Project
###Database App

The whole project consists of two parts; the database management system, and the database application. These two parts will work together to achieve a user-friendly electronic diary application. However, without both parts the system cannot work. The database management system is required to provide relational algebra in order to manipulate relations.
The data base application covers aspects that a DML doesn’t cover. 

The DML does not include input and output controls or any control flows. With the help of a hybrid code where the main language is C++, we can make most of the user interface. This will provide display menus, keyboard inputs from the users and outputs of the application. Thus, with this application the DML will become more user-friendly.

The end result of the application and the DML together will function like a blog. This blog will have a user interface with the help of the application and therefore, it will be useful to people who are seeking to use a social electronic diary.

###Database Engine
The Database Engine is a Database Management System (DBMS) based on
the principles of relational algebra. The Engine understands a subset
of the SQL language (defined below).

Database Engines are needed to quickly create, access and edit
databases in order to implement a variety of applications. Many
applications can be implemented on top of a database, e.g. payrolls,
banking systems, blogs, etc.

##High Level Design
###Database App
There are three parts to a database app:
* **User I/O** := The App defines a CLI interface for the user
* **App Logic** := The App handles how it makes use of the DBMS, what tables contain what, how views are constructed, etc.
* **DBMS** := The App Logic interfaces with the DBMS through the DML interface

![prob2](https://github.tamu.edu/github-enterprise-assets/0000/0780/0000/0187/12612fa0-afc7-11e4-9f2c-6d66ce502755.jpg)

###Database Management System
The Database Management System has 4 main parts:

* **Engine** := The Engine is the core of the DBMS. It validates the actions of each of its three arms
  1. **Parser** := The Parser breaks down queries into functions and classes in C++ that the Engine understands
  2. **DML Interface** := The DML Interface handles the queries sent from the DB App and sends back the queried information
  3. **File I/O** := The I/O arm handles how the database is represented on the filesystem

![Database Engine Diagram](https://github.tamu.edu/gwydir8/CSCE315-Project2/raw/master/docs/DBEngine%20Diagram.png)
###Database
####Definitions
* **Database** := A Collection of Tables
  * **Table** := A List of N-Tuples, with Attributes for Columns N-Tuples for Rows
  * **Tuples** := A list of entries with types given by the attribute

####Relationships
* A post has 1 author, many tags, and if it has comments enabled, many comments.
* An author has many posts and many comments.
* A tag has many posts.
* A comment has 1 author, 1 post and references at most 1 other comment.

For Entity-Relationship Diagram:
* **Database** := The Database is a Collection of Tables
* **Tables** := The Blog App will have the following Tables
  * **Posts** (**ID**, Title, AuthorID, DateTime, Content, CommentEnabled)
    * ID: INT, Title: VARCHAR(1024), AuthorID: INT, DateTime: TIMESTAMP, Content: VARCHAR(32768), CommentEnabled: BOOLEAN
    * A Post has 1 author
  * **Authors** (**ID**, Name)
    * ID: INT, Name: VARCHAR(128)
  * **Tags** (**ID**, Name)
    * ID: INT, Name: VARCHAR(128)
  * **TagMap** (**ID**, PostID, TagID)
    * ID: INT, PostID: INT, TagID: INT
    * TagMap maps posts to tags. Each row has 1 postID and 1
      TagID. For a post to have many tags it must have many rows, 1
      for each tag.
  * **Comments** (**ID**, **PostID**, **AuthorID**, **DateTime**, Content, inRefToID)
    * ID: INT, PostID: INT, AuthorID: INT, DateTime: TIMESTAMP, Content: VARCHAR(2048), inRefToID: INT
    * A Comment has 1 post, 1 author, and references 1 other comment
      or 0 (it is the root comment)

![Entity-Relationship Diagram for Database](https://github.tamu.edu/gwydir8/CSCE315-Project2/raw/master/docs/Entity-Relationship%20Diagram.png)
##Low Level Design
### Design Choices
We have chosen the following languages and frameworks.

* Language: C++ (w/C++14)
  * Source File Extension .cc
  * Header File Extension .h
* Compiler: g++ (v 4.9.0)
* Build System: cmake (v 2.8.12)
* Testing Framework: [GoogleTest (v 1.7.0)](https://code.google.com/p/googletest/)

###Database App
There are three parts to a database app:
#### User I/O
The App defines a CLI interface for the user. In other words it allows input and outputs interactions between user and the app. It takes in command line inputs from user and loads the information into the application.
#### App Logic
The application decides how it will utilize the information that the DBMS contains. For example, tables contain information of all entries, they contain author’s name the title of the post, the date of when the post was created. The app will make use of this information accordingly, so if the user wants to look at an entry from a date, the application will go through the tables and pull out entries from that date.
#### DBMS
The App Logic interfaces with the DBMS through the DML interface. SQL data change statements modify stored data but not the schema or the database objects. SQL manipulates persistent database objects using the SQL schema states (select, insert, update and delete.)
###Database Management System
#### File I/O
The File I/O arm of the Database Management System directly reads and
writes the ASCII text files that represent the tables in the database.
#### Parser
The Parser arm of the DBMS parses SQL and translates this into
functions that the Engine can directly work with (C++ functions/Classes).
#### Engine
The Engine sits between the other 3 arms of the DBMS. It controls
communications between each arm. For example, a query may come over
the DML interface. The Engine asks the parser to translate the
actions. The Engine then may read or write the database through the
File I/O arm according to the query and then transmit the output back
over the DML interface.
#### DML Interface
The DML Interface handles the queries sent from the DB App and sends
back the queried information. It alone directly communicates with the
DB App and formats input and output accordingly.

##Benefits, Assumptions, & Risks
###Benefits
Since the end result will be a simple application only for electronic diary purposes, it will be a simple application that is user-friendly. It will have simple design so people of all ages can use the database application without trouble.
TODO
###Assumptions
1.) The Database Application and DBMS itself make the assumption that the
app and database will be stored and run locally.

2.) Another assumption that the Database application makes is that the information input by the user is correct and that the database will be able to interpret the information and send the right information.
TODO
###Risks
1.) Because our App and Database are only meant to be run locally, there
is absolutely no security of any type implemented. There is no sort of
authentication before creating a post or comment, one could easily
masquerade as someone else in a post or the comments section. The only
type of authentication is whatever may be implemented on the system
being used to run the App and Database.

2.) The application will have error checking however sometimes the input seems right but it is actually not right. For example, if a person's entry includes something out of the ordinary like a semicolon, that could harm the database. So, assuming that the user will give a correct input could be harmful to the database.
***
######References
* [How to write an effective design document](http://blog.slickedit.com/2007/05/how-to-write-an-effective-design-document/)