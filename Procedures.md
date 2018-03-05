# PROCEDURES

Procedures can be transient or persitent.

Transient procedures exist for the lifetime of the session
that created them.

Persistent procedures are defined in the context of a
database.

Procedures can return a value to the caller using the
RETURN statement.

RETURN causes the procedure to exit execution.

Example of persitent procedure:

            CREATE PROCEDURE DB:proc1(@val1, @val2)
            BEGIN
              SET @temp = @val1 + @val2
              RETURN @temp
            END

            USE DB

            EVAL proc1(1, 2)

            DROP PROCEDURE DB:proc1

A transient procedure is defined without a database
reference, e.g.

            CREATE PROCEDURE proc2(@val1, @val2)
            BEGIN
              SET @temp = @val1 + @val2
              RETURN @temp
            END
