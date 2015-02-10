# Proposed Usage

This is how I think the app can make use of the db.These aren't real functions yet...or maybe ever depending on how we decide to do this.

# App
```C++
#include "database.h"
#include "sqltypes.h"

int main() {

  // Create Database
  Database db();

  // Create Tables
  db.execSQL(
      "CREATE TABLE posts (id INTEGER, title VARCHAR(1024), author "
      "VARCHAR(128), datetime TIMESTAMP, content VARCHAR(32768), "
      "enableComments BOOLEAN) PRIMARY KEY(id)");

  // Write Tables
  db.writeall();
  // Close Tables
  db.closeall();
}
```
