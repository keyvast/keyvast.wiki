# SESSION CONTEXT

Sessions can switch context to a default database and/or
dataset.

By default no context is selected and key statements
and expressions need to specify the database and dataset,
e.g.

            INSERT db:ds\1 "Hello"

Context is switched using the 'USE' statement.

When context is switched to a database, the database key
can be omitted from keys, e.g.

            USE db
            INSERT ds\1 "Hello"

When context is switched to a dataset, both the database
and dataset keys can be omitted from keys, e.g.

            USE db:ds
            INSERT 1 "Hello"

To reset context back to none, issue the USE command with
an asterisk, e.g.

            USE *
