#Design Document

* Language: C++ (w/C++14)
  * Source File Extension .cc
  * Header File Extension .h
* Compiler: g++ (v 4.9.0)
* Build System: cmake (v 2.8.12)
* Testing Framework: [GoogleTest (v 1.7.0)](https://code.google.com/p/googletest/)

##Database Engine
###State the purpose of your project/sub-system
The Database Engine is a Database Management System (DBMS) based on
the principles of relational algebra. The Engine understands a subset
of the SQL language (defined below).

Database Engines are needed to quickly create, access and edit
databases in order to implement a variety of applications. Many
applications can be implemented on top of a database, e.g. payrolls,
banking systems, blogs, etc.

###Define the high level entities in your design
Database := "A Collection of Tables"
Table := "A List of N-Tuples, with Attributes for Columns N-Tuples for Rows"
Tuples := "A list of entries with types given by the attribute"

Query := "A valid statement according to the grammar that operators
on the database"

Engine := "A program to create, access and edit a database"
App := "Sits on top of a Database Engine and implements and front-end,
(e.g. blog)"

TODO: Create Diagram
###For each entity, define the low level design
A tuple will be implemented using a
std::vector<std::vector<string>> tuple. Each entry, n in the vector will be a
attribute for column n.

A Table is a std::set of tuples. A table can hold any number of
tuples with any number of attributes.

####Grammar:
```
query := relation-name <- expr ;

relation-name := identifier

identifier := alpha { ( alpha | digit ) }

alpha := a | … | z | A | … | Z | _

digit := 0 | … | 9

expr := atomic-expr | selection | projection | renaming | union | difference | product

atomic-expr := relation-name | ( expr )

selection := select ( condition ) atomic-expr

condition := conjunction { || conjunction }

conjunction := comparison { && comparison }

comparison := operand op operand | ( condition )

op := == | != | < | > | <= | >=

operand := attribute-name | literal

attribute-name := identifier

literal := intentionally left unspecified (strings, numbers, etc.)

projection := project ( attribute-list ) atomic-expr

attribute-list := attribute-name { , attribute-name } 

renaming := rename ( attribute-list ) atomic-expr

union := atomic-expr + atomic-expr

difference := atomic-expr - atomic-expr

product := atomic-expr * atomic-expr
```

####Query Grammar:
```
command := ( open-cmd | close-cmd | write-cmd | exit-cmd | show-cmd | create-cmd | update-cmd | 
    insert-cmd | delete-cmd ) ; 

open-cmd := OPEN relation-name 

close-cmd := CLOSE relation-name 

write-cmd := WRITE relation-name 

exit-cmd := EXIT 

show-cmd := SHOW atomic-expr 

create-cmd := CREATE TABLE relation-name ( typed-attribute-list ) PRIMARY KEY ( attribute-list ) 

update-cmd := UPDATE relation-name SET attribute-name = literal { , attribute-name = literal } WHERE condition 

insert-cmd := INSERT INTO relation-name VALUES FROM ( literal { , literal } ) | 
    INSERT INTO relation-name VALUES FROM RELATION expr 

delete-cmd := DELETE FROM relation-name WHERE condition 

typed-attribute-list := attribute-name type { , attribute-name type } 

type := VARCHAR ( integer ) | INTEGER 

integer := digit { digit }

A program in our data manipulation language (DML) is then defined as:

program := { ( query | command ) }


```
###Benefits, assumptions, risks/issues

##Database App Testing
###State the purpose of your project/sub-system
* write a few paragraphs that describe what the project or sub-system does.
  * What is the problem it is trying to solve?
  * Why does it need to exist?
  * Who will use it?

###Define the high level entities in your design
###For each entity, define the low level design
###Benefits, assumptions, risks/issues

##References
* [How to write an effective design document](http://blog.slickedit.com/2007/05/how-to-write-an-effective-design-document/)
