#Development Log

#### February 4, 2015
Sam Gwydir (9:00-9:20AM):
 * Created repository.
 * Created development log and design document stubs.
 * Created team info page.

#### February 9, 2015

Sam Gwydir (10:00-11:00AM): 
 * Added execDML to engine.h
 * Declared and added return type for createTable in engine.h
 * Added new functions to engine.h and commented on parts that have to be implemented.

#### February 10, 2015

Sam Gwydir (3:10-4:00PM):
 * Added Sqltypes.h to the engine folder.
 * Added relation.h and attribute.h to the engine folder.
 * Added an INVALID type to sqltypes.h
 * Changed createTable in engine.h.

#### February 11, 2015

Daniel Koon (5:03-6:11PM): 
 * Added setters to attribute.h .
 * Defined createTable in engine.h.
 * Included primarykey() in relations.h.

Sam Gwydir (8:00-8:39PM):
 * Added more function declarations to engine.h: dropTable, inserTuple, showTable, 
 dropTuple and closeTable.

#### February 12, 2015

Daniel Koon (7:12-9:09PM):
 * Added getters and setters to relation.h.
 * Added operators to sqltypes.h.
 * Implemented engine.h, engine.cc and relation.h: added find_table, get_table, 
 get_all_tables and rename_attribute.

#### February 13, 2015

GROUP (4:10-5:10PM):
 * Changed attribute.h to column.h, now there is no need for attributes.
 * Fixed openTable to a point where it returns the success of constructor.
 * Made it so that a tuple contains a vector of strings.

Daniel Koon (6:00-7:12PM):
 * Defined insertTuple in engine.cc.
 * Defined writeTable in engine.cc.
 * Fixed bools in column.h.

Nicolas Juarez (6:13-6:45PM):
 * Added rename_table to relation.h.

#### February 14, 2015

Rabia Gunonu (5:20-6:22PM):
 * Fixed unsigned int errors in engine.cc.
 * Defined dropTable in engine.cc.

Daniel Koon (6:10-7:05PM):
 * Defined showTable in engine.cc.
 * Added constructors.
 * Defined setTable and dropTuple in engine.cc.

Sam Gwydir (6:10-7:22PM):
 * Added main.cc that tests the database.
 * Fixed some simple errors such as semicolons and extra commas.
 * Added build instructions and fixed Cmake.
 * Compiled the files.

#### February 15, 2015:

Sam Gwdir (9:00-11:03AM)
 * Created a line drawing function in main.cc.
 * Added list and print open tables in main.cc
 * Shortened some functions to have better readability.
 * Added Insert_Entry, [] operator to column.h.
 * Used insert_entry instead of push_back in engine.cc.
 * Fixed the code to a point where –Wreorder warnings don’t show anymore.

Nicolas Juarez (8:30-9:30AM):
 * Fixed comments and indentation.

Daniel Koon (2:10-3:13PM):
 * Defined find_tuple_index in engine.cc.
 * Defined dropTuple, dropTable, closeTable, setTable and showTable in engine.cc

Rabia Gunonu (2:10-3:13PM):
 * Added constructors.

GROUP (4:00-6:30PM):
 * Rearranged logic readability. Some lines are easier to read now.
 * Fixed openTable bug. Now the table writes outputs correctly.
 * Changed openTable incrementations because there were one too many outputs.
 * Added some parts of the relational algebra.

Sam Gwydir (9:30-11:45):
 * Added find_relation to engine.cc.
 * Implemented engine.cc, relation.cc, relation.h, main.cc and engine.h to make sure 
  everything compile with the latest additions. 
 * Changed main.cc to test every part of the engine.

GROUP(11:45-11:50PM):
 * Did final testing and compiling before turning in the assignment.  

#### February 16, 2015:
Sam Gwydir:
* Reformatted files for readability.
* Relocated files into lib.
* Fixed errors that occurred during the completion of the remaing parts.

#### February 17, 2015:
Sam Gwydir:
* Completed the remaining features of the DBE.
* Added grammar.h.

#### February 18, 2015:
Sam Gwydir:
* Fixed compiling errors.

#### February 19, 2015:
Sam Gwydir:
* Added Grammar to grammar.h.
* Made build install boost and ccache.
* Fixed compiling errors.

Daniel Koon:
* Added Grammar to grammar.h.
* Fixed compiling errors.

#### February 20, 2015:

Sam Gwydir:
* Deleted some functions that did not work in grammar.h.

Daniel Koon:
* Fixed compiling errors.

#### February 21, 2015:

Sam Gwydir:
* Added sample phrases to main.cc

#### February 27, 2015:

Sam Gwydir:
* Implemented grammar.h, engine.cc, engine.h, main.cc and grammar_objects.h so that 
engine directly uses grammar to parse SQL.

#### February 28, 2015:

Sam Gwydir:
* Removed parser.h and parser.cc.
* Updated grammar.h, engine.cc, grammar_objects.h and main.cc. 
* Fixed compiling errors.

#### March 1, 2015:

Sam Gwydir:
* Moved command to use expressions.
* Removed unused functions in engine.cc.
* Implemented grammar.h and grammar_objects.h so that all commands have recursive expressions.
* Moved function definitions from grammar_objects.h to grammar_objects.cc.
* Fixed header declarations.
* Fixed parser.cc and parser.h so that grammar and objects can be included without errors.
* Fixed compiling errors.

Daniel Koon:
* Fixed unsigned comparison warnings.
* Added parser.cc and parser.h.
* Added engine methods that took relation as arguments.
* Added relation rename_column.
* Defined some of the command layout in engine.cc, engine.h and parser.cc.
* Fixed compiling errors.