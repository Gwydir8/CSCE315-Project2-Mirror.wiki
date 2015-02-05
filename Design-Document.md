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

* **App** := "Sits on top of a Database Engine and implements and front-end, (e.g. blog)"

###Database Engine

* **Database** := "A Collection of Tables"
  * **Table** := "A List of N-Tuples, with Attributes for Columns N-Tuples for Rows"
  * **Tuples** := "A list of entries with types given by the attribute"

* **Engine** := "A program to create, access and edit a database using queries"
  * **Query** := "A valid statement according to the grammar that operators on the database"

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
