## KEYS

A fully specified record key has the format:

            <database> ':' <dataset> '\' <record key>

e.g.

            USERS:user\1
            USERS:name\john

When an element of a fully specified record key contains
special characters, the element can be quoted using
double quotes, e.g.

            USERS:user\"rec 1"
            USERS:email\"john@test.com"

A record key can be extended with a field key or list index in
cases where the value is a dictionary or list:

            [ <database> ':' ] <dataset> '\' <record key>
                ( [ '.' <field key> ] [ '[' <list index> ']' ] )*

e.g.

            USERS:user\7.email
            USERS:user\7.addresses[0].city
