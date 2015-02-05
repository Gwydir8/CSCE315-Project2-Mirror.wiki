#Grammar
The Database Engine makes use of queries that are defined by the following grammar:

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
