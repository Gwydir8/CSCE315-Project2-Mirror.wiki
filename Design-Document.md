#Design Document

##Purpose of Project
###Database App
...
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

###Database Management System
The Database Management System has 4 main parts:

* **Engine** := The Engine is the core of the DBMS. It validates the actions of each of its three arms
  1. **Parser** := The Parser breaks down queries into functions and classes in C++ that the Engine understands
  2. **DML Interface** := The DML Interface handles the queries sent from the DB App and sends back the queried information
  3. **File I/O** := The I/O arm handles how the database is represented on the filesystem
  

* **Database** := The Database is a Collection of Tables
* **Tables** := The Blog App will have the following Tables
  * **Posts** (**ID**, Title, AuthorID, DateTime, Content, CommentEnabled)
    * ID: INT, Title: VARCHAR(1024), AuthorID: INT, DateTime: TIMESTAMP,
      Content: VARCHAR(32768), CommentEnabled: BOOLEAN
  * **Authors** (**ID**, Name)
    * ID: INT, Name: VARCHAR(128)
  * **Tags** (**ID**, Name)
    * ID: INT, Name: VARCHAR(128)
  * **TagMap** (**ID**, PostID, TagID)
    * ID: INT, PostID: INT, TagID, INT
  * **Comments** (**ID**, **PostID**, **AuthorID**, **DateTime**, Content, inRefToID)
    * ID: INT, PostID: INT, AuthorID: INT, DateTime: TIMESTAMP,
      Content: VARCHAR(2048), inRefToID: INT

* **Database** := A Collection of Tables
  * **Table** := A List of N-Tuples, with Attributes for Columns N-Tuples for Rows
  * **Tuples** := A list of entries with types given by the attribute

* **Engine** := A program to create, access and edit a database using queries
  * **Query** := A valid statement according to the grammar that operators on the database

TODO: Create Diagram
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
...
###Database Engine
A tuple will be implemented using a
`std::vector<std::vector<string>> tuple`. Each entry, n in the vector will be a
attribute for column n.

A Table is a std::set of tuples. A table can hold any number of
tuples with any number of attributes.

##Benefits, Assumptions, & Risks
###Benefits
###Assumptions
###Risks

***
######References
* [How to write an effective design document](http://blog.slickedit.com/2007/05/how-to-write-an-effective-design-document/)
