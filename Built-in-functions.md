# BUILT-IN FUNCTIONS

Numeric

            INTEGER(x)   Constructs integer from x.
            FLOAT(x)     Constructs float from x.
            ROUND(x)     Returns float x rounded to integer.

String

            STRING(x)    Constructs string from x.
            LOWER(x)     Returns lower case string x.
            UPPER(x)     Returns upper case string x.
            TRIM(x)      Returns string x trimmed.
            REPLACE(s,f,r)
                         Finds string f in s and replace with r.
            INDEXOF(f,s)
                         Returns index of sub string f in
                         string s.
            SUBSTRING(s,i,l)
                         Returns sub string from string s
                         starting at index i of length l.
            CHAR(x)      Constructs string value of length one from
                         integer x Unicode character.

Date

            DATETIME(x)  Constructs date/time from string parameter.
            GETDATE()    Current date and time.

Binary

            BYTE(x)      Constructs binary value of length one from
                         byte value x.
            BINARY(x)    Constructs binary value from parameter.

Various

            LEN(x)       Returns length of string or list x.
            ISNULL(x,y)
                         Use alternative expression y if
                         expression x is null.
            SETOF(x)     Constructs set value from list of
                         strings x.
