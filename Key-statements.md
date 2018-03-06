# KEY STATEMENTS AND EXPRESSIONS

The following key statements and expressions are provided:

            INSERT <value ref> <value>
            UPDATE <value ref> <value>
            APPEND <value ref> <value>
            SELECT <value ref>
            DELETE <value ref>
            EXISTS <value ref>
            MKPATH <record ref>

<value ref> references a record or a value.

For example, referencing a record:

            INSERT db:ds\1 "Hello"
            UPDATE db:ds\1 "world"
            INSERT db:ds\test1 {name:"John";age:20}
            DELETE db:ds\1
            INSERT db:ds\test2 [1,2,3,"4"]

When the value in a record is a dictionary or a list, the
statements can be extended to access elements of the value,
for example:

            UPDATE db:ds\test1.name "Andile"
            DELETE db:ds\test1.age
            UPDATE db:ds\test2[3] 4

The insert statement for a dictionary value accepts a
dictionary as parameter. To reference the root dictionary,
append .@ to the value reference, for example:

            INSERT db:ds\test1.@ {city:"NY"}

