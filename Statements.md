# STATEMENTS

## 1. If statement

For example:

            IF @a = @b THEN
                SET @c = 1
            ELSE
                BEGIN
                  SET @c = 2
                  SET @d = 3
                END


## 2. While statement

The while statement executes a block of code while a
condition is true.

For example:

            WHILE @a < @b
            BEGIN
                SET @a = @a + 1
            END


## 3. Database and dataset management statements

Databases and datasets can be created and destroyed using
the CREATE and DROP statements, e.g.

            CREATE DATABASE DB
            CREATE DATASET DB:ds

            DROP DATASET DB:ds
            DROP DATABASE DB


## 4. Scope statements

SET is used to assign a value to a variable in the
current scope, e.g.

            SET @myvar = "Hello"

Variables can be accessed in any expression, e.g.

            SET @myvar = @myvar + " world"


## 5. Iteration statements

If needed, all records in a dataset can be iterated.
The iterator is stored in a local variable which resolves
to true while there are more records available.

For example:

            ITERATE_RECORDS DB:ds @iter
            WHILE @iter
            BEGIN
              SET @key = ITERATOR_KEY @iter
              SET @val = ITERATOR_VALUE @iter
              ITERATE_NEXT @iter
            END

